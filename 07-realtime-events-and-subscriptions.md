# 07 - Realtime Events and Subscriptions

A capability-oriented pub/sub layer on top of `network-light`, built so that
high-frequency event traffic is governed by the **telemetry** rules (frequency
caps), not the broker's task limiter.

## Wire frames

Three message types in the `p2p-hub:network` envelope, each allowed only after a
verified `auth` (frames before auth ⇒ connection closed):

- `sub_req` (subscriber → publisher): `{subscriptionId, topic, action, ttlMs?}`
- `sub_ack` (publisher → subscriber): `{subscriptionId, topic, accepted, reason?, ttlMs?}`
- `event_emit` (publisher → subscriber): `{subscriptionId, topic, publisherPeerId, timestamp, sequenceNumber, payload}`

Canonical field order, pinned bytes, strict topic validation
(`<ns>:<name>` + delimiter-anchored `:*` wildcard).

## Authorization is declarative

A topic is remotely subscribable **only** on exact match against the emitting
plugin's `manifest.exposedEvents`; everything else is default-deny
(`topic-not-exposed`). `checkPeerAccess` sits underneath as the peer-level gate
(default `open-lan`: any transport-verified, non-blocked peer — the topic
exposure itself is the capability). No parallel registry concept.

## Two gates protect the wire

- **TelemetryGate per (peer, topic) channel, both sides.** Receiver-side before
  handler dispatch; sender-side in `emitLocal` before the wire send, so a hot
  publisher cannot flood a subscriber on the wire either. Overflow **drops** —
  it never queues/spams/closes, and a dropped frame does not advance the per-
  subscription `sequenceNumber` (no phantom gaps).
- **`publisherPeerId` is never a trusted loose field.** The transport enforces it:
  a wire value that differs from the Fase 1B-authenticated connection peerId
  closes the connection; the adapter re-checks (defense-in-depth). V1 is direct
  publisher→subscriber; relaying events through an intermediate peer is
  explicitly not built (it would need a publisher signature the transport auth
  can't vouch for).

## Hard caps

`MAX_SUBSCRIPTIONS_PER_PEER` (64), `MAX_SUBSCRIPTIONS_PER_TOPIC` (128), TTL
capped at 5 minutes (default 60s) with lazy + interval sweep. Exceeding a cap
returns `sub_ack` `subscription-cap` — a subscribe flood is a resource-exhaustion
vector, not an opening.

## Plugin surface

`ctx.events` exposes `publishRemote` / `subscribeRemote` / `unsubscribeRemote`.
`publishRemote` is namespace-bound (own `<pluginId>:` prefix). The hub + adapter
build lazily (a host that never touches events builds nothing); sandboxed plugins
get a fail-closed stub.

## Consumers

- **SmartProjects** hangs a per-peer subscription guard on `tasks:project:`
  (per-project membership at subscribe and emit time) — see
  [[04 - SmartProjects Engine]].
- **Trust governance** streams matrix deltas to operators over authenticated SSE,
  replaying on heartbeat.

This is the substrate for the streaming direction: continuous telemetry
(positions, sensor feeds) belongs here, under frequency caps, not under the
request/response limiter.
