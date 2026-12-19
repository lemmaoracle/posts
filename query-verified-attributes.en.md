---
slug: "query-verified-attributes"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "Query Verified Attributes"
abstract: "Query by condition and get back attributes with provenance — proof status, schema, and issuer — ready for your RAG policy layer."
solution: attribute-check
tags:
  - attribute-verification
  - rag
  - provenance
  - verifiable-origin
---

> This article explains how Lemma is designed. API calls may change; for the current shape, see the [`@lemmaoracle/sdk` README](https://www.npmjs.com/package/@lemmaoracle/sdk).

## The Last Mile: From Proofs to Answers

Encryption, commitments, ZK proofs, and selective disclosure are all infrastructure. What a developer or AI agent actually needs is an answer: "Give me verified attributes matching this condition."

Lemma's `attributes.query` API is that last mile. It accepts structured queries and returns verified attributes with provenance metadata.

## Structured Queries

```typescript
import { create, attributes } from "@lemmaoracle/sdk";

const client = create({ apiKey: "YOUR_API_KEY" });

const { results, hasMore } = await attributes.query(client, {
  attributes: [
    { name: "age_bucket", operator: "eq", value: "adult" },
    { name: "country", operator: "eq", value: "JP" },
  ],
  proof: { required: true, type: "zk-snark" }, // type: "zk-snark" | "opaque"
  targets: {
    schemas: ["user-kyc-v1"],
    chainIds: [10143], // ← optional: filter by chain ID (10143 is the Sandbox's Monad Testnet)
  },
});
```

`user-kyc-v1` is an example name. To ask in natural language — "users over 18 in Japan" — convert it to a structured query first with the separate `@lemmaoracle/parser` package.

The response's `results` include, for each matching document:

- The verified attributes (e.g., `{ age_bucket: "adult", country: "JP" }`).
- Proof status (`proof.status`): verified on-chain, verified off-chain, and so on.
- The circuit that produced the proof (`proof.circuitId`).
- The schema that defines the attribute space (`schema`).
- The `issuerId` that signed the original document.
- The on-chain anchor status (`anchor.status`).

This is not a key-value lookup. It is a provenance-rich response that lets your application or AI agent make trust decisions.

## RAG Policy Integration

The provenance metadata returned by `attributes.query` is designed to feed directly into RAG policy layers. Common patterns:

- **Proof-required policy**: Only use attributes where `proof.status === "onchain-verified"`.
- **Schema whitelist**: Accept only attributes from known, audited schemas.
- **Issuer trust list**: Filter by trusted issuers to exclude unverified sources.
- **Anchor check**: Limit to documents where `anchor.status === "anchored"`.
- **Circuit pinning**: Require a specific `proof.circuitId` so only attributes proven by a known circuit are used.

These policies are implemented in your application layer, not in Lemma itself. Lemma provides the facts and their provenance; your application decides which facts to trust.

## What Sets This Apart

Traditional oracles return values. Lemma returns values with proof. When your AI says "this user qualifies," it can point to the circuit, schema, issuer, and on-chain anchor record that support the claim. This is the difference between an assertion and evidence.
