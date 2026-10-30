# 02 — Transport

## Overview

Vemde does not depend on any particular transport, but it does depend on certain transport properties. This section states those requirements and defines bindings for WebRTC (the reference transport), WebSocket and byte streams. A transport that meets the requirements can get a new binding without changing any message.

## Requirements

A binding MUST provide:

1. **Message boundaries.** Each envelope arrives whole, or not at all.
2. **A primary channel with reliable, ordered delivery.** Every message travels on it, except presence messages, which a binding MAY move to a secondary channel (see below).
3. **Encoding agreement.** Both sides know whether the connection uses JSON or protobuf before the first message.
4. **Loss detection.** Each side learns within bounded time that the connection is gone.
5. **Confidentiality and integrity** whenever traffic crosses a network the endpoints do not both trust.
6. **No visible size limit.** If the underlying transport limits message size, the binding fragments and reassembles.

A binding MAY offer a **secondary channel** with unordered, unreliable delivery. Only `vemde.presence.update` and `vemde.presence.changed` may use it. Presence carries full state rather than deltas, so a lost or reordered presence message is superseded by the next one (see [08 — Presence](./08-presence.md)).

A binding MAY select the session and authenticate the client before the first message, for example through a signaling server or HTTP authentication. Otherwise the client does both in `vemde.session.hello`.

## Encoding Tokens

| Token | Encoding |
|---|---|
| `vemde.json` | JSON, as defined in [01 — Overview](./01-overview.md) |
| `vemde.protobuf` | Protobuf `Envelope` |

Every server accepts `vemde.json`, so a client can always fall back to it.

## WebRTC Binding

This is the reference binding. Signaling is out of scope: any mechanism that exchanges SDP and ICE candidates works.

### Channels

The client creates the channels.

| Label | Options | Use |
|---|---|---|
| `vemde` | `ordered: true`, no `maxRetransmits`, no `maxPacketLifeTime`, `protocol: <encoding token>` | Primary channel. Required. |
| `vemde.presence` | `ordered: false`, `maxRetransmits: 0`, same `protocol` | Secondary channel. Optional. |

The server reads the encoding from the primary channel's `protocol` attribute. If it does not support that encoding, it closes the channel. When the client has created `vemde.presence`, the server SHOULD send presence on it. Otherwise presence travels on the primary channel.

### Framing

Each data channel message is one frame, sent as binary for both encodings.

```
+--------+---------------------------+
| flags  | body                      |
| 1 byte | 0..n bytes                |
+--------+---------------------------+

flags = 0x00   final frame of a message
flags = 0x01   more frames of this message follow
```

The bodies of a message's frames, concatenated, form the encoded envelope: UTF-8 JSON or protobuf. A receiver that sees any other flags value MUST close the connection.

- The frames of one message MUST be sent back to back on their channel.
- A frame MUST NOT exceed the negotiated `RTCSctpTransport.maxMessageSize`. Senders SHOULD keep frames at or below 16 KiB. Browsers do not interleave messages across channels, so one large message holds up every other channel on the connection, presence included, until it finishes. Some browsers are reported to cap messages at 256 KiB. Read the limit at runtime rather than hardcoding it.
- Messages on `vemde.presence` MUST fit in a single frame.

### Connection Loss

The connection is lost when the primary channel closes or the ICE connection state becomes `failed` or `closed`. The `disconnected` state can recover, so it is not a loss.

## WebSocket Binding

- The encoding token is the WebSocket subprotocol, negotiated with `Sec-WebSocket-Protocol`. If the client and server have no subprotocol in common, the handshake fails.
- Each WebSocket message carries one envelope: JSON in text frames, protobuf in binary frames. WebSocket handles fragmentation itself.
- There is no secondary channel. Presence travels on the primary channel.
- The URL MAY select the session. HTTP authentication MAY authenticate the client.
- Connections MUST use `wss://`, except over loopback.
- Loss detection uses WebSocket ping and pong.

## Stream Binding

For TCP, Unix sockets and stdio: local tools, tests and conformance harnesses.

- Each envelope is prefixed with its length as a 4-byte unsigned big-endian integer.
- The encoding is fixed by configuration on both ends.
- There is no secondary channel.
- Streams that cross a network MUST run inside TLS.
