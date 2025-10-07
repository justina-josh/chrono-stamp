# 🕓 ChronoStamp: Bitcoin-Backed Document Notarization

ChronoStamp is a secure and privacy-preserving smart contract that anchors document fingerprints (SHA-256 hashes) to Bitcoin via the Stacks blockchain. It enables decentralized, immutable proof-of-existence for digital assets — without revealing the content itself.

---

## 📌 Use Cases

* Intellectual Property (patents, inventions)
* Legal Agreements (contracts, NDAs)
* Research & Academic Data (lab results, datasets)
* Regulatory Compliance (audits, policy changes)
* Digital Provenance (art, certificates, software)

---

## ⚙️ System Overview

ChronoStamp operates as a decentralized notary system where:

* Users hash their documents off-chain using SHA-256.
* The hash is submitted to the smart contract as an **attestation**.
* The attestation is permanently recorded with metadata (issuer, subject, block height).
* Anyone can later **verify** a document’s integrity by re-submitting the hash.
* The system tracks verifications and prevents tampering or spoofing.

Only the **fingerprint** (hash) of the content is stored — ensuring total confidentiality.

---

## 📐 Contract Architecture

### Key Components

| Component             | Description                                                       |
| --------------------- | ----------------------------------------------------------------- |
| `attestations`        | Core mapping that stores each attestation's details by unique ID. |
| `hash-index`          | Index for reverse lookup of attestations via content hash.        |
| `user-stats`          | Tracks total attestations created per principal.                  |
| `attestation-counter` | Auto-incrementing counter for unique attestation IDs.             |
| `protocol-version`    | Maintains current contract version for future upgrades.           |

### Access Control

* Only the **contract owner** (deployer) can update the protocol version.
* **All other functions** are open to the public, with robust validation.

### Error Handling

Meaningful error codes are defined and used across all logic branches:

* `ERR_UNAUTHORIZED` – Unauthorized access
* `ERR_INVALID_HASH` – Hash format is invalid
* `ERR_ATTESTATION_NOT_FOUND` – Attestation ID does not exist
* `ERR_SELF_REFERENCE` – Users cannot attest to themselves
* ...and more.

---

## 🔄 Data Flow

### ➕ Create Attestation

1. **Input:** `(subject principal, content-hash buff[32])`
2. **Checks:**

   * Valid SHA-256 hash (32 bytes)
   * Not self-attesting
   * Valid recipient (not burn address)
3. **Process:**

   * Increment global `attestation-counter`
   * Store record in `attestations`
   * Add to `hash-index` and `user-stats`

**Returns:** `attestation-id` (uint)

---

### ✅ Verify Attestation

1. **Input:** `(attestation-id, provided-hash)`
2. **Checks:**

   * Attestation exists
   * Hash is valid
3. **Process:**

   * Compares provided hash with stored hash
   * If matched:

     * Mark attestation as verified
     * Increment verification count in `hash-index`

**Returns:** `bool` – whether verification succeeded

---

## 📚 Read-Only Functions

| Function                 | Purpose                                       |
| ------------------------ | --------------------------------------------- |
| `get-attestation`        | Fetch full record by `attestation-id`         |
| `get-user-stats`         | Total attestations created by user            |
| `get-total-attestations` | Global attestation count                      |
| `get-protocol-version`   | Current contract version                      |
| `hash-exists`            | Checks if a hash was registered               |
| `get-verification-count` | Number of successful verifications for a hash |

---

## 🔐 Admin Function

### `update-protocol-version(new-version uint)`

* Only callable by contract deployer
* Enforces strictly increasing version numbers

---

## 🧪 Validation Helpers (Private)

* `valid-hash?` – Ensures hash length is exactly 32 bytes
* `valid-principal?` – Ensures address is not burn address
* `update-user-stats` – Increments attestation count for issuer

---

## 🪙 Blockchain Anchoring

ChronoStamp indirectly leverages **Bitcoin's security** by committing attestation hashes to the Stacks blockchain, which itself anchors to Bitcoin through proof-of-transfer (PoX). This ensures:

* **Immutable timestamps**
* **Global verification without intermediaries**
* **Censorship resistance**

---

## 📦 Deployment Considerations

* **Contract Owner:** Defined at deployment as `tx-sender`
* **Burn Address:** Used to invalidate or check against invalid principals
* **Upgradability:** Controlled via `protocol-version`, enforcing forward-only updates

---

## 🧩 Integration Guide

1. Client hashes the document using SHA-256
2. Call `create-attestation` with:

   * Subject address (recipient of notarization)
   * Hash buffer (32 bytes)
3. To verify, call `verify-attestation` with:

   * Attestation ID
   * Re-computed hash
4. (Optional) Use read-only functions to query statistics or details

---

## 📑 Example Workflow

```lisp
;; SHA-256("confidential.pdf") => 0xabc123... (32 bytes)
(create-attestation 'SPXYZ... 0xabc123...)
;; Returns: (ok u1)

(verify-attestation u1 0xabc123...)
;; Returns: (ok true)
```

---

## ✅ Audit & Security Notes

* No document content is ever stored or transmitted on-chain.
* Hashes are one-way, collision-resistant (SHA-256).
* Attestations are immutable once registered.
* Contract includes validation to prevent self-attestation or invalid principals.

---

## 🛠 Future Enhancements

* Multi-signature attestations
* Expiration and revocation support
* Hashing metadata (e.g., content type)
* NFT-based attestation proof

---

## 📄 License

ChronoStamp is open-source under the MIT License.

---

## 🤝 Contributing

Pull requests and audits are welcome. Please fork the repository and open a PR with proposed changes. For security-sensitive issues, please contact the core maintainers directly.
