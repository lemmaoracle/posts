---
slug: "ehr-authenticity-after-sign-off"
date: "2026.12.18"
category: "Solutions"
audience: business
industries: [healthcare]
coverPhoto: /assets/covers/ehr-authenticity-after-sign-off.jpg
section: "Essays"
title: 'What "authenticity" means for electronic health records — what Japan''s guideline v7.0 asks for, and how people outside the hospital can check records after sign-off'
abstract: "Japan's Ministry of Health, Labour and Welfare guideline on the security of medical information systems (version 7.0) defines EHR authenticity as records being protected from false entry, rewriting, deletion and mix-ups, with responsibility for their creation clear to a third party. This article separates what the hospital's own sign-off, identification and change history cover from what auditors and receiving hospitals cannot easily check for themselves, and explains how registering only a record's fingerprint outside the hospital lets them confirm it has not been altered since sign-off."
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

Suppose a hospital sends a patient's medical record to another hospital on referral. Months later, a dispute arises over that record, and the receiving physician or an auditor asks: "Has this record been changed since it was signed off?"

The hospital's EHR keeps a change history, and it shows no changes after sign-off. But that history, and the logs behind it, sit inside the sending hospital's own system. The person asking has no way to check for themselves other than trusting the sender's account.

This article looks at what Japan's guideline means by authenticity, in its own words, and separates what the hospital's internal systems cover from what people outside the hospital cannot easily check.

## What the guideline means by "authenticity"

Japan's Ministry of Health, Labour and Welfare (MHLW) revised its Guidelines for the Security Management of Medical Information Systems to version 7.0 in June 2026. Section 14.3 of the System Operations volume, on finalizing EHR data, defines authenticity as records created under proper authority being protected from false entry, rewriting, deletion and mix-ups, with responsibility for their creation clear to a third party.

The same section explains that a mix-up means recording information against the wrong patient, or getting the relationships between recorded items wrong. Authenticity is not only about preventing rewrites; it also covers whether an outsider can tell under whose responsibility a record was made.

## Four things the hospital is asked to do

The guideline's Q&A (September 2026) lists four measures for preventing false entry, rewriting, deletion and mix-ups:

- Identify and authenticate the person entering and the person signing off, and limit sign-off to people with the authority to do it
- Before sign-off, confirm that the content and the patient are correct
- Record, on the finalized record, identifying information for the person who entered it, the person who signed it off or the device, along with the time of creation from a trusted time source
- When correcting a record after sign-off, keep a history showing the content before and after and the order of changes, and set a procedure for restoring the original if a change was made in error

All four are handled by the EHR system and the hospital's own operations. Who entered and who signed off a record can only be known through the hospital's own identification and authentication.

## What remains hard to check from outside

With all four in place, the hospital can trace a record's history internally. When the person who wants to check is outside the hospital, some things remain:

- Change histories and audit logs live in the same system as the record. To read them, an outsider has to accept whatever the system's operator hands over
- A record attached to a referral letter, or a file exported for an audit, loses its link to that history once it leaves the hospital's system
- After a system migration, or after restoring from backup following an outage, an outsider has no way of their own to check that a restored record is the same as when it was signed off

None of these mean the hospital's systems fall short. They come from a different situation: the person checking is outside the party that holds the record.

## Register the record's fingerprint outside the hospital at sign-off

The way to cover this gap is to register the record's fingerprint (its hash) with a registry outside the hospital when the record is signed off. A fingerprint is a fixed-length value computed from the content; change a single character and the value changes. The content cannot be recovered from it.

The guideline's Q&A itself, discussing timestamps applied to a batch of scanned images, mentions combining the hash of each file and timestamping the top of the resulting tree (ERS). Working with a record's fingerprint rather than the record itself is an idea the guideline already discusses.

With Lemma, the flow is:

1. Your EHR sign-off or export flow registers the record's fingerprint with Lemma. The chart and the patient's personal data are not sent
2. How you share records does not change. You can add a link for checking to a referral letter or audit materials
3. The receiving physician or the auditor computes the fingerprint of the record they have and checks it against the registered one. Checking is free and needs no account

The person checking does not need access to the sending hospital's system. They compare the record in hand with the registered fingerprint.

## What it shows, and what it does not

When a fingerprint is registered at sign-off, the person checking can tell:

- That the record came from the registered hospital
- When it was registered
- That it has not been altered since it was registered

It does not show:

- Whether the content of the record is medically correct
- Who entered and signed off the record. Your EHR's identification and authentication covers this
- A substitute for the electronic signatures and timestamps the guideline requires

In the guideline's terms, Lemma covers the part of authenticity where people outside the hospital can check for themselves that nothing was rewritten or deleted after sign-off. Making responsibility for creation clear is the job of the hospital's identification and authentication, and of the electronic signatures required by law.

## How this relates to e-signatures and timestamps

Chapter 15 of the System Operations volume asks for electronic signatures that meet its requirements on documents that legally need a name and seal, and for appropriate timestamps on information whose time of creation or change needs to be proven. These are put in place according to their own requirements.

Registering fingerprints does not replace them. It lets whoever receives a signed-off record, including records without an e-signature or timestamp, quickly check that it has not been altered. The differences are laid out in [our comparison with e-signatures and timestamps](https://lemma.frame00.com/compare/).

## Where to start: records that leave the hospital

You do not have to register every record at once. The easiest place to start is records that people outside the hospital receive and may later want to check, such as clinical information sent on referral or records exported for an audit.

You can begin by adding one fingerprint registration to your current sign-off and export flow. How this works for hospitals is described on [the healthcare page](https://lemma.frame00.com/solutions/use-cases/healthcare/).

## Resources

- Guidelines for the Security Management of Medical Information Systems, version 7.0 (June 2026, Japanese) — [MHLW](https://www.mhlw.go.jp/stf/shingi/0000516275_00006.html)
- System Operations volume (14.3 Finalizing EHR data; 15 Electronic signatures and timestamps, Japanese) — [MHLW (PDF)](https://www.mhlw.go.jp/content/10808000/001716295.pdf)
- Guideline Q&A (September 2026, Japanese) — [MHLW (PDF)](https://www.mhlw.go.jp/content/10808000/001752355.pdf)
