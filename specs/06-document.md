# 06 — Document

## Overview

Document sync keeps every peer's copy of a document identical to the server's while several peers type at once, without ever throwing away a peer's edit because someone else got there first.

The model is a central sequencer, as in Jupiter, Google Wave and Etherpad:

- The server puts all changes to a document into one total order. Each accepted change produces the next **revision**.
- A client applies its own edits locally at once, then sends them, one change in flight at a time.
- If a change is based on an older revision, the server **transforms** it over the changes the client had not yet seen, then applies it. Concurrency never causes a rejection.
- The server sends every accepted change to every subscriber, **including its author**. For the author, seeing its own change come back is the acknowledgement.
- A rejection means one thing only: the server's policy refused the change (read-only, too large, failed validation).

Clients carry no authority, but they do carry the sync logic below. That logic is mechanical and fully specified, so every implementation converges on the same text. The change format and the algorithms are in [07 — Changes](./07-changes.md).

## Concepts

**Revision (`rev`).** A per-document integer, set by the server. Each accepted change increases it by exactly 1. Revisions are 1 or greater, so `0` always means "none". A revision never decreases or resets within a session. Revisions from a different session (a different `sessionId`) mean nothing.

**Subscription.** A peer receives a document's changes only between its `vemde.document.open` and its `vemde.document.close`, or until the server sends `vemde.document.closed`.

**Confirmed state.** The client's copy of the content at the latest revision it has received. It is exactly the server's content at that revision.

**Pending changes.** The client's own edits that the server has not yet acknowledged:

- `inflight` — at most one change, sent and awaiting acknowledgement;
- `buffer` — at most one change: every edit made since `inflight` was sent, composed together.

**Local view.** What the user sees: the confirmed state with `inflight`, then `buffer`, applied on top.

**Sequence number (`seq`).** The client numbers its changes to each document 1, 2, 3, and so on. The server echoes the number unchanged. The pair (`origin`, `seq`) identifies a change.

**Checksum.** `sha256:` followed by the lowercase hex SHA-256 of the content's UTF-8 encoding. The server MUST NOT normalize content in any way, including Unicode and line endings, so every peer hashes identical bytes.

## Lifecycle

```
Client A                     Server                     Client B
   |                           |                           |
   |-- open d7 --------------->|                           |
   |<-- opened d7 rev 4 -------|                           |
   |                           |                           |
   |-- change base 4, seq 1 -->|<-- change base 4, seq 9 --|   concurrent
   |                           |                           |
   |                           |  A's change becomes rev 5 |
   |<-- changed rev 5 (A,1) ---|--- changed rev 5 (A,1) -->|   A: ack
   |                           |                           |   B: transform pending
   |                           |  transform B's over rev 5 |
   |                           |  B's change becomes rev 6 |
   |<-- changed rev 6 (B,9) ---|--- changed rev 6 (B,9) -->|   B: ack
   |   A: apply                |                           |
```

## Messages

### `vemde.document.open` — Client → Server, request

**Protobuf**
```proto
message DocumentOpen {
  string doc_id    = 1;
  uint32 since_rev = 2;  // 0: send a snapshot. Otherwise: catch up from this revision.
}
```

**JSON**
```json
{ "type": "vemde.document.open", "id": 12, "payload": { "docId": "d7" } }
```

Opening a document that is already open re-synchronizes it, and the subscription continues. This is how a client recovers from a gap or a checksum mismatch (see Client Rules). Changes the server sends before it processes the request are covered by the reply, so the client drops them while it waits.

---

### `vemde.document.opened` — Server → Client, reply to `open`

**Protobuf**
```proto
message DocumentOpened {
  string doc_id = 1;
  uint32 rev    = 2;  // the revision the client is at after processing this reply
  oneof state {
    Snapshot snapshot = 3;
    CatchUp  catch_up = 4;
  }
  repeated PresenceState presence = 5;  // 08 — Presence; only with the "presence" capability
}

message Snapshot {
  string content = 1;
}

message CatchUp {
  repeated DocumentChanged changes = 1;  // revisions since_rev + 1 through rev, in order
}
```

**JSON**
```json
{
  "type": "vemde.document.opened",
  "re": 12,
  "payload": {
    "docId": "d7",
    "rev": 4,
    "snapshot": { "content": "# Introduction\n\nHello." },
    "presence": []
  }
}
```

When `sinceRev` is set and the server still holds every change after it, the server replies with `catchUp`. Otherwise it replies with a snapshot. The client processes catch-up changes exactly like live `vemde.document.changed` messages. The changes MAY include the client's own unacknowledged change.

Changes to the document that come after the reply arrive as `vemde.document.changed`, starting at `rev + 1`.

---

### `vemde.document.close` — Client → Server, notification

```proto
message DocumentClose {
  string doc_id = 1;
}
```

The subscription ends. Changes already in transit may still arrive, and the client ignores them.

---

### `vemde.document.closed` — Server → Client, notification

```proto
message DocumentClosed {
  string doc_id = 1;
  string reason = 2;  // "deleted" | "forbidden" | "unloaded"; unknown values mean "unloaded"
}
```

The server ended the subscription. The client discards its pending changes for the document.

---

### `vemde.document.change` — Client → Server, notification

**Protobuf**
```proto
message DocumentChange {
  string doc_id            = 1;
  uint32 base_rev          = 2;  // the revision this change was made against
  uint32 seq               = 3;
  repeated Component ops   = 4;  // 07 — Changes
}
```

**JSON**
```json
{
  "type": "vemde.document.change",
  "payload": {
    "docId": "d7",
    "baseRev": 4,
    "seq": 1,
    "ops": [{ "retain": 2 }, { "insert": "An " }, { "retain": 20 }]
  }
}
```

---

### `vemde.document.changed` — Server → Subscribers, notification

**Protobuf**
```proto
message DocumentChanged {
  string doc_id          = 1;
  uint32 rev             = 2;  // the revision this change produced; the previous one is rev - 1
  string origin          = 3;  // the author's peerId; empty if the server made the change
  uint32 seq             = 4;  // the author's seq; 0 if origin is empty
  repeated Component ops = 5;  // relative to the content at rev - 1
  string checksum        = 6;  // optional; the checksum of the content at rev
}
```

**JSON**
```json
{
  "type": "vemde.document.changed",
  "payload": {
    "docId": "d7",
    "rev": 5,
    "origin": "p3",
    "seq": 1,
    "ops": [{ "retain": 2 }, { "insert": "An " }, { "retain": 20 }]
  }
}
```

Every subscriber receives every change, in revision order, exactly once.

---

### `vemde.document.rejected` — Server → Author, notification

**Protobuf**
```proto
message DocumentRejected {
  string doc_id = 1;
  uint32 seq    = 2;
  Error  error  = 3;  // 01 — Overview
}
```

**JSON**
```json
{
  "type": "vemde.document.rejected",
  "payload": { "docId": "d7", "seq": 1, "error": { "code": "forbidden", "message": "read-only" } }
}
```

| Code | Cause |
|---|---|
| `bad_request` | The change is malformed: non-canonical, or its base length is wrong |
| `forbidden` | The document is read-only for this peer |
| `too_large` | The change, or the resulting document, exceeds a limit |
| `history_unavailable` | `baseRev` is older than the server's retained history |
| `<namespace>.<code>` | A plugin's validation refused the change |

## Server Rules

When the server receives `vemde.document.change`:

1. If `baseRev` is greater than the current revision, reject with `bad_request`. If it is older than the retained history, reject with `history_unavailable`.
2. Let `c` be the change. For each revision `r` from `baseRev + 1` to the current revision, in order: `c := transform(history[r], c).second`. The change already in history wins ties (see [07 — Changes](./07-changes.md)). If a change's base length does not match the content it applies to, reject with `bad_request`.
3. The server MAY reject on policy at any point before it applies the change.
4. Apply `c`, increase the revision by 1, and append `c` to history.
5. Send `vemde.document.changed` with the transformed `c`, `origin` set to the author and the author's `seq`, to every subscriber, the author included.

A transformed change may end up changing nothing, for instance when two peers deleted the same text. The server still records it as a revision and sends it, because the author needs its acknowledgement.

Changes the server makes itself (a plugin, a file changed on disk, a git checkout) are based on the current revision, have an empty `origin` and `seq` 0, and are broadcast like any other change. An external rewrite becomes a change computed by diffing the old and new content. It is never a reset, so concurrent edits survive it.

The server SHOULD include `checksum` periodically, for example every 50 revisions and on the last change of a catch-up. How much history it keeps is its choice.

## Client Rules

Pseudocode for one open document. The functions `apply`, `compose` and `transform` are defined in [07 — Changes](./07-changes.md).

```
state: rev, confirmed, view, inflight = none, buffer = none, nextSeq = 1, opening = false

on local edit e:                     # e is relative to view
  view := apply(view, e)
  if inflight is none: send(e)
  else if buffer is none: buffer := e
  else: buffer := compose(buffer, e)

send(c):
  inflight := { seq: nextSeq, ops: c }; nextSeq += 1
  emit vemde.document.change { baseRev: rev, seq: inflight.seq, ops: c }

reopen(since):
  opening := true
  emit vemde.document.open { docId, sinceRev: since }

on vemde.document.opened with a snapshot:
  opening := false
  confirmed := view := snapshot.content; rev := opened.rev
  inflight := none; buffer := none     # SHOULD keep the discarded edits to show the user

on vemde.document.opened with a catch-up:
  opening := false
  for m in catchUp.changes: process(m)

on vemde.document.changed m:
  if opening: drop m; return           # the open reply covers it
  process(m)

process(m):
  if m.rev != rev + 1: reopen(rev); stop
  confirmed := apply(confirmed, m.ops); rev := m.rev
  if m.checksum is set and checksum(confirmed) != m.checksum: reopen(0); stop
  if m.origin is this peer (or a previous peerId of this client) and m.seq == inflight.seq:
    inflight := none
    if buffer is not none: c := buffer; buffer := none; send(c)
    return
  s := m.ops
  if inflight is not none: (s, inflight.ops) := transform(s, inflight.ops)
  if buffer is not none:   (s, buffer)       := transform(s, buffer)
  view := apply(view, s)

on vemde.document.rejected m (m.seq == inflight.seq):
  inflight := none; buffer := none
  view := confirmed                  # the rejected edit and every edit made after it are discarded
```

Requirements:

- A client MUST NOT send a change for a document while that document has an unacknowledged change in flight.
- `baseRev` MUST be the latest revision the client has received for the document.
- A client MUST NOT send a change that changes nothing.
- On a gap in revisions, the client MUST re-open the document with `sinceRev` set to its `rev`.
- On a checksum mismatch, the client MUST re-open with `sinceRev: 0`, because its own state can no longer be trusted. It SHOULD keep its unacknowledged edits so it can show them to the user.
- While an open request for a document is outstanding, the client MUST drop `vemde.document.changed` messages for that document. The reply covers them: a catch-up contains every one of them, and a snapshot already includes their effect.
- A client that does not want optimistic local edits, such as a bot, may skip the buffer. It sends one change, waits for the change to come back, and only then sends the next.

## Reconnection

A client keeps its document state (`rev`, `confirmed`, `view`, `inflight`, `buffer`) across a reconnection. If the new welcome has the same `sessionId`:

1. The client re-opens each document with `sinceRev` set to its `rev`, and processes the catch-up as usual. If its old `inflight` appears there, that is its acknowledgement.
2. If `inflight` is still unacknowledged, the client resends it with the new `baseRev` once its old `peerId` is gone from the peer list, that is, absent from the welcome or announced in `vemde.peer.left`. A resumed peer whose `peerId` did not change can resend at once.

Before a server announces that a lost connection's peer has left, it MUST finish processing every message it received from that connection (see [03 — Session](./03-session.md)). Waiting for that announcement is what stops a change from being applied twice.

If the `sessionId` differs, or the server answers with a snapshot rather than a catch-up, the client cannot tell whether its pending edits were applied. It MUST NOT resend them automatically. It SHOULD offer them to the user.

## What This Leaves to Implementations

- **Policy.** Who may edit, size limits, validation plugins. All of these appear as rejections.
- **History retention.**
- **Undo.** Undo happens on the client. An undo is a new change: the inverse of the user's own earlier edit, mapped forward to the current revision.
- **Persistence.** When and where content is saved.
