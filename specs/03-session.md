# 03 — Session

## Overview

A session is a live collaborative context owned by a Vemde server. A server MAY host many sessions. When a session starts and stops is an implementation decision.

Each connection joins exactly one session. A connection becomes a peer when the server accepts its `vemde.session.hello`.

## Lifecycle

```
Client                                     Server
  |                                          |
  |--- vemde.session.hello (request) ------->|
  |<-- vemde.session.welcome (reply) --------|   or vemde.error
  |                                          |
  |          (peer is in the session)        |
  |                                          |
  |--- vemde.session.leave ----------------->|   client leaves
  |                       transport closed   |
  |                                          |
  |<-- vemde.session.closed -----------------|   or the server ends it
  |                       transport closed   |
```

Until the welcome:

- the client MUST NOT send anything except `vemde.session.hello`;
- the server MUST NOT send anything except the reply to it.

A server MAY close a connection that does not send `hello` within a timeout of its choosing.

The welcome is a complete snapshot of everything the peer is allowed to see. Every later change reaches the peer as an ordered delta.

## Messages

### `vemde.session.hello` — Client → Server, request

**Protobuf**
```proto
message SessionHello {
  repeated uint32 versions     = 1;  // protocol versions the client supports
  string session               = 2;  // target session; empty if the binding selects it
  ClientInfo client            = 3;
  repeated string capabilities = 4;  // see Capabilities
  repeated string plugins      = 5;  // plugin protocol URIs the client implements
  string display_name          = 6;  // a hint; the server may ignore it
  Credentials credentials      = 7;  // optional
  string resume_token          = 8;  // from an earlier welcome, to resume
}

message ClientInfo {
  string name    = 1;  // e.g. "uvemde-web"
  string version = 2;
}

message Credentials {
  string scheme = 1;  // defined by the server or an auth plugin
  string token  = 2;
}
```

**JSON**
```json
{
  "type": "vemde.session.hello",
  "id": 1,
  "payload": {
    "versions": [0],
    "client": { "name": "uvemde-web", "version": "0.1.0" },
    "capabilities": ["presence", "contributions", "ui.input", "ui.notify"],
    "plugins": ["https://ulus.tech/vemde/git/1"],
    "displayName": "alice"
  }
}
```

---

### `vemde.session.welcome` — Server → Client, reply to `hello`

**Protobuf**
```proto
message SessionWelcome {
  uint32 version                         = 1;   // chosen protocol version
  string session_id                      = 2;
  string peer_id                         = 3;   // assigned to this connection
  string resume_token                    = 4;   // empty if the server does not support resume
  bool   resumed                         = 5;
  ServerInfo server                      = 6;
  repeated string capabilities           = 7;   // none are defined yet
  repeated PluginInfo plugins            = 8;   // 11 — Plugins
  repeated Peer peers                    = 9;   // 04 — Peers; includes this peer
  repeated DocumentInfo documents        = 10;  // 05 — Workspace
  repeated Contribution contributions    = 11;  // 09 — Contributions
}

message ServerInfo {
  string name    = 1;
  string version = 2;
}
```

**JSON**
```json
{
  "type": "vemde.session.welcome",
  "re": 1,
  "payload": {
    "version": 0,
    "sessionId": "s-41f0",
    "peerId": "p3",
    "resumeToken": "q2V…",
    "server": { "name": "uvemde-server", "version": "0.1.0" },
    "plugins": [
      { "namespace": "git", "protocol": "https://ulus.tech/vemde/git/1", "version": "0.3.0" }
    ],
    "peers": [
      { "peerId": "p1", "displayName": "bob", "metadata": {} },
      { "peerId": "p3", "displayName": "alice", "metadata": {} }
    ],
    "documents": [
      { "docId": "d7", "path": "docs/intro.md" }
    ],
    "contributions": []
  }
}
```

The server picks the highest version in `versions` that it supports. If there is none, it replies `vemde.error` with code `unsupported_version` and `data: { "versions": [...] }`, listing the versions it does support.

If authentication fails, the server replies `unauthenticated`. If the client may not join, it replies `forbidden`.

---

### `vemde.session.leave` — Client → Server, notification

The client is leaving on purpose. The server discards the peer's resume state, broadcasts `vemde.peer.left` with reason `left`, and closes the transport.

```proto
message SessionLeave {}
```

---

### `vemde.session.closed` — Server → Client, notification

The server is ending this peer's participation. It closes the transport after sending.

**Protobuf**
```proto
message SessionClosed {
  string reason  = 1;  // see below; unknown values mean "ended"
  string message = 2;  // human-readable, optional
}
```

**JSON**
```json
{ "type": "vemde.session.closed", "payload": { "reason": "kicked" } }
```

| Reason | Meaning |
|---|---|
| `ended` | The session ended. |
| `shutdown` | The server is shutting down. |
| `kicked` | The peer was removed from the session. |
| `unauthenticated` | The peer's credentials expired or were revoked. |
| `replaced` | Another connection resumed this peer. |
| `protocol_error` | The peer violated this specification. |

## Capabilities

The client lists the optional message groups it handles. The server MUST NOT send a client any message from a group the client did not declare.

| Capability | The client receives |
|---|---|
| `presence` | `vemde.presence.changed`, and presence in `vemde.document.opened` |
| `contributions` | `vemde.contributions.*`, and `contributions` in the welcome |
| `ui.input` | `vemde.ui.input` requests |
| `ui.notify` | `vemde.ui.notify` |

A headless client, such as a bot or a CI job, might declare none of them.

Server capabilities are an extension point. This draft defines none.

## Reconnection

How and when a client reconnects is the client's choice. The protocol makes reconnection safe.

1. When a peer's connection is lost, the server first finishes processing every message it received on that connection. It then broadcasts `vemde.peer.left` with reason `disconnected`, and the peer's document subscriptions end.
2. The client reconnects and sends a new `hello`. If it has a `resume_token`, it includes it.
3. **Resume.** If the server accepts the token, the peer keeps its `peerId`, the welcome has `resumed: true`, and the server announces the peer again with `vemde.peer.joined`. The server MUST stop processing messages from the old connection before it accepts the resume.
4. **No resume.** The server rejects the token by ignoring it. The client gets a new `peerId`.
5. **Same session.** If `sessionId` matches the old session, the client re-opens each document with `sinceRev` set to its last confirmed revision. The catch-up replay shows whether its unacknowledged change was applied (see [06 — Document](./06-document.md)). The client recognizes that change by its old `peerId` and `seq`, whether or not the resume succeeded.
6. **Different session.** If `sessionId` differs, revisions from the old session mean nothing. The client opens every document from a fresh snapshot.

Resume tokens are bearer secrets (see [12 — Security](./12-security.md)). A server that supports resume issues a fresh token in every welcome.
