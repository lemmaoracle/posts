---
title: "How it works"
---

The purchasing team issues the AI a credential with a role and limit. The AI attaches a proof to its order request, and the purchasing system verifies it before confirming.

This proof covers only the role and the limit. The purchasing system compares the order amount with the limit. It also checks vendor, item, period and running totals.

We have also built a version in which the proof checks that the amount of a single transaction is within the limit, and ties the recipient and deadline to that transaction. It runs on a test network, using a token swap as the example. The same design works for purchase orders.

We presented this version at an ETHGlobal hackathon in December 2026. An AI agent handles household shopping, and a proof stops any trade beyond the set limit. [See the talk page](https://corp.frame00.com/en/talks/ethglobal-agentic-markets)
