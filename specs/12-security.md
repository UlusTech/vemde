# 12 — Security

## Trust Model

- **Clients trust their server.** The server has authority over everything a client shows, so a client should connect only to servers its user trusts.
- **Servers do not trust clients.** Every client message is untrusted input: core payloads, plugin payloads, and changes.

## Sender Identity

The server identifies the sender of every message by its connection, never by a field in the payload (see [04 — Peers](./04-peers.md)). Fields that name a peer (`origin`, `peerId` in presence, the sender handed to plugins) are always set by the server.

## Authentication

The core protocol defines no authentication scheme. Authentication happens in one of two places:

- in the transport binding, before the first message: WebRTC signaling, HTTP authentication on the WebSocket upgrade;
- in `credentials` in `vemde.session.hello`, with a scheme defined by the server or an auth plugin.

Credentials MUST only be sent over a transport that provides confidentiality (see [02 — Transport](./02-transport.md)).

## Authorization

Authorization happens only on the server. It MUST be enforced on every request and every change. `readOnly` and `disabled` are user-interface hints. A client that ignores them is refused by the server.

## Resume Tokens

A resume token is a bearer secret. Anyone holding it can take over the peer's identity.

- It MUST be unguessable, with at least 128 bits of entropy.
- It MUST be bound to the session that issued it.
- It MUST become invalid once used, because each welcome issues a fresh one.
- It SHOULD expire with the server's resume grace period.

If a resume succeeds while the old connection is still alive, the old connection receives `vemde.session.closed` with reason `replaced`.

## UI Requests

The server can put prompts in front of the user, which makes it a phishing channel.

- `vemde.ui.input` has no secret or password field kind. Clients MUST NOT render any field as a password input.
- Clients MUST show the `source` of every input request and notification.
- Authentication happens through the mechanisms above, never through prompts.

## Content

Document content, paths, display names, metadata and every contribution string are untrusted.

- Clients that render markdown MUST sanitize it. Raw HTML and `javascript:` links in a document are an XSS vector in every peer's preview.
- Clients MUST NOT interpret contribution text as markup unless a future version of this specification says so.
- `icon` is an identifier, never a URL to fetch.

## Resource Limits

Servers SHOULD bound:

- message size, document size and the size of a change, using `too_large`;
- the rate of changes and of presence updates per connection;
- the number of open documents per peer;
- outstanding requests per connection;
- retained history.

## Privacy

Presence reveals what each peer is doing and where. Peer metadata can contain email addresses or account names. The server decides what each peer may see. It SHOULD expose no more than the session needs.
