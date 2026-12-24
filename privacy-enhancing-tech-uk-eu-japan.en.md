---
slug: "privacy-enhancing-tech-uk-eu-japan"
date: "2026.12.23"
draft: true
category: "Industry"
audience: business
section: "Essays"
title: "How public bodies are starting to treat “verify without showing” technology — the UK, the EU and Japan"
ogTitle: "How public bodies are starting to treat “verify without showing” technology"
abstract: "Show a driving licence to prove your age and the shop also sees your address. At work, too, we often hand over a whole data set when the other side needs to check one thing. Public bodies have started to name the technologies that remove this over-sharing. In 2023 the UK regulator recommended that organisations start considering them over the next five years. In 2024 an EU regulation said digital identity wallets should integrate them. In 2026 a resolution attached to Japan's amended privacy law asked the government to promote their use. This article sets the three side by side from primary sources, notes that none of them is a mandate, and lists what you can prepare now."
solution: dataless
tags:
  - privacy
  - zk-proof
  - compliance
  - selective-disclosure
relatedLinks:
  - label: "Prove Facts with Zero Knowledge"
    href: "https://lemma.frame00.com/blog/prove-facts-with-zero-knowledge/"
  - label: "From Data Sharing to Verification Sharing: The Evolution of Supply Chain Trust Infrastructure"
    href: "https://lemma.frame00.com/blog/from-data-sharing-to-verification-sharing/"
  - label: "Disclose Only What AI Needs"
    href: "https://lemma.frame00.com/blog/disclose-only-what-ai-needs/"
---

**In short**

- We often hand over a whole data set when the other side needs to check one thing. Between 2023 and 2026, public bodies in the UK, the EU and Japan started to name the technologies that remove this over-sharing
- None of them is a mandate. The UK text is a recommendation, the EU text is a recital, and the Japanese texts are a request from parliament to the government and a working paper for rule-making
- They do point the same way. Alongside "collect it and protect it", the rule-makers are starting to write in a second option: do not hand it over in the first place

## One thing to check, everything handed over

Say you buy alcohol in Japan and show your driving licence to prove your age. The shop only needs to know whether you are 20 or over. The licence also shows your name, your address and your date of birth. There is one thing to check, and everything is visible.

The same thing happens at work.

- You send full financial statements and contracts for a pre-deal review
- You give a contractor your customer list as it is, so they can do a job
- You and another company pool customer data to look at a trend together

Data you hand over stays on the other side as well. So controls have focused on what happens after the handover: contracts that limit use, access limited to a few people, encryption at rest. If the data leaks on the other side, it is still your problem.

## Technologies that avoid the handover

A group of technologies changes the step before that. They let the other side check or analyse something without receiving the data itself. Together they are called privacy-enhancing technologies (PETs).

In the licence example, you hand over only the answer "20 or over", in a form that cannot be faked. The date of birth and address are never shown.

The main ones are below. You do not need to remember the names. You can tell them apart by what stays with you.

| Technology | In one line | For example |
|---|---|---|
| Zero-knowledge proof | Shows that a condition is met without showing the underlying data | Show you are 20 or over without showing your date of birth |
| Secure computation | Computes on data while it stays encrypted, and reveals only the result | Two companies count the customers they have in common without seeing each other's lists |
| Federated learning | Trains where the data sits and collects only what was learned | Several hospitals train a model without their records leaving the building |
| Differential privacy | Adds a small amount of noise to statistics so individuals are hard to single out | Usage statistics can be published while one person's data is hard to pick out |
| Synthetic data | Creates artificial data with properties similar to the original | Test a system on artificial data in place of real customer data |

Note: classifications and names differ between sources.

In the last few years, public bodies have started to name these technologies. The three sections below follow the order in which the texts appeared.

## UK: the regulator recommended considering them "over the next five years"

The Information Commissioner's Office (ICO) has been the UK's public body for supervising the handling of personal data. On 30 September 2026 its role passed from the office of the Commissioner to a new corporate body, the Information Commission, under a change in the law. This article uses "ICO", the name at the time of the announcement. On 19 June 2023 the ICO published guidance on privacy-enhancing technologies. In the announcement, Commissioner John Edwards said:

> If your organisation shares large volumes of data, particularly special category data, we recommend that over the next five years you start considering using PETs.

The announcement says the guidance is aimed at data protection officers and others who use large personal data sets in finance, healthcare, research, and central and local government.

The guidance has a chapter for each technology, including differential privacy, synthetic data, homomorphic encryption, zero-knowledge proofs, trusted execution environments and secure multiparty computation.

The guidance has been revised since. On 28 September 2026 the explanation of zero-knowledge proofs was updated to clarify how they can support selective disclosure. The guidance as a whole is also under review following the change in the law.

Three things to keep in mind when reading it:

- The UK is outside the EU. This is a recommendation by the UK regulator, not an EU rule
- "Five years" counts from June 2023, which points to around 2028
- It is not a mandate. The wording is "start considering"

## EU: a regulation said wallets should integrate zero-knowledge proof

In April 2024 the EU adopted the regulation that sets up the European Digital Identity Framework, Regulation (EU) 2024/1183. Each Member State is to provide at least one wallet that people can use on a phone to show who they are and what they are entitled to. It works like a digital wallet for identity documents and certificates.

Recital 14 names zero-knowledge proof. Recitals come before the articles and explain the aims and reasoning of a regulation.

> Member States should integrate different privacy-preserving technologies, such as zero knowledge proof, into the European Digital Identity Wallet.

The next sentence explains the aim: a relying party should be able to validate whether a statement is true without any of the underlying data being revealed. As in the licence example, this covers showing that you are 18 or over without showing your date of birth.

In the articles, Article 5a(4) requires that the wallet makes selective disclosure possible, meaning that the user can show only the items needed.

Two things to keep in mind when reading it:

- Zero-knowledge proof appears in a recital, and the wording is "should". The articles require selective disclosure (Article 5a(4)) and privacy-preserving techniques that prevent uses from being linked where the user does not need to be identified (Article 5a(16)), but they do not name zero-knowledge proof as a technology
- The deadline for providing a wallet is 24 months from the entry into force of the implementing acts (Article 5a(1)). The implementing regulation on the wallet's core functionalities, (EU) 2024/2979, entered into force in December 2024, which puts the deadline at around December 2026

## Japan: an upper-house resolution asked the government to promote their use

Japan's amendment to the Act on the Protection of Personal Information was passed on 10 July 2026 and promulgated on 17 July. As a rule, it takes effect within two years of promulgation.

One pillar of the amendment is an exception that removes the need for the individual's consent, for example when personal data is provided to a third party, where the data is used only to produce statistics and similar outputs. This opens more room for several companies to pool data for analysis.

Committees of both houses attached supplementary resolutions to the bill. A supplementary resolution is a document in which the committee that examined a bill asks the government to keep certain points in mind when applying the law. Item 6 of both resolutions refers to privacy-enhancing technologies. The House of Councillors text, dated 8 July 2026, reads as follows (our translation):

> In using privacy-enhancing technologies (PETs), and from the standpoint of also contributing to the industrial competitiveness of our country, the government should endeavour to research technological trends and to promote active use by businesses, and should consider appropriate incentives.

The Personal Information Protection Commission is working on the cabinet order, rules and guidelines needed before the law takes effect. Its paper of 9 December 2026, on the safeguards required when the statistics exception is used, says that measures such as putting an organisational structure in place and using PETs could be carried out and recorded on the basis of a risk assessment, and that concrete examples are expected to be given in guidelines (our summary of the Japanese text).

Three things to keep in mind when reading it:

- A supplementary resolution is a request to the government. It does not create obligations for businesses
- The text of the amended Act does not name privacy-enhancing technologies. The December paper lists them as an example of the measures required under the statistics exception, but that will only be settled by the rules and guidelines still to come
- The Commission's paper has statistics and analysis in mind. The resolutions do not limit the setting. Neither names zero-knowledge proof

## The three side by side

| | UK | EU | Japan |
|---|---|---|---|
| Issued by | The regulator (ICO) | European Parliament and Council | Parliamentary committees; the Personal Information Protection Commission |
| When | June 2023 | April 2024 | May and July 2026; December 2026 |
| Form | Guidance and announcement | Recital and articles of a regulation | Requests from parliament to the government; a working paper for rule-making |
| Main setting | Sharing large volumes of personal data | Showing identity and entitlements | Data sharing for statistics (the Commission's paper) |
| Zero-knowledge proof | Has its own chapter in the guidance | Named in a recital | Not named |
| Strength | Recommendation | "Should" in the recital; selective disclosure and related points in the articles | Request to the government; an example of a measure |

The settings and the strength differ. The three still point the same way: alongside "collect it and protect it", the rule-makers have started to write in "do not hand it over in the first place" as an option.

## What you can prepare now

In none of the three is using these technologies a duty. At the same time, the EU wallet deadline falls around December 2026, Japan's rules and guidelines will take shape through 2027, and the UK's "five years" reaches its mark around 2028. An organisation that shares large volumes of personal data with partners or contractors can start with three things.

- **List what you hand over**: Write down the data you give to partners and contractors, and separate the cases where the other side needs the contents from the cases where it only needs to know whether a condition is met. In the licence example: does the other side need the date of birth, or only whether the person is 20 or over?
- **Match the technology to the setting**: To look at a trend across pooled data, secure computation or federated learning fits. To show only that a condition is met, zero-knowledge proof fits
- **Keep a record of what was checked**: Record what was not handed over and what was checked, in a form a third party can check later

## Where Lemma fits

Lemma is infrastructure for verifying without showing. In the technology table above, it covers the zero-knowledge proof row: the setting where you want to show only that a condition is met.

The contents stay with you, and only a proof that they meet the condition goes to the other side. The other side can check that the condition is met without receiving the underlying data. For example, you can show a business partner that a contract meets the agreed conditions without showing the contract itself. Checking is free, and third parties such as business partners or auditors can check for themselves.

Pooling data for statistics or analysis is the territory of secure computation and similar technologies, and is not what Lemma covers. We are glad to start from sorting out which of the two settings your operations fall into.

[Talk to us about checking without handing over data →](https://clubs.place/f/oO3hRWnB-YHCztynTKmKLUFY?topic=Lemma%3A%20Contact)

## Resources

- ICO urges organisations to harness the power of data safely by using privacy enhancing technologies (19 June 2023) — [ICO](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2023/06/ico-urges-organisations-to-harness-the-power-of-data-safely-by-using-privacy-enhancing-technologies)
- Privacy-enhancing technologies (PETs) guidance — [ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/privacy-enhancing-technologies/)
- The Data (Use and Access) Act 2025 (Commencement No. 9 and Transitional and Saving Provisions) Regulations 2026 (date of the move to the Information Commission) — [legislation.gov.uk](https://www.legislation.gov.uk/uksi/2026/1015/made)
- Regulation (EU) 2024/1183 (European Digital Identity Framework) — [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1183/oj)
- Commission Implementing Regulation (EU) 2024/2979 (core functionalities of the wallet) — [EUR-Lex](https://eur-lex.europa.eu/eli/reg_impl/2024/2979/oj)
- The 2026 amendment to the Act on the Protection of Personal Information (in Japanese) — [Personal Information Protection Commission](https://www.ppc.go.jp/personalinfo/legal/r8kaiseihogohou/)
- Supplementary resolution on the amendment bill, House of Representatives (in Japanese) — [House of Representatives](https://www.shugiin.go.jp/internet/itdb_rchome.nsf/html/rchome/Futai/chikodigi3D0F75975000490249258DFF001CC9F0.htm)
- The Commission's next steps after the amendment, 31 July 2026, including both resolutions (in Japanese) — [Personal Information Protection Commission (PDF)](https://www.ppc.go.jp/files/pdf/260731_kongonotorikumi.pdf)
- Details of the cabinet order and rules, part 2, 9 December 2026 (in Japanese) — [Personal Information Protection Commission (PDF)](https://www.ppc.go.jp/files/pdf/261209_gutaitekinanaiyounitsuite_2.pdf)
