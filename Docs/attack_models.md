# Attack Models

## Overview

To evaluate the security of the protocol, multiple attack scenarios were
considered.

The goal is to determine whether an adversary can successfully manipulate the
verification process.

---

## Forgery Attack

In a forgery attack, an adversary attempts to generate a quantum state that is
accepted as a legitimate fingerprint.

The adversary does not possess Alice's original fingerprint and must rely on
guessing or random state preparation.

### Objective

Cause Bob and Charlie to accept an invalid signature.

### Evaluation Metric

Forgery success probability.

---

## Cloning Attack

In a cloning attack, the adversary attempts to copy Alice's fingerprint.

Due to the no-cloning theorem, perfect duplication of an unknown quantum state
is impossible.

Any cloning attempt introduces disturbance.

### Objective

Create an approximate copy while maintaining sufficient fidelity to pass
verification.

### Evaluation Metric

Acceptance probability as a function of cloning disturbance.

---

## Repudiation Attack

In a repudiation attack, Alice attempts to create conditions under which:

- Bob accepts
- Charlie rejects

This creates disagreement between recipients.

### Objective

Invalidate non-repudiation guarantees.

### Evaluation Metric

Repudiation probability.

---

## Noise-Based Disturbance

Practical quantum systems experience noise during transmission.

Noise can affect verification outcomes even when all participants are honest.

### Objective

Measure robustness under realistic operating conditions.

### Evaluation Metric

Acceptance probability under increasing disturbance levels.

---

## Security Assumptions

The implementation assumes:

- Honest verification procedures
- Secure local computation
- Independent verifier decisions
- Accurate SWAP-test estimation

Under these assumptions, the protocol demonstrates strong resistance to all
considered attack models.
