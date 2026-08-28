# 01 - Architecture Overview

The system is one pipeline, not a stack of optional features:

```
Identity → Discovery → Authenticated P2P transport → Versioned protocol
        → Scoped capabilities/services → Plugins / Peer Apps
```

P2P exposure is a first-class protocol layer, not an HTTP add-on.

## Four orthogonal axes

Kept invariant in every slice since Fase 2:

| Axis | Question | Implementation |
| --- | --- | --- |
| **Identity** | Who is the peer? | Ed25519 peerId, contact records, ENS as a naming adapter, derived child-identities for agents |
| **Capability** | What may that peer do? | `p2p-hub:<cap>:v1` naming, default-deny, TaskBroker gates |
| **Transport** | How do I reach that peer? | `network-light` (TLS + mDNS) today, `network-libp2p` (relay) for WAN; WebRTC would be another transport, never a capability |
| **Content** | Which assets? | website = content, kept separate from authorization |

A human and an agent are both *peers*; the world topology is abstracted (relay /
forward is a transport matter). No speculative dependencies.

## Repo map

- **`sdk`** — wire contracts, boundary guards (JSON depth, payload size), PBX/OLE
  object-graph standard, capability types.
- **`core`** — PluginHost, TaskBroker, vault, IdentityManager, events hub,
  sandbox, site mirror, certification.
- **`plugins/*`** — the product layer (see below).
- **`apps/core-server`** — the local HTTP/WS bridge + P2P wiring.
- **`apps/desktop-shell`** — Tauri shell with the sandboxed plugin-UI bridge.
- **`apps/testlab`** — multi-peer integration harness (A↔B↔C).

## Execution model

- Plugins load in-process by default, or in a child-process sandbox (Fase 3):
  crash/abuse containment, not OS-level isolation — a sandboxed plugin still runs
  as the same OS user. The Ed25519 key holder remains the trust boundary.
- Documents that need cross-plugin embedding use the SDK's PBXBuilder, so OLE
  `$ref` embedding works everywhere without ad-hoc JSON shapes.

## The beats, condensed

1. **Week 1 (outline):** `plan.md` roadmap; Fase 0 = CI + testlab + storage
   locking + mDNS hygiene; Fase 1 = the wire contract, identity binding,
   per-peer abuse limits.
2. **Week 2 (fill-in):** Fase 2A platform-enforced remote access → 2B capability
   matrix → 2C signed manifests → Fase 2-Eindcriterium (static website) → A1
   agent identity/media/telemetry → Fase 3 sandbox → certification → WAN →
   governance.
3. **Apps:** SmartProjects, media sessions, content sharing, realtime events.
