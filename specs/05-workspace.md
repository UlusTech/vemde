# 05 — Workspace

## Overview

The workspace is the set of documents a session exposes. The server owns it. Clients learn the workspace from the welcome and then follow changes to it through `vemde.workspace.changed`.

Each document has a server-assigned `docId` and a `path`. The `docId` is the document's identity: it stays the same for the whole session, including across renames. The `path` is an attribute that can change.

The workspace holds text documents only. Binary assets, such as images referenced from markdown, are out of scope.

## DocumentInfo

**Protobuf**
```proto
message DocumentInfo {
  string doc_id    = 1;  // stable for the session
  string path      = 2;  // see Path Rules
  bool   read_only = 3;  // for the peer receiving this message
}
```

**JSON**
```json
{ "docId": "d7", "path": "docs/intro.md", "readOnly": false }
```

The server MAY show different peers different workspaces, or different `readOnly` values. `readOnly` is a hint for the user interface. The server enforces permissions whatever the client displays (see [12 — Security](./12-security.md)).

## Path Rules

- Segments are separated by `/`.
- A path has no leading or trailing `/`, no empty segments, and no `.` or `..` segments.
- Comparison is exact: case-sensitive, with no Unicode normalization.
- Paths are unique within the workspace at any moment.

A path is relative to the workspace root, whatever the server maps that root to: a directory, a git tree, a database. Nothing in the protocol assumes a version control system.

## Messages

### `vemde.workspace.changed` — Server → Client, notification

**Protobuf**
```proto
message WorkspaceChanged {
  repeated string       removed  = 1;  // docIds
  repeated DocumentInfo upserted = 2;  // added, renamed, or permission changed
}
```

**JSON**
```json
{
  "type": "vemde.workspace.changed",
  "payload": {
    "upserted": [{ "docId": "d7", "path": "docs/introduction.md" }]
  }
}
```

The receiver applies `removed` first, then `upserted`. Path uniqueness holds once the whole message is applied. A rename is an upsert of the same `docId` with a new path. Open subscriptions are unaffected by a rename.

These messages carry every workspace change, whether a peer requested it or something on the server caused it, such as a git checkout or a file changed on disk.

When a document is removed, the server MUST send `vemde.document.closed` to its subscribers before the `vemde.workspace.changed` that removes it.

---

### `vemde.workspace.create` — Client → Server, request

**Protobuf**
```proto
message WorkspaceCreate {
  string path    = 1;
  string content = 2;  // initial content; may be empty
}

message WorkspaceCreated {  // reply: vemde.workspace.created
  string doc_id = 1;
}
```

**JSON**
```json
{ "type": "vemde.workspace.create", "id": 9, "payload": { "path": "docs/new.md" } }
```

Reply: `vemde.workspace.created`. The server MUST send the `vemde.workspace.changed` that adds the document before it sends the reply. The client therefore already knows the document when the reply arrives.

---

### `vemde.workspace.rename` — Client → Server, request

```proto
message WorkspaceRename {
  string doc_id = 1;
  string path   = 2;
}
```

Reply: `vemde.ok`.

---

### `vemde.workspace.delete` — Client → Server, request

```proto
message WorkspaceDelete {
  string doc_id = 1;
}
```

Reply: `vemde.ok`.

## Errors

| Situation | Code |
|---|---|
| Invalid path | `bad_request` |
| The path is taken | `already_exists` |
| Unknown `docId` | `not_found` |
| Not permitted | `forbidden` |
