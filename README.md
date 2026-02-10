> **Status:** Open for external expert review  
> **Primary document:** `whitepaper/QSP_Whitepaper_v1.pdf`  
> **Purpose:** Collect critical feedback on security claims, threat boundaries,
> and fail-closed design of QSP (Quantum-Safe Session Protocol).

# Stage183 — External Review Kit (QSP)

This folder contains the **external expert review package** for QSP
(Quantum-Safe Session Protocol).

The goal is **not standardization**, but **critical review** of:
- security claims
- failure semantics
- threat boundaries
- validation methodology

This kit is intentionally concise and reviewable within ~30 minutes.

---

## What is QSP?

QSP is a **fail-closed session protocol** that combines:
- Quantum Key Distribution (QKD)
- Post-Quantum Cryptography (PQC)

Unlike primitive-focused designs, QSP explicitly defines:
- failure behavior
- key provenance
- epoch lifecycle
- downgrade and replay detection
- continuous attack validation via CI

---

## What is claimed (high level)

- No application data before authenticated handshake
- Deterministic fail-closed behavior on mismatch
- Monotonic epoch progression
- Cryptographic key separation across rekey
- Explicit downgrade detection

Details are in `claims/security_claims.md`.

---

## What is *not* claimed

- Resistance to physical QKD device compromise
- Side-channel resistance
- Transport-layer DoS prevention

Threat boundaries are documented in the whitepaper.

---

## How to review (suggested order)

1. `whitepaper/QSP_Whitepaper_v1.md`
2. `claims/security_claims.md`
3. `attacks/attack_coverage.md`
4. `evidence/ci_results.md`
5. `review/review_questions.md`

---

## Status

This is an **open review request**.
Any level of feedback—critical or partial—is welcome.

Author: Motohiro Suzuki  
License: MIT