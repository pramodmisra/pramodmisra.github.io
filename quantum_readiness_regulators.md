---
layout: page
title: Which regulators have set post-quantum deadlines for insurers?
description: No US regulator has, as of December 2026. India requires an inventory and Germany expects a roadmap by June 2027. What each one said, and its force.
permalink: /quantum-readiness-regulators
section: quantum
date: 2026-12-28
last_modified_at: 2026-12-28
seo:
  type: Article
---
# Which regulators have set post-quantum deadlines for insurers?

*Last verified December 24 to 28, 2026. This is research, not legal advice.*

**In the United States, none that I've found as of December 28, 2026.** What exists is advice, plus older duties the advice now points to.

Two countries stand out abroad. **India** has the only binding requirement I've found. Its insurance regulator's audit rules check whether insurers and brokers keep an up-to-date inventory of their cryptography, with no date for replacing it ([IRDAI](https://irdai.gov.in/en/document-detail?documentId=9189223)). **Germany** has the most detailed final timetable. BaFin expects firms under the EU's DORA rules, including insurers except the smallest, to have a roadmap by June 30, 2027 and critical systems moved by the end of 2030 ([notice, in German](https://www.bafin.de/SharedDocs/Veroeffentlichungen/DE/Aufsichtsmitteilung/2026/aufsichtsmitteilung_11_2026_ikt-risiken_aus_quantencomputing_in_finanzunternehmen_ba.html)).

## If you're a small New York firm

You may have a limited exemption from New York's cybersecurity rule, Part 500. You qualify by meeting any one test: fewer than 20 employees and contractors, under $7.5 million in revenue in each of the last three years, or under $15 million in assets. Affiliates count ([500.19](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.19)).

The exemption doesn't remove everything. These are the sections that touch encryption, taken from the regulator's own list ([DFS](https://www.dfs.ny.gov/cybersecurity/exemptions)). Others still apply too, such as multi-factor login and training. See [all nine](/nydfs-small-firm-exemption).

| Section | What it asks for | With the exemption |
|---|---|---|
| [500.9](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.9) | A risk assessment, updated at least once a year | Still applies |
| [500.11](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.11) | A policy for checking vendors' security | Still applies |
| [500.13(a)](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.13) | An asset inventory. Cryptography isn't a listed field | Still applies |
| [500.15](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.15) | A written encryption policy that meets industry standards | **Exempt** |
| [500.17(b)](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.17) | A yearly filing by April 15 | Still applies |

## United States

| Who | What it says | Force |
|---|---|---|
| New York DFS, December 3, 2026 | Use your asset inventory to find cryptography, consider the risk in your risk assessment, and consider your vendors ([letter](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-transitioning-to-post-quantum-cryptography)) | Advice. No deadline |
| New York Governor, December 14, 2026 | Describes the December 3 letter as "directing" insurers to map their cryptography, update risk assessments and check vendors ([release](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20261214)) | A press release. The letter itself says "should" |
| New York DFS, September 10, 2026 | Names quantum advances as an example of an emerging risk ([guidance](https://www.dfs.ny.gov/industry_guidance/industry_letters/il20260910-cyber-risk-assessment)) | Guidance. Says it creates no new obligations |
| NAIC model law #668 | Protect data "by encryption or other appropriate means", review safeguards yearly and check vendors ([model law](https://content.naic.org/sites/default/files/model-law-668.pdf)). Adopted in [28 jurisdictions](https://content.naic.org/sites/default/files/government-affairs-brief-data-security-model-law.pdf). New York and Georgia aren't among them | Law where a state adopted it. Check your state's version |
| NIST, October 27, 2026 | Deprecates RSA and elliptic curve after 2030 and disallows them after 2035 ([IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)) | Federal guidance, widely followed |
| NIST, December 3, 2026 | A "revised and more aggressive" timeline is coming ([statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)) | Notice. No new dates yet |
| White House, June 22, 2026 | Quantum-safe key exchange by the end of 2030 and signatures by the end of 2031, on the most sensitive systems ([EO 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)) | Binds federal agencies only |
| FDIC, December 1, 2026 | Asks about bank IT exams, and mentions this transition ([request](https://www.federalregister.gov/documents/2026/12/01/2026-24372/request-for-information-regarding-information-technology-exams)) | Questions to the public until January 15, 2027. Banks, not insurers |

The NAIC's cybersecurity working group planned meetings on quantum risk in August 2026 ([minutes](https://content.naic.org/sites/default/files/national_meeting/29-minutes-hcmte.pdf)). I've found no guidance from it since.

## Other countries

| Who | What it says | Force |
|---|---|---|
| India, IRDAI, April 6, 2026 | Audit control 110 asks whether the firm keeps an up-to-date inventory of its cryptographic assets, to prepare for post-quantum cryptography ([guidelines, Annexure B](https://irdai.gov.in/en/document-detail?documentId=9189223)) | **Binding** on insurers, brokers, corporate agents and others from the financial year that began in April 2026. No migration date |
| Canada, OSFI, December 11, 2026 | Institutions, including insurers, should "immediately accelerate" ([letter](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/osfi-expects-institutions-accelerate-post-quantum-cryptography-pqc-migration)) | Supervisory expectation |
| Germany, BaFin, December 7, 2026 | A roadmap approved by management by June 30, 2027, a full inventory by the end of 2028, critical systems and long-lived data by the end of 2030, and the rest by the end of 2035 ([notice, in German](https://www.bafin.de/SharedDocs/Veroeffentlichungen/DE/Aufsichtsmitteilung/2026/aufsichtsmitteilung_11_2026_ikt-risiken_aus_quantencomputing_in_finanzunternehmen_ba.html)) | Supervisory expectation for firms under the EU's DORA rules, which cover insurers except the smallest. Dates may move earlier |
| Australia, APRA, November 12, 2026 | Encourages the banks, insurers and superannuation funds it regulates "to begin identifying where vulnerable cryptography is used" ([outlook](https://www.apra.gov.au/news-and-publications/apras-system-risk-outlook-november-2026)). Its corporate plan points to national dates: a plan by the end of 2026, and a start by the end of 2028 ([plan](https://www.apra.gov.au/apra-corporate-plan-2026-27/our-strategic-objectives)) | Encouragement, plus an expectation of "timely progress" |
| South Korea, FSC, December 28, 2026 | Large financial institutions "will be required" to submit transition plans and report progress ([release](https://www.fsc.go.kr/eng/pr010101/88477)) | Announced, not yet a rule. The 2027 date in the news applies to virtual-asset firms, not insurers |
| European Supervisory Authorities, September 23, 2026 | Plan and prepare for quantum risk ([update](https://www.esma.europa.eu/sites/default/files/2026-09/JC_2026_29_JC_update_on_risks_and_vulnerabilities_autumn_2026.pdf)) | Recommendation. No date for firms |
| Switzerland, FINMA, July 9, 2026 | Have a roadmap by mid-2027 ([guidance](https://finma.ch/en/news/2026/07/20260709-mm-am-05-26)) | Recommendation |
| Singapore, MAS, November 2026 | Plan by the end of 2027, critical systems by the end of 2030, the rest by the end of 2034 ([paper](https://www.mas.gov.sg/-/media/mas-media-library/publications/consultations/trpd/2026/p019-2026-november-2026-consultation-paper-on-quantumsafe-migration-guidance-and-timelines-for-the-f.pdf)) | Proposal, not binding |
| UK, FCA, November 4, 2026 | "We expect firms to act now" to understand the cryptography they use. Points to national dates of 2028, 2031 and 2035 ([blog](https://www.fca.org.uk/news/blogs/act-now-be-resilient-quantum-future)) | An expectation, stated in a blog. Insurers aren't named |
| UK, Bank of England, PRA and FCA, November 19, 2026 | Describes effective practices, and doesn't name insurers ([practices](https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing)) | Not a formal expectation |
| G7 Cyber Expert Group, January 2026 | Aims at 2035 overall ([roadmap](https://home.treasury.gov/system/files/136/G7-CEG-Quantum-Roadmap.pdf)) | Says it sets no regulatory expectations |

## What the industry says

A report by KPMG, Lloyd's of London and QuantumBasel calls long-term confidentiality "the sharpest exposure for insurers", most of all for health data. It recommends an inventory and a roadmap ([report](https://www.lloyds.com/insights/risk-reports/insurance-insights-quantum-computing-2026)). It sets no deadline, and I found no advice in it aimed at brokers or MGAs.

## What changed

- **December 28, 2026, correction:** this page said Germany had gone furthest. That overlooked India's binding inventory requirement. Added India, Australia, South Korea and the UK's FCA, each read at the source.
- **December 28, 2026:** page published, then updated the same day. Added the Governor's December 14 release and the regulator's own list for exempt firms, which confirms what this page had given as my reading.

Seen something I've missed? [Message me on LinkedIn](https://www.linkedin.com/in/pramodmisra/).
