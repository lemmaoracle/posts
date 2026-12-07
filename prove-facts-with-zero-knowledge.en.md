---
slug: "prove-facts-with-zero-knowledge"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "Prove Facts with Zero Knowledge"
abstract: "Turn business rules like 'over 18' or 'revenue above threshold' into machine-checkable facts. Each proof is recorded with the circuit it used."
tags:
  - zk-proof
  - attribute-verification
  - provenance
  - compliance
---

> This article explains how Lemma is designed. API calls may change; for the current shape, see the [`@lemmaoracle/sdk` README](https://www.npmjs.com/package/@lemmaoracle/sdk).

## From Business Rules to Provable Facts

"Is this user over 18?" is a business rule. "The value `"adult"` is committed at path `$["data"]["age_bucket"]`, verified with circuit `data-commitment-v1.1` against `commitmentRoot` on Monad Testnet (chain ID 10143)" is a provable fact. `user-kyc-v1` in this article is an example schema name.

Lemma bridges the gap. You define business logic as ZK circuits, and every time a condition is checked, the result is a cryptographic proof that anyone can verify — without seeing the underlying data.

## How ZK Proofs Work in Lemma

The process has three steps:

1. **Normalize** the raw document into typed attributes using a schema.
2. **Commit** the normalized attributes via a Poseidon-based Merkle Tree to produce a `commitmentRoot`.
3. **Prove** a predicate against the commitments using a ZK circuit.

```typescript
import { create, normalize, commitDeep, prover } from "@lemmaoracle/sdk";

const client = create({ apiKey: "YOUR_API_KEY" });

// Load the schema with define() first
const norm = await normalize<UserKycRaw, UserKycNorm>(client, {
  schema: "user-kyc-v1",
  payload: rawDoc,
});

// The data-commitment-v1.1 tree has depth 16
const c = commitDeep({ data: norm }, { maxDepth: 16 });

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
```

What `data-commitment-v1.1` proves is that the committed tree contains the pair of path `$["data"]["age_bucket"]` and value `"adult"`. No other value in the data is revealed. The circuit does not decide "over 18" itself; the value `"adult"` is set by the schema during normalization (`normalize`). `commitDeep` returns the tree's `root` and `randomness`, plus per-leaf `leafPreimages` (path and value hashes) and `inclusionProofs` (Merkle proofs).

## Circuits are chosen, not written

A circuit is a kind of condition to check. Developers do not need to write circuits: you choose one Lemma provides and pass its `circuitId`. Registered circuits include holding a registered key (`seal-identity-v2.2`), matching a delegated spending limit (`role-spend-limit-v1`), and data unchanged since registration (`data-commitment-v1.1`).

For conditions the provided circuits do not cover, Lemma builds a dedicated circuit — start by telling us about the business condition. The current SDK can generate proofs for snarkjs Groth16 (BN254) and WHIR (KoalaBear) circuits.

The SDK's `prover.prove` resolves the artifact location from the `circuitId`, downloads the `wasm`/`zkey`, and generates the proof locally. The witness is never sent to Lemma. If a circuit has no registered artifacts, a SHA-256 fallback value is returned instead of a ZK proof.

## Permanent Proof Records

Once generated, a proof is submitted to Lemma with `proofs.submit` and verified on-chain or off-chain. The verification result is recorded with:

- Which `docHash` the proof pertains to (optional).
- Which `circuitId` was used.
- The public inputs that were verified (`inputs`).
- The verification status (`status`) and a `verificationId` to look the record up.

This means your AI can later ask "how was this fact proven?" and look up the circuit and verification status with `proofs.getById`. From the circuit metadata, the schema and verification method can be traced. Not just a boolean.

## Trust Boundary

Lemma does not trust the client's normalization code or generator scripts. It trusts the ZK proof, the commitment, and the on-chain verifier. If the circuit checks consistency with the commitment, a proof built from mismatched values will not pass verification. Correctness rests on cryptographic verification, not on trust in client code.
