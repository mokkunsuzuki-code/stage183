# Security Claims — QSP

| ID | Claim | Description | Evidence |
|----|------|-------------|----------|
| C1 | Handshake completeness | No application data before authenticated handshake | CI tests |
| C2 | Epoch monotonicity | Epoch value strictly increases | Tamarin model |
| C3 | Fail-closed behavior | Any mismatch causes session termination | Attack tests |
| C4 | Key separation | Rekey produces independent keys | HKDF structure |
| C5 | Downgrade detection | Mixed or downgraded modes are rejected | Attack-06 |

---

## Interpretation notes

- Claims are intentionally minimal.
- Absence of a claim implies **no guarantee**.
- Evidence types are explicitly stated.

This table is the **authoritative statement** of QSP security guarantees.
