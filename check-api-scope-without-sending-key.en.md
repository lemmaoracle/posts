---
slug: "check-api-scope-without-sending-key"
date: "2026.12.29"
category: "Technical"
audience: technical
section: "Essays"
title: "Check what a caller may do, without receiving their API key — when a hash or signature is enough, and when you need a proof"
ogTitle: "Check what a caller may do, without receiving their API key"
abstract: "Put an API key in a header and it also reaches your load balancers, API gateway and logs. All the receiver needs to know is whether this caller may perform this operation. We show a flow that checks permission without the key being sent, using a published npm package and code we ran. We also separate the cases where a hash or a signature is enough from the ones that call for a zero-knowledge proof."
solution: agent-authority
tags:
  - authentication
  - authorization
  - api-security
  - zk-proof
  - agent-security
relatedLinks:
  - label: "Proof-as-Auth: Sign In Without Sending Your Key"
    href: "https://lemma.frame00.com/blog/proof-as-auth-sign-in-without-sending-your-key/"
  - label: "An audit trail for MCP tool calls that anyone can check afterwards"
    href: "https://lemma.frame00.com/blog/mcp-tool-call-audit-trail/"
  - label: "Prove Facts with Zero Knowledge (Lemma Docs)"
    href: "https://lemma.frame00.com/docs/guides/prove-facts-with-zero-knowledge/"
---

**TL;DR**

- You can check permissions without the API key being sent
- In most cases, a public-key or HMAC signature is enough
- You need a proof when issued keys must stay and leaked hashes must not allow impersonation
- Besides verifying the proof, the server checks the nonce, the key and the permission

## Why avoid handing over an API key?

An API key can leak from whoever you gave it to. In December 2026, a cloud service in Japan [disclosed](https://www.oro.com/ja/pressrelease/2026/2026120902.html) (Japanese) that unauthorized access had leaked credentials, including API keys, that its business customers had registered for integrations.

Even if your own key management is sound, a key that leaks where it is stored or where it passes can be used by someone else. This article is about reducing the places a key passes through on every request. It does not prevent leaks where the other party has to hold the key itself, such as a key you register with a cloud service.

## Your key reaches more than the other server

Say you let a partner company or an AI agent use an API that reads invoices. The common approach is to hand over an API key and have them put it in a request header.

The connection is protected by TLS. Once decrypted, though, the key passes through load balancers, the API gateway, error monitoring and debug logs. If just one of them records headers, a working key is now sitting there.

The standard for OAuth bearer tokens in headers ([RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)) starts from the fact that anyone holding the token can use it, and requires it to be protected in storage and in transport. As long as you send the key, every component that touches it has to be protected.

## When a hash or a signature is enough

A proof is not the only way to protect a key. Start by checking whether something else will do.

| Problem                                                      | What is enough                                                                                            | What remains                                                  |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| A database leak must not leak the keys                       | Store only a hash of each key on the server                                                               | The key still arrives with every request                      |
| You need to control where keys live internally               | Use a secrets manager                                                                                     | The key is still sent when it is used                         |
| The key must not be sent, and you can build something new    | Register a public key and sign requests ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421), for example) | A key pair to create and register for each caller             |
| The key must not be sent, and issued keys cannot be replaced | Sign with HMAC, using the hash of the key as the HMAC key                                                 | If the hash on the server leaks, a caller can be impersonated |
| The same, and a leaked hash must not allow impersonation     | Zero-knowledge proof                                                                                      | Generating a proof takes time                                 |

If one of the first four covers you, use it. They are lighter, and there is far more operational experience with them.

The last row is where a proof comes in. It shows that the caller knows the key behind a registered hash, without revealing the key. Unlike HMAC, having the hash alone is not enough to produce a proof.

This works when the server holds an unsalted SHA-256 of the key and the key is 64 characters long. The circuit used here (the program that defines what is proved) cannot be used as is with keys stored using bcrypt or similar, or with prefixed keys of a different length.

## The flow: receive a nonce, return a proof

There are two parties: the caller, and the verifier.

1. The caller says which operation it wants, such as reading invoices
2. The verifier issues a nonce and stores it with the operation it is for
3. The caller generates a proof locally from the key and the nonce
4. The verifier verifies the proof, checks it against what it stored, and executes only if the operation is allowed

What reaches the verifier is the proof, the nonce, and a value called a nullifier. The nullifier is computed from the hash of the key and the nonce, so it changes with every nonce. Neither the key nor its hash is sent.

## The caller: the key stays local

The npm package [@lemmaoracle/seal](https://www.npmjs.com/package/@lemmaoracle/seal) generates and verifies the proofs.

```bash
npm install @lemmaoracle/seal poseidon-lite
```

```ts
// client.mjs
import * as seal from "@lemmaoracle/seal";

export const proveKey = (secret, nonce) => seal.prove({ secret, nonce });
```

`secret` is an API key of 64 ASCII characters. The circuit takes an input of fixed length, so any other length raises an error. A key made of 32 random bytes written in hex works as is.

The circuit files (about 36 MB) are fetched for the first proof after the process starts, then kept in memory. The circuit's metadata is requested from Lemma's server for every proof. Neither the key nor the nonce is sent in those requests. You need no Lemma account and no API key.

## The verifier: four checks, in order

```ts
// verifier.mjs
import { createHash, randomBytes } from "node:crypto";
import * as seal from "@lemmaoracle/seal";
import { poseidon3 } from "poseidon-lite";

export const sha256 = (s) => createHash("sha256").update(s).digest("hex");

// Registry: the hash of each key, and the operations it may perform
const registry = [];
export const register = (keyHash, scopes) => registry.push({ keyHash, scopes });

// Issued nonces: which operation each is for, and when it expires
const challenges = new Map();
export const issueChallenge = (operation) => {
  const nonce = BigInt("0x" + randomBytes(31).toString("hex")).toString();
  challenges.set(nonce, { operation, expiresAt: Date.now() + 5 * 60_000 });
  return nonce;
};

const nullifierOf = (keyHash, nonce) =>
  poseidon3([
    BigInt("0x" + keyHash.slice(0, 32)),
    BigInt("0x" + keyHash.slice(32)),
    BigInt(nonce),
  ]).toString();

export const authorize = async (sealProof) => {
  // 1. Is the proof valid?
  const verified = await seal.verify(sealProof);
  if (!verified) return { ok: false, reason: "proof" };

  // 2. Did we issue this nonce? (single use, not expired)
  const challenge = challenges.get(verified.nonce);
  challenges.delete(verified.nonce);
  if (!challenge || challenge.expiresAt < Date.now())
    return { ok: false, reason: "challenge" };

  // 3. Does it match a registered key?
  const entry = registry.find(
    (e) => nullifierOf(e.keyHash, verified.nonce) === verified.nullifier,
  );
  if (!entry) return { ok: false, reason: "unknown key" };

  // 4. Is this key allowed to perform this operation?
  return entry.scopes.includes(challenge.operation)
    ? { ok: true, operation: challenge.operation }
    : { ok: false, reason: "scope" };
};
```

Only step 1 verifies the proof. Steps 2 to 4 are ordinary lookups.

If step 1 alone allowed execution, a resent proof would pass, and so would a proof made with an unregistered key. As proofs, both are valid.

The operation is read from what was stored when the nonce was issued, not accepted alongside the proof. Otherwise, a proof made for reading invoices could be reused to register a payment.

## Confirm what does not pass

With a key that is allowed only `invoices:read`, we try five cases.

```ts
// run.mjs
import { randomBytes } from "node:crypto";
import { proveKey } from "./client.mjs";
import { authorize, issueChallenge, register, sha256 } from "./verifier.mjs";

const secret = randomBytes(32).toString("hex");
const otherSecret = randomBytes(32).toString("hex");
register(sha256(secret), ["invoices:read"]);

const request = (key, operation) => proveKey(key, issueChallenge(operation));

const proof = await request(secret, "invoices:read");
console.log("allowed operation", await authorize(proof));
console.log("same proof again", await authorize(proof));
console.log(
  "operation not allowed",
  await authorize(await request(secret, "payments:write")),
);
console.log(
  "unregistered key",
  await authorize(await request(otherSecret, "invoices:read")),
);

const fresh = await request(secret, "invoices:read");
const [nullifier, nonce] = fresh.publicSignals;
const altered = [nullifier, (BigInt(nonce) + 1n).toString()];
console.log(
  "altered nonce",
  await authorize({ ...fresh, publicSignals: altered }),
);

process.exit(0);
```

Running `node run.mjs` gives:

```text
allowed operation { ok: true, operation: 'invoices:read' }
same proof again { ok: false, reason: 'challenge' }
operation not allowed { ok: false, reason: 'scope' }
unregistered key { ok: false, reason: 'unknown key' }
altered nonce { ok: false, reason: 'proof' }
```

One passed. The other four stopped, each for a different reason.

## Not for every request

On our Mac (Node.js 26, `@lemmaoracle/seal` 0.3.9), generating one proof took about 2.7 seconds. The first took about 5 to 7 seconds, including fetching the circuit files. On the verifier's side, all four checks together took 0.02 to 0.03 seconds. These come from a few runs on a single machine, so treat them as a rough guide.

That is too heavy to attach to every API call. Use it in one of two ways:

- **Once, at the start of a connection.** If it passes, issue a short-lived token and use that for the calls that follow
- **Once, before an important operation.** Limit it to actions worth a wait of a few seconds, such as registering a payment or changing permissions

## What this code does not confirm

- **Whether the right person used the key.** The proof shows that whoever made it knows the key. If the key is stolen, the thief's proof passes too. You need a separate procedure for removing keys from the registry
- **Whether the registered permission is right.** Write an overly broad permission in the registry, and it passes as written
- **Who sent it.** The proof is not bound to a destination or a connection. If a fake API relays a genuine nonce, or an intermediary such as a proxy uses the proof first, it passes. Send proofs only over TLS, and only to an endpoint you know is the real one
- **The contents of the request.** Only the name of the operation is tied to the nonce. If an amount or a payee is changed in transit, this proof will not reveal it. To bind the contents, signing a digest of the body (RFC 9421 with Content-Digest, for example) is a better fit
- **Which key it was, from the verifier.** The verifier compares against its registry, so it does learn which key was used. The parties that cannot tell are the gateways and logs that do not hold the registry
- **Whether the circuit files are genuine.** The files that take your key as input are fetched at run time. The current SDK does not check their hash, so you are trusting whoever serves them

Before using this in production, take care of four things.

- Keep issued nonces in shared storage rather than a `Map`, and read and delete them in a single operation. With several servers, the same proof could otherwise pass on two of them at once
- Rate-limit nonce issuance, and clear expired ones
- Once a caller has switched, stop accepting its key in the header. If you leave that open, a leaked key still works
- If any keys are guessable strings, replace them with random ones first

## Where to look first

Open the logs of your API gateway and error monitoring, and check whether `Authorization` headers are being kept. If they are, excluding them comes first. You can do that today, with no proofs involved.

Then list the parties you have given keys to, and split them into those who can move to signatures and those who will keep their issued keys and also need protection if the hashes leak. For proofs, one important operation from the second group is enough to start with.

The Lemma dashboard uses the same mechanism for sign-in. Once you have created an account and a key, you can sign in without sending the key and see it work on screen.

[Try it in the dashboard →](https://dashboard.lemma.workers.dev/signin)

## Resources

- Circuits available in Lemma, and how proofs work — [Prove Facts with Zero Knowledge (Lemma Docs)](https://lemma.frame00.com/docs/guides/prove-facts-with-zero-knowledge/)
- Specification of commitments and proofs — [Lemma Specs (Lemma Docs)](https://lemma.frame00.com/docs/specs/)
- The OAuth 2.0 Authorization Framework: Bearer Token Usage — [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)
- HTTP Message Signatures — [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)
