---
slug: "proof-as-auth-sign-in-without-sending-your-key"
title: "Proof-as-Auth: Sign In Without Sending Your Key"
date: "2026.05.25"
category: "Technical"
audience: technical
secondary_categories:
  - "Announcements"
section: "Changelog"
abstract: "Every conventional auth flow has one inescapable step: at some point, the secret crosses the wire. Bearer tokens, refresh tokens, hashed passwords — the server receives something it must store and protect. Seal proof authentication breaks that assumption. The key never leaves the browser. What the server receives is a zero-knowledge proof of key possession — bound to a nonce, so it cannot be used for a different sign-in challenge. The key's hash never appears on the wire either."
tags:
  - zk-proof
  - authentication
  - seal
  - verifiable-ai
  - provenance
cover: "assets/cover-technical.png"
relatedLinks:
  - label: "Check what a caller may do, without receiving their API key — when a hash or signature is enough, and when you need a proof"
    href: "https://lemma.frame00.com/blog/check-api-scope-without-sending-key/"
---
## Authentication without ever receiving the key

We've all been taught that authentication works by sending something the server recognizes: a password, a token, a cookie. The server checks what it received against what it stored — that instinct is reasonable.

Seal proof authentication works differently. The browser runs a Groth16 zero-knowledge circuit on your key, producing a *proof* and a short *nullifier* — a value unique to this key and this session, but revealing nothing about the key itself or even its hash. The server verifies the proof and confirms identity through the nullifier. If it matches, you're in.

The proof and nullifier arrive at the server. The key does not. The key's hash does not either.

---

## What actually happens in the browser

When you click "Sign in with a Seal proof" on the Lemma Dashboard, three things happen in sequence:

**1. Challenge fetch.** The server issues a random nonce and wraps it in a short-lived signed token (5-minute TTL). This nonce is what binds the proof to this specific sign-in attempt — and what makes the nullifier unique to this session.

**2. Proof generation.** Your API key is expanded into 512 bits (64 ASCII bytes). The `seal-identity-v2.2` Groth16 circuit running in your browser via WebAssembly takes those bits as a *private* input alongside the nonce as a *public* input. Internally, the circuit:

- Computes `keyHash = SHA-256(keyBits)` — but keeps it as an internal signal, not a public output
- Splits the 256-bit hash into two 128-bit field elements: `keyHash_hi` and `keyHash_lo`
- Computes `nullifier = Poseidon(keyHash_hi, keyHash_lo, nonce)`

The public signals the proof produces are exactly two values: `nullifier` and `nonce`. The key bits and the SHA-256 hash never appear in any output.

The core of the code that runs in the browser:

```ts
import { secretToBits } from "@lemmaoracle/seal";
import { create, prover } from "@lemmaoracle/sdk";

const witness = {
  keyBits: secretToBits(key).map(Number),
  nonce: challenge.nonce,
};

const client = create({});
const { proof, inputs } = await prover.prove(client, {
  circuitId: "seal-identity-v2.2",
  witness,
});
```

**What the proof actually convinces the server of.** The resulting proof simultaneously establishes three claims:

1. **Proof of knowledge.** "I know the 512-bit `keyBits` behind this `nullifier`." The secret input exists and is known to the prover; its value is hidden. Whether that key is registered is checked by the server afterwards.

2. **Proof of computation.** "I correctly computed `nullifier = Poseidon(SHA-256(keyBits)_hi, SHA-256(keyBits)_lo, nonce)`." The intermediate chain — SHA-256, 128-bit split, Poseidon — was executed correctly, attested only through the public outputs. The server trusts the computation without seeing any intermediate value.

3. **Proof of freshness.** "This proof was generated for *this* nonce and cannot be reused for another." The `nonce * nonce` constraint binds the nonce into the circuit. A proof captured from a previous sign-in cannot be submitted against a different challenge.

Taken together, the proof says: *"I hold this key, and I produced a nullifier for this challenge."* The server repeats the calculation from its registered hashes to find which account matches. A third party without the registered hashes cannot tell which key was used.

**3. Proof submission.** The proof and two public signals (`nullifier`, `nonce`) are sent to the server. The server verifies the proof's mathematical validity, matches the nullifier against values computed from its registered hashes to identify the account, and issues a session cookie.

The network log shows: one POST to `/api/auth/seal` carrying `proof`, `publicSignals` (two values), and a `token`. No API key. No key hash.

---

## How this compares to access tokens, refresh tokens, and Passkeys

**What the server stores.** An access token (also called a Bearer token) system stores (or can reconstruct) the secret itself. A refresh-token system keeps a long-lived token server-side. Passkeys (WebAuthn) keep the key on the client device, and the server registers only the public key. Seal proof auth also keeps the key on the client, like a Passkey, but the server registers only the key's hash — not a public key. All of these carry some risk from database breaches or key theft. With Seal, however, what is sent during authentication is the proof, the nullifier, the nonce and the challenge token — not the key, not even its hash.

**Replay resistance.** A leaked access token works until it expires. A Seal proof is bound to the nonce of its challenge, so a leaked proof cannot be used for a different one. Even for the same challenge, it stops working once the 5-minute limit has passed. Within that window, though, a proof that leaks together with its challenge token could be resent, so submissions are protected with TLS. The same key yields a different nullifier in every session, so a third party without the registered hashes cannot link sign-ins from the nullifiers. (Passkeys also prevent replay by signing a challenge.)

**Where the secret lives.** With access tokens, the secret (the token) is sent to the server. With both Passkeys and Seal proofs, the secret never leaves the device or browser. The distinction is that Passkeys rely on hardware (security keys, biometrics) while Seal relies on a software key (an API key). That makes Seal applicable to agent auth and M2M (system-to-system) auth as well.

**The more fundamental difference.** In an access token flow, trust is established by *possession of the secret*. With a Passkey, it is *possession of the private key*. In a Seal proof flow, trust is established by *proof of knowledge of the pre-image of a hash* — where the hash itself is also hidden behind a Poseidon commitment. The secret participates in the proof circuit but never appears in the output. The hash participates in the nullifier derivation but also never appears in the output. Neither the key nor its hash can leak from the traffic or logs of a Seal proof sign-in. The server still holds the registered hash, but a hash alone is not enough to produce a proof.

---

## What the nullifier guarantees

The nullifier is unique to this key and this session's nonce. The same key used in two different sessions produces two different nullifiers. The server repeats the calculation from its registered hashes and the nonce to find the matching account. It never needs the key itself.

The server does a little more work per sign-in; in exchange, the key hash does not have to be sent.

---

## A simple use case

You are building a developer tool where users authenticate with Lemma API keys. You want to support sign-in without your backend receiving the raw key, and without the key or its hash showing up in traffic or logs at every sign-in.

With Seal proof auth, the sign-in flow is fully client-side up to the proof submission. Users enter their key locally, the circuit generates a nullifier bound to the current session nonce, and your backend verifies the proof and resolves the account by scanning hashes. Each session produces a different nullifier, so the nullifiers in traffic or logs do not by themselves show that two sign-ins used the same key. Only the backend that holds the registered hashes can identify the account.

The same principle applies to AI agents signing themselves into sessions. The agent holds the raw key; it generates the proof; the orchestrator layer stores only hashes, and receives proofs and nullifiers, never the key.

---

## A note on the Dashboard

Lemma Dashboard at [dashboard.lemma.workers.dev](https://dashboard.lemma.workers.dev/signin) is available as a preview release. The first time only, you confirm who you are with another option shown on the screen, such as GitHub, which creates the account and an API key for signing in. The key is sent from the server to the browser when it is issued. After that, you can sign in with a Seal proof alone. The snippet above shows the essential part of the code the Dashboard runs in your browser.

---

## What is never sent to the server

The server receives `proof` and public signals (`nullifier`, `nonce`). It verifies the proof's validity, matches the nullifier against values computed from its registered hashes to identify the account, and issues a session.

Neither your API key nor its SHA-256 hash is sent to the server when you sign in. The key is processed in the browser, and the hash is handled as an intermediate value in the circuit. What the server holds is the hash registered when the key was issued, which it uses for matching.

To use the same mechanism for checking API permissions rather than signing in, see [Check what a caller may do, without receiving their API key](https://lemma.frame00.com/blog/check-api-scope-without-sending-key/), which includes code you can run.

---

## Where to start

Proof-as-Auth is one expression of a broader Seal pattern: prove possession of a secret without ever exposing it. Keyless dashboard sign-in, agent and M2M authentication, and per-session identifiers that third parties without the hashes cannot link all build on the same foundation.

For **platform engineers**, **security and identity teams**, and **builders of agentic systems**, three concrete starting points:

- **Try it in the Dashboard.** Seal proof sign-in is live in preview at [dashboard.lemma.workers.dev](https://dashboard.lemma.workers.dev/signin).
- **Join the developer waitlist.** [tally.so/r/kd0bZR](https://tally.so/r/kd0bZR) — early access to the SDK and circuits.
- **Talk to us.** Book a [Discovery Call](https://clubs.place/f/oO3hRWnB-YHCztynTKmKLUFY?topic=Lemma%3A%20Contact) about keyless auth for your product or agents. We respond within one business day.

*Built for decisions that matter.*
