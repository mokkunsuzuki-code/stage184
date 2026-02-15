# QSP Stage184 — Research Hardening Edition

MIT License © 2025 Motohiro Suzuki

---

## Overview

Stage184 strengthens the research posture of QSP (Quantum-Safe Protocol).

This stage does NOT introduce new cryptographic primitives.
Instead, it:

- Reduces security claims to strictly enforceable properties
- Explicitly declares non-goals
- Defines architectural abstraction boundaries
- Limits formal verification scope

The objective is to prevent overstatement
and provide research-grade structural clarity.

---

## Security Claims (Strictly Limited)

C1. Handshake gating  
C2. Epoch monotonicity  
C3. Fail-closed behavior  
C4. Key separation after rekey  
C5. Controlled QKD failover  

All claims are traceable to:

- Implementation logic
- Formal modeling
- CI attack validation

No broader guarantees are implied.

See:
- CLAIMS.md
- formal/formal_claims_table.md
- formal/verification_mapping.md

---

## Non-Goals

Out of scope:

- QKD physical-layer attacks
- Side-channel resistance
- DoS resilience
- Cryptographic hardness proofs
- Hardware trust guarantees
- OS-level protections

See:
- NON_GOALS.md
- security/threat_surface.md

---

## Abstraction Model

QSP is separated into 5 layers:

Layer 0 — Physical Layer (Out of Scope)  
Layer 1 — Key Source Interface (Trusted Boundary)  
Layer 2 — Key Derivation (Formally Modeled)  
Layer 3 — Protocol State Machine (Formally Modeled)  
Layer 4 — Implementation Layer (Out of Scope)

Formal verification applies only to Layer 2–3.

See:
- abstraction/abstraction_model.md
- abstraction_boundary.png

---

## Formal Verification Scope

Modeled properties:

- Handshake completion gating
- Epoch monotonicity
- Fail-closed transitions
- Key separation invariants
- Deterministic failover behavior

Not modeled:

- Side-channel leakage
- Physical attacks
- Probabilistic hardness
- Deployment safety

See:
- FORMAL_SCOPE.md

---

## Research Position

Stage184 transforms QSP from
a functional PoC into a bounded security model.

Security guarantees are:

- Explicit
- Layered
- Traceable
- Limited by design

No implicit guarantees exist.

---

## License

MIT License © 2025 Motohiro Suzuki
