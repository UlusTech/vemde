# 11 — Plugins

## Overview

Plugins extend the server. They run on the server and talk to clients through their own messages, which travel on the same bus as core messages. They can also use every core facility: contributions, document changes, UI requests and peer metadata.

Vemde routes plugin messages. It does not interpret their payloads.

## Protocols and Namespaces

A plugin implements a **plugin protocol**, identified by an absolute URI such as `https://ulus.tech/vemde/git/1`.

- The URI includes the protocol's major version. An incompatible change gets a new URI.
- The URI SHOULD resolve to the plugin protocol's specification.
- No central registry exists or is needed. Whoever controls the URI controls the name.

Within a session, the server binds each loaded plugin protocol to a short **namespace** alias, such as `git`. Every message type, contribution id, error code and metadata key the plugin uses carries that alias.

Clients identify plugins by protocol URI, never by alias. Suppose two servers bind the same alias to different protocols, or the same protocol to different aliases. A client that knows `https://ulus.tech/vemde/git/1` still handles whatever namespace that protocol is bound to, and ignores any other plugin that happens to be called `git`.

The idea is borrowed from XML namespaces, where a short prefix is bound to a URI.

**Protobuf**
```proto
message PluginInfo {
  string namespace = 1;  // alias for this session; [a-z][a-z0-9-]*, never "vemde"
  string protocol  = 2;  // absolute URI
  string version   = 3;  // implementation version, informational
}
```

**JSON**
```json
{ "namespace": "git", "protocol": "https://ulus.tech/vemde/git/1", "version": "0.3.0" }
```

Within one session, a namespace MUST NOT be rebound to a different protocol.

Clients list the protocols they implement in `vemde.session.hello` under `plugins`. A server SHOULD send a plugin's messages only to clients that listed its protocol. It MAY adapt in other ways, for example by offering contributions instead of custom messages.

## Plugin Messages

A plugin message is an ordinary envelope whose `type` is `<namespace>.<name>`. There is no wrapper message.

- **Payload.** Plugin payloads use the JSON data model. In the JSON encoding the payload is any JSON value. In the protobuf encoding it is a serialized `google.protobuf.Value`. A plugin therefore defines its payloads once and works with both encodings.
- **Kinds.** Requests, replies and notifications work exactly as in core (see [01 — Overview](./01-overview.md)). A plugin reply is either a type the plugin defines, `vemde.ok`, or `vemde.error` with a `<namespace>.<code>` code.
- **Client to server.** The server routes the message to the plugin that owns the namespace, together with the sender's `peerId`, which comes from the connection. A request to an unknown namespace gets `unknown_type`.
- **Server to client.** A client that does not implement the bound protocol ignores notifications, and replies `unknown_type` to requests.

**JSON**
```json
{
  "type": "git.status",
  "payload": { "branch": "main", "modified": ["d7"], "staged": [] }
}
```

## Lifecycle

### `vemde.plugin.loaded` — Server → All Clients, notification

```proto
message PluginLoaded {
  PluginInfo plugin = 1;
}
```

Plugins that are already loaded when a peer joins are listed in its welcome instead.

---

### `vemde.plugin.unloaded` — Server → All Clients, notification

```proto
message PluginUnloaded {
  string namespace = 1;
}
```

When a plugin unloads:

- every contribution in its namespace is removed, without further messages;
- outstanding requests in its namespace fail with `unavailable`.

## Plugin Loading

How plugins are loaded, sandboxed and configured is an implementation decision. The protocol only defines how loaded plugins communicate.

## Example: a Git Plugin Protocol (sketch)

The following is a sketch of what `https://ulus.tech/vemde/git/1` might define. It is not part of the core specification.

- Contributions: commands `git.commit`, `git.checkout` and `git.pull`; status item `git.branch`; file decorations `git.status.<docId>`.
- `git.commit` asks for its message through `vemde.ui.input`.
- `git.checkout` changes documents through ordinary server-made changes, and adds and removes documents through `vemde.workspace.changed`. Open editors keep their concurrent edits.
- An optional `git.status` notification is sent to clients that implement the protocol and want richer UI than contributions provide.
- The plugin exports unified diffs between revisions for review. Unified diffs belong here, at the version control boundary, not in the live protocol.
