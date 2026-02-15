# QSP Stage184 — Abstraction Model

MIT License © 2025 Motohiro Suzuki

---

## 1. Purpose

This document defines the architectural abstraction boundaries
of QSP Stage184.

Security guarantees are valid only within the defined layers.

No property crosses abstraction boundaries implicitly.

---

## 2. Layered Architecture

QSP is structured as five conceptual layers.

Security properties apply only to explicitly modeled layers.

🧱 QSP Abstraction Layers








3. Layer Definitions
Layer 0 — Physical Layer (Out of Scope)
Includes:

QKD photon transmission

Optical channels

Hardware entropy sources

Device firmware

Not Modeled
Not Verified
Not Claimed

QSP assumes Layer 0 produces authenticated key material when available.

Layer 1 — Key Source Interface
Function:

Accepts key material from QKD or PQC sources

Abstracts input as byte strings

Properties:

No assumptions about physical origin

No entropy validation

Formal Status:
Not formally verified
Treated as trusted input boundary

Layer 2 — Key Derivation Layer
Function:

HKDF-based mixing

Domain separation per epoch

Rekey derivation logic

Security Properties:

Key separation

Controlled mixing of QKD/PQC input

Formal Coverage:
Yes (abstract KDF model)

Layer 3 — Protocol State Machine
Function:

Handshake transitions

Rekey transitions

Epoch increment enforcement

Fail-closed behavior

Security Properties:

Handshake gating

Epoch monotonicity

Explicit termination on mismatch

Formal Coverage:
Yes (state transition model)

Layer 4 — Implementation Layer
Includes:

Logging discipline

Zeroization practices

Memory management

Runtime behavior

Security Status:
Not formally verified
Partially tested via CI
Environment-dependent

4. Boundary Rules
The following boundaries are strict:

Layer 0 does not inherit guarantees from Layer 2–3.

Layer 4 correctness is not implied by formal proofs.

Layer 1 input trust is assumed, not proven.

Cryptographic hardness is assumed, not modeled.

Security guarantees do not cross layers implicitly.

5. Formal Verification Boundary
Formal verification applies only to:

Layer 2 (Key Derivation Logic)
Layer 3 (Protocol State Machine)

Everything else is explicitly excluded.

6. Abstraction Philosophy
QSP Stage184 follows these principles:

Separate physical, logical, and implementation domains.

Limit formal claims to modelable components.

Prevent assumption leakage across layers.

Avoid implicit security inheritance.

7. Risk Containment
By isolating layers:

Physical-layer compromise does not imply logical proof invalidity.

Implementation bugs do not invalidate formal state logic.

Cryptographic primitive failure does not retroactively alter modeled transitions.

Each layer has independent risk domains.

8. Summary
QSP Stage184 explicitly defines
where security guarantees start and end.

Security is bounded, not universal.

All claims must be traceable to a specific layer.