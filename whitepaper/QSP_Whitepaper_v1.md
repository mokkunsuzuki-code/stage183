# QSP: A Fail-Closed Hybrid QKD–PQC Session Protocol

## Abstract

QSP is a session-layer protocol designed to combine Quantum Key Distribution (QKD)
with post-quantum cryptography (PQC) in a fail-closed manner.

Rather than focusing solely on cryptographic primitives, QSP defines explicit
failure semantics, key provenance, epoch lifecycle, and continuous attack
validation through CI-driven testing.

This document presents the protocol design, security claims, threat boundaries,
and validation evidence for expert review.

---

## 1. Motivation

Many QKD–PQC hybrid proposals focus on cryptographic strength but leave
operational behavior underspecified.

In practice, security failures arise from:
- unclear downgrade behavior
- ambiguous failure handling
- mismatch between formal models and implementation

QSP addresses this by treating **failure behavior as a first-class security
property**.

---

## 2. Design Overview

### Core principles

- Fail-closed by default
- Epoch-based session lifecycle
- Explicit key provenance
- Algorithm agility
- Deterministic QKD ↔ PQC fallback

The protocol ensures that **ambiguity results in termination, not continuation**.

---

## 3. Threat Model and Non-Goals

### In scope

- Replay attacks
- Downgrade attacks
- Partial transcript reuse
- Epoch confusion
- Rekey race conditions

### Out of scope

- Physical compromise of QKD devices
- Side-channel resistance
- Network-level denial of service

These boundaries are intentional and explicit.

---

## 4. Security Claims

QSP makes a limited set of **explicit claims**, summarized in
`claims/security_claims.md`.

Each claim is linked to:
- implementation evidence
- attack-based validation
- or formal verification

---

## 5. Validation Methodology

Validation is continuous and reproducible:
- CI executes attack scenarios
- downgrade and replay tests are mandatory
- formal models are synchronized with implementation
- Docker-based reproduction is provided

---

## 6. Discussion

Open questions include:
- epoch granularity trade-offs
- operational impact of fail-closed semantics
- interop with existing QKD APIs

---

## 7. Conclusion

QSP does not aim to solve all problems in quantum-safe communication.
Instead, it provides a framework where **security claims, implementation,
and validation remain continuously aligned**.
