---
title: "How it works"
---

The person in charge issues the AI a credential with a role and limit. Trust402 creates and attaches the proof before an HTTP payment.

This proof covers only the role and the limit. The payment amount is compared with the limit before payment. Allowed payees are set in Trust402, and period and monthly totals are checked by your payment system.

We have also built a version in which the proof checks that the amount of a single transaction is within the limit, and ties the recipient and deadline to that transaction. It runs on a test network, using a token swap as the example. The same design works for API payments.

We presented this version at an ETHGlobal hackathon in December 2026. An AI agent handles household shopping, and a proof stops any trade beyond the set limit. [See the talk page](https://corp.frame00.com/en/talks/ethglobal-agentic-markets)
