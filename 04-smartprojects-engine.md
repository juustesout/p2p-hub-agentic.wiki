# 04 - SmartProjects Engine

`plugins/tasks` — the first *real* collaborative app on the platform. v1.1 adds
the collaboration layer: dependencies, delegation to network peers, and
cryptographically proven completion.

## Single-writer FIFO concurrency — no CRDTs

The project owner is **authoritative**. All incoming mutation requests (local
and via the `requestMutation` network skill, gated `verified-contact`) are
processed sequentially in one deterministic queue, each getting a monotonic
`mutationSeq`. Enqueue is synchronous before the first await, so the order of
`Promise.allSettled` on the same event loop *is* the call order — the outcome is
the ordering proof, with zero timing heuristics. A FIFO test runs three mutations
in one `allSettled` and asserts the deterministic failure + sequence numbers.

Why not CRDTs: the workflow is linear (assign → accept → sign → submit → done);
a CRDT would defer conflicts while undermining the owner's authority. The owner
as single writer is the honest, testable model at project scale.

## Dynamic topic authorization

Remote events are per-project namespaced: `tasks:project:<projectId>:updated`,
declared as `exposedEvents: ["tasks:project:*"]`. Static exposure alone would let
every verified peer subscribe to every project, so the plugin installs a
**per-peer subscription guard** on `tasks:project:`:

- delimiter-anchored (no `tasks:project`-prefix leak);
- validates the projectId and checks the caller is a project member;
- runs on top of the `exposedEvents` gate, at subscribe **and** before every
  `event_emit` to an already-subscribed peer — a member removed after subscribing
  stops receiving immediately;
- fails closed (missing/throwing guard = deny).

The guard mechanism itself is generic in the core `SubscriptionHub`
(`registerSubscriptionGuard`); tasks is the first consumer.

## Cryptographic proof of completion

The assigned peer signs the completion before the owner marks the task done:

```
payload   = "p2p-hub:tasks:completion-proof:v1:" + "<taskId>:<projectId>:<timestamp>"
signature = ctx.identity.sign(prefix, payload)      // domain prepended by core
```

Verification runs under the same domain. Because core prepends the domain
structurally, a signature minted in another protocol (chat, media, ...) is
byte-wise meaningless here — tested with a foreign-domain signature. Further
invariants:

- `signedBy` must equal the transport-verified sender (forged `signedBy` fails);
- a proof before accept is refused (lifecycle: delegate → accept → sign → submit → done);
- a declined delegation stays rejected.

Beneath it: the **dependency guard** — a task with non-`done` dependencies cannot
move to `in-progress`/`done`, locally or over `requestMutation`, and the
done-cascade cannot smuggle an unfinished dependency (`Invalid Dependency State`).

## The platform contract

- `requestMutation` is the **only** network skill (`verified-contact`).
- All 13 UI mutation skills are `httpBridgeOnly` — local operator privilege,
  structurally never peer-facing.
- Pure computations (critical path, capacity, working days) live in a separate
  module, unit-tested, and are wired to the store via `LOG_TIME` mutations.
- Tests run against a real second node (own vault, own IdentityManager) so
  `sign`/`verify` round-trips cross node boundaries for real.

This is the reference pattern for future collaborative plugins: owner-authoritative
state, guarded topics, domain-bound proofs — no new trust machinery.
