# Glossary

**Session**
An ephemeral, live collaborative context hosted by a Vemde server. A session has one or more peers and a workspace of documents. It is identified by a `sessionId`. Revisions are meaningful only within one session.

**Server**
The process that owns a session. It is the absolute authority: it orders, transforms, accepts or rejects every change, and describes all state to clients.

**Client**
A process connected to a session. A client holds replicas of server state, renders them, sends intent, and runs the protocol's sync algorithms. It has no authority.

**Peer**
A client that has joined a session. Each peer has a `peerId`, assigned by the server, and may have plugin-contributed identity metadata.

**Workspace**
The set of documents a session exposes to a peer.

**Document**
A text document in the workspace. It has a stable `docId`, a `path` that can change, content, and a revision.

**Revision (`rev`)**
A per-document integer, set by the server, that increases by exactly 1 with each accepted change.

**Change**
A list of `retain`, `insert` and `delete` components that walks a document's whole base content. Lengths count Unicode scalar values.

**Transform**
The normative algorithm that rewrites one of two concurrent changes so it applies after the other, with the same result whichever order they are applied in.

**Confirmed state**
A client's copy of a document at the latest revision it has received. It is identical to the server's content at that revision.

**Pending changes**
A client's own unacknowledged edits: at most one change in flight, plus a buffer of later edits composed together.

**Acknowledgement**
A client's own change arriving back in `vemde.document.changed`, recognized by its `origin` and `seq`.

**Checksum**
`sha256:<hex>` of a document's UTF-8 content, sent from time to time so clients can detect that their copy has drifted.

**Presence**
Display-only state: which document each peer is in, its selections, and its status. Positions are tied to a revision.

**Contribution**
A keyed piece of UI data registered by the server or a plugin: a command, a status item, a file decoration, or a set of text annotations.

**Command**
A named action contributed to the UI. Clients run it with `vemde.command.run`, together with the current context.

**Plugin protocol**
A sub-protocol defined by a plugin and identified by an absolute URI.

**Namespace**
The first segment of a message type. `vemde` is the core protocol. Every other namespace is a session-local alias for a plugin protocol.

**Binding**
The mapping of Vemde onto a concrete transport: WebRTC, WebSocket or stream.

**Encoding**
JSON or protobuf. There is one schema, and JSON is defined by the proto3 JSON mapping. Every server supports JSON.
