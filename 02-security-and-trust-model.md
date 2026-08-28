# 02 - Security and Trust Model

The security posture is best read as a chain of fail-closed gates, each
enforced at its own boundary, never assumed to be covered by another.

## A peer is an untrusted external actor

Even on your own LAN. This is the Fase 1 rule and it never relaxed. mDNS
advertises only `{id, version, certFingerprint, peerId?, announceSeq}` — skill
names never leave the machine until after an authenticated handshake.

## The identity chain

```
claimed peerId ↔ Ed25519 key ↔ transport cert
```

Proven in one step during the Fase 1B handshake: both sides exchange nonces,
sign the binding (`IDENTITY_BINDING_CONTEXT ‖ nonces ‖ certFingerprint`), and
verify. Cross-connection replay is impossible because both nonces are in the
signature. Mutual TLS without `rejectUnauthorized: false`; the private key never
leaves `IdentityManager` — providers get signed bytes, not keys.

## The TaskBroker is the single authorization point

Since Fase 2A, "who may invoke a skill over the network" is a platform decision:

- A skill declares a `remote` policy (`verified-contact` / `access-pass` / `any`);
  `handleRemote` evaluates it **before** dispatch — the handler never runs when
  the gate is closed.
- Fail-closed everywhere: no policy on a network-exposed skill = deny; a missing
  or throwing gate = deny; anonymous callers (no transport-verified `peerId`)
  can never satisfy contact/pass gates.
- `any` (public) requires an extra manifest permission `network:public:<id>.<skill>`.
- Access passes are ephemeral, scoped, expiring, peer-bound — **never bearer
  tokens**; possession is proven over the transport.
- One shared primitive, `checkPeerAccess(peerId, options, context)`, replaces
  hand-rolled OR-logic everywhere (broker RemoteGate included).

## Capability matrix

- Fase 2B made the capability matrix structural: `httpExposed` needs
  `network:http:`; `ctx.dataDir` is scoped per plugin; cross-namespace `hooks.on`
  needs a permission; plugin UIs get an origin-pinned bridge with a
  manifest-declared `ui.skills` allowlist (no `"*"`).
- `ctx.identity.sign(domain, data)` **prepends the domain structurally** — a
  plugin cannot sign raw caller-chosen bytes, and signatures from one protocol
  are meaningless in another (the completion proofs in
  [[04 - SmartProjects Engine]] rely on this).
- The governance matrix narrows but never widens:
  `EffectiveAccess = ManifestExposed ∩ PeerMatrixAllowed ∩ VerifiedStatus`.
- Fase 3 added process isolation (crash/abuse containment) and a fail-closed
  `ctx` shim in the sandbox. The Node Permission Model was researched and found
  to raise the bar but not be a boundary (no network scope; bypassable); it is
  documented as such, not sold as a sandbox.

## Secrets

- The vault is core-only; plugins get `ctx.vault` without `getSecret`; `ctx.ai`
  never exposes a raw key.
- Wrong key / corrupt ciphertext returns `null`, never a reason leak.
- Storage writes are atomic (temp → fsync → rename) and cross-process locked;
  corruption fails loudly (`StorageCorruptionError`), never silently "empty".
- The HTTP bridge authenticates every `/api/*` and `/ws` with a per-boot token
  (`timingSafeEqual` over SHA-256 digests; `0600` on disk). The token sits in the
  `/ws` query string only — an accepted, documented compromise of the browser
  WebSocket API. `/ui/*` and `/remote-site/*` are served *without* the boot token
  by design: a token in an iframe URL is readable by the (untrusted) plugin code.

## Trust governance

The operator surface (Stap 6) exposes catalog/topology/matrix over the bridge,
enforces Tier-2 native confirmation on every write, streams live deltas over
SSE, and keeps topology functional-only (no addresses/RTT — no topology leak).
