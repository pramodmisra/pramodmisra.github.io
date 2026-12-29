---
layout: page
title: Free quantum readiness kit for insurance firms
description: A free encryption inventory, vendor letter and risk assessment wording for insurance agencies, MGAs and small carriers.
permalink: /quantum-readiness-kit
section: quantum
date: 2026-12-28
last_modified_at: 2026-12-28
seo:
  type: Article
---
# Free quantum readiness kit

Three files for an insurance agency, MGA or small carrier that wants to act on the [December letter from New York's regulator](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-transitioning-to-post-quantum-cryptography) without buying anything. No sign-up, and nothing to install.

<ul class="downloads">
<li><p><b>Encryption inventory</b><br>Excel, with dropdowns, a priority rule and a filled-in example</p><a class="button" href="https://github.com/pramodmisra/insurance-quantum-readiness-kit/releases/latest/download/crypto-inventory.xlsx">Download Excel</a></li>
<li><p><b>Vendor letter</b><br>Word, eight questions with blanks to fill in</p><a class="button" href="https://github.com/pramodmisra/insurance-quantum-readiness-kit/releases/latest/download/vendor-letter.docx">Download letter</a></li>
<li><p><b>Risk assessment wording</b><br>Word, a sample entry with four decisions to choose from</p><a class="button" href="https://github.com/pramodmisra/insurance-quantum-readiness-kit/releases/latest/download/risk-assessment-wording.docx">Download wording</a></li>
</ul>

Version 1.1, December 28, 2026. The example is also available as [a CSV file](https://github.com/pramodmisra/insurance-quantum-readiness-kit/releases/latest/download/crypto-inventory.csv). This is research, not legal advice. GitHub hosts the files and counts downloads. I can't see who downloads them.

## How to use it

1. **List your systems.** Sit down with whoever runs your IT. A rough first version is fine, and so is "Don't know".
2. **Send the letter** to every vendor that controls its own encryption. For most agencies that's the management system first.
3. **Copy the High and Medium lines** into your risk assessment, with a decision for each.

## What's in the inventory

New York's rule already asks for an asset inventory with certain fields ([500.13](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.13)). Cryptography isn't one of them, so the kit adds it.

| Column | From | How to fill it in |
|---|---|---|
| System or connection | Part 500.13(a) | One line for each thing that sends, stores or signs data. Split a system if its parts use different encryption. |
| Owner | Part 500.13(a) | The person who answers for it. |
| Where it runs | Part 500.13(a) | Your office, a cloud service, or a vendor's systems. |
| Sensitivity | Part 500.13(a) | Use the classes you already have. |
| Support ends | Part 500.13(a) | When the vendor stops supporting this version. |
| Recovery time goal | Part 500.13(a) | How quickly you need it back after an outage. |
| Who controls the encryption | Added | If it's the vendor, your next step is the letter. |
| What the encryption does | Added | Connections come first. They can be recorded today and opened later. |
| Method in use | Added | Don't know is a fine answer to start with. It's rated as if it were RSA. |
| Can it be changed? | Added | No means it needs new hardware or a new product. |
| Secret or trusted until (year) | Added | The last year this data would hurt someone if it leaked, or the last year a signature has to stand up. |
| Priority | Added | Filled in for you by the rule below. |
| Vendor asked on | Added | The date you sent the letter. |
| Vendor's answer | Added | Write down the date they gave, or that they gave none. |
| Decision and next review | Added | Copy this line into your risk assessment. |

### How the priority is set

- **High:** the data must stay secret, or the signature must be trusted, after 2035.
- **Medium:** the same, but after 2030.
- **Low:** neither.
- **Up one level:** if the encryption can't be changed, Low becomes Medium and Medium becomes High.
- **Watch:** the method is already quantum-safe, or it's symmetric encryption such as AES, which isn't what NIST is retiring. Check how its keys are protected.

This rule is my own judgment. No regulator sets it. The years come from NIST's current plan ([IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)), and NIST has said a faster one is coming ([statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)). When it arrives, change two cells and every line updates.

## The vendor letter

Replace the parts in square brackets. Drop the sentence about New York if it doesn't apply to you.

<div class="sheet" markdown="1">

**Subject:** Post-quantum cryptography: questions about [product]

Dear [name],

We use [product] to send and store client information, some of which has to stay confidential for decades. [New York's Department of Financial Services has advised the firms it regulates to prepare for quantum-safe encryption.] We're asking each of our main vendors the same eight questions.

Please reply in writing by [date]. "We don't know yet" is a useful answer if you also tell us when you will.

1. Do you keep an inventory of the cryptography in [product], including parts supplied by other companies?
2. Which connections to [product] can use quantum-safe key exchange today, such as X25519MLKEM768? Is it on for our account, or do we have to turn it on?
3. Which parts still depend only on RSA or elliptic curves, including P-256, X25519 and Ed25519?
4. Is any of the cryptography fixed in hardware or code, so that changing it needs a new device or a new version?
5. By what date will our data be protected by quantum-safe key exchange everywhere you send it, including to your own suppliers?
6. How are our stored files and backups encrypted, and how are the keys protected?
7. What is your plan for signatures and certificates, including automatic renewal as certificate lifetimes get shorter?
8. Is this work included in what we pay today?

If your dates change later, please tell us. We'll keep your answers with our risk assessment and look at them again when our contract renews on [date].

Thank you,

[Name, title, firm]

</div>

## The risk assessment wording

| Field | Sample wording |
|---|---|
| **Risk** | Client information we send or store today could be read in the future if the encryption protecting it is broken. Traffic can be recorded now and opened later. |
| **Why it's here** | On December 3, 2026, New York's Department of Financial Services strongly recommended that the firms it regulates consider these advances in their risk assessments. NIST plans to retire RSA and elliptic-curve encryption in stages after 2030 and 2035, and has said a faster timeline is coming. |
| **What's exposed** | [Social Security numbers, medical files in claim folders, driver's license details.] Some of it must stay confidential past 2035. |
| **Where** | See our cryptography inventory dated [date]. It has [number] lines rated High and [number] rated Medium. |
| **Controls today** | [Connections use TLS 1.2 or later. Laptops are encrypted. Vendors have been asked about their plans.] |
| **Rating** | Likelihood: [ ]   Impact: [ ]   Overall: [ ] |
| **Decision** | Use one of the four statements below for each line rated High or Medium. |
| **Owner** | [Name and title] |
| **Next review** | [A date within 12 months, or sooner if NIST or your regulator changes its dates] |

Choose one statement for each line rated High or Medium:

- **We turned it on:** We control this setting. Quantum-safe key exchange was turned on on [date] and checked by [name].
- **We're waiting on the vendor:** The vendor controls this encryption. We asked on [date], and they answered: [summary]. We'll ask again by [date]. If there's no dated plan by our renewal on [date], we'll look at alternatives.
- **We'll replace it:** This can't be updated. We'll replace it by [date]. Until then, we've limited what it sends to [description].
- **We accept it for now:** This data doesn't need to stay secret after [year]. We accept the risk until our next review on [date].

### What's required and what isn't

- **Required in New York:** a risk assessment, reviewed and updated at least once a year (section 500.9).
- **Recommended, not required:** considering quantum advances in it. The December 3 letter sets no deadline.
- **Small firms:** the limited exemption in section 500.19(a) doesn't remove these duties. The regulator lists the risk assessment, the vendor policy and the asset inventory among the sections exempt firms must still follow.

Small firms can see [all nine duties that still apply](/nydfs-small-firm-exemption). The text of [500.9](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.9) and [500.19](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.19) is worth reading yourself.

## Use it freely

The kit is licensed under CC BY 4.0: use it, change it and share it, with credit. If something is wrong or missing, [tell me on LinkedIn](https://www.linkedin.com/in/pramodmisra/). I'd most like to hear what stopped you from finishing it.
