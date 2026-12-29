---
slug: "lemma-oracle-specs"
date: "2026.02.24"
category: "Foundations"
title: "Lemma Specs"
abstract: "A cryptographically verified truth layer enabling AI to reason over confidential data via zero‑knowledge proofs, selective disclosure, and on‑chain provenance — all while keeping raw content encrypted."
solution: none
tags:
  - verifiable-origin
  - provenance
  - zk-proof
  - selective-disclosure
---

> This article explains how Lemma is designed. API calls may change; for the current shape, see the [`@lemmaoracle/sdk` README](https://www.npmjs.com/package/@lemmaoracle/sdk).

## Lemma Overview

Lemma is a mathematically guaranteed truth layer that lets AI reason over verified data without exposing the underlying sensitive content. It acts as a high‑trust record and reference layer for mission‑critical data rather than a universal wrapper for all AI interactions.

AI agents access Lemma via MCP as a reliable data source for use cases like safety‑critical workflows, fair rights management, and accurate responses based on cryptographically verified facts.

### Key Features and Benefits

- Full transparency across the entire data lifecycle, ensuring auditability and trust.
- Tamper resistance so AI systems always read from integrity‑protected data.
- Strong privacy guarantees that keep confidential information encrypted while preserving security and correctness.

### Technical Foundations

- **Zero‑knowledge proofs**: Arbitrary JSON documents (e.g., contracts, logs, applications) remain encrypted while Lemma only proves whether they satisfy specific conditions. Combined with blockchains, this provides confidentiality, condition satisfaction claims, and public, tamper‑evident provenance.
- **Selective disclosure (BBS+)**: Documents are signed so that holders can reveal only selected fields while proving the entire document is authentic. This enables role‑based and party‑specific partial disclosure without leaking unrelated data.
- **Commitments**: Each attribute is stored as a cryptographic commitment, enabling zero‑knowledge queries such as membership in a category or range without decryption. Combined with selective disclosure, content can be revealed and used for training or inference only when appropriate agreements are in place.

## Spec summary

- **Document model**
  - Handles arbitrary JSON documents, including but not limited to W3C VCs (e.g. weather data, KYC results, medical metrics).
  - Documents are encrypted client-side to the holder's public key (ECIES: secp256k1 ECDH + HKDF-SHA256 + AES-256-GCM). `docHash` is the SHA3-256 of the ciphertext, and `cid` is a CIDv1 computed locally from the ciphertext. Storing the ciphertext itself (on IPFS or elsewhere) is the application's job. What you hand to Lemma is `docHash` and `cid` (plus `attributes`, if you pass them at registration).
- **Schemas and normalization**
  - Per `schemaId`, you define `Raw`, `Norm`, and `normalize: Raw -> Norm` so that comparisons and proofs operate on a normalized attribute space (e.g. bucketing age, temperature).
  - Normalization runs client-side; Lemma only trusts commitments, ZK proofs, and registry metadata, not your normalize code itself.
- **Commitments and ZK**
  - Normalized attributes are committed via a **Poseidon-based Merkle Tree** to produce `commitmentRoot` and per-attribute commitments used as ZK witnesses/public inputs.
  - The `commitments` object includes a `scheme` field (default: `"poseidon"`) that specifies the hash algorithm used for commitments, allowing future migration to other ZK-friendly hashes like Poseidon2.
  - Circuits are chosen from those registered with Lemma and referenced by `circuitId`. Circuit metadata links a `circuitId` to schema, public inputs, verifier (on/off-chain), and artifacts (`wasm`, `zkey`, etc. on IPFS/HTTPS). For conditions the provided circuits do not cover, Lemma builds a dedicated circuit. The current SDK can generate proofs for snarkjs Groth16 (BN254) and WHIR (KoalaBear) circuits.
- **Selective disclosure (BBS+)**
  - Issuer BBS+ (BLS12-381) signs the raw document; Holder creates proofs that reveal only selected attributes.
  - A verifier checks that disclosed attributes are part of the signed document with `disclose.verifyProof`, using the disclosed attributes, the proof, and the issuer's public key. Lemma records the `disclosure` received with a proof submission and returns it in query results.
- **On-chain provenance and hooks**
  - `LemmaRegistry` contracts store `docHash`, `commitmentRoot`, the schema ID hash, issuer/subject ID hashes, the revocation root, and the registration time.
  - Optional smart-contract hooks can be executed at document registration, receiving the same provenance (public inputs) as the registry call.
- **Architecture and trust**
  - **5-layer model**:
    1. **On-Chain Provenance**: `LemmaRegistry` stores `docHash`, `commitmentRoot`, schema, issuer/subject IDs (hashed), and the revocation root. When a ZK verification result is recorded on-chain, the `LemmaProofSettlement` contract emits a `ProofSettled` event.
    2. **Off-Chain Storage**: Storing encrypted documents (on IPFS or elsewhere) is the application's job. The `cid`/`docHash` pair is recorded in Lemma at registration.
    3. **Commitments / ZK**: Poseidon commitments, plus ZK proof generation (locally, in the SDK) and verification (by the Lemma API or on-chain verifiers) components (snarkjs Groth16, WHIR).
    4. **Oracle Core / Registries / Query Gateway**: API endpoints for document registration, proof submission, verified attributes query, and schema/circuit/generator registries.
    5. **Client / AI / RAG / dApps**: Consumes Lemma API via the TypeScript SDK (`@lemmaoracle/sdk`) or MCP.
  - Lemma’s trust boundary excludes client code; it relies on ZK proofs, commitments, issuer signatures, and on-chain registry/verifier correctness.

---

## Use-Cases

### DeFi Private Lending & Under-Collateralized Loans

- **Problem:** DeFi is trapped in over-collateralization — no way to assess off-chain credit on-chain.
- **Solution:** Borrowers register encrypted income/credit data with Lemma; protocols verify "score ≥ 700" via ZK — zero raw financials exposed.
- **Impact:** Under-collateralized DeFi loans become real, bridging TradFi credit into on-chain markets.

### DeFi Compliance — Privacy-Preserving KYC/AML

- **Problem:** Regulators demand KYC/AML; storing user PII on-chain destroys privacy.
- **Solution:** One-time off-chain KYC → the result is registered with Lemma, and protocols check "verified, not sanctioned" via ZK — no name or passport revealed.
- **Impact:** AML/CFT + GDPR satisfied simultaneously; permissionless DeFi access preserved.

### RWA — Tokenization of Real-World Assets

- **Problem:** On-chaining real estate, securities, or commodities demands strict KYC and ownership proof — but full disclosure on a public ledger is a non-starter.
- **Solution:** Issuers and custodians register encrypted ownership/compliance data with Lemma; RWA protocols verify "wallet is KYC'd and owns asset X" via ZK — no identity or balance sheet exposed.
- **Impact:** Compliant, privacy-preserving RWA issuance, transfer, and collateralized lending — institutional-grade without the data risk.

### Autonomous AI Agent Settlement & Personal Data

- **Problem:** AI agents trading on users' behalf must settle payments and respect personal constraints (risk limits, budgets, KYC) — without leaking private data to counterparties.
- **Solution:** User constraints and KYC credentials are registered with Lemma; agents attach ZK proofs ("within risk limits," "counterparty is compliant") to every trade or settlement instruction.
- **Impact:** Fully autonomous, policy-compliant agent-to-agent commerce — every decision verifiable, every identity shielded.

### KYC, Identity & Credential Attestation

- **Problem:** Users re-submit the same PII to every service, multiplying breach risk.
- **Solution:** Register once with Lemma; prove "age ≥ 20" or "holds license X" via ZK — no raw data shared.
- **Impact:** One registration, unlimited privacy-preserving verifications across all services.

### Sensitive Data Screening — Payroll, Health & Loans

- **Problem:** Loan and insurance reviews force disclosure of exact salaries and diagnoses.
- **Solution:** Signed records registered with Lemma; reviewers check only "income ≥ ¥5M" or "no re-exam" via ZK.
- **Impact:** Eligibility proven; actual figures never leave the vault.

### Protecting Originality & Compensating Data Creators

- **Problem:** AI training lacks verifiable provenance and fair creator compensation.
- **Solution:** Creators register signed metadata with Lemma; AI operators verify rights via ZK before access.
- **Impact:** Originality proof + usage audit trail + payment distribution — one platform, clean-data marketplace ready.

### Verified Information for AI / RAG

- **Problem:** AI chatbots cite outdated, unreviewed, or restricted documents.
- **Solution:** Per-document metadata (version, review status, classification) served as ZK-proven attributes.
- **Impact:** RAG uses only verified sources; restricted content invisible to unauthorized queries.

### Attribute-Based Access Control

- **Problem:** Every app gets a copy of HR/org data just to authorize users.
- **Solution:** Attributes (role, department, clearance) are registered with Lemma; access rights verified via ZK — no PII hits the app.
- **Impact:** True zero-trust: "Service A sees department only; Service B sees role only".

---

## Minimal developer workflow (simplified)

### 1. Install and initialize

```shellscript
npm install @lemmaoracle/sdk
```

```typescript
import { create } from "@lemmaoracle/sdk";

const client = create({
  apiKey: process.env.LEMMA_API_KEY!, // the SDK sends it in the x-api-key header
});
```

If you omit `apiBase`, the default API URL is used.

### 2. Define schema and normalization

```typescript
import { define, schemas } from "@lemmaoracle/sdk";

type UserKycRaw = { age: number; country: string };
type UserKycNorm = { age_bucket: "adult" | "minor"; country: string };

// 1. Fetch schema metadata (id + NormalizeArtifact)
const schemaMeta = await schemas.getById(client, "user-kyc-v1");

// 2. Download the WASM, verify its SHA-256, instantiate, and register
const userKycSchema = await define<UserKycRaw, UserKycNorm>(schemaMeta);
```

`user-kyc-v1` is an example name. In practice, pass the ID of a registered schema.

### 3. Encrypt, normalize, and commit

```typescript
import { encrypt, normalize, commitDeep } from "@lemmaoracle/sdk";

const rawDoc: UserKycRaw = { age: 25, country: "JP" };
const holderPubKey = "..."; // holder's public key (compressed secp256k1)

const enc = await encrypt(client, {
  payload: rawDoc,
  holderKey: holderPubKey,
});
// enc.docHash     → SHA3-256 of the ciphertext (on-chain primary key)
// enc.cid         → CID of the encrypted document (computed locally)
// enc.ciphertext  → Base64-encoded encrypted document
// enc.algorithm   → encryption algorithm used (e.g. "aes-256-gcm")

const norm = await normalize<UserKycRaw, UserKycNorm>(client, {
  schema: userKycSchema.id,
  payload: rawDoc,
});
// norm → normalized attributes (e.g. { age_bucket: "adult", country: "JP" })

// The data-commitment-v1.1 tree has depth 16
const c = commitDeep({ data: norm }, { maxDepth: 16 });
// c.root, c.leaves, c.randomness, c.leafPreimages, c.inclusionProofs
```

One line explanation: `encrypt` returns `docHash`/`cid`/`ciphertext`/`algorithm` without any network call; `normalize` returns normalized attributes, and `commitDeep` returns a Poseidon Merkle-tree commitment. Storing the ciphertext (on IPFS or elsewhere) is the application's job.

### 4. Sign and create selective disclosure

```typescript
import { disclose } from "@lemmaoracle/sdk";

// Generate a BBS+ key pair
const kp = await disclose.generateKeyPair();

// Turn the payload into sorted "key:value" messages
const messages = disclose.payloadToMessages({ age: 25, country: "JP" });
// → ["age:25", "country:JP"]  (sorted by key)

// Issuer signs
const signed = await disclose.sign(client, {
  messages,
  secretKey: kp.secretKey, // issuer's BBS+ secret key
  header: new TextEncoder().encode("my-app-header"),
  issuerId: "issuer-1",
});
// signed.signature → BBS+ signature

// Holder reveals selected fields
const revealed = await disclose.reveal(client, {
  signature: signed.signature,
  messages,
  publicKey: signed.publicKey, // issuer's public key
  indexes: [0], // indexes to reveal (not attribute names)
  header: signed.header,
});
// revealed.disclosed → { age: "25" }
// revealed.proof     → BBS+ derived proof

// Wrap in the spec shape (with the public key, header, and message count needed to verify)
const sd = disclose.toSelectiveDisclosure(revealed, {
  publicKey: signed.publicKey,
  header: signed.header,
  count: messages.length,
});
// sd.format → "bbs+", sd.attributes → { age: "25" }, sd.proof → hex string
```

### 5. Register document (options trimmed)

```typescript
import { documents } from "@lemmaoracle/sdk";

await documents.register(client, {
  schema: userKycSchema.id,
  docHash: enc.docHash,
  cid: enc.cid,
  issuerId: "issuer-1",
  subjectId: "holder-1",
  commitments: {
    scheme: "poseidon",
    root: c.root,
    leaves: c.leaves,
    randomness: c.randomness,
  },
  revocation: { scheme: "none", root: "0x" + "0".repeat(64) },
  signature: {
    format: "bbs+",
    payload: "...", // hex-encoded BBS+ signature
    issuerId: "issuer-1",
  },
});
// → { status: "registered", docHash: "0x…" }
```

`revocation` is a required field; if you have no revocation process, pass a zero value as above. Non-essential options such as detailed revocation settings and `hooks` are omitted here.

### 6. Generate and submit proof (options trimmed)

```typescript
import { prover, proofs } from "@lemmaoracle/sdk";

// Pick the (path, value) leaf to prove
const i = c.leafPreimages.findIndex((p) => p.name === '$["data"]["age_bucket"]');
const leaf = c.leafPreimages[i];
const inclusion = c.inclusionProofs[i];

const zkResult = await prover.prove(client, {
  circuitId: "data-commitment-v1.1",
  witness: {
    // public inputs
    root: BigInt(c.root),
    randomness: BigInt(c.randomness),
    pathHash: BigInt(leaf.nameHash),
    valueHash: BigInt(leaf.valueHash),
    // private inputs (Merkle proof)
    siblings: inclusion.siblings.map((s) => BigInt(s)),
    indices: inclusion.indices,
  },
});
// zkResult.proof   → ZK proof (base64 string)
// zkResult.inputs  → public inputs
```

```typescript
const submitted = await proofs.submit(client, {
  docHash: enc.docHash,
  circuitId: "data-commitment-v1.1",
  proof: zkResult.proof,
  inputs: zkResult.inputs,
  disclosure: sd,
});
// submitted.status, submitted.verificationId
```

What `data-commitment-v1.1` proves is that the committed tree contains the pair of path `$["data"]["age_bucket"]` and value `"adult"`. The circuit does not decide "over 18" itself; the value `"adult"` is set by the schema during normalization. The witness is never sent to Lemma; the proof is generated locally. Here we keep only the core fields needed to attach the proof and link it to the document.

### 7. Query verified attributes

```typescript
import { attributes } from "@lemmaoracle/sdk";

const { results, hasMore } = await attributes.query(client, {
  attributes: [
    { name: "age_bucket", operator: "eq", value: "adult" },
    { name: "country", operator: "eq", value: "JP" },
  ],
  proof: { required: true, type: "zk-snark" },
  targets: {
    schemas: ["user-kyc-v1"],
    chainIds: [8453], // optional: filter by chain ID (8453 is Base, the production chain; the Sandbox uses 10143, Monad Testnet)
  },
});
```

This returns verified attributes plus proof status (`proof.status`) and on-chain anchor status (`anchor.status`) that your app or AI agent can consume. Natural-language questions such as "users over 18 in Japan" are converted into a structured query with the separate `@lemmaoracle/parser` package before being passed in.
