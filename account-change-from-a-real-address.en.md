---
slug: "account-change-from-a-real-address"
date: "2026.12.10"
category: "Industry"
audience: business
section: "Essays"
title: "When a bank-detail change arrives from a real address, how do you check it before paying?"
cover: "assets/cover-industry.png"
abstract: "When a supplier's mailbox is taken over, a request to change payment details arrives from the real address, over the real route. Walking through case 7 of IPA's business email compromise reports, this essay explains why login protection and mail authentication do not stop it, and what a layer that checks the request itself before execution can do. No check covers everything, and we set out those limits too."
tags:
  - business-email-compromise
  - impersonation
  - pre-execution-check
  - account-change
  - cybersecurity
relatedLinks:
  - label: "Impersonation — stop look-alike requests right before they run"
    href: "https://lemma.frame00.com/solutions/impersonation/"
  - label: "Who did this information come from? — J-Alert and proof of origin for AI"
    href: "https://lemma.frame00.com/blog/j-alert-spoofing-origin-verification-gap/"
  - label: "The last layer left in AI-era cyber defense"
    href: "https://lemma.frame00.com/blog/detection-is-not-proof/"
---

## If the address is real, is the request real?

Your usual contact at a supplier writes from their usual address: "Our bank account has changed." The name matches the address, and the message reads as the next step in an ongoing thread.

There is almost nothing to make you suspicious. And if the supplier's mailbox has been taken over, the request is fake.

Mail that claims a known name from the wrong address can be filtered out by mail settings before it reaches anyone. What gets through is a request sent from the real address. This essay follows one such case.

## The case: a bank-detail change from the supplier's own account

Case 7 of the business email compromise (BEC) reports published by IPA, Japan's Information-technology Promotion Agency, in May 2024 took place between November and December 2023, between a Japanese company (the payer) and an overseas supplier (the payee). The loss exceeded ten million yen.

It unfolded like this:

1. The attacker is believed to have broken into a supplier employee's mailbox and read the correspondence about the deal.
2. The first message was not about bank details. It asked when payment was scheduled.
3. About a week before the payment date, the attacker asked for the destination account to be changed, attaching a forged request form.
4. To delay discovery, mail was also sent under the same name from a look-alike domain, steering replies to the fake side.

IPA believes the request came from the supplier's legitimate account. It also notes that the supplier's employee may not have noticed the takeover because forwarding or deletion rules had been planted in the mailbox.

## Why neither login protection nor mail settings stop it

From the receiving side, there is almost nothing wrong with this request.

| What is checked                      | Result in this case | Why it did not stop                            |
| ------------------------------------ | ------------------- | ---------------------------------------------- |
| Sender domain (SPF, DKIM, DMARC)     | Passes              | Sent from the legitimate account               |
| Name and address mismatch            | None                | The address itself is real                     |
| Thread and timing                    | Consistent          | Written as a continuation of the stolen thread |
| Your own login protection (MFA etc.) | Not involved        | The account taken over was the supplier's      |

Login protection answers one question: may this person enter this account? No layer checks whether each request sent from that account reflects the registered person's intent, within the role they were given.

Detection and monitoring exist to find suspicious behaviour. When a plausible request arrives from a legitimate account over a legitimate route, there is nothing for detection to catch. What is missing is a layer in front of detection: a pre-execution check on the request itself.

In IPA's "10 Major Security Threats 2026", business email compromise is ranked tenth among threats to organisations.

## Checks you can put in place now

Japan's National Police Agency advises that when you receive an email asking for a transfer, you confirm with the named party by a means other than email. In light of case 7, three rules are worth agreeing in advance:

- Never confirm a bank-detail change by replying to the email. The person reading the reply may be the attacker. Use a phone number or contact you already had on file.
- Do not pay a change made just before the payment date until it has been confirmed. Urgency is the method; a rule decided in advance removes the hesitation.
- If two messages arrive under the same name, compare the addresses. Look-alike domains are used to delay discovery.

All three rest on the same idea: confirm using what you already knew, not what the message tells you.

## Confirmations can be imitated too

A gap remains.

If the payer emails the supplier to ask "Did this change really come from you?", the wording, reference number and link in that email can be imitated, as with any email. To the supplier, a real confirmation and a fake one look the same. And when the supplier's mailbox itself has been taken over, as in case 7, the attacker can write the reply.

A phone call helps, but it is still a conversation between people. It is hard to be sure the number was never swapped, or that the person who answered is the one entrusted with the change.

## Attach a proof to the request

Lemma adds something to check outside the email: the requester attaches a proof to the request, made with a key they registered.

The supplier's contact registers once, as the person in charge. The key used to create proofs is kept in that person's browser and never leaves their hands; it is never sent by email. When they request a bank-detail change, they create a proof with that key and attach it to the request.

A single proof shows three things at once (circuit account-change-v1):

- This is the registered contact (authentication).
- They hold the role allowed to change payment details (authorization).
- This is the content of the request (the proof is bound to it; altering the request in transit makes it fail).

The payer's system verifies the proof right before execution and lets only what passes go ahead. Taking over a mailbox does not give the attacker the key in the contact's browser. Even with a real address and a real-looking thread, no proof means the payment stays stopped.

The proof uses zero-knowledge proofs. What reaches Lemma is the proof and values used for matching. The verifying side can check it free of charge, with no key and no account.

## What a proof cannot confirm

This layer has limits as well:

- If the registered contact, of their own will, sends the wrong account, the proof is valid and the content is wrong. Whether the content makes business sense needs a separate check.
- If the contact's own device is compromised and the key is used, verifying the proof alone cannot tell this apart from a legitimate action. A procedure for revoking keys, and approval thresholds by amount, need to be decided alongside it.
- If the initial registration is fake, every later proof points to a fake person. Register contacts only after confirming them through contact details you already had.

A proof does not remove the need to confirm. It turns "confirm using what you already knew" into something a machine can check on every request.

## Use it from a screen, or build it into your systems

For bank-detail changes and transfer instructions, Proof Gate, an option in CLUBS, works from the screen today. When the destination differs from the last payment, or is new, the payment stops before approval and does not proceed until the supplier's proof, or confirmation through registered contact details, is in place.

To protect other actions, such as permission changes or AI agent operations, the same verification can be built into your systems through the API. The architecture is on the [impersonation](https://lemma.frame00.com/solutions/impersonation/) page.

A request from a real address is not necessarily a real request. Check the request itself before it runs. If you are deciding where in your operations that layer belongs, we start by hearing which actions you want to stop: [get in touch](https://tally.so/r/xX0VYv).

Built for decisions that matter.

## Resources

- Business Email Compromise (BEC) detailed case 7: a supplier's mail account taken over and used to send fraudulent mail (16 May 2024, Japanese) — [IPA](https://www.ipa.go.jp/security/bec/hjuojm0000003c8r-att/bec_case7.pdf)
- 10 Major Security Threats 2026 (29 January 2026, Japanese) — [IPA](https://www.ipa.go.jp/security/10threats/10threats2026.html)
- Beware of business email compromise (Japanese) — [National Police Agency](https://www.npa.go.jp/bureau/cyber/countermeasures/bec.html)
