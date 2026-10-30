# Rationale

This document records why Draft 2 is shaped the way it is: each decision, the alternatives that were rejected, and what the decision rules out later. It also maps Draft 1 messages to their Draft 2 equivalents.

## D1. Concurrency: server-side transform

**Problem.** In Draft 1, when several patches were based on the same `baseRev`, the first one won and every other was rejected and rolled back. With two people typing, every keystroke except the winner's was erased. Live editing worked for one typist.

**Decision.** The server sequences changes. A stale change is transformed over the changes its author missed, then accepted. Every change is acknowledged by echo. Rejection means policy only.

**Rejected alternatives.**
- *Client rebase* (CodeMirror and ProseMirror collab). The server rejects stale changes, and the client rebases and retries. The server is simpler, but under contention a high-latency peer can keep losing the race and starve. Clients need the same amount of logic as with server-side transform.
- *CRDTs* (Yjs, Automerge). These make the server's ordering role pointless and put the most logic on the client. They keep metadata for every character. Adopting Yjs's update format would mean taking one implementation as the spec. Their main strength, offline merging, is out of scope here.
- *Differential synchronization*. It relies on fuzzy patching, whose results differ between implementations, so it cannot be specified normatively.

**What it rules out.** Servers can no longer choose their own conflict policy, because the algorithm is normative. "Clients are dumb" becomes "clients have no authority". Clients now carry a few hundred lines of specified sync logic. The reference implementation used for verification is about 250 lines.

## D2. Character operations instead of unified diffs

**Problem.** Unified diffs work by line, and a markdown paragraph is usually a single line, so two peers in the same paragraph always conflicted. Each keystroke carried a hunk header and context lines. The edge cases (no newline at the end of the file, CRLF, fuzzy matching) were unspecified.

**Decision.** Changes are `retain`, `insert` and `delete` components in a canonical form, with lengths in Unicode scalar values. These are the ot.js and Easysync operations. They have been in production for more than a decade, and only TP1 is required.

**What it rules out.** Changes on the wire are no longer readable as git patches. Unified diffs move to the git plugin, at the version control boundary, where they belong.

**Verification.** The algorithms in 07 were checked against a reference implementation (not in this repo):

- 600,000 random TP1 and compose cases;
- 18,000 steady-state sessions with 3–4 clients, random message interleaving and policy rejections;
- 9,000 sessions exercising the rules in 06 for reconnection and re-sync: about 86,000 dropped connections with lost messages and new peer ids, and about 38,000 re-opens of documents already open.

Every client converged with the server, and no change was applied twice. Two deliberately broken variants (not dropping changes while a re-open is pending, and resending a change that had already been acknowledged) were both caught.

## D3. Integer revisions, plus an optional checksum

**Problem.** `baseRev` was a content hash with no defined algorithm. It meant the parent revision in a client patch, and the resulting revision once the server broadcast it. A hash has no order, so a client could never ask for "everything since X".

**Decision.** Each document has a per-document integer revision, set by the server. There is an optional `sha256:` checksum of the exact UTF-8 content, used only to detect drift. Content is never normalized.

**What it rules out.** Revisions mean nothing outside their session, so a client cannot keep one across a server restart.

## D4. Identity comes from the connection

**Problem.** The client generated its own `peerId` and repeated it in every payload, so any client could speak as another peer, or send `leave` on its behalf.

**Decision.** The server assigns `peerId` and works out the sender from the connection. Payloads never name their own sender. A lasting user identity is a credential or plugin claim, shown as namespaced metadata.

## D5. One envelope with request and reply semantics

**Problem.** Draft 1 had no correlation id and no error model. `type` and `namespace` repeated each other. `vemde.plugin.message` wrapped the envelope a second time. Rejections did not say which patch they referred to.

**Decision.** The envelope is `type`, `id`, `re` and `payload`, with the kinds request, reply and notification. Errors use `vemde.error` with string codes, which plugins prefix with their namespace. `vemde.cancel` cancels a request. Plugin messages are ordinary envelopes.

**Rejected alternative.** JSON-RPC 2.0. It is JSON-only, and its replies do not carry their type, so a protobuf receiver could not decode a reply without tracking the request. In Vemde every message decodes on its own.

## D6. One schema, two encodings

**Problem.** Two hand-written schemas, both normative, had already drifted: the payload was bytes in protobuf but an object in JSON. Implementations were told to "choose one", and nothing let them agree, so the ecosystem would have split in two.

**Decision.** The protobuf schemas are normative, and JSON is defined by the proto3 canonical JSON mapping. Servers MUST support JSON. The binding chooses the encoding before the first message. Every enumeration is a string, which keeps JSON readable and lets new values be added. There are no 64-bit integers, so no number is ever encoded as a string.

## D7. Handshake with versions and two-way capabilities

**Decision.** `hello` carries the supported versions, the target session, client capabilities, the plugin protocols the client implements, credentials and a resume token. `welcome` returns a complete snapshot: version, the client's `peerId`, peers, plugins, documents and contributions. The model is LSP's `initialize`.

**Capabilities** (`presence`, `contributions`, `ui.input`, `ui.notify`) let headless clients, such as bots or CI, opt out. They also stop the server from sending input requests that nobody can answer.

## D8. Reconnection without losing or doubling edits

**Decision.** A document is re-opened with `sinceRev`, and the server answers with the missed changes. The client recognizes its own unacknowledged change by its (`origin`, `seq`). Before announcing that a lost peer has left, the server finishes processing everything that peer sent. The client resends only after that announcement, so a change is never applied twice. A re-open while the document is still open drops live changes until the reply arrives, because the reply covers them. Both paths are covered by the reconnection simulation described under D2. Resume tokens keep the `peerId`, but the protocol is correct without them.

## D9. Documents identified by `docId`; a workspace layer

**Problem.** Only the server could open a document. There was no way to list, create, rename or delete one. Using the path as identity breaks on rename and on case and Unicode differences between operating systems. "Relative to the repo root" assumed git.

**Decision.** Documents have a stable `docId`, and `path` is a mutable attribute. Clients subscribe with `vemde.document.open` and `vemde.document.close`. `vemde.workspace.*` handles listing and create, rename and delete. A rename leaves subscriptions intact.

## D10. Presence tied to revisions

**Problem.** `line`/`col` had no unit, carried no revision, so cursors drifted, and allowed only one selection with no direction. New joiners saw nothing, because the server stored no presence.

**Decision.**
- Positions are scalar-value offsets in a confirmed revision.
- Selections are `anchor`/`head`, and there may be several.
- The server maps presence forward and stores the latest state.
- New subscribers get the current presence in `vemde.document.opened`.
- `seq` makes presence safe on an unordered channel.

## D11. Contributions as a keyed set; text annotations

**Problem.** There were three message shapes (register, update and revoke). Decorations were keyed by path, so plugins collided. Commands had no context and no arguments. There was no way to mark a range of text, so the spellcheck example could not render without client-specific code.

**Decision.**
- `set` and `remove` act on contributions keyed by namespaced ids.
- Commands have a `disabled` flag.
- `CommandRef` carries preset arguments.
- `vemde.command.run` carries the document, the revision and the selections, and gets a reply.
- `TextAnnotations` provide ranged, mappable marks that can offer quick fixes, in the style of LSP diagnostics.

## D12. Plugin protocols identified by URI

**Problem.** Plugin namespaces were bare names, so two different "git" plugins could clash. With a dot allowed inside a namespace (`myorg.review`), splitting a message type was ambiguous.

**Decision.** Namespaces are single-segment, session-local aliases, each bound to an absolute protocol URI in the welcome. Clients match on the URI. No central registry exists, which keeps the ecosystem federated, in line with the Ulus philosophy.

## D13. A transport section

**Problem.** "Transport agnostic" was stated, but the protocol's real requirements were not: ordered, reliable delivery for changes, and message size. In practice the Chrome and Safari data channels are reported to cap messages at around 256 KiB, and one large message blocks every other channel on the connection.

**Decision.** The requirements are listed explicitly. Bindings are defined for WebRTC (a reliable ordered primary channel, an optional lossy presence channel, a 1-byte fragmentation header), WebSocket (encoding chosen by subprotocol) and streams (4-byte length prefix).

## D14. UI requests attributed and without secrets

**Decision.**
- `vemde.ui.input` has typed values (booleans are booleans), a `source` set by the server, and no password field kind.
- The client's cancellation is an error reply, and the server's cancellation is `vemde.cancel`.
- A new `vemde.ui.notify` covers results that arrive asynchronously.

## Deliberately Left Out

- Viewport and "follow" mode. These can be added later as an optional presence field.
- Collaborative undo beyond "an undo is a new change". This is a client concern.
- Binary assets in the workspace.
- Server capabilities. The field exists, but none are defined yet.

## Draft 1 → Draft 2

| Draft 1 | Draft 2 |
|---|---|
| `Envelope { type, namespace, payload }` | `Envelope { type, id, re, payload }` |
| `vemde.session.hello` | `vemde.session.hello` (versions, capabilities, plugins, credentials, resume) |
| `vemde.session.welcome` | `vemde.session.welcome` (complete snapshot) |
| `vemde.session.joined` | `vemde.peer.joined` |
| `vemde.session.leave` | `vemde.session.leave` (empty payload) |
| `vemde.session.left` | `vemde.peer.left` |
| — | `vemde.session.closed` |
| `vemde.identity.update` | `vemde.peer.updated` |
| `vemde.document.opened` (pushed by the server) | `vemde.document.open` → `vemde.document.opened` |
| `vemde.document.patch` (unified diff, both directions) | `vemde.document.change` (C→S) and `vemde.document.changed` (S→C) |
| `vemde.document.rejected` | `vemde.document.rejected` (keyed by `seq`, carries an `Error`) |
| `vemde.document.closed` | `vemde.document.close` (C→S) and `vemde.document.closed` (S→C) |
| — | `vemde.workspace.changed`, `create`, `created`, `rename`, `delete` |
| `vemde.presence.update` (both directions) | `vemde.presence.update` (C→S) and `vemde.presence.changed` (S→C) |
| `vemde.contributions.register` / `update` | `vemde.contributions.set` |
| `vemde.contributions.revoke` | `vemde.contributions.remove` |
| `vemde.action` | `vemde.command.run` → `vemde.command.result` |
| `vemde.input.request` / `response` | `vemde.ui.input` → `vemde.ui.input.result` |
| `vemde.input.cancel` | a `cancelled` error reply, or `vemde.cancel` |
| — | `vemde.ui.notify` |
| `vemde.plugin.message` | removed: plugin messages are ordinary envelopes |
| — | `vemde.plugin.loaded`, `vemde.plugin.unloaded` |
| — | `vemde.error`, `vemde.ok`, `vemde.cancel` |
