QSP – Actual Protocol Specification

Stage183-B (Final Polished Version)
MIT License © 2025 Motohiro Suzuki

1. Cryptographic Assumptions

All security properties stated in this document rely on the following assumptions:

KEM is IND-CCA secure.

Signature scheme is EUF-CMA secure.

AEAD provides IND-CPA confidentiality and INT-CTXT integrity.

HKDF is modeled as a PRF (RFC5869).

Hash function H is collision resistant and preimage resistant.

HMAC is existentially unforgeable under chosen-message attack.

QKD, when present, is treated strictly as additional entropy input.
It does NOT provide authentication, forward secrecy, or integrity guarantees by itself.

2. Long-Term Keys

Each party possesses:

Signature key pair:

(pk_sig_I, sk_sig_I)

(pk_sig_R, sk_sig_R)

No long-term KEM key is assumed in the default deployment model.
Static KEM mode MUST be explicitly configured and is outside the default security scope.

3. Handshake Protocol
3.1 Message Flow

I → R : ClientHello
R → I : ServerHello || Sig_R
I → R : Sig_I
I ↔ R : Finished

Handshake completes only after both Finished messages verify.

3.2 ClientHello

Fields:

version

supported_kem_list

supported_signature_list

qkd_capability_flag

random_I

kem_ephemeral_pk_I

Initiator generates ephemeral KEM keypair:

(pk_eI, sk_eI)

Ephemeral keys MUST be freshly generated per handshake.

3.3 ServerHello

Responder computes:

(ct, K_pqc) = Encaps(pk_eI)

ServerHello contains:

selected_kem

selected_signature

qkd_mode

random_R

ct

Initiator computes:

K_pqc = Decaps(ct, sk_eI)

✔ Forward secrecy is achieved via ephemeral KEM.

No responder ephemeral public key is required in this construction.

4. Transcript Definition

Define:

transcript = ClientHello || ServerHello

transcript_hash = H(transcript)

The transcript binds:

Algorithm negotiation

qkd_mode

Random nonces

Ephemeral public key

KEM ciphertext

Any modification invalidates authentication.

5. Authentication

Responder signs:

Sig_R = Sign(sk_sig_R, transcript_hash)

Initiator verifies Sig_R.

Initiator signs:

Sig_I = Sign(sk_sig_I, transcript_hash)

Responder verifies Sig_I.

Failure → connection MUST abort.

Authentication explicitly covers:

Algorithm selection

KEM parameters

qkd_mode

All randomness inputs

6. Master Secret Derivation
6.1 Extract Phase

If QKD available:

IKM = H(K_pqc || K_qkd)

Else:

IKM = H(K_pqc)

Compute:

PRK = HKDF-Extract(
salt = transcript_hash,
IKM = IKM
)

6.2 Expand Phase

K_master = HKDF-Expand(
PRK,
info = "qsp master",
L = security_parameter_length
)

Hashing before HKDF enforces domain separation and removes structural bias.

7. Session Identifier

session_id = H(transcript_hash || K_master)

All subsequent traffic binds to session_id.

8. Traffic Key Schedule

Initial epoch = 0

epoch_secret_0 = K_master

For epoch n:

K_client_send = HKDF(epoch_secret_n, "c_s")
K_client_recv = HKDF(epoch_secret_n, "c_r")
K_server_send = HKDF(epoch_secret_n, "s_s")
K_server_recv = HKDF(epoch_secret_n, "s_r")

Directional key separation is guaranteed.

9. Finished Messages

Define:

K_finished = HKDF(epoch_secret_0, "finished")

Each side sends:

Finished = HMAC(K_finished, transcript_hash)

Verification failure → abort.

Upon success:

State = ESTABLISHED(epoch = 0)

10. Application Data

Encryption:

AEAD_Encrypt(
key = traffic_key,
nonce,
plaintext,
associated_data = session_id || epoch
)

Decryption failure → immediate abort (fail-closed).

11. Rekey and Epoch Transition
11.1 Rekey Trigger

Triggered by:

Time threshold

Byte threshold

Policy update

QKD availability change

11.2 Rekey Message Authentication

RekeyRequest contains:

epoch_next

qkd_mode_next

rekey_reason

MAC is computed as:

rekey_mac_key = HKDF(epoch_secret_current, "rekey_mac")

MAC = HMAC(
rekey_mac_key,
epoch_next || qkd_mode_next || rekey_reason
)

Rules:

epoch_next > current_epoch

Replay → abort

Regression → abort

11.3 Epoch Secret Update (Chained)

epoch_secret_next = HKDF(
epoch_secret_current,
"epoch" || epoch_next
)

Traffic keys are derived from epoch_secret_next.

✔ Limits compromise window
✔ Provides forward secrecy across epochs

12. Downgrade Protection

Downgrade is defined as:

(qkd_mode_previous = enabled)
AND
(qkd_mode_next = disabled)

Requirements:

qkd_mode is transcript-bound during handshake

qkd_mode_next is authenticated in RekeyRequest

Mode transitions MUST be explicit

Unauthorized downgrade → abort.

13. State Machine

States:

INIT
→ HANDSHAKE
→ AUTHENTICATED
→ ESTABLISHED(epoch=0)
→ ESTABLISHED(epoch=n)
→ CLOSED

Transitions guarded by:

Signature verification

HMAC verification

Epoch monotonicity

AEAD success

Any violation → CLOSED.

14. Fail-Closed Definition

Immediate termination on:

Signature failure

KEM failure

HMAC failure

AEAD failure

Epoch regression

Mode mismatch

Transcript mismatch

No insecure fallback mode exists.

15. Formal Modeling Boundary

Formal model includes:

Mutual authentication

Forward secrecy (ephemeral KEM)

Key separation

Epoch monotonicity

Downgrade detection

Fail-closed termination

Formal model excludes:

Physical-layer QKD guarantees

Side-channel resistance

DoS resilience

Constant-time implementation guarantees