---
slug: "encrypt-everything-expose-nothing"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "Encrypt Everything, Expose Nothing"
abstract: "How @lemmaoracle/sdk keeps every document AES-256-GCM encrypted on the client so your AI never touches raw PII — only docHash and CID are exposed as stable anchors for provenance."
tags:
  - privacy
  - provenance
  - encryption
  - rag
---

> This article explains how Lemma is designed. API calls may change; for the current shape, see the [`@lemmaoracle/sdk` README](https://www.npmjs.com/package/@lemmaoracle/sdk).

## The Problem with Raw Data in AI Pipelines

Most AI systems ingest documents in plaintext. The moment a PDF, JSON record, or API response enters a RAG pipeline, every field — names, addresses, salaries, diagnoses — becomes readable by the model, the embedding store, and anyone with database access.

This is not a theoretical risk. A single misconfigured vector store can expose millions of records. Encryption at rest does not help when the application layer decrypts everything before indexing.

## How Lemma Encrypts Documents

Documents are encrypted on the client with `encrypt` from `@lemmaoracle/sdk` **before** they enter the system. `encrypt` makes no network call; it runs locally. The private key needed to decrypt stays with the Holder and is never sent to Lemma's servers.

1. The Holder's public key (compressed secp256k1) is obtained.
2. A shared key `K_doc` is derived via ECDH + HKDF as a hybrid encryption key.
3. The raw document is encrypted with AES-256-GCM to produce `encryptedDoc`.
4. A `cid` (CIDv1) is computed from the encrypted blob. Storing the blob itself (on IPFS or elsewhere) is up to your application.
5. A `docHash = SHA3-256(encryptedDoc)` is computed and used as the on-chain primary key.

From this point forward, operations revolve around two identifiers: `docHash` and `cid`. The server holds no decryption key, so it cannot recover plaintext from the ciphertext. If you pass `attributes` at registration, only those attributes reach the server. The `encrypt` function returns the `algorithm` used (default: `"aes-256-gcm"`) alongside `docHash`, `cid`, and `ciphertext`, so the Holder can record it for later decryption.

```typescript
import { create, encrypt } from "@lemmaoracle/sdk";

const client = create({ apiKey: "YOUR_API_KEY" });

const enc = await encrypt(client, {
  payload: rawDoc,
  holderKey: holderPubKey,
  algorithm: "aes-256-gcm", // optional — defaults to "aes-256-gcm"
});
// enc.docHash    → document hash (on-chain primary key)
// enc.cid        → CID of the encrypted document (computed locally)
// enc.ciphertext → Base64-encoded encrypted document
// enc.algorithm  → encryption algorithm used (e.g., "aes-256-gcm")
```

## What AI Actually Sees

An AI agent querying Lemma never receives raw fields. Instead, it receives **verified attributes** — typed, proven facts with provenance metadata. The raw document stays encrypted; the AI works with the output of ZK proofs and selective disclosure.

This means your RAG pipeline can answer "is this user over 18?" without seeing their date of birth, address, or government ID number.

## Why docHash and CID Are Enough

`docHash` is a cryptographic commitment to the encrypted content. If anyone tampers with the stored document, the hash will not match. `cid` is a content-addressed identifier that lets authorized parties locate and decrypt the original — but only if they hold the correct key.

Together, these two values give Lemma everything it needs to:

- Anchor the document's existence on-chain.
- Link ZK proofs and selective disclosure back to a specific document.
- Allow authorized holders to retrieve and decrypt when needed.

Raw content never has to leave the trust boundary in plaintext.

## When to Use This

Encrypt-first is the standard flow in Lemma. Every call to `encrypt()` produces a `docHash`/`cid` pair, and subsequent operations (registering, submitting proofs) reference these identifiers. If your application handles PII, financial records, medical data, or any document that should not be readable by intermediaries, this is the foundation everything else builds on.
