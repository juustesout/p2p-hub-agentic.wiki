# Welcome to the p2p-hub-agentic wiki

P2P-first, plugin-extensible desktop suite in TypeScript (npm workspaces:
`sdk`, `core`, `plugins/*`, `apps/*`). A local peer safely offers
capabilities/services to other peers over mDNS (LAN) and circuit-relay (WAN),
with a plugin host as the only execution surface and the TaskBroker as the only
authorization point.

## The big line

The repo was built in three beats, and the wiki mirrors them:

1. **Week 1 — the sketch.** `plan.md` as the outline: identity → discovery →
   authenticated transport → versioned protocol → scoped capabilities → plugins.
   Fase 0 built the ground rules (cross-platform CI, multi-peer testlab, storage
   locking, mDNS hygiene). Everything after that is enforcement of those rules,
   not new doctrine.
2. **Week 2 — filling in the outline.** The security layers became load-bearing:
   Fase 1 protocol contract + identity binding, Fase 2 platform-enforced remote
   access, capability matrix, signed manifests, Fase 3 process sandbox, WAN
   transport, governance. The architecture stops being "the plan" and becomes
   "the code".
3. **Now — apps.** With the trust model stable, the value moves to the plugin
   layer: SmartProjects (delegation, dependencies, completion proofs), the P2P
   static-website slice, media sessions, real-time subscriptions. The platform is
   a substrate, not the product.

## Index

- [[01 - Architecture Overview]] — layers, four-axis separation, repo map
- [[02 - Security and Trust Model]] — deny-by-default, identity chain, broker gates
- [[03 - WAN Networking and Relays]] — LAN bootstrap, circuit-relay, identity unification
- [[04 - SmartProjects Engine]] — single-writer concurrency, topic guards, completion proofs
- [[05 - P2P Content Sharing]] — the static-website slice, site mirroring, containment
- [[07 - Realtime Events and Subscriptions]] — pub/sub, TelemetryGate, subscription guards

> The source of truth for every page is `docs/journey/` in the main repo
> (numbered ADR/design-session logs). This wiki is generated from those files;
> when they diverge, the journey logs win.
