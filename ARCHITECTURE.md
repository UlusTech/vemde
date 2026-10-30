# Architecture

## Core Concept

Vemde is a session protocol. A session is a live, ephemeral context in which one or more peers edit markdown documents together. Each session has a single server, which is the absolute authority for all of its state. Clients hold replicas of that state. They render what the server describes and send user intent back.

The design is modeled on VSCode's Live Share and on the Language Server Protocol.

```
┌──────────────────────────────────────────────┐
│                 Vemde Server                 │
│  session · workspace · document order        │
│  presence · contributions · plugins          │
└──────────────────────┬───────────────────────┘
                       │  Vemde Protocol (over a transport binding)
          ┌────────────┼────────────┐
          ↓            ↓            ↓
     [Client A]   [Client B]   [Client C]
     replica      replica      replica (headless bot)
```

## Layering

```
┌────────────────────────────────────────────────────────┐
│ plugins: git.* · spellcheck.* · forgejo.* · …           │  protocols identified by URI
├────────────────────────────────────────────────────────┤
│ vemde.*: session · peers · workspace · document         │  core protocol
│          presence · contributions · ui · plugin         │
├────────────────────────────────────────────────────────┤
│ envelope: type · id · re · payload                      │  01 — Overview
│ encoding: JSON | protobuf                               │
├────────────────────────────────────────────────────────┤
│ binding: WebRTC | WebSocket | stream                    │  02 — Transport
└────────────────────────────────────────────────────────┘
```

Everything beyond the core is a plugin or an implementation concern: git, markdown rendering, permissions, authentication. Plugins send their own messages on the same bus. Each plugin is bound to a short namespace alias in the session and identified by its protocol URI.

## Server Authority

The server is the single source of truth. Clients send intent. The server accepts, transforms or rejects it, and tells every peer the result.

What the server *permits* is its own business: permissions, validation and session rules are implementation decisions. How concurrent edits *combine* is not. That is fixed by the protocol, because clients have to compute the same result the server does.

## Document Sync

```
            local edit                    other peers' changes
                ↓                                 ↓
client:  view = confirmed + inflight + buffer     transform pending over them
                │ one change in flight
                ↓
server:  transform over the changes it missed → apply → rev + 1
                │
                ↓ vemde.document.changed, to every subscriber, author included
client:  author: ack · others: apply, after transforming their own pending changes
```

- The server sequences changes into revisions, so there is a single order.
- Changes are character-level operations counted in Unicode scalar values. They are not line diffs, so two people typing in the same paragraph never conflict.
- The algorithms are normative and come with test vectors (see [07 — Changes](./specs/07-changes.md)).
- A rejection means policy, never "someone else typed first".

## Transport

The protocol defines messages and the properties it needs from a transport:

- message boundaries;
- reliable, ordered delivery for everything except presence;
- encoding agreement before the first message;
- loss detection;
- confidentiality.

Bindings map those properties onto WebRTC data channels (the reference binding), WebSocket, and length-prefixed byte streams. A new transport needs only a new binding.

## Async Work

Vemde is a live session protocol only. Asynchronous collaboration (working offline, syncing later, merging work that has diverged) is outside its scope. A version control system handles that, and a plugin connects it to the session. Unified diffs belong at that boundary, not on the live wire.

## Sessions

Every session is owned by a server. The server may be:

- a dedicated, always-on process: a team's shared Vemde server, usually reached over WebSocket;
- a server embedded in a desktop client, where a user shares their own machine, usually reached over WebRTC;
- any other process that implements the protocol.

If the server becomes unavailable, the session is interrupted. Clients may reconnect. Revisions, sequence numbers and resume tokens let them recover without losing or duplicating edits (see [03 — Session](./specs/03-session.md) and [06 — Document](./specs/06-document.md)).
