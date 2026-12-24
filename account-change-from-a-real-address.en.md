---
slug: "account-change-from-a-real-address"
date: "2026.12.24"
draft: true
category: "Industry"
audience: business
industries: [finance, supply-chain]
section: "Essays"
title: "Did they really ask for that account change? — What a mailbox takeover tells us about proving a request"
ogTitle: "Did they really ask for that account change?"
abstract: "When a supplier's mailbox is taken over, a request to change bank details arrives from a genuine address. Starting from a business email compromise case published by Japan's IPA, we set out what mail authentication and login protection confirm, and what they leave open. We then walk through a design that uses a zero-knowledge proof to verify, before execution, that a registered contact made this request in a role entrusted to them — and where that design stops."
solution: origin-check
tags:
  - business-email-compromise
  - impersonation
  - pre-execution-check
  - zk-proof
  - cybersecurity
relatedLinks:
  - label: "Impersonation (use case)"
    href: "https://lemma.frame00.com/solutions/impersonation/"
  - label: "Who did this information come from? — J-Alert and proof of origin for AI"
    href: "https://lemma.frame00.com/blog/j-alert-spoofing-origin-verification-gap/"
  - label: "The last layer left in AI-era cyber defense"
    href: "https://lemma.frame00.com/blog/detection-is-not-proof/"
  - label: "Proof-as-Auth: Sign In Without Sending Your Key"
    href: "https://lemma.frame00.com/blog/proof-as-auth-sign-in-without-sending-your-key/"
---

**Key points**

- When a supplier's mailbox is taken over, the request to change bank details arrives from a genuine address. Email authentication and your own login protections do not stop it
- Move the check from the account and the route to the request itself: before acting, verify that a registered contact, in the role they were given, made this particular request
- A proof leaves some things unchecked. The first registration, key management and whether the request makes business sense still need people

## If the address is real, did that person make the request?

Your usual contact at a supplier writes from their usual address: "Our bank account has changed." It reads as the next message in the thread. Nothing about the name or the address looks wrong.

One thing is still unconfirmed. Did that person actually write it?

In [our piece on the J-Alert report](https://lemma.frame00.com/blog/j-alert-spoofing-origin-verification-gap/), we asked how a receiver can establish where information came from. This time we go one step further. When the account is genuine but someone else is operating it, what should the receiving side base its decision on?

## What happened in the case IPA published

In May 2024, Japan's Information-technology Promotion Agency (IPA) published [detailed case 7](https://www.ipa.go.jp/security/bec/hjuojm0000003c8r-att/bec_case7.pdf) in its series on business email compromise (Japanese). It took place between November and December 2023, between a company in Japan (the payer) and an overseas supplier (the payee). The loss exceeded ten million yen.

The account believed to have been taken over belonged to a product contact at the supplier who was copied on the thread. IPA infers that the attacker read the correspondence from there. The first message asked when payment was scheduled. About a week before the payment date came a request to change the destination account, citing an audit and attaching a document with the new details. From the first message on, the supplier's other staff on CC had been swapped for fake addresses on a domain one character off. After the transfer, the real accounting contact asked why payment had not arrived. Within half a day a message from the fake domain, under that contact's name, followed. The payer replied to the newer one, so the answer never reached the real supplier. IPA infers the aim was to delay discovery.

IPA believes the change request itself was sent from the supplier's legitimate account. The payer did question the bank's country and the signature, and accepted the answers that came back. IPA infers that neither the sender's address nor the thread made it easy to notice anything wrong.

## Mail authentication and login protection answer different questions

IPA's report does not say which defenses the two companies had in place. Here is what common measures confirm.

| Measure                              | What it confirms                                       | When the supplier's account is taken over              |
| ------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| SPF, DKIM, DMARC                     | Whether the mail was sent from that domain             | Passes, because the legitimate account sent it         |
| The payer's multi-factor login       | Whether your own people may enter your own accounts    | Not involved; it was the supplier that was entered     |
| Detection of unusual mail or actions | Whether anything differs from normal                   | Hard to spot on the usual account over the usual route |
| Calling back a number on file        | Whether the person confirms it over a separate channel | Effective, though every request takes someone's time   |

Each has its role. But the first three look at accounts and routes, not at the request itself. Japan's National Police Agency also [advises confirming by a means other than email](https://www.npa.go.jp/bureau/cyber/countermeasures/bec.html). The only way to ask the person directly lies outside email.

Calling back is still the central measure. The question is whether the same confirmation can happen on every request, without resting on one employee's memory and time.

## Four separate questions about the request itself

"Did they really ask for this?" becomes easier to handle once it is split up.

| What to confirm                        | For a bank-detail change                              | How                                          |
| -------------------------------------- | ----------------------------------------------------- | -------------------------------------------- |
| Is it the registered person?           | Did a contact registered in advance make the request? | Proof of holding the registered key          |
| Is it their role to ask?               | Has that contact been entrusted with account changes? | A match against the registered role          |
| Is the approval for this request?      | Is it reused from another request, or from last time? | Binding to a per-request number and deadline |
| Is the content right for the business? | Do the reason and the effective date make sense?      | Confirmation by a person                     |

A digital signature can also confirm that the sender holds a registered key, and that the content has not changed since signing. To check the role, or when the person was registered, the receiver needs the registration details as well. Lemma uses a zero-knowledge proof here, so that the first three questions can be verified together without receiving those details.

## Attaching a proof to the request

Lemma provides a circuit for bank-detail changes, [account-change-v1.1](https://lemma.frame00.com/solutions/impersonation/). A circuit is the definition of a computation that confirms "these conditions are met" without showing the values the conditions were checked against.

The supplier's contact registers once. The key used for proofs is created inside their browser at that point. It is sent neither to the payer nor to Lemma; what goes into the payer's registry is a value computed from the key and the role.

To request a change, the contact creates a proof on their own device. It passes only when all of the following hold.

- [x] **The contact is in the payer's registry and holds the registered key.**
- [x] **The registered role matches the role required to change bank details.**
- [x] **The time of registration is earlier than the time the request was received.**
- [x] **The holder name on the new account matches the registered name of the supplier.** Even with a leaked key, no proof can be made that names a different holder. The name on the actual account is checked against the payer's and the bank's records.
- [x] **The proof is bound to a number the payer issued for this request, and to its deadline.**

Taking over a mailbox does not yield the key. A request whose address and thread look genuine can still be told apart before execution, because it arrives with no valid proof.

Technically, the proof is Groth16 over BN254, the circuit is written in Circom, and the registry is a Merkle tree of Poseidon hashes. The contact's key, the registered name, and the old and new account details are all private inputs to the circuit. The circuit source is on [GitHub](https://github.com/lemmaoracle/lemma/tree/main/packages/account-change).

### Why even a hash of the account number stays private

The values used for verification do not include the account number. They do not include its hash either — the fixed-length value computed from it.

A hash cannot be run backwards. But an account number has a fixed number of digits. Once the bank and branch are known, an attacker can compute the hash of every possible number and compare, until the original turns up.

So a single-use random value is mixed in for each request, and only the result leaves the proof. Without the random value, a third party cannot work back to the account. The payer, who holds it together with the account details, can match it against the actual account.

## "The proof is valid" and "this payment may go ahead" are two decisions

Proofs can be verified through [the Lemma API](https://lemma.frame00.com/docs/api/). It is free, and needs no API key and no account.

What comes back, though, answers only whether the proof is valid. A proof used for an earlier change is still a valid proof when someone sends it again. When you build this in, the payer's system also confirms two things.

- That the number, deadline and registry value inside the proof are the ones you issued for this request. A number that has been used once is not accepted again.
- That the account you are about to register is the one bound to the proof. Recompute the value with the random number mixed in, and compare it with the one in the proof.

Verify the proof, then match it to your own request, and let only what passes both go ahead. If you decide in advance that anything else is held and confirmed by calling the number on file, your callbacks can concentrate on the requests that stopped.

## What a proof cannot confirm

A proof that passes does not tell you the following.

- Whether the content is right. If the contact was deceived into asking for the change, the proof still passes.
- Whether it was the contact who used the key. If their device is taken over, it cannot be told apart from their own action. The name match still applies, but you need a separate procedure for revoking keys.
- Whether the first registration was right. If a false contact was registered, later proofs pass as that contact's.
- Whether the account exists. That has to be confirmed with information from the bank.

Instead of doubting every email, you become strict about the first registration and about how keys are kept. With a proof, that is where the attention goes.

## Five things to check before the next payment date

Some of this can start before any proof is built in.

- List who may change bank details. For each supplier, decide whose requests you will accept.
- Register the contact details you will confirm with before a request arrives. Do not use a number written in the email.
- Decide how to handle changes that arrive just before a payment date. If the rule is that neither the old nor the new account is paid until it is confirmed, pressure to hurry changes nothing.
- Decide where to stop. Choose one point — when the account record is changed, or when the transfer is approved — that cannot be passed until confirmation is done.
- Keep a record. Tie the request, the person who confirmed it and the result to one number, in [a form that can be verified later](https://lemma.frame00.com/blog/mcp-tool-call-audit-trail/).

For heads of accounting and finance, teams that manage supplier records, and developers preparing to hand payments to AI agents: which confirmation belongs in front of which action? We can work through it from your actual operations. To build it into your own systems, see [Lemma Cyber](https://lemma.frame00.com/cyber/). For a version you use from a screen, see [Proof Gate](https://clubs.place/proof-gate), an option on the CLUBS company plan (Japanese).

[Talk to us about checking a request before acting on it →](https://clubs.place/f/oO3hRWnB-YHCztynTKmKLUFY?topic=Lemma%3A%20Contact)

## Resources

- Business Email Compromise (BEC), detailed case 7 (16 May 2024, Japanese) — [IPA](https://www.ipa.go.jp/security/bec/hjuojm0000003c8r-att/bec_case7.pdf)
- Beware of business email compromise (Japanese) — [National Police Agency](https://www.npa.go.jp/bureau/cyber/countermeasures/bec.html)
