# Summary

## What Vemde Is

Vemde is a minimal session protocol for real-time collaborative markdown editing. It defines the message contract between a session server and its connected clients.

## What Vemde Is Not

- A full editor or platform
- A version control system
- A file storage system
- An authentication system
- A transport protocol

## What Vemde Defines

- One envelope with request, reply and notification semantics, and a shared error model
- Two encodings of one schema: protobuf, and JSON through the proto3 JSON mapping
- Transport requirements, and bindings for WebRTC, WebSocket and byte streams
- Session lifecycle: version and capability negotiation, leaving, reconnection
- Peers, with server-assigned ids and plugin-contributed identity metadata
- The workspace: listing, creating, renaming and deleting documents
- Document sync: revisions, character-level changes, server-side transform, acknowledgement by echo
- Normative change algorithms, with test vectors
- Presence: multiple selections, tied to a revision
- Contributions: commands, status items, file decorations, text annotations
- UI requests: input prompts and notifications
- Plugin protocols, identified by URI and aliased by namespace

## What Vemde Leaves to Implementations

- Signaling for WebRTC, and the choice of binding
- Edit policy: permissions, size limits, validation. These appear as rejections.
- History retention and persistence
- Plugin loading and sandboxing
- Authentication schemes
- Async collaboration, which belongs to the version controller
- How a client presents what the server describes

## Design Principles

1. **The server is the authority.** The server accepts, orders or rejects every operation. Clients hold replicas of server state.
2. **Clients have no authority, only mechanical logic.** Clients render, send intent, and run the specified sync algorithms. They carry no business logic.
3. **Concurrency never rejects.** Concurrent edits are transformed, not refused. A rejection always means policy.
4. **One schema, explicit transport requirements.** Messages are independent of transport, but what a transport must provide is stated, and bindings are specified.
5. **Plugins first.** Everything beyond the session core, git included, is a plugin.
6. **Contributions, not rendering.** The server describes data. The client decides how to display it.
7. **The spec is the source of truth.** Every schema is inline. Nothing generated lives in this repo.
