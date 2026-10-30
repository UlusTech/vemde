# 04 — Peers

## Overview

A peer is a connection that has joined a session. The server assigns every peer a `peerId` and describes it to the other peers. Who the peer *is*, a person or an account, is a claim the server makes on the strength of credentials or plugins. The core protocol neither defines nor verifies identity.

## Sender Identity

The server identifies the sender of every message by the connection it arrived on.

- Core payloads never carry the sender's own `peerId`.
- Where a payload names a peer (`origin`, `peerId` in presence), the server sets that field. A client cannot.
- Plugins receive the sender from the server runtime, never from the payload (see [11 — Plugins](./11-plugins.md)).

So no client can speak as another peer.

## Peer

**Protobuf**
```proto
message Peer {
  string peer_id               = 1;  // assigned by the server
  string display_name          = 2;  // chosen by the server; may come from the hello hint
  map<string, string> metadata = 3;  // keys are "<namespace>.<key>"
}
```

**JSON**
```json
{
  "peerId": "p3",
  "displayName": "Alice",
  "metadata": {
    "forgejo.login": "alice",
    "forgejo.avatarUrl": "https://code.example.org/avatars/alice.png"
  }
}
```

- A `peerId` is unique within its session and is never reused for a different peer in that session. A resumed peer keeps its `peerId`.
- Each metadata key is prefixed with the namespace of the plugin that set it. The `vemde.` prefix is reserved.
- Clients decide how to display metadata. A client that does not recognize a key ignores it.
- A server SHOULD only expose metadata it has verified or clearly marks as unverified. A plugin MAY, for example, set `forgejo.login` only after it has checked a token.

There are no roles in the core protocol. Permissions show up where they take effect: `readOnly` on documents ([05 — Workspace](./05-workspace.md)) and `disabled` on commands ([09 — Contributions](./09-contributions.md)).

## Messages

### `vemde.peer.joined` — Server → All Clients, notification

```proto
message PeerJoined {
  Peer peer = 1;
}
```

Sent when a peer joins or resumes. The joining peer receives the full peer list in its welcome instead.

---

### `vemde.peer.updated` — Server → All Clients, notification

The peer's display name or metadata changed. The message carries the complete new state, which replaces the old one.

```proto
message PeerUpdated {
  Peer peer = 1;
}
```

---

### `vemde.peer.left` — Server → All Clients, notification

**Protobuf**
```proto
message PeerLeft {
  string peer_id = 1;
  string reason  = 2;  // "left" | "disconnected" | "kicked"; unknown values mean "left"
}
```

**JSON**
```json
{ "type": "vemde.peer.left", "payload": { "peerId": "p1", "reason": "disconnected" } }
```

When a peer leaves, clients discard its presence.
