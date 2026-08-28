# 05 - P2P Content Sharing

The Fase 2-Eindcriterium slice: a peer publishes a local directory as a P2P
website; another peer mirrors + fetches it and renders it in the sandboxed UI —
**without a public HTTP server**.

## The contract: `p2p-hub:website:v1`

A capability-level, versioned envelope in the SDK (`sdk/src/website-contract.ts`):
request `{protocol, version, path}` with fixed field sets, canonical key order
and pinned serialized bytes. Unknown protocol/version or any shape mismatch
(missing/extra keys, smuggled fields like a caller-supplied `peerId`) defaults to
typed errors — an independent implementation can interoperate without sharing
TypeScript. Bounds: `MAX_WEBSITE_PATH_LENGTH` (256) and
`MAX_WEBSITE_ASSET_BYTES` (128 KiB).

## Serving side (Peer A)

`peersite.fetchAsset` parses the envelope payload **after** the broker gate on
the transport-verified caller; stat-checks before readFile; oversized assets fail
with `payload-too-large`, never silent truncation. Gate:
`verified-contact`/`access-pass`, scope `site-read-only`.

## Mirror side (Peer B)

`core/src/site/site-mirror.ts`:

- `mirrorDestination` = write-side containment mirroring the read-side rules
  (dot-segments/dotfiles/backslashes/NUL deny, trailing-separator-anchored) but
  **without** a realpath requirement — the file may legitimately not exist yet.
- The destination filename comes only from B's own requested path; a hostile
  peer's `name` field is ignored, so it can never control B's filenames.
- Binary assets stay byte-exact: base64 on the wire → `Uint8Array` →
  `atomicWriteFile` (bytes, not strings). Per-asset cap enforced both sides.

## Local preview: `/remote-site/<peerId>/*`

Loopback-gated, GET/HEAD-only, hardened UI-CSP (`default-src 'none';
connect-src 'none'; form-action 'none'; no-store`), path containment, fetch-on-miss.
Served **without** the boot token — the site content is not secret; the token is.

## The shell viewer and source pinning

`SiteViewer` renders in a sandboxed iframe. The remote site shares the
core-server origin with plugin UIs, so an origin check alone cannot tell them
apart — the shell bridge therefore **binds the exact iframe window** to a plugin
id (`bindSource`) and accepts calls only from bound windows. The remote site
never gets a binding and can never reach the bridge.

## Roots

Grew out of the PeerSite plugin (Fase 2–4B): scoped API + LAN opt-in, `ctx.trust`
in-process contact lookup, inbound challenge-response peer-auth
(`p2p-hub:peersite:auth:v1:`), shared site containment, ENS as a naming adapter,
and access passes with native confirmation (later centralized into
`AccessPassManager`/`ctx.access`).

## Accepted non-goals

Cross-origin subresource bundling (one asset per request today), an optional
per-asset `contentHash` for consumer caching, and render-time `img-src`-CSP
enrichment are documented follow-ups, not current scope.
