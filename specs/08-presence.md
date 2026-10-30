# 08 — Presence

## Overview

Presence tells peers which document each peer is in and where its cursors and selections are. It is for display only and never affects document state. A client may render presence however it likes, or not at all.

Presence carries full state, not deltas. Each update replaces the last, so a lost update costs nothing once the next one arrives. That is why a binding may carry presence over an unreliable channel (see [02 — Transport](./02-transport.md)).

## Coordinates

Every position belongs to a specific revision, so it can be moved correctly when the text changes around it.

- **Senders** express positions in a confirmed revision `rev` of the document: one the sender has received, *without* the sender's own unacknowledged changes. A client with pending changes maps each local position back through them with `mapPositionBack`: through `buffer`, then through `inflight`. A cursor inside the client's own unacknowledged typing therefore shows at the point where that typing begins. That matches what other peers can see, because they have not received the typing yet.
- **The server** maps every presence it forwards or stores to its current revision with `mapPosition`. It uses bias `after` through changes whose `origin` is the presence's own peer, and `before` through everyone else's.
- **Receivers** map from `rev` to their local view: through their own `inflight`, then `buffer`, with bias `before`. On the primary channel `rev` always equals the receiver's confirmed revision when the message arrives, so the receiver needs no history.

A presence update that arrives on an unordered channel may name a revision the receiver does not hold:

- ahead of the receiver: hold the latest such update per peer until the receiver catches up;
- behind the receiver: map it forward if the receiver still has the changes, or drop it.

## Messages

### `vemde.presence.update` — Client → Server, notification

**Protobuf**
```proto
message PresenceUpdate {
  uint32 seq                   = 1;  // increases with every update this client sends
  string doc_id                = 2;  // empty: not in any document
  uint32 rev                   = 3;  // the revision the positions refer to
  repeated Selection selections = 4;  // the primary selection first; empty means no cursor
  string status                = 5;  // "active" | "idle"; unknown values mean "active"
}

message Selection {
  uint32 anchor = 1;  // where the selection started
  uint32 head   = 2;  // where the cursor is; anchor == head is a plain cursor
}
```

**JSON**
```json
{
  "type": "vemde.presence.update",
  "payload": {
    "seq": 41,
    "docId": "d7",
    "rev": 5,
    "selections": [{ "anchor": 12, "head": 12 }]
  }
}
```

A peer is in at most one document at a time.

---

### `vemde.presence.changed` — Server → Clients, notification

Sent to every peer that declared the `presence` capability, apart from the peer itself.

**Protobuf**
```proto
message PresenceState {
  string peer_id               = 1;  // set by the server
  uint32 seq                   = 2;  // the sender's seq, forwarded unchanged
  string doc_id                = 3;
  uint32 rev                   = 4;
  repeated Selection selections = 5;
  string status                = 6;
}

message PresenceChanged {
  PresenceState state = 1;
}
```

**JSON**
```json
{
  "type": "vemde.presence.changed",
  "payload": {
    "state": {
      "peerId": "p3",
      "seq": 41,
      "docId": "d7",
      "rev": 5,
      "selections": [{ "anchor": 12, "head": 12 }]
    }
  }
}
```

## Server Rules

- The server keeps the latest presence of each peer, kept current by mapping it to the current revision.
- It drops any update whose `seq` is not greater than the last `seq` from that connection.
- It includes the stored presence of every peer in a document in `vemde.document.opened`, already mapped to the revision of that reply.
- It clears a peer's presence when the peer leaves or closes the document. If the document closes, it broadcasts the cleared state (an empty `docId`).
- It MAY throttle or coalesce updates. Clients SHOULD send at most about 20 updates per second.
