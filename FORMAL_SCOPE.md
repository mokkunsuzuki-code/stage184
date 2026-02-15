# QSP Stage184 — Formal Verification Scope

MIT License © 2025 Motohiro Suzuki

---

## Purpose

This document defines the exact scope of formal modeling
and verification performed for QSP at Stage184.

The goal is to clearly separate:

- What is modeled and verified
- What is intentionally not modeled

No properties outside this scope are claimed.

---

## Modeled Components

Formal modeling applies only to:

Layer 2 — Key Derivation Logic  
Layer 3 — Protocol State Machine

The following properties are within scope.

---

## Verified Properties

### 1. Handshake Completion Gating

Property:
Application data is not processed before handshake completion.

Modeled As:
State transition restriction in the protocol state machine.

Verified By:
- Formal state transition lemma
- Model check of valid/invalid execution traces

---

### 2. Epoch Monotonicity

Property:
Epoch values strictly increase and cannot decrease.

Modeled As:
Monotonic state variable constraint.

Verified By:
- Formal invariant lemma
- Invalid trace rejection

---

### 3. Fail-Closed Transitions

Property:
Invalid protocol states lead to termination.

Modeled As:
No undefined transitions exist.

Verified By:
- Exhaustive transition analysis in formal model
- Explicit termination state enforcement

---

### 4. Key Separation After Rekey

Property:
Keys derived in different epochs are independent.

Modeled As:
Domain-separated key derivation function.

Verified By:
- Abstract KDF separation lemma
- State-based independence property

---

### 5. Controlled QKD Failover

Property:
If QKD material is unavailable, protocol transitions
to a defined PQC-only state.

Modeled As:
Explicit branch in state machine.

Verified By:
- Deterministic transition rule
- No undefined mixed-state acceptance

---

## Modeling Assumptions

The formal model assumes:

- Cryptographic primitives behave as ideal functions.
- Adversary is symbolic (Dolev-Yao style).
- No probabilistic leakage is modeled.
- Transport layer delivers messages faithfully unless adversarially modified.
- Key inputs from QKD/PQC are abstract byte strings.

These assumptions are intentional.

---

## Explicitly Not Modeled

The formal model does NOT include:

- Probabilistic cryptographic hardness
- Side-channel leakage
- Physical QKD attacks
- Timing behavior
- Resource exhaustion
- Operating system interaction
- Memory zeroization correctness
- Real-world entropy quality

No claims are made about these properties.

---

## Adversary Model

The adversary can:

- Intercept messages
- Replay messages
- Modify messages
- Inject arbitrary messages
- Reorder messages

The adversary cannot:

- Break cryptographic primitives
- Extract secret material outside modeled transitions
- Exploit physical hardware weaknesses

---

## Soundness Boundaries

The formal verification ensures:

- Logical correctness of state transitions
- Absence of undefined protocol paths
- Enforcement of modeled invariants

It does NOT guarantee:

- Absolute security
- Resistance to future cryptanalytic advances
- Deployment safety

Formal verification results are bounded
by the abstraction and assumptions defined here.

---

## Philosophy of Scope Limitation

Stage184 intentionally narrows verification claims.

Security properties are asserted only if:

- They are modeled explicitly.
- They are enforced by implementation.
- They are validated by CI or formal lemma.

No implicit guarantees exist outside this scope.
