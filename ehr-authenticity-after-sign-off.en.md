---
slug: "ehr-authenticity-after-sign-off"
date: "2026.12.18"
category: "Solutions"
audience: business
industries: [healthcare]
coverPhoto: /assets/covers/ehr-authenticity-after-sign-off.jpg
section: "Essays"
title: "EHR authenticity and tampering — how people outside the hospital can check"
abstract: "A hospital's own sign-off, identification and change history protect the authenticity of its electronic health records. What is missing is a way for people who receive a record outside the hospital, such as a referral physician or an auditor, to check it for themselves. A timestamp shows that a record existed at a given time, but not who issued it, and checking it takes compatible software or tools. If the record's fingerprint is registered with Lemma at sign-off, the recipient can confirm, with only the record in hand and a link, that the registered hospital issued it and that it has not been altered since."
tags:
  - provenance
  - healthcare
  - audit-trail
  - compliance
relatedLinks:
  - label: "Healthcare (industry page)"
    href: "https://lemma.frame00.com/solutions/use-cases/healthcare/"
  - label: "Record proof"
    href: "https://lemma.frame00.com/solutions/record-proof/"
  - label: "Compared with e-signatures and timestamps"
    href: "https://lemma.frame00.com/compare/"
  - label: "Records that hold up later. Make incident and complaint records tamper-proof"
    href: "https://lemma.frame00.com/blog/incident-response-record-proof/"
draft: true
---

**In short**

- A hospital's own sign-off, identification and change history protect EHR authenticity
- What is missing is a way for people who receive a record outside the hospital, such as a referral physician or an auditor, to check it for themselves
- If the record's fingerprint is registered with Lemma at sign-off, the recipient can confirm, with the record in hand and a link, that it has not been altered, free of charge. It does not replace timestamps; it is added to records that leave the hospital

## When someone outside asks, "Has this been tampered with?"

Suppose a hospital sends a patient's medical record to another hospital on referral. Months later, a dispute arises over that record, and the receiving physician or an auditor asks: "Has this record been tampered with since it was signed off?"

Japanese courts have found EHR records to have been tampered with (Osaka District Court, March 30, 2012; Tokyo District Court, April 30, 2021). An EHR is not tamper-proof; it is more likely to leave traces of tampering, and depending on its settings, the version before a change may not be kept.

The hospital's EHR keeps a change history, and it shows no changes after sign-off. But that history and its logs sit inside the sending hospital's own system. The person asking can only trust the sender's account.

## Authenticity can be protected inside the hospital

Japan's Ministry of Health, Labour and Welfare (MHLW) revised its Guidelines for the Security Management of Medical Information Systems to version 7.0 in June 2026. Section 14.3 of the System Operations volume, on finalizing EHR data, defines authenticity as records created under proper authority being protected from false entry, rewriting, deletion and mix-ups, with responsibility for their creation clear to a third party.

The guideline's Q&A (September 2026) lists four measures for this:

- Identify and authenticate the person entering and the person signing off, and limit sign-off to people with the authority to do it
- Before sign-off, confirm that the content and the patient are correct
- Record, on the finalized record, identifying information for the person who entered it, the person who signed it off or the device, along with the time of creation from a trusted time source
- When correcting a record after sign-off, keep a history showing the content before and after and the order of changes, and set a procedure for restoring the original if a change was made in error

All four are handled by the EHR system and the hospital's own operations. With all four in place, the hospital can trace a record's history internally.

## Once a record leaves, the recipient cannot check it

Things change when the person who wants to check is outside the hospital.

- Change histories and audit logs live in the same system as the record. An outsider can only accept whatever the system's operator hands over
- A record attached to a referral letter, or a file exported for an audit, loses its link to that history once it leaves the hospital's system
- After a system migration, or after restoring from backup following an outage, an outsider has no way of their own to check that a restored record is the same as when it was signed off

The hospital's systems are not falling short. The problem is that the person checking is outside the party that holds the record.

## Where timestamps don't reach

The first tool people reach for to show that a record has not changed is a timestamp. Chapter 15 of the guideline's System Operations volume, on electronic signatures and timestamps, also asks for appropriate timestamps on information whose time of creation or change needs to be proven.

But a timestamp shows that a record existed at a given time and has not changed since. Compared with what an outsider wants to check, there are differences:

| | Timestamp | Registering a fingerprint with Lemma |
|---|---|---|
| What it shows | The record existed at that time and has not changed since | When it was registered, and that it has not been altered since |
| Who issued the record | Not shown | Shows the hospital that registered it |
| How the recipient checks | Needs compatible software or verification tools | Opens a link and checks the record in hand against it (free) |
| What the sender hands over | The timestamped record | The record and a link for checking |

Specifications vary by service and provider.

Records that legally need proof of their time of creation will still need timestamps. Registering fingerprints does not replace them. It is added to records leaving the hospital, with or without a timestamp, so that the recipient can check for themselves. How Lemma differs from other approaches is laid out in [our comparison with e-signatures and timestamps](https://lemma.frame00.com/compare/).

## How checking works with Lemma

A fingerprint (hash) is a fixed-length value computed from a record's content. Change a single character and the value changes, and the content cannot be recovered from it. The guideline's Q&A itself, discussing timestamps applied to a batch of scanned images, mentions combining the hash of each file and timestamping the top of the resulting tree (ERS). The guideline already works with fingerprints rather than the records themselves.

1. Your EHR sign-off or export flow registers the record's fingerprint with Lemma. The chart and the patient's personal data are not sent
2. How you share records does not change. You add a link for checking to a referral letter or audit materials
3. The receiving physician or the auditor opens the link and checks that the fingerprint of the record they have matches the registered one. Checking is free and needs no access to the sending hospital's system, so any third party who receives the record can check it for themselves

The person checking can tell three things:

- That the record came from the registered hospital
- When it was registered
- That it has not been altered since it was registered

It does not show whether the content is medically correct, or who entered and signed off the record. Those are covered by your EHR's identification and authentication and by the hospital's own operations. Of authenticity, Lemma covers the part where people outside the hospital can check for themselves that nothing was rewritten or deleted after sign-off.

## Start with records sent on referral

You do not have to register every record at once. The easiest place to start is records that people outside the hospital receive and may later want to check, such as clinical information sent on referral or records exported for an audit. You can begin by adding one fingerprint registration to your current sign-off and export flow.

How this works for hospitals is described on [the healthcare page](https://lemma.frame00.com/solutions/use-cases/healthcare/). To discuss building it into your EHR or document management system, get in touch.

[Talk to us about medical records →](https://clubs.place/f/oO3hRWnB-YHCztynTKmKLUFY?topic=Lemma%3A%20Contact)

## Resources

- Guidelines for the Security Management of Medical Information Systems, version 7.0 (June 2026, Japanese) — [MHLW](https://www.mhlw.go.jp/stf/shingi/0000516275_00006.html)
- System Operations volume (14.3 Finalizing EHR data; 15 Electronic signatures and timestamps, Japanese) — [MHLW (PDF)](https://www.mhlw.go.jp/content/10808000/001716295.pdf)
- Guideline Q&A (September 2026, Japanese) — [MHLW (PDF)](https://www.mhlw.go.jp/content/10808000/001752355.pdf)
- A case where EHR tampering was found (Osaka District Court, March 30, 2012; Japanese) — [Hamamatsucho Owls Law Office](https://www.juu-i.owls-law.com/2022/06/2365/)
- Spotting tampered medical records: EHR history and legal liability (Japanese) — [Namba Minami Law Office](https://minami.law/karute-kaizan/)
- Correcting medical records after the fact (Tokyo District Court, April 30, 2021; Japanese) — [Nexill&Partners](https://nexillpartners.jp/law/kigyou/fields/medical/news/2580/)
