---
name: atproto-domain
description: This skill should be used when the user asks to "resolve a Bluesky handle", "look up a DID", "find a PDS endpoint", "discover an auth server", "work with ATProto identity", "query XRPC endpoints", "what is did:plc vs did:web", "get a user's profile", "build on AT Protocol", "create a Bluesky bot", "how does federation work", or mentions AT Protocol architecture, DID documents, handle resolution, PDS discovery, plc.directory, ATProto scopes, XRPC NSIDs, Bluesky API structure, data repositories, feed generators, labelers, or app views. Covers identity, discovery, data model, federation architecture, and API fundamentals — not OAuth flows (see atproto-oauth for authentication).
---

# AT Protocol Domain Knowledge

The AT Protocol (ATProto) is a decentralized social networking protocol. Bluesky (`bsky.social`) is the largest network built on it. This skill covers the identity layer, discovery mechanisms, data model, and protocol fundamentals that underpin all ATProto integrations.

## Federation Architecture

ATProto separates **speech** (permissive, distributed data layer) from **reach** (flexible aggregation for content discovery). The network has five service types:

| Service | Role | Example |
|---|---|---|
| **PDS** (Personal Data Server) | Hosts user repos, manages auth, stores private data | `bsky.network` hosts, or self-host via [pds repo](https://github.com/bluesky-social/pds) |
| **Relay** | Crawls all PDSes, emits a unified firehose stream | `bsky.network` relay |
| **App View** | Consumes firehose, builds domain-specific indices and APIs | `public.api.bsky.app` for `app.bsky` lexicon |
| **Feed Generator** | Produces custom feed algorithms consumed by App Views | Third-party or self-hosted |
| **Labeler** | Applies moderation labels to content | Bluesky moderation service or custom |

Data flows: PDS → Relay (firehose) → App View → Client. The PDS is the user's agent in the network — it hosts their data and handles their requests. Anyone can run any of these services.

For detailed architecture information, see **`references/federation-architecture.md`**.

## Data Model

User data lives in **signed repositories** on the user's PDS.

- **Repository** — a signed Merkle tree of records, identified by the user's DID
- **Collection** — a group of records within a repo, named by Lexicon NSID (e.g. `app.bsky.feed.post`)
- **Record** — a single JSON document (a post, like, follow, etc.) identified by an `rkey` (record key)
- **AT URI** — `at://{did}/{collection}/{rkey}` — the canonical address for any record
- **CID** — content hash of a record, used for integrity verification
- **Blob** — binary data (images, video) stored on the PDS, referenced by CID from records

### Lexicons

Lexicons are schemas (similar to JSON Schema) that define the XRPC methods and record types. They use reverse-DNS NSIDs:

- `com.atproto.*` — core protocol operations (identity, repo, sync, server)
- `app.bsky.*` — Bluesky social app (feed, actor, graph, notification)

New applications define their own lexicons and deploy corresponding App Views. The schema system enables interoperability — any client that understands a lexicon can work with any server implementing it. For the full type system, naming conventions, evolution rules, and tooling, see the **atproto-lexicon** skill.

## Identity System

ATProto identity has three layers: **handles** (human-readable), **DIDs** (persistent identifiers), and **DID documents** (service discovery).

```
Handle (alice.bsky.social)
  → DID (did:plc:abc123)
    → DID Document
      → PDS endpoint (https://morel.us-east.host.bsky.network)
        → Auth server, data, XRPC endpoints
```

### Handles

- Domain-based identifiers (e.g. `alice.bsky.social`, `alice.com`)
- Mutable — users can change handles without changing DID
- Always strip `@` prefix and lowercase before resolution
- Custom domain handles prove domain ownership

### DIDs

Two DID methods in use:
- **`did:plc`** — most common, resolved via `plc.directory` (e.g. `https://plc.directory/did:plc:abc123`)
- **`did:web`** — resolved via `https://{domain}/.well-known/did.json`

DIDs are the stable, permanent identifier. Always store DIDs, not handles, as the canonical user reference.

### DID Documents

Contain service endpoints and verification keys. The `#atproto_pds` service entry points to the user's Personal Data Server (PDS). Extract it with:

```
did_doc.service.find(s => s.id === "#atproto_pds").serviceEndpoint
```

For full DID document examples (`did:plc` and `did:web`), see **`references/did-document-examples.md`**.

## Handle Resolution

> **Warning: this plugin is deprecated, and earlier versions of this section left out a mandatory check.** Resolving a handle to a DID is only half of the lookup. The DID document must also claim the handle. Without that check, anyone can point a handle at another person's account. Follow the official specs: https://atproto.com/specs/handle and https://atproto.com/specs/oauth.

Three methods, in priority order:

1. **Bluesky API** — `GET https://public.api.bsky.app/xrpc/com.atproto.identity.resolveHandle?handle={handle}` — works everywhere, use as primary
2. **DNS TXT** — `_atproto.{handle}` via DNS-over-HTTPS — fails from Cloudflare Workers (`cloudflare-dns.com` unreachable from within Workers)
3. **HTTP well-known** — `GET https://{handle}/.well-known/atproto-did` — fails for DNS-based custom domain handles

For most implementations, method 1 is sufficient. Use methods 2-3 as fallbacks for self-hosted or offline-first scenarios.

None of the three methods proves that the handle belongs to the account. Verify it after every resolution, before trusting or displaying the handle and before starting OAuth:

1. Resolve the DID to its DID document.
2. Take the first syntactically valid `at://` handle in `alsoKnownAs`.
3. Compare it with the input handle, both lowercase. If they differ or there is none, treat the handle as invalid.

When the lookup starts from a DID (stored user, `sub`, record author), check the other direction: take the claimed handle from `alsoKnownAs`, resolve it, and treat it as invalid unless it returns the same DID. Anyone can write any handle into their own DID document.

If the DID document or the handle cannot be fetched, the handle is unverified. Do not display it or start OAuth with it.

## PDS and Auth Server Discovery

### PDS Discovery

From a DID document, extract the `#atproto_pds` service endpoint. This is the user's PDS.

### Auth Server Discovery

Two-step discovery from the PDS:

```
GET {pds}/.well-known/oauth-protected-resource
→ { "authorization_servers": ["https://bsky.social"] }

GET {auth_server}/.well-known/oauth-authorization-server
→ { authorization_endpoint, token_endpoint, pushed_authorization_request_endpoint, ... }
```

Always discover dynamically — ATProto is decentralized. Self-hosted PDS instances use different auth servers. Never hardcode `bsky.social` as the auth server.

## XRPC

ATProto APIs use XRPC (Cross-Reference Procedure Call):
- **Queries** — `GET /xrpc/{nsid}?params` (read operations)
- **Procedures** — `POST /xrpc/{nsid}` with JSON body (write operations)
- NSIDs use reverse-DNS notation: `com.atproto.identity.resolveHandle`, `app.bsky.feed.getTimeline`

### Key Public Endpoints

These work without authentication via `public.api.bsky.app`:
- `com.atproto.identity.resolveHandle` — handle → DID
- `app.bsky.actor.getProfile` — public profile data
- `app.bsky.feed.getAuthorFeed` — public posts

### Authenticated Endpoints

Require OAuth tokens, sent to the user's PDS:
- `com.atproto.repo.createRecord` — create posts, likes, follows
- `com.atproto.repo.deleteRecord` — delete records
- `app.bsky.feed.getTimeline` — authenticated timeline
- `app.bsky.notification.listNotifications` — notifications

## Scopes

ATProto OAuth scopes control access levels. The permission scope syntax is defined in https://atproto.com/specs/permission.

- `atproto` — mandatory for all sessions
- `repo:<collection>` — write records in a collection, optionally limited with `action=create|update|delete`
- `blob:<mime>` — upload blobs, e.g. `blob:*/*`
- `rpc:<lxm>?aud=<service DID>` — call an XRPC endpoint on another service
- `account:<attr>` — account settings, e.g. `account:email`, `account:repo?action=manage`
- `identity:<attr>` — identity settings, e.g. `identity:handle`
- `include:<nsid>` — a permission set, expanded by the authorization server

Legacy transitional scopes. The spec plans to deprecate and remove them, so use the granular scopes in new code:

- `transition:generic` — broad PDS read/write, equivalent to legacy App Passwords
- `transition:chat.bsky` — DM access (requires `transition:generic`)
- `transition:email` — account email access

## Common Pitfalls

1. **Hardcoding `bsky.social`** — ATProto is decentralized. Always discover the PDS and auth server dynamically from the user's DID.
2. **Storing handles as identifiers** — handles change. Store DIDs as the canonical reference.
3. **Cloudflare Workers DNS** — `cloudflare-dns.com` is unreachable from within Workers. Use the Bluesky API for handle resolution instead of DNS-over-HTTPS.
4. **Missing `@` strip** — handles entered by users often include `@` prefix. Always strip and lowercase.
5. **Assuming PDS = API** — public API (`public.api.bsky.app`) is for unauthenticated reads. Authenticated requests go to the user's PDS endpoint from their DID document.

## SDKs

- **TypeScript**: `@atproto/api` — `npm install @atproto/api`
- **Python**: `atproto` — `pip install atproto`
- **Dart**: community-maintained `atproto.dart`
- **CURL/HTTP**: all endpoints are standard XRPC over HTTP

SDKs handle session management, token refresh, and request signing automatically.

## Authentication

Two approaches:

1. **App Passwords** (simple, for bots/scripts) — call `com.atproto.server.createSession` with identifier + app password. Returns `accessJwt` (short-lived) and `refreshJwt` (long-lived). SDKs manage refresh automatically.
2. **OAuth** (production apps) — full Authorization Code flow with PAR, DPoP, PKCE. See the **atproto-oauth** skill.

App passwords are created in Bluesky Settings → App Passwords. They are scoped to the account but cannot access DMs without explicit scope.

## Account Portability

Accounts can migrate between PDSes because identity is anchored to DIDs, not servers:

- **Signing key** — managed by the PDS, signs repo commits
- **Recovery key** — held by the user, can override the signing key within 72 hours
- **Migration** — export repo from old PDS, import to new PDS, update DID document to point to new PDS

Data repos are signed Merkle trees, so integrity is verifiable independent of the hosting PDS.

## Additional Resources

### Reference Files

- **`references/did-document-examples.md`** — Full DID document examples for `did:plc` and `did:web`, verification method structures, and service endpoint formats
- **`references/federation-architecture.md`** — Detailed federation architecture: PDS, Relay, App View roles, data flow, self-hosting
