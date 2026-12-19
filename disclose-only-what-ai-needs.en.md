---
slug: "disclose-only-what-ai-needs"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "Disclose Only What AI Needs"
abstract: "Selective disclosure lets holders reveal just the attributes your model requires, while the link to the original issuer signature stays intact."
solution: dataless
tags:
  - selective-disclosure
  - privacy
  - provenance
  - agent-security
---

> This article explains how Lemma is designed. API calls may change; for the current shape, see the [`@lemmaoracle/sdk` README](https://www.npmjs.com/package/@lemmaoracle/sdk).

## The Selective Disclosure Problem

A signed document contains many fields. A KYC record might include name, date of birth, address, nationality, ID number, and verification status. But a lending protocol only needs to know "is this person verified and not sanctioned?" — not their home address.

Without selective disclosure, you face a binary choice: share everything or share nothing. Lemma introduces a third option: share exactly the fields that matter, with cryptographic proof that they belong to the original signed document.

## How BBS+ Selective Disclosure Works

Lemma uses BBS+ signatures as the default selective disclosure mechanism. The SDK's `disclose` module provides functions to sign, disclose, and verify with BBS+:

**Key generation and message preparation:**

```typescript
import { create, disclose } from "@lemmaoracle/sdk";

const client = create({ apiKey: "YOUR_API_KEY" });

// Generate BBS+ key pair
const kp = await disclose.generateKeyPair();

// Convert payload to sorted "key:value" messages
const messages = disclose.payloadToMessages({
  age: 25,
  name: "Alice",
  country: "JP",
});
// → ["age:25", "country:JP", "name:Alice"]
```

**Issuer signs the full document:**

```typescript
const signed = await disclose.sign(client, {
  messages,
  secretKey: kp.secretKey,
  header: new TextEncoder().encode("my-app-header"),
  issuerId: "issuer-1",
});
// signed.signature → BBS+ signature
```

**Holder reveals only selected attributes:**

```typescript
const revealed = await disclose.reveal(client, {
  signature: signed.signature,
  messages,
  publicKey: signed.publicKey,
  indexes: [0], // index of "age:25" in the messages array (not the attribute name)
  header: signed.header,
});
// revealed.disclosed → { age: "25" }
// revealed.proof → BBS+ selective disclosure proof

// Wrap for spec compliance (add the public key, header, and message count needed to verify)
const sd = disclose.toSelectiveDisclosure(revealed, {
  publicKey: signed.publicKey,
  header: signed.header,
  count: messages.length,
});
// sd.format → "bbs+", sd.attributes → { age: "25" }, sd.proof → hex-encoded
```

With this proof, a verifier can check with `disclose.verifyProof` that the `age` value is part of the document the issuer signed. No other field is disclosed, and the verifier does not need to see the full document.

## Provenance Survives Partial Views

A common concern with selective disclosure is loss of context. If you only see one field, how do you know it is trustworthy?

In Lemma, disclosed attributes carry provenance:

- The issuer who signed the original document.
- The schema that defines the attribute's type and normalization.
- The proof that links the disclosed value to the original BBS+ signature.
- The document's registration record (and, if anchored on-chain, its registry entry).

Even a single disclosed field can be traced back to its origin through cryptographic evidence.

## Role-Based and Party-Specific Views

Different consumers need different views of the same document:

- A lending protocol sees `{ verified: true, not_sanctioned: true }`.
- An age-gated service sees `{ age_bucket: "adult" }`.
- An internal auditor sees `{ country: "JP", verification_date: "2026-01-15" }`.

Each view is generated from the same signed document with a different `indexes` array passed to `disclose.reveal`. No separate copies of the data are created. No additional signing steps are needed.

## Future-Proof Design

The SDK's `disclose` namespace is named for the function it performs, not the cryptographic scheme it uses. The current implementation uses BBS+. When you call `disclose.reveal`, you are expressing intent ("show only these fields") rather than choosing a specific algorithm.

### Complete BBS+ API

The `disclose` module includes the following BBS+ operations:

- `generateKeyPair()`: Create BBS+ key pair (32-byte secret, 96-byte public)
- `payloadToMessages()`: Convert attribute object to sorted "key:value" array
- `sign()`: BBS+ signing with issuer secret key and header
- `verify()`: Verify BBS+ signature against issuer public key
- `reveal()`: Generate selective disclosure proof for specific message indexes
- `verifyProof()`: Verify selective disclosure proof
- `toSelectiveDisclosure()`: Wrap `RevealOutput` and the signing context (public key, header, message count) into the spec-compliant `SelectiveDisclosure` type
- `messagesToDisclosedMap()`: Utility to rebuild the disclosed attribute map
