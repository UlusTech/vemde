# Vemde Protocol Specification

**THIS IS CURRENTLY JUST AI, WE WILL RE-WRITE ALL!**

**Vemde** (Versioned Editing for MarkDown Environments) is an open protocol for real-time collaborative markdown editing. It defines how clients and servers communicate during a live editing session. Version control, persistence and authentication are left to implementations and plugins. Transports plug in through bindings.

Vemde is intentionally minimal. It is the session layer only, the equivalent of VSCode's Live Share and not a full editor or platform.

## Read the Spec

- [Architecture](./ARCHITECTURE.md)
- [Glossary](./GLOSSARY.md)
- [Summary](./SUMMARY.md)
- [Rationale](./RATIONALE.md): why the design is what it is, and what changed from Draft 1

### Specifications

- [01 — Overview](./specs/01-overview.md): envelope, encodings, errors, versioning
- [02 — Transport](./specs/02-transport.md): requirements, and the WebRTC, WebSocket and stream bindings
- [03 — Session](./specs/03-session.md): handshake, capabilities, reconnection
- [04 — Peers](./specs/04-peers.md): peers and identity
- [05 — Workspace](./specs/05-workspace.md): the document list, create, rename, delete
- [06 — Document](./specs/06-document.md): document sync
- [07 — Changes](./specs/07-changes.md): the change format and its normative algorithms
- [08 — Presence](./specs/08-presence.md): cursors and selections
- [09 — Contributions](./specs/09-contributions.md): commands, status items, decorations, annotations
- [10 — UI Requests](./specs/10-ui.md): input prompts and notifications
- [11 — Plugins](./specs/11-plugins.md): plugin protocols and namespaces
- [12 — Security](./specs/12-security.md): security considerations

## Status

Draft 2, protocol version `0`. Not stable.

## License

See [LICENSE](./LICENSE).
