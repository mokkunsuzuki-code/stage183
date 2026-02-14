# Stage183 — External Review Kit (Explicit Protocol Edition)

Author: Motohiro Suzuki  
License: MIT License © 2025 Motohiro Suzuki  

---

## Overview

Stage183 is an external-review-ready package of QSP (Quantum-Safe Protocol).

This revision explicitly includes the **concrete protocol definition**, addressing the gap between design principles and actual protocol behavior.

The goal is to provide a reproducible, bounded, and reviewable hybrid QKD–PQC session protocol.

---

## What Changed in This Revision

Based on expert feedback, Stage183 now includes:

- Explicit message flow
- Concrete key derivation structure
- Rekey procedure
- Fail-closed state transitions
- Deterministic QKD fallback behavior

The protocol is no longer described only at the design-principle level.
A formal “Actual Protocol Specification” is now included.

---

## Repository Structure

stage183/
│
├── protocol/
│ └── actual-protocol.md # Concrete protocol description
│
├── whitepaper/
│ ├── QSP_Whitepaper_v1.tex
│ └── QSP_Whitepaper_v1.pdf # See "Actual Protocol Specification"
│
├── claims/
│ └── (Security claims table)
│
├── attacks/
│ └── (CI attack scenarios)
│
├── evidence/
│ └── (Validation artifacts)
│
└── review/
└── (Review-related notes)


---

## Core Protocol Properties

QSP enforces:

- Fail-closed semantics  
- Strict epoch monotonicity  
- Deterministic QKD fallback  
- Explicit downgrade detection  
- Rekey key separation  

Application data is prohibited before successful handshake completion.

Ambiguity results in termination.

---

## Actual Protocol (Direct Link)

Concrete message sequence and key schedule:

👉 `protocol/actual-protocol.md`

Whitepaper PDF (see Section “Actual Protocol Specification”):

👉 `whitepaper/QSP_Whitepaper_v1.pdf`

---

## Security Claims

Explicit claims are intentionally limited and bounded.

| ID | Claim | Evidence |
|----|-------|----------|
| C1 | No application data before handshake | CI tests |
| C2 | Epoch monotonicity | Formal model |
| C3 | Fail-closed on mismatch | Attack tests |
| C4 | Rekey key separation | Derivation structure |
| C5 | Downgrade detection | CI scenario |

Absence of a claim implies no guarantee.

---

## Validation Methodology

- CI-executed attack scenarios  
- Downgrade regression tests  
- Synchronization with formal models  
- Docker-based reproducibility  

The emphasis is on long-term alignment between:

Claims ↔ Implementation ↔ Formal reasoning ↔ CI validation

---

## Scope and Non-Goals

Out of scope:

- Physical compromise of QKD devices  
- Side-channel resistance  
- Network-level DoS mitigation  

This document defines protocol-layer behavior only.

---

## Purpose of Stage183

Stage183 is not a standard proposal.

It is a reviewable research package intended to:

- Enable expert critique  
- Identify missing assumptions  
- Clarify protocol-level guarantees  
- Refine formal boundaries  

---

## License

MIT License © 2026 Motohiro Suzuki