---
slug: "detection-is-not-proof"
date: "2026.05.22"
category: "Industry"
audience: business
industries: [public-sector, manufacturing, ai]
coverPhoto: /assets/covers/detection-is-not-proof.jpg
section: "Essays"
title: "The last layer left in AI-era cyber defense"
cover: "assets/cover-industry.png"
abstract: "In ten days, Japan's AI cyber defense response cascaded from cabinet directive to direct implementation requests aimed at critical infrastructure operators and local governments. Every measure asked for sits squarely on the detection side. What current operating models still do not treat as a distinct layer is the provenance layer: a cryptographic record that proves, before a transaction settles, who delegated what authority, to whom, and how far."
tags:
  - provenance
  - verifiable-ai
  - audit-trail
  - agent-security
  - pre-execution-attestation
relatedLinks:
  - label: "Did they really ask for that account change? — What a mailbox takeover tells us about proving a request"
    href: "https://lemma.frame00.com/blog/account-change-from-a-real-address/"
  - label: "Who did this information come from? — J-Alert and proof of origin for AI"
    href: "https://lemma.frame00.com/blog/j-alert-spoofing-origin-verification-gap/"
  - label: "An audit trail for MCP tool calls that anyone can check afterwards"
    href: "https://lemma.frame00.com/blog/mcp-tool-call-audit-trail/"
---

Lemma builds that layer across multiple domains, starting with payments (Trust402) and authentication.

**Detection ≠ Proof**

**Log monitoring ≠ Guardrail**

---

## Domestic momentum: AI cyber defense reaching the field

In May 2026, Japan's government walked the AI cyber defense staircase down to the field in ten days. On May 12, the Prime Minister issued the directive. On May 18, a multi-ministry council released a four-pillar package: intelligence aggregation, response capacity, international cooperation, vendor patching. On May 21, the Minister for Internal Affairs and Communications convened telecom operators, NHK, the commercial broadcasters' association, Japan Post, and the National Governors' Association — and asked them directly. The backdrop is Project Glasswing — the defensive program Anthropic launched on April 7 to give a limited set of defenders access to its unreleased frontier model, Claude Mythos Preview (participants include AWS, Apple, Cisco, Google, Microsoft, and Cloudflare). A model whose automated zero-day discovery capability is now widely recognized as a dual-use risk: it can turn to the attacker's side too.

What matters is the substance of those requests. Vulnerability assessments, prompt patching, budget and headcount allocation, intelligence aggregation, personnel development, vendor-side patching — every line item resolves to either detection-layer hardening or post-detection containment. Japan's Active Cyber Defense Act, taking effect on October 1 across 15 sectors and roughly 250 designated entities, runs on the same axis.

## The shared gap: detection alone cannot close it

The bridge from detection to legal proof has not yet emerged as a distinct layer in current security operating models. This is not specific to any single response — it reflects the worldview the industry has shared so far.

Three problems stack. First, Mythos-grade AI attacks leave no attribution residue. Second, a detection tool's confidence score is not evidence admissible in regulatory filings, administrative proceedings, or court. "99.7% probability of anomaly" does not establish that an unauthorized authority was exercised. Third, in an agent-mediated world, the delegation graph itself — who authorized what, to whom, to what limit — becomes the audit target, and logs alone cannot reconstruct it.

Across domains, the structural commonality is the same. MetLife Japan disclosed on May 1, 2026, that employees stationed across 36 bank-channel agencies had exfiltrated 2,476 internal files over four and a half years, undetected. SolarWinds-class supply-chain compromises went unnoticed for years. Municipal contractor-side leaks involving resident records and medical vendor intrusions follow the same pattern. The list runs across sectors and converges on one form: incidents that stayed hidden left no usable post-hoc trail. Public alerting shows the same structure: J-Alert's satellite-delivered data carries no origin verification, and the receiving side has no way to establish whether an arriving warning is genuine Kyodo News reported it in August 2026; we took the gap apart in [J-Alert and proof of origin for AI](https://lemma.frame00.com/blog/j-alert-spoofing-origin-verification-gap/).

The same structural gap is being named on the participant side of Project Glasswing. Cloudflare CSO Grant Bourzikas — Cloudflare is a participant — writes plainly on the company's blog that "patching faster is not enough," acknowledging that the more you compress regression testing, the more new bugs you introduce. That speeding up the detection-to-repair axis alone will not narrow the structural gap is the view of a security chief at one of the industry's largest players, too.

## Why the gap widens at AI speed

So far this is the human-speed story. MetLife's four and a half years of zero detection unfolded in a world where attackers and operators were human, and API call rates were within human supervisory bandwidth.

With agents, delegation-to-execution collapses to seconds or minutes. A detection cycle that resolves "N hours after the event" cannot keep up with batch-delegated agent authority. The absence of usable audit trail — a state that took MetLife four and a half years to reach — can be reached in seconds.

The history of security operations is a history of where humans sit on the loop. Human In The Loop (HITL) places human approval after machine judgment. Human Off The Loop (HOTL) removes individual approval and asks machines to verify machine decisions, machine-to-machine. At AI-agent operating speeds, HITL is implementable but not operable; HOTL is the only option that scales. The honest question follows: why would a world without per-transaction human approval be safe? The honest answer: because the system is cryptographically attesting compliance on the human's behalf.

## Lemma's answer: guardrails inside the system

Strengthening detection further does not close the structural gap.

The same question is being posed from the Cloudflare side. On the company's blog, Bourzikas lays out three principles that change the shape of the patch pipeline itself — (1) block the path to a bug before it reaches the application, (2) design the application so a flaw in one part of the code cannot give an attacker access to other parts, (3) roll a fix out to every place the code runs at the same moment, rather than waiting on individual teams to deploy. The point is a shift away from speeding up the detection-to-repair axis and toward making an attack hard even when the bug exists.

Lemma's "move guardrails inside the system" approach sits on that axis. _Make an attack hard even when the bug exists_ — the principle Bourzikas pursues through architecture and operations, Lemma implements in cryptographic proof. Generate the record of who, to whom, what authority, to what limit, _before_ the transaction settles — not post-hoc forensic recovery, but pre-execution attestation. A provenance layer that satisfies both verifiability (any third party can re-check) and pre-emptiveness (the record exists before the trade clears) sits inside the system. It does not prevent every attack. It does let you stop an operation before it runs when its authorization cannot be verified.

Lemma builds this inside-the-system guardrail across multiple domains, rolling it out in sequence. The axes currently public are payments and authentication.

**Payments — Trust402.** [Trust402](https://lemma.frame00.com/trust402/) works on the buyer's side, before an AI agent pays over x402. It generates a zero-knowledge proof (Groth16) that the agent's role and spending limit fit the rules you set. If the proof cannot be generated, the request is not sent. You can also have it check the price and the recipient before signing. It covers payments that go through Trust402. A payment made by another route is not checked.

**Authentication.** You can sign in by proving that you hold a valid API key, without sending the key. We explain how in [Proof-as-Auth: Sign In Without Sending Your Key](https://lemma.frame00.com/blog/proof-as-auth-sign-in-without-sending-your-key/). The inside-the-system guardrail that supports HOTL does not stop at payments, nor at authentication. Lemma will continue to extend this provenance layer into additional domains.

Models change. Proofs remain.

## Where to start

| Step                     | What                                     | URL                                                                                   |
| ------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------- |
| 1. See the demo          | Provenance proofs in action              | https://demo-lemma.frame00.com/                                                       |
| 2. Try it as a developer | Trust402 Quickstart                      | https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md                  |
| 3. Talk to us            | Whitepaper / enterprise PoC consultation | [Contact us](https://clubs.place/f/oO3hRWnB-YHCztynTKmKLUFY?topic=Lemma%3A%20Contact) |

For critical infrastructure CISOs, financial regulators, cyber policy operators, AI agent platforms, and x402 / MCP builders — the entry point is here, not as a detection-layer complement, but as the guardrail that sits inside the system.

Built for decisions that matter.

## Resources

- Multi-ministry package briefing (NISC): https://www.cyber.go.jp/pdf/press/20260518_AI_CS_kankeishouchoukaigi.pdf
- Project Glasswing (Anthropic, 2026-04-07): https://www.anthropic.com/glasswing
- Cloudflare's commentary on Project Glasswing (Grant Bourzikas, 2026): https://blog.cloudflare.com/cyber-frontier-models/
- Japan's Active Cyber Defense Act (Cabinet Secretariat): https://www.cas.go.jp/jp/seisaku/cyber_anzen_hosyo_torikumi/index.html
