# QSP Stage184 — Formal Claims Table

MIT License © 2025 Motohiro Suzuki

---

## Purpose

This table maps each security claim to:

- Architectural Layer
- Implementation component
- Formal model lemma
- CI attack validation
- Verification status

Only claims present in CLAIMS.md are listed.

No additional guarantees are implied.

---

| Claim ID | Property | Layer | Implementation Reference | Formal Lemma | CI / Attack Evidence | Status |
|----------|----------|-------|---------------------------|--------------|----------------------|--------|
| C1 | Handshake gating | Layer 3 | protocol core state machine | handshake_completion_gating | attack: pre-handshake APP_DATA rejected | Verified |
| C2 | Epoch monotonicity | Layer 3 | rekey transition logic | epoch_monotonicity_invariant | attack: epoch replay / downgrade rejected | Verified |
| C3 | Fail-closed behavior | Layer 3 | mismatch termination branch | no_undefined_transition | attack: invalid transition closes connection | Verified |
| C4 | Key separation after rekey | Layer 2 | HKDF domain-separated derivation | key_independence_across_epochs | CI: rekey separation tests | Verified |
| C5 | Controlled QKD failover | Layer 2–3 | QKD availability branch | deterministic_failover_transition | CI: QKD_UNAVAILABLE simulation logs | Verified |

---

## Claim-to-Layer Mapping

Layer 0 (Physical Layer):  
No claims apply.

Layer 1 (Key Source Interface):  
No formal claims apply. Input assumed trusted.

Layer 2 (Key Derivation):  
C4, C5

Layer 3 (Protocol State Machine):  
C1, C2, C3

Layer 4 (Implementation Layer):  
No formal claims apply.

---

## Verification Notes

1. Formal lemmas operate under symbolic adversary assumptions.
2. CI validation confirms implementation alignment with formal properties.
3. No probabilistic or physical-layer properties are modeled.
4. Key derivation independence assumes ideal HKDF behavior.

---

## Interpretation Guidance

"Verified" in this table means:

- The property exists in the formal model.
- The property maps to a concrete implementation segment.
- At least one CI test enforces the expected behavior.

It does NOT imply:

- Absolute security
- Side-channel resistance
- Future cryptanalytic immunity
- Deployment correctness

---

## Boundaries

Claims outside this table are not recognized as security guarantees.

Security evaluation must remain bounded
by FORMAL_SCOPE.md and NON_GOALS.md.
