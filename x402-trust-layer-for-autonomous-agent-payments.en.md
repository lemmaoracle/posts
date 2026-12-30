---
slug: "x402-trust-layer-for-autonomous-agent-payments"
date: "2026.04.28"
category: "Announcements"
audience: technical
section: "Changelog"
title: "x402 settles the payment. Here is what it leaves for you to check"
cover: "assets/cover-announcements.png"
abstract: "x402 lets an AI agent pay over HTTP with a wallet. It does not tell you whether the agent was allowed to spend that amount, or whether the data that came back is the data you meant to buy. This guide covers what to check before the payment and after it, with code from the published npm packages."
tags:
  - agent-security
  - provenance
  - zk-proof
  - payments
  - x402
relatedLinks:
  - label: "Trust402: checks before an agent pays"
    href: "https://lemma.frame00.com/trust402/"
  - label: "Trust402 Quickstart (GitHub)"
    href: "https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md"
  - label: "example-x402: seller-side reference implementation (GitHub)"
    href: "https://github.com/lemmaoracle/example-x402"
---

**TL;DR**

- x402 confirms that a payment settled. Whether the agent was allowed to make it is a separate check
- Before paying: check the role, the spending limit and the price, and only then sign
- After paying: hash the data you received and compare it with the registered hash
- A proof attached to a payment does not replace looking up the transaction on chain

_First published in April 2026 as the announcement of our x402 reference implementation. Rewritten on December 30, 2026 to match the packages as they work today._

## What x402 confirms, and what it doesn't

[x402](https://docs.x402.org/) uses the HTTP status `402 Payment Required` to let a client pay for a request. The server states a price, the client signs a payment, and a facilitator verifies and settles it. The agent needs a wallet, not an account on every service.

That answers one question: did the payment go through? Three others stay open.

| Question                                   | Does settlement answer it?                           | Where to check                          |
| ------------------------------------------ | ---------------------------------------------------- | --------------------------------------- |
| Did the payment settle?                    | Yes                                                  | The transaction on chain                |
| Was this agent allowed to pay this much?   | No. A valid signature only shows that the key signed | On the buyer's side, before signing     |
| Is the price what you expected?            | No. The server sets it                               | On the buyer's side, before signing     |
| Is the data what the publisher registered? | No                                                   | On the buyer's side, after receiving it |

The second and third have to happen before the signature. Once a payment settles, a log can only tell you what went wrong.

## Before the payment: role, limit and price

[Trust402](https://lemma.frame00.com/trust402/) wraps the `fetch` your agent already uses. It generates a zero-knowledge proof that the agent's role and spending limit fit the rules you set. If the proof cannot be generated, the request is never sent.

```bash
npm install @trust402/protocol @lemmaoracle/sdk
```

```typescript
import { create } from "@lemmaoracle/sdk";
import { nodeSigner, wrapFetchWithProof } from "@trust402/protocol";

const lemma = create({ apiKey: process.env.LEMMA_API_KEY });

// USD cents: this gate accepts a spending limit of up to $10.00
const gate = { role: "purchaser", maxSpend: 1000 };

const agentFetch = wrapFetchWithProof(fetch, artifact, gate, lemma, {
  payment: {
    apiBase: "https://api.example.com",
    getSigner: async () => nodeSigner(process.env.AGENT_PRIVATE_KEY!),
    allowedPayTo: "0xSellerAddress",
    maxAmountMicroUsdc: 1_000_000, // 1 USDC per request
  },
});
```

`artifact` holds the agent's credential: who it is, its role and its limit. The [Quickstart](https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md) shows how to create one.

The two limits do different jobs.

- **`gate.maxSpend`** is compared with the spending limit in the credential. It does not read the price in the 402 response
- **`maxAmountMicroUsdc`** is compared with the price the server asks for. If the price is higher, nothing is signed and your code gets the 402 response back

Set both. With only the first one, an agent with a valid credential can still be asked for more than you expected.

The built-in payment step handles `POST` requests under `/v1/` by default, and the x402 v1 response format. If your server uses another path, set `allowedPathPrefix`.

## After the payment: is this the data you paid for?

Receiving a `200` does not mean the content is what its publisher registered. For that, the publisher registers a hash of the content in advance, and the buyer compares.

Our reference implementation, [example-x402](https://github.com/lemmaoracle/example-x402), does it in four steps on the Base Sepolia test network.

1. **Fetch the content for free.** The response points to a verification URL in the `X-Lemma-Attestation` header
2. **Treat it as unverified.** The agent holds the content but does not act on it yet
3. **Pay $0.001 for the verification.** The response carries the registered attributes: author, date and the SHA-256 of the text
4. **Hash and compare.** Only if the hashes match does the agent mark the content as verified

A match means the text is the same as the text that was registered. It does not mean that what the text says is true.

## If you are the seller: attach a proof to each settlement

`@lemmaoracle/x402` has the same interface as the `@x402/*` packages. Swap the import, pass a Lemma API key, and a proof is generated after each settlement.

```typescript
import {
  ExactEvmScheme,
  HTTPFacilitatorClient,
  paymentMiddleware,
  x402ResourceServer,
} from "@lemmaoracle/x402";

const server = new x402ResourceServer(
  new HTTPFacilitatorClient(facilitatorConfig),
  { apiKey: process.env.LEMMA_API_KEY }, // without this, no proof is generated
).register("eip155:84532", new ExactEvmScheme());

app.use("*", paymentMiddleware(routes, server));
```

The proof is returned in the `PAYMENT-RESPONSE` header, under `extensions.lemma`. Your route handlers stay as they are.

Four things to know before you rely on it.

- **It does not look at the chain.** The proof ties together the values the server supplied: transaction hash, recipient, amount and time. The recipient is included only in part, not the full address, and the time is when the proof was generated, not when the payment settled. To confirm that the money moved, look up the transaction
- **It does not check the amount or the time for you.** The circuit does not enforce that the amount meets a minimum or that the time is within a limit. Check both against the transaction
- **It says nothing about the payer's authority.** That is the buyer-side check above
- **It can be missing.** If proof generation fails, the settlement still stands and the response arrives without a proof. Decide in advance how your client handles that

## Where to start

Look at the code that signs payments for your agent, and find the line that compares the price with a limit. If there isn't one, add that first. You don't need a proof to do it.

A proof becomes useful when someone else has to confirm the limit was respected, and you would rather not hand over the credential to show them.

[See how Trust402 works →](https://lemma.frame00.com/trust402/)

## References

- Setting up the buyer-side check: [Trust402 Quickstart](https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md)
- What Trust402 does not cover yet: [Weak points and honest lines](https://github.com/lemmaoracle/trust402/blob/main/docs/weak-points.md)
- Seller-side reference implementation: [example-x402](https://github.com/lemmaoracle/example-x402)
- Circuits and how the proofs work: [Prove Facts with Zero Knowledge (Lemma Docs)](https://lemma.frame00.com/docs/guides/prove-facts-with-zero-knowledge/)
- The protocol: [x402 documentation](https://docs.x402.org/)
