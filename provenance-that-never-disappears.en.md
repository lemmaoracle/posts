---
slug: "provenance-that-never-disappears"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "Provenance That Never Disappears"
abstract: "Document commitments, schemas, issuers, and ZK verification results are anchored on-chain. Your RAG index can be rebuilt, your embeddings re-computed — the provenance survives even when you rebuild the application."
tags:
  - provenance
  - rag
  - audit-trail
  - verifiable-origin
---

> This article explains how Lemma is designed. API calls may change; for the current shape, see the [`@lemmaoracle/sdk` README](https://www.npmjs.com/package/@lemmaoracle/sdk).

## Why On-Chain Provenance

Off-chain databases can be modified, deleted, or lost. Backups drift. Logs get rotated. If provenance metadata only lives on a server, the guarantee is only as strong as the operator's integrity and uptime.

Lemma anchors provenance on-chain because blockchain state is append-only, publicly auditable, and resilient to any single point of failure. Once a document is anchored on-chain, its provenance record persists independently of the operator's servers. (You can also register without anchoring.)

## What Gets Anchored

The `LemmaRegistry` contract stores the following for each registered document:

- `docHash` — the SHA3-256 hash of the encrypted document.
- `commitmentRoot` — the Merkle root of all attribute commitments.
- `schemaIdHash` — identifies which schema was used.
- Hashes of the issuer and subject identifiers (`issuerHash`, `subjectHash`).
- The revocation root (`revocationRoot`).
- The registration time (`registeredAt`).

```solidity
struct DocumentProvenance {
  bytes32 docHash;
  bytes32 commitmentRoot;
  bytes32 schemaIdHash;
  bytes32 issuerHash;
  bytes32 subjectHash;
  bytes32 revocationRoot;
  uint256 registeredAt;
}
```

When a ZK verification result is recorded on-chain, the `LemmaProofSettlement` contract emits a `ProofSettled` event with the `verificationId`, `docHash`, `circuitIdHash`, verifier address, and the result. This event stays in the blockchain's event log.

## Rebuilding Without Losing Trust

Applications change. Vector databases get re-indexed. Embedding models get upgraded. RAG pipelines get rebuilt from scratch.

None of this affects provenance. Because the trust anchor lives on-chain, you can:

- Rebuild your RAG index and re-verify all attributes against the same on-chain records.
- Migrate to a new embedding model without re-proving — the proofs and their verification events are already recorded on-chain.
- Audit historical claims by replaying on-chain events.

The provenance layer is decoupled from the application layer. Your infrastructure can evolve freely.

## Smart-Contract Hooks

Lemma supports optional smart-contract hooks that execute at document registration time. These hooks receive the same public inputs that are registered in the registry.

This enables composability with other on-chain protocols — a registered document can automatically trigger DeFi actions, update access control lists, or notify downstream contracts, all with the same provenance data.

## The Trust Model

Lemma's trust boundary is clear: it does not trust client-side code. It trusts:

- ZK proofs and their on-chain/off-chain verification.
- Cryptographic commitments.
- Issuer BBS+ signatures.
- On-chain registry and verifier contract correctness.

If the circuit checks consistency with the commitment, a proof built from mismatched values will not pass verification. If someone tampers with a stored document, the `docHash` will not match. The reference point is the on-chain record, which remains even when you rebuild the application.
