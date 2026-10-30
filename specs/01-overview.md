# 01 — Overview

## Purpose

Vemde defines the message contract for a live collaborative markdown editing session. A session has one server and one or more clients. The server owns all state. Clients hold replicas of that state, send intent, and render what the server describes.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals.

## Envelope

Every message is carried in an envelope.

**Protobuf**
```proto
syntax = "proto3";

package vemde;

message Envelope {
  string type    = 1;  // "<namespace>.<name>", e.g. "vemde.document.change"
  uint32 id      = 2;  // nonzero when the sender expects a reply
  uint32 re      = 3;  // id of the request this message replies to
  bytes  payload = 4;  // the payload message, protobuf-encoded
}
```

**JSON**
```json
{
  "type": "vemde.document.open",
  "id": 4,
  "payload": { "docId": "d7" }
}
```

`type` alone determines how `payload` is decoded. Every message is therefore decodable without knowing what came before it.

## Message Kinds

| Kind | `id` | `re` | Meaning |
|---|---|---|---|
| Request | nonzero | 0 | The sender expects exactly one reply. |
| Reply | 0 | nonzero | Answers the request whose `id` equals `re`. |
| Notification | 0 | 0 | No reply is sent. |

A message MUST NOT set both `id` and `re`.

- Request ids are chosen by the sender and are scoped to the sender's side of one connection. A sender MUST NOT reuse an id while a request with that id is outstanding. Senders SHOULD increment ids.
- Every request receives exactly one reply: either the result type defined for that request, or `vemde.error`.
- Requests flow in both directions. The server sends requests to clients too (for example `vemde.ui.input`).

### `vemde.error` — Reply, both directions

**Protobuf**
```proto
import "google/protobuf/struct.proto";

message Error {
  string code    = 1;  // see the table below, or "<namespace>.<code>" for plugin errors
  string message = 2;  // human-readable, optional
  google.protobuf.Value data = 3;  // optional, code-specific
}
```

**JSON**
```json
{
  "type": "vemde.error",
  "re": 4,
  "payload": { "code": "not_found", "message": "no document d7" }
}
```

| Code | Meaning |
|---|---|
| `bad_request` | The message is malformed or violates this specification. |
| `unknown_type` | The receiver does not implement this request type. |
| `unsupported_version` | No common protocol version. `data` is `{ "versions": [...] }`. |
| `unauthenticated` | Credentials are missing or invalid. |
| `forbidden` | The sender is not permitted to do this. |
| `not_found` | A referenced entity does not exist. |
| `already_exists` | The entity being created already exists. |
| `too_large` | The request exceeds a server limit. |
| `history_unavailable` | The referenced revision is older than the retained history. |
| `unavailable` | The target exists but cannot serve the request right now. |
| `cancelled` | The request was cancelled, or the user dismissed it. |
| `internal` | The receiver failed unexpectedly. |

Plugin error codes MUST be prefixed with the plugin's namespace: `git.dirty_worktree`.

### `vemde.ok` — Reply, both directions

The empty success reply, for requests that have no result.

```proto
message Ok {}
```

### `vemde.cancel` — Notification, both directions

Asks the receiver to abandon a request the sender made earlier. The receiver SHOULD stop work. It MUST still reply to the original request, with `cancelled` or with the result if it had already finished.

```proto
message Cancel {
  uint32 request = 1;  // id of the request to cancel
}
```

## Encodings

There is one schema and two encodings.

- **Protobuf** — the protobuf schemas in this specification are normative.
- **JSON** — the envelope is a JSON object with the fields `type`, `id`, `re` and `payload`. `payload` holds the payload message in the proto3 canonical JSON mapping. It is a JSON object, not base64. JSON examples in this specification are illustrative; the mapping is normative.

The consequences of the proto3 JSON mapping are deliberate:

- field names are lowerCamelCase (`doc_id` → `docId`);
- fields at their default value MAY be omitted, and receivers MUST treat an omitted field as its default;
- `uint32` fields are JSON numbers. This specification uses no 64-bit integers, so no number is ever encoded as a string;
- `google.protobuf.Value` and `google.protobuf.Struct` are plain JSON values and objects.

Servers MUST support JSON. Protobuf is optional for both sides. The encoding is fixed per connection by the transport binding before the first message (see [02 — Transport](./02-transport.md)).

## Conventions

- **Enumerations are strings.** Fields with a fixed set of values (`severity`, `reason`, `kind`) are strings, not protobuf enums. Receivers MUST treat an unknown value as the default documented for that field.
- **Text is Unicode.** Every string MUST be valid Unicode. Document positions and lengths count Unicode scalar values (see [07 — Changes](./07-changes.md)).
- **Identifiers are opaque.** Ids assigned by the server (`peerId`, `docId`, `sessionId`) are opaque strings. Clients MUST NOT parse them.
- **The sender is the connection.** The server identifies the sender of every message by the connection it arrived on. Core payloads never carry the sender's own identity (see [04 — Peers](./04-peers.md)).

## Namespaces

`type` is `<namespace>.<name>`. The namespace is everything before the first `.`, and the name is the rest, which may contain further dots.

- A namespace matches `[a-z][a-z0-9-]*`. Namespaces are a single segment, so splitting a type is never ambiguous.
- `vemde` is reserved for the core protocol.
- Every other namespace is a session-local alias for a plugin protocol (see [11 — Plugins](./11-plugins.md)).

## Processing Rules

- Receivers MUST ignore unknown fields.
- Receivers MUST ignore notifications of unknown type.
- Receivers MUST reply `unknown_type` to requests of unknown type.
- A malformed request is answered with `bad_request`. A malformed notification is dropped, unless its section defines a rejection for it: a malformed `vemde.document.change` is answered with `vemde.document.rejected` (see [06 — Document](./06-document.md)). A server MAY close a connection that sends malformed messages repeatedly.
- The server processes the messages of one connection in the order received.
- The server sends messages to each client in the order of the state transitions they describe.

## Versioning

The protocol version is a single integer, negotiated in `vemde.session.hello` (see [03 — Session](./03-session.md)).

- Draft specifications use version `0`. Drafts carry no compatibility promises.
- From version `1` on, changes within a version are additive only: new optional fields, new message types and new capability strings. A protobuf field number is never reused.
- Removing or changing the meaning of anything requires a new version.

## Message Index

| Type | Direction | Kind | Spec |
|---|---|---|---|
| `vemde.error` | both | reply | 01 |
| `vemde.ok` | both | reply | 01 |
| `vemde.cancel` | both | notification | 01 |
| `vemde.session.hello` | C → S | request | 03 |
| `vemde.session.welcome` | S → C | reply | 03 |
| `vemde.session.leave` | C → S | notification | 03 |
| `vemde.session.closed` | S → C | notification | 03 |
| `vemde.peer.joined` | S → C | notification | 04 |
| `vemde.peer.updated` | S → C | notification | 04 |
| `vemde.peer.left` | S → C | notification | 04 |
| `vemde.workspace.changed` | S → C | notification | 05 |
| `vemde.workspace.create` | C → S | request | 05 |
| `vemde.workspace.created` | S → C | reply | 05 |
| `vemde.workspace.rename` | C → S | request | 05 |
| `vemde.workspace.delete` | C → S | request | 05 |
| `vemde.document.open` | C → S | request | 06 |
| `vemde.document.opened` | S → C | reply | 06 |
| `vemde.document.close` | C → S | notification | 06 |
| `vemde.document.closed` | S → C | notification | 06 |
| `vemde.document.change` | C → S | notification | 06 |
| `vemde.document.changed` | S → C | notification | 06 |
| `vemde.document.rejected` | S → C | notification | 06 |
| `vemde.presence.update` | C → S | notification | 08 |
| `vemde.presence.changed` | S → C | notification | 08 |
| `vemde.contributions.set` | S → C | notification | 09 |
| `vemde.contributions.remove` | S → C | notification | 09 |
| `vemde.command.run` | C → S | request | 09 |
| `vemde.command.result` | S → C | reply | 09 |
| `vemde.ui.input` | S → C | request | 10 |
| `vemde.ui.input.result` | C → S | reply | 10 |
| `vemde.ui.notify` | S → C | notification | 10 |
| `vemde.plugin.loaded` | S → C | notification | 11 |
| `vemde.plugin.unloaded` | S → C | notification | 11 |
