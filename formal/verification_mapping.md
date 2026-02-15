# QSP Stage184 — Verification Mapping

MIT License © 2025 Motohiro Suzuki

---

## Purpose

This document provides a detailed mapping between:

- Security claims
- Protocol state logic
- Implementation components
- Formal model properties
- CI attack scenarios

The goal is to demonstrate alignment between
implementation behavior and formal verification.

---

## Mapping Overview

Each claim is mapped across five dimensions:

1. Architectural Layer
2. Implementation Logic
3. Formal Model Representation
4. CI Validation Scenario
5. Boundary Conditions

---

# C1 — Handshake Gating

Layer:
Layer 3 (Protocol State Machine)

Implementation:
- Handshake completion flag
- APP_DATA handler requires completed session state

Formal Model:
- State transition rule: APP_DATA allowed only after HANDSHAKE_DONE
- Lemma: handshake_completion_gating

CI Validation:
- Pre-handshake APP_DATA injection test
- Expected result: rejection / termination

Boundary:
- Does not protect against application-layer misuse
- Assumes correct state variable integrity

---

# C2 — Epoch Monotonicity

Layer:
Layer 3 (Protocol State Machine)

Implementation:
- Epoch increment on valid rekey only
- Reject if received epoch < current

Formal Model:
- Monotonic epoch invariant
- Lemma: epoch_monotonicity_invariant

CI Validation:
- Replay with old epoch
- Downgrade attempt
- Expected result: fail-closed

Boundary:
- Does not prevent resource exhaustion from repeated attempts
- Assumes atomic state update

---

# C3 — Fail-Closed Behavior

Layer:
Layer 3

Implementation:
- Explicit termination branch on invalid transition
- No fallback state

Formal Model:
- No undefined transitions
- Lemma: no_undefined_transition

CI Validation:
- Invalid state injection
- Message structure corruption
- Expected result: connection closure

Boundary:
- Availability may be reduced
- No mitigation against repeated reconnect attempts

---

# C4 — Key Separation After Rekey

Layer:
Layer 2 (Key Derivation)

Implementation:
- HKDF with domain-separated labels
- Epoch-specific derivation context

Formal Model:
- Distinct key symbols per epoch
- Lemma: key_independence_across_epochs

CI Validation:
- Rekey test producing distinct traffic keys
- Domain label inspection

Boundary:
- Assumes ideal HKDF behavior
- Does not prove resistance to cryptanalysis

---

# C5 — Controlled QKD Failover

Layer:
Layer 2–3

Implementation:
- QKD availability check
- Deterministic fallback to PQC-only state
- No mixed undefined state

Formal Model:
- Explicit failover branch
- Lemma: deterministic_failover_transition

CI Validation:
- QKD_UNAVAILABLE simulation
- Audit log FAILOVER event confirmation

Boundary:
- Does not validate QKD authenticity
- No guarantee of physical-layer correctness

---

## Alignment Guarantees

For each claim above:

- The formal property corresponds to an explicit state rule.
- The implementation contains a concrete enforcement mechanism.
- CI tests simulate adversarial conditions.
- No claim exists without mapping.

---

## Non-Mapped Areas

The following components are not formally mapped:

- Memory zeroization routines
- Logging discipline enforcement
- Random number generation quality
- Hardware trust anchors
- OS-level protections

These remain outside formal scope.

---

## Synchronization Rule

If implementation changes affect:

- State transitions
- Epoch handling
- Key derivation logic
- Failover handling

Then:

1. Formal model must be updated.
2. Lemma validation must be rerun.
3. CI attack scenarios must pass.
4. This document must be updated.

Verification mapping is version-bound.

---

## Interpretation

Verification alignment means:

- Logical consistency under symbolic adversary model.
- Implementation behavior matches modeled transitions.

It does NOT mean:

- Absolute security
- Deployment safety
- Side-channel immunity
- Post-quantum mathematical proof
