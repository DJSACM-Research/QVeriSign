# Results Summary

## Overview

The security and robustness of the Quantum Digital Signature protocol were evaluated through a series of experiments. 

The experiments were devoted to forgery, cloning, repudiation, and noise tolerance. 

---

## Forgery Analysis

Random quantum states are compared to fingerprints. 

Results indicate that the amount of overlap between random states and legitimate fingerprints is extremely small. 

So, it becomes increasingly unlikely that a fingerprint can be successfully forgery as the size increases. 

---

## Cloning Analysis

An approximate cloning experiment was conducted by altering the state of the fingerprints in a controlled manner. 

The results show that 
- Fidelity declines with disturbance 
- Acceptance probability decreases with disturbance 
- Verification thresholds effectively reject degraded copies. 

This is consistent with the no-cloning theorem.
 
---

## Repudiation Analysis

The probability of revocation was assessed for different lengths of signatures. 

The results indicate: 
- The probability of rejecting a token decreases as the number of tokens increases 
- Longer signatures provide a more reliable estimate of fidelity 
- Difference between signatures can be significantly reduced by independent verification 

Thus, the protocol has a non-repudiation guarantee. 

---

## Noise Analysis

Controlled channel noise was introduced into the fingerprints transmitted. 

- High acceptance rates at low noise levels. 
- Gradual degradation as noise increases. 
- Different operating characteristics for Bob and Charlie. 

The protocol remains stable under moderate disturbance. 

---

## Overall Security Assessment

The combined experimental results showed that the protocol is very resistant to forgery, cloning, and repudiation. It is robust under realistic noise. The dual-verifier architecture plays a significant role in achieving these security properties. 

---

## Future Work

Possible extensions include:

- Full quantum channel simulation
- Error-correcting mechanisms
- Multi-recipient signature distribution
- Hardware execution on real quantum devices
- Advanced adversarial models
