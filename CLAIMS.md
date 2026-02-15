# QSP Stage184 — Security Claims

MIT License © 2025 Motohiro Suzuki

---

## Scope

This document defines the security properties that QSP explicitly claims
to enforce at Stage184.

Only properties that are demonstrably supported by implementation
and/or formal modeling are listed here.

No broader guarantees are implied.

---

## Claim C1 — Handshake Gating

Statement:
Application data (APP_DATA) is not accepted before successful handshake completion.

Enforcement:
- Protocol state machine enforces handshake-complete flag.
- APP_DATA processing requires completed session state.

Evidence:
- Implementation: protocol core handshake state transition logic
- Formal model: handshake gating lemma
- CI: attack scenarios verifying rejection before completion

---

## Claim C2 — Epoch Monotonicity

Statement:
Session epoch values strictly increase and cannot decrease or repeat.

Enforcement:
- Epoch increment occurs only during valid rekey transitions.
- Any mismatch results in fail-closed behavior.

Evidence:
- Implementation: rekey state machine
- Formal model: epoch monotonicity property
- CI: attack scenarios (epoch skip / replay tests)

---

## Claim C3 — Fail-Closed Behavior

Statement:
On protocol mismatch, invalid transition, or integrity failure,
the connection is closed.

Enforcement:
- Explicit connection termination on unexpected state.
- No fallback to undefined state.

Evidence:
- Implementation: fail-closed branches in protocol core
- CI: mismatch / downgrade / replay tests
- Formal model: invalid transition leads to termination state

---

## Claim C4 — Key Separation After Rekey

Statement:
Traffic keys derived after a rekey operation are cryptographically
separated from previous epoch keys.

Enforcement:
- HKDF-based derivation with domain separation.
- Rekey uses new input material.

Evidence:
- Implementation: HKDF derivation logic
- Formal model: key independence lemma
- Code inspection: domain labels differ per epoch

---

## Claim C5 — QKD Failover Safety

Statement:
If QKD material is unavailable, the protocol safely operates
in PQC-only mode without undefined behavior.

Enforcement:
- Explicit QKD availability check.
- Deterministic fallback to PQC key schedule.
- No mixed undefined state.

Evidence:
- Implementation: QKD availability branch
- Audit logs: FAILOVER events recorded
- CI: QKD unavailable simulation tests

---

## Claim Boundaries

The above claims apply only to:

- Layer 2 (Key Derivation)
- Layer 3 (Protocol State Machine)

Claims do NOT apply to:

- Physical QKD hardware
- Side-channel resistance
- Denial-of-Service resilience
- Cryptographic hardness assumptions
- Implementation timing behavior

These exclusions are intentional and documented in NON_GOALS.md.

---

## Claim Philosophy

QSP Stage184 intentionally minimizes claims.

If a property cannot be:

- directly enforced in implementation,
- mapped to a formal lemma, or
- tested in CI,

it is not claimed.

No implicit guarantees exist beyond this document.
