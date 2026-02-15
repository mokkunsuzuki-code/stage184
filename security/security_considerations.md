# QSP Stage184 — Security Considerations

MIT License © 2025 Motohiro Suzuki

---

## 1. Introduction

This section describes the security properties,
assumptions, limitations, and threat model
applicable to QSP Stage184.

QSP does not attempt to provide universal
post-quantum security guarantees.

Security claims are strictly bounded by
the scope defined in CLAIMS.md and FORMAL_SCOPE.md.

---

## 2. Threat Model

The adversary is assumed to have:

- Full control over the network channel.
- Ability to intercept, replay, modify, reorder, and inject messages.
- Knowledge of protocol specifications.
- Ability to initiate arbitrary sessions.

The adversary is NOT assumed to have:

- Ability to break cryptographic primitives.
- Physical access to trusted QKD hardware.
- Side-channel extraction capabilities.
- Unlimited computational breakthroughs beyond assumed primitive security.

The adversary model is symbolic and corresponds to
a Dolev-Yao style network attacker.

---

## 3. Security Properties Within Scope

QSP Stage184 enforces the following properties:

### 3.1 Handshake Gating

Application data is rejected unless
a valid handshake has completed.

### 3.2 Epoch Monotonicity

Session epochs strictly increase.
Invalid or regressed epochs cause termination.

### 3.3 Fail-Closed Behavior

Protocol mismatches or invalid transitions
lead to explicit connection closure.

### 3.4 Key Separation

Keys derived after rekey are domain-separated
and independent from previous epoch keys.

### 3.5 Controlled QKD Failover

If QKD input is unavailable,
the protocol transitions to a defined PQC-only state.

---

## 4. Assumptions

The following assumptions are required:

1. Cryptographic primitives behave as ideal functions.
2. Key derivation (HKDF) is collision-resistant.
3. Underlying signature/KEM algorithms are secure.
4. QKD interface provides authenticated key material.
5. Randomness sources are sufficient.

Violation of these assumptions invalidates security guarantees.

---

## 5. Out-of-Scope Considerations

The following are NOT addressed by QSP:

- QKD physical-layer attacks
- Side-channel leakage
- Denial-of-Service resilience
- Traffic analysis resistance
- Transport-layer security
- Operating system hardening
- Hardware trust anchors
- Entropy source quality validation

No implicit protection is assumed in these areas.

---

## 6. Key Management Considerations

Rekey operations generate fresh traffic keys
using domain-separated derivation.

However:

- Key zeroization is not formally verified.
- Memory management correctness depends on deployment.
- Long-term key storage security is environment-dependent.

---

## 7. Downgrade and Replay Handling

QSP enforces:

- Explicit epoch checking.
- Transition validation.
- Termination on mismatch.

However:

- Large-scale resource exhaustion from repeated attempts
  is not mitigated.
- Availability under adversarial flooding is not guaranteed.

---

## 8. Fail-Closed Tradeoffs

Fail-closed behavior increases safety
but may reduce availability.

In adversarial environments,
legitimate sessions may terminate
upon detection of inconsistencies.

---

## 9. Cryptographic Agility

QSP supports algorithm selection.

Security depends on:

- Correct primitive selection.
- Secure implementation.
- Proper configuration.

No automatic resistance to weak algorithm choices is guaranteed.

---

## 10. Residual Risk

Residual risks include:

- Implementation defects
- Misconfiguration
- Future cryptanalytic advances
- Deployment mistakes
- Incomplete threat modeling

Users must evaluate deployment context independently.

---

## 11. Summary

QSP Stage184 provides a bounded set
of enforceable protocol-level guarantees.

It does not claim universal post-quantum security.

All security claims are:

- Explicitly scoped
- Formally bounded
- Traceable to implementation or modeling artifacts
