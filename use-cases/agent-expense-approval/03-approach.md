---
title: "How it works"
---

The team in charge issues the AI a credential with a role and limit. The AI attaches a proof to its request, and the expense system verifies it before acting.

This proof covers only the role and the limit. The expense system compares the requested amount with the limit. It also checks expense category, department, period and monthly totals.

We have also built a version in which the proof checks that the amount of a single transaction is within the limit, and ties the recipient and deadline to that transaction. It runs on a test network, using a token swap as the example. The same design works for expense requests.

We presented this version at an ETHGlobal hackathon in December 2026. An AI agent handles household shopping, and a proof stops any trade beyond the set limit. [See the talk page](https://corp.frame00.com/en/talks/ethglobal-agentic-markets)
