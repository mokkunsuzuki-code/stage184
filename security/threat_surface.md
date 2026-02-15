# QSP Stage184 — Threat Surface Analysis

MIT License © 2025 Motohiro Suzuki

---

## Purpose

This document enumerates the threat surface relevant to QSP Stage184.

Each threat category is classified as:

- Covered (within formal/implementation scope)
- Partially Covered
- Out of Scope

Coverage is strictly bounded by CLAIMS.md,
FORMAL_SCOPE.md, and NON_GOALS.md.

---

## Threat Classification Table

| Threat Category | Example Attack | Layer | Coverage | Mitigation / Handling |
|-----------------|---------------|-------|----------|------------------------|
| Network Interception | Passive eavesdropping | Layer 3 | Covered (symbolic) | Cryptographic protection assumed |
| Message Replay | Replay old handshake/epoch | Layer 3 | Covered | Epoch monotonicity + fail-closed |
| Downgrade Attack | Force lower epoch or mode | Layer 3 | Covered | Explicit mismatch termination |
| Invalid State Injection | Malformed transition | Layer 3 | Covered | No undefined transitions |
| Rekey Manipulation | Mixed epoch keys | Layer 2–3 | Covered | Domain separation + invariant |
| QKD Unavailability | Missing QKD input | Layer 2–3 | Covered | Deterministic PQC fallback |
| QKD Physical Attack | Photon interception | Layer 0 | Out of Scope | Assumed trusted interface |
| Side-Channel Attack | Timing/power analysis | Layer 4 | Out of Scope | Not modeled |
| DoS (Flooding) | Resource exhaustion | Layer 3–4 | Out of Scope | Fail-closed may reduce availability |
| Memory Disclosure | Secret leakage in RAM | Layer 4 | Out of Scope | Deployment-dependent |
| Entropy Failure | Weak randomness | Layer 1 | Out of Scope | Assumed sufficient |
| Cryptanalytic Break | PQC/KDF break | Primitive level | Out of Scope | Assumed secure primitives |
| OS Compromise | Kernel exploit | Layer 4 | Out of Scope | Deployment-dependent |
| Traffic Analysis | Metadata inference | Network layer | Out of Scope | Not addressed |

---

## Coverage Interpretation

Covered means:

- The threat is represented in the formal model OR
- The implementation enforces a direct invariant OR
- CI tests simulate adversarial input

Out of Scope means:

- Not modeled formally
- Not enforced explicitly
- Security depends on external systems

---

## Threat Surface by Layer

Layer 0 (Physical):
- Not covered.

Layer 1 (Key Source Interface):
- Input trust assumed.
- No entropy validation.

Layer 2 (Key Derivation):
- Key separation covered.
- Primitive security assumed.

Layer 3 (Protocol State Machine):
- Replay, downgrade, invalid transitions covered.
- DoS not covered.

Layer 4 (Implementation):
- Side-channel, memory safety, OS-level attacks not covered.

---

## Residual Risk

Residual risks include:

- Implementation bugs
- Configuration errors
- External hardware compromise
- Future cryptanalytic advances
- Incomplete adversary modeling

These risks remain outside Stage184 guarantees.

---

## Risk Containment Philosophy

QSP Stage184 focuses on:

- Logical correctness of protocol transitions
- Enforced invariants within symbolic adversary model
- Deterministic fail-closed behavior

It does not attempt to eliminate all systemic risks.

---

## Summary

The QSP threat surface is intentionally bounded.

Security guarantees apply only to:

- Modeled state transitions
- Epoch enforcement
- Key derivation separation
- Controlled failover behavior

All other threats require independent evaluation.
