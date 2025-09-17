# TrustVault: Self-Sovereign Identity & Verifiable Credential Platform

**TrustVault** is a fully decentralized, self-sovereign identity and verifiable credential management platform built on the **Stacks blockchain**. It enables individuals to own, manage, and verify their digital identity and credentials using cryptographic primitives, zero-knowledge proofs, and secure identity recovery mechanisms.

---

## 🌐 System Overview

TrustVault introduces a trust-minimized identity framework by anchoring identity metadata and credentials on-chain while ensuring privacy through selective disclosure and zero-knowledge verification.

### Core Objectives

* Empower users with **full control** over their digital identities.
* Allow trusted entities to **issue verifiable credentials** with flexible expiration and revocation mechanisms.
* Provide **zero-knowledge proof infrastructure** for privacy-preserving validation.
* Maintain a **reputation system** for trust signaling across the ecosystem.
* Ensure **secure identity recovery** using designated recovery addresses.

---

## 📐 Contract Architecture

The system is implemented in Clarity and comprises the following core modules:

| Module                  | Description                                                             |
| ----------------------- | ----------------------------------------------------------------------- |
| `identities`            | Registers and maintains identity metadata with optional recovery logic. |
| `credentials`           | Handles lifecycle of verifiable credentials (issue, verify, revoke).    |
| `zero-knowledge-proofs` | Stores and verifies cryptographic proofs linked to identity assertions. |
| `reputation`            | Enables administrative updates to identity reputation scores.           |
| `admin`                 | Facilitates administrative functions such as ownership transfer.        |

---

## 🧱 Contract Components

### 🪪 Identity Management

* **Registration:** Users register a hashed representation of their identity on-chain.
* **Recovery:** Optional trusted recovery addresses allow identity recovery in case of key loss.
* **Status Tracking:** Status such as `ACTIVE` or `RECOVERED` is maintained per identity.

```lisp
(register-identity (identity-hash (buff 32)) (recovery-addr (optional principal)))
```

### 📜 Credential Lifecycle

* **Issuance:** Admin or authorized issuers can assign credentials to registered identities.
* **Verification:** Validates expiration and revocation status.
* **Revocation:** Credentials can be revoked at any time by the issuer.

```lisp
(issue-credential (subject principal) (claim-hash (buff 32)) (expiration uint) (metadata (string-utf8 256)))
```

```lisp
(verify-credential (issuer principal) (nonce uint)) ;; Returns true/false
```

### 🔐 Zero-Knowledge Proofs

* **Submission:** Registered users submit ZK proofs for assertions (e.g., KYC, credentials).
* **Verification:** Admins verify proofs, updating on-chain status.

```lisp
(submit-proof (proof-hash (buff 32)) (proof-data (buff 1024)))
```

```lisp
(verify-proof (proof-hash (buff 32)))
```

### ⭐ Reputation System

* **Dynamic Updates:** Admin can adjust identity reputation score (bounded between `0` and `1000`).
* **Validation:** Ensures non-negative scores and prevents excessive penalties.

```lisp
(update-reputation (subject principal) (score-change int))
```

### 🛡️ Identity Recovery

* **Recovery Address:** Registered identities may assign a trusted principal for recovery.
* **Recovery Execution:** The designated recovery address may reset the identity hash in case of compromise or key loss.

```lisp
(initiate-recovery (identity principal) (new-hash (buff 32)))
```

---

## 🧮 State and Storage Models

### Maps

| Name                    | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| `identities`            | Stores identity metadata including credentials and score |
| `credentials`           | Verifiable credentials keyed by issuer and nonce         |
| `zero-knowledge-proofs` | Stores submitted proof data and verification status      |

### Variables

| Variable           | Purpose                         |
| ------------------ | ------------------------------- |
| `admin`            | Tracks administrative authority |
| `credential-nonce` | Auto-increments credential IDs  |

---

## ✅ Validation & Security

TrustVault includes strong validation mechanisms:

* **Input Sanity:** Validates hashes, metadata length, expiration, and proof size.
* **Authorization Checks:** Verifies role-based access (admin, issuer, recovery address).
* **Zero-Knowledge Guardrails:** Prevents replay attacks or duplicate proof submissions.

---

## 🔎 Query Functions

| Function            | Description                                          |
| ------------------- | ---------------------------------------------------- |
| `get-identity`      | Fetch identity data for a principal                  |
| `get-credential`    | Fetch a credential issued by an issuer using nonce   |
| `verify-credential` | Check if a credential is valid (not expired/revoked) |
| `get-proof`         | Get proof data and verification status by hash       |

---

## 🔄 Example Data Flow

### Credential Issuance Flow

1. **Registration:** User registers with `register-identity`.
2. **Issuance:** Trusted issuer calls `issue-credential`.
3. **Verification:** Credential can be verified using `verify-credential`.

### Zero-Knowledge Proof Flow

1. User computes and submits a ZKP via `submit-proof`.
2. Admin verifies via `verify-proof`.
3. Verifiers may query proof status with `get-proof`.

---

## 🔐 Access Control Summary

| Function            | Access Role         |
| ------------------- | ------------------- |
| `set-admin`         | Admin only          |
| `issue-credential`  | Any registered user |
| `revoke-credential` | Issuer only         |
| `update-reputation` | Admin only          |
| `verify-proof`      | Admin only          |
| `initiate-recovery` | Recovery address    |

---

## 📄 License

This smart contract is released under the **MIT License**. Use at your own risk; ensure thorough testing in sandbox or testnet environments before deployment.

---

## 📬 Contact & Contributions

For issues, suggestions, or contributions, please open a GitHub issue or submit a pull request. We welcome ecosystem developers interested in decentralized identity on Stacks.
