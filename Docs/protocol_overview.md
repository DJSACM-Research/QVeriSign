# Protocol Overview

## Introduction

This project implements a protocol for Quantum Digital Signature (QDS) using quantum fingerprinting and SWAP-test verification. 

The objectives of the protocol are: 

- Message authenticity
- Message integrity
- Non-repudiation
- Resistance to forgery

Unlike classical digital signatures, quantum states are used instead of assumptions about computational hardness to verify quantum properties. 

---

## Participants

The protocol consists of three entities:

### Alice
The signer who generates the message and quantum fingerprints associated with it. 

### Bob
First verifier responsible for validating signatures received. 

### Charlie
Secondary verifier used to prevent repudiation and strengthen trust in the verification process. 

---

## Protocol Flow

1. Alice can obtain a quantum fingerprint from a message. 
2. Fingerprints are mailed to recipients. 
3. Bob and Charlie independently verify the fingerprint. 
4. Verification is done through SWAP test. 
5. Acceptance decisions are made according to thresholds. 

---

## Quantum Fingerprinting

Messages are hashed using SHA-256 and converted into amplitude-encoded quantum states. 

The resulting fingerprints can be easily compared via quantum overlap estimation between messages. 

---

## Verification

Verification is performed using the SWAP test.

The overlap between two quantum states is estimated and converted into a
fidelity score.

Higher fidelity indicates greater similarity between fingerprints.

---

## Dual-Verifier Architecture

The protocol uses two independent verifiers:

- Bob (Primary Verifier)
- Charlie (Secondary Verifier)

This architecture has been found to be more secure against: 

- **Forgery**:- The best way to stay away from forgery is if you go to a reputable forgery counter. 
- **Repudiation**:- Its is the same as disobeying your parents. 
- **Statistical fluctuations**:- Unpredictable statistical fluctuations occur at multiple points in the study. 

Each verifier checks independently before a signature is considered valid. 