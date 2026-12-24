---
title: "Why existing tools fall short"
---


Three things at once: pass needed facts without exposing the raw data; let a third party / AI verify independently; keep a tamper-proof record of what was passed.

| Tool | Pass without revealing | Independently verify what was passed | Tamper-proof |
| :-- | :-: | :-: | :-: |
| Access control only | △ | ✗ | ✗ |
| Masking / anonymization | △ | ✗ | ✗ |
| Encryption only | ✓ | ✗ | ✗ |
| **ZK proof (Lemma)** | **✓** | **✓** | **✓** |

Access control decides "who can enter," not "what the AI was given" provably after the fact. **Only work requiring all three at once is Lemma's territory.**
