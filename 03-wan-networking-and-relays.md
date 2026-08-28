# 03 - WAN Networking and Relays

Two transports, one identity.

## LAN: `network-light` (default)

mDNS bootstrap + TLS with the Fase 1B identity binding. Capability-less
advertisement (TXT carries only `{id, version, certFingerprint, peerId?,
announceSeq}`); capabilities arrive exclusively over the authenticated handshake.
Per-IP abuse limits (connections, concurrent tasks, request windows) and
payload-size guards run at the transport edge. A physical-LAN interface detector
fixes one-sided discovery on Windows (virtual adapters are skipped; loopback
multicast for in-process peers still works).

## WAN: `network-libp2p` (opt-in)

Strictly opt-in (`P2P_HUB_WAN_ENABLED`, gated on networking) — the LAN-only
default boot is byte-identical without it. The provider dials only
operator-configured relays/listen addresses; there is **no discovery surface**.
A circuit-relay v2 node makes NAT/CGNAT peers reachable via a stable
`/p2p-circuit` multiaddr.

### Identity unification (Optie B)

The libp2p transport PeerId **is** the p2p-hub Ed25519 identity. `IdentityManager`
exports a 64-byte `seed ‖ publicKey` buffer (JWK-intern derived) through a single
purpose-built method; the provider is built with `privateKeyFromRaw`. The PKCS8
PEM never leaves the class. Result: identity and routing are cryptographically
one — no separate transport keys to audit or mis-pin.

### The relay's role

The VPS (`144.172.102.63:4002`, first-party, operator-controlled, paid through
July 2027) is an **E2E-encrypted bytepipe**. It terminates no Noise session, so
it cannot substitute its own PeerId — the MITM a self-signed-cert pin defended
against does not exist here. Channel binding is a transport-*identity* pin
(SHA-256 of the long-lived PeerId), deliberately not a per-session hash: js-libp2p
Noise exposes no session transcript to the application (verified against
`@chainsafe/libp2p-noise@17`).

**Accepted trade-off:** the relay observes endpoints and volume/timing of
encrypted streams — it is a single point of *metadata*, never content. For full
sovereignty, point `P2P_HUB_WAN_RELAY` at relays you run yourself (~20 lines).

## DHT was considered and rejected

No Kademlia-DHT, no GossipSub — enforced as a hard block in the
dependency-surface test, so it cannot silently reappear. Why:

1. The problem doesn't exist here: a fixed relay gives every contact a stable
   multiaddr independent of home-IP churn.
2. An open overlay contradicts the invite-only, deny-by-default model; even a
   client-mode node leaks *which peers* it knows to the queried node.
3. Vanilla Kademlia is Sybil/Eclipse-prone; hardening would be a prerequisite.
4. Open discovery forces transport-level handshakes from unknown peers *before*
   the broker can rate-limit them — a connection-flood surface the current
   per-peer limiter does not touch.

The WAN layer is functionally complete: relay + identity unification + direct
contact routing. A future "relay privacy" step (onion/cascade routing) is
documented as out of scope.
