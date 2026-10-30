# 09 — Contributions

## Overview

Contributions are how the server fills in a client's user interface. The server, or a plugin running on it, contributes commands, status items, file decorations and text annotations. The client decides how to present them, if at all. A terminal client may ignore decorations. A minimal client may render only commands.

The idea comes from VSCode's contribution points, with one difference: every contribution is plain data that the server keeps up to date. Enablement logic stays on the server and reaches the client as the `disabled` flag.

Contributions are sent only to clients that declared the `contributions` capability.

## State Model

The contributions a peer can see form a set keyed by `id`.

- `id` is `<namespace>.<name>` and is unique in the session. Because ids carry their namespace, two plugins cannot collide.
- The welcome carries the initial set. After that the set changes only through `vemde.contributions.set` (add or replace by id) and `vemde.contributions.remove`.
- When a plugin unloads, every contribution in its namespace is removed. The server does not send a separate removal.
- The server MAY show different peers different sets. A peer who may not commit simply never receives `git.commit`.

## Contribution

**Protobuf**
```proto
import "google/protobuf/struct.proto";

message Contribution {
  string id = 1;
  oneof kind {
    Command         command          = 2;
    StatusItem      status_item      = 3;
    FileDecoration  file_decoration  = 4;
    TextAnnotations text_annotations = 5;
  }
}

message Command {
  string title    = 1;
  string icon     = 2;  // a hint; clients may ignore it
  bool   disabled = 3;
}

message CommandRef {  // a command invocation with preset arguments
  string command              = 1;  // the id of a Command contribution
  google.protobuf.Value args  = 2;
}

message StatusItem {
  string     text    = 1;
  string     tooltip = 2;
  CommandRef action  = 3;  // optional; run when the item is activated
}

message FileDecoration {
  string doc_id  = 1;
  string badge   = 2;  // short text, e.g. "M"
  string tooltip = 3;
}

message TextAnnotations {  // the complete set of annotations from one source for one document
  string doc_id                 = 1;
  uint32 rev                    = 2;  // the revision the positions refer to
  repeated TextAnnotation items = 3;
}

message TextAnnotation {
  uint32 start              = 1;
  uint32 end                = 2;
  string severity           = 3;  // "hint" | "info" | "warning" | "error"; unknown values mean "info"
  string message            = 4;
  repeated CommandRef fixes = 5;  // quick fixes offered with the annotation
}
```

### Text Annotations

Text annotations mark ranges of a document's text, for example spelling mistakes, lint findings, review comments or git blame. Plugins get this without needing any client-side code of their own.

- A `TextAnnotations` contribution replaces every earlier annotation under the same `id`. A spellcheck plugin uses one id per document, for example `spellcheck.d7`.
- Positions refer to `rev`. Receivers map them to their local view as they map presence (see [08 — Presence](./08-presence.md)): `start` with bias `after` and `end` with bias `before`. If `start` ends up past `end`, the range collapses to `start`.
- Text annotations go only to peers subscribed to the document. When a peer opens the document, the server sends the current annotations immediately after `vemde.document.opened`. When the peer closes it, the client discards them, and the server sends nothing.

## Messages

### `vemde.contributions.set` — Server → Client, notification

**Protobuf**
```proto
message ContributionsSet {
  repeated Contribution items = 1;
}
```

**JSON**
```json
{
  "type": "vemde.contributions.set",
  "payload": {
    "items": [
      { "id": "git.commit", "command": { "title": "Commit", "icon": "git-commit" } },
      {
        "id": "git.branch",
        "statusItem": {
          "text": "main",
          "tooltip": "Current branch",
          "action": { "command": "git.checkout" }
        }
      },
      { "id": "git.status.d7", "fileDecoration": { "docId": "d7", "badge": "M", "tooltip": "Modified" } },
      {
        "id": "spellcheck.d9",
        "textAnnotations": {
          "docId": "d9",
          "rev": 12,
          "items": [{
            "start": 16,
            "end": 20,
            "severity": "warning",
            "message": "Unknown word \"Helo\"",
            "fixes": [{ "command": "spellcheck.replace", "args": { "start": 16, "end": 20, "with": "Hello" } }]
          }]
        }
      }
    ]
  }
}
```

---

### `vemde.contributions.remove` — Server → Client, notification

```proto
message ContributionsRemove {
  repeated string ids = 1;
}
```

---

### `vemde.command.run` — Client → Server, request

Sent when the user triggers a command, a status item action, or a quick fix.

**Protobuf**
```proto
message CommandRun {
  string command              = 1;
  google.protobuf.Value args  = 2;  // from the CommandRef, if any
  CommandContext context      = 3;  // where the user was when they ran it
}

message CommandContext {
  string doc_id                 = 1;  // empty if no document is focused
  uint32 rev                    = 2;  // the confirmed revision the selections refer to
  repeated Selection selections = 3;  // 08 — Presence; same coordinate rules
}

message CommandResult {  // reply: vemde.command.result
  google.protobuf.Value value = 1;
}
```

**JSON**
```json
{
  "type": "vemde.command.run",
  "id": 21,
  "payload": {
    "command": "git.commit",
    "context": { "docId": "d7", "rev": 5, "selections": [{ "anchor": 12, "head": 12 }] }
  }
}
```

While the command runs, it may ask the invoking peer for input (`vemde.ui.input`), change documents, update contributions, or send notifications. The server replies once the command has finished:

- `vemde.command.result` on success;
- `vemde.error` on failure, with code `forbidden` if the command is disabled or not visible to this peer, `not_found` if it does not exist, or a code of the plugin's own.
