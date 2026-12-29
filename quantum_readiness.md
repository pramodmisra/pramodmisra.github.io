---
layout: page
title: Does New York require post-quantum encryption for insurance firms?
description: No, not as of December 2026. What New York's regulator said, the dates that matter, and five steps for insurance agencies, MGAs and small carriers.
permalink: /quantum-readiness
section: quantum
date: 2026-12-24
last_modified_at: 2026-12-28
seo:
  type: Article
---
# Does New York require post-quantum encryption for insurance firms?

*Last verified December 24 to 28, 2026. This is research, not legal advice.*

**No.** As of December 28, 2026, New York's cybersecurity rule has no post-quantum requirement, and its regulator's December 3 letter sets no deadline ([NYDFS letter](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-transitioning-to-post-quantum-cryptography)). The letter does tell regulated firms to start preparing, using the asset inventory and risk assessment they already owe. I found no US deadline that binds a private insurance firm directly.

The encryption behind your website, your VPN and your vendors' portals is being replaced all the same. NIST, which sets the federal standards, plans to deprecate RSA and elliptic-curve cryptography after 2030 and disallow it after 2035 ([NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)). Treat those as outer limits: on December 3, NIST said it "will soon release a revised and more aggressive deprecation timeline" ([NIST statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)).

My view: a small agency doesn't need to buy anything yet. It needs a list of where its encryption lives, and a written answer from each major vendor.

The [free kit](/quantum-readiness-kit) has a worksheet for the list and a letter for the vendors. The [regulator tracker](/quantum-readiness-regulators) shows who has said what, and [settings to check](/quantum-readiness-settings) covers the connections you run yourself.

{% include secrecy-chart.html %}

## The dates

| When | What changes | Who it binds |
|---|---|---|
| End of 2030 | Quantum-safe key exchange on the most sensitive systems | US federal agencies ([EO 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)) |
| After 2030, under revision | RSA and elliptic curve deprecated | NIST standards ([IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)) |
| End of 2031 | Quantum-safe signatures on the same systems | US federal agencies ([EO 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)) |
| After 2035, under revision | RSA and elliptic curve disallowed | NIST standards ([IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)) |

The G7's roadmap for the financial sector also aims at 2035, and says it sets no regulatory expectations ([G7](https://home.treasury.gov/system/files/136/G7-CEG-Quantum-Roadmap.pdf)). Canada has gone further. On December 11 its regulator told the institutions it supervises, insurers included, to "immediately accelerate" the move ([OSFI](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/osfi-expects-institutions-accelerate-post-quantum-cryptography-pqc-migration)).

## What New York actually said

The December 3 letter is worded as advice. Firms "should utilize" their asset inventory (500.13) to find where cryptography is used. The Department "strongly recommends" considering the risk in the risk assessment (500.9). And firms "should consider third-party risk" ([NYDFS letter](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-transitioning-to-post-quantum-cryptography)). One law firm's analysis ties it to the vendor and encryption sections as well ([Sidley](https://datamatters.sidley.com/2026/12/07/new-york-department-of-financial-services-issues-cybersecurity-advisory-on-transitioning-to-post-quantum-cryptography/)). Eleven days later, the Governor's office went further and described the letter as "directing" insurers and others to do these things ([release](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20261214)).

Small firms aren't out of its reach. The limited exemption removes the encryption section (500.15), but the regulator's own list keeps the risk assessment, the vendor policy and the asset inventory ([DFS](https://www.dfs.ny.gov/cybersecurity/exemptions)). I've set out [all nine duties that still apply](/nydfs-small-firm-exemption).

There's a catch. The rule's list of inventory fields doesn't include cryptography ([500.13](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.13)). Neither does the state's [small-firm checklist](https://www.dfs.ny.gov/industry_guidance/cybersecurity/pt500_require_checklist_regulated_entities_limited_exemptions) or its [program template](https://www.dfs.ny.gov/cybersecurity/Program-Template). You'll have to add that column yourself.

## Five steps, in order

1. **Add cryptography to your asset inventory.** For each system, note what protects it, whether you or a vendor chose it, and whether it can be updated. The [kit](/quantum-readiness-kit) has the columns ready.
2. **Rank by how long the data must stay secret.** Someone can record encrypted traffic today and open it years later. Social Security numbers and medical files in claim folders stay sensitive for decades. Last week's quote doesn't.
3. **Ask your vendors in writing.** Do you keep an inventory of the cryptography in your product? Is any of it fixed in hardware or code? What will be quantum-safe before the end of 2030? CISA, NSA and Australia's cyber agency publish a longer list ([CISA](https://www.cisa.gov/resources-tools/resources/post-quantum-questions-ask-your-vendors)).
4. **Turn on quantum-safe key exchange where you run the server.** The standard is [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html), and it needs TLS 1.3. [Chrome](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html?m=1) and [Edge](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/postquantumkeyagreementenabled) already use it. Windows Server 2025 ships with it switched off, and [other systems differ](/quantum-readiness-settings) ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later)).
5. **Automate certificate renewal.** Public website certificates can't use the new signatures yet. Their maximum life drops to 100 days in March 2027 and 47 days in March 2029, so you'll need this anyway ([CA/Browser Forum](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)).

On step 3: I searched for public statements from seven insurance software vendors on December 24 and found none. I didn't check customer portals, so that doesn't show they're unprepared. It does mean you'll have to ask.

## What we don't know

On December 2, US agencies said recent advances "do not present an immediate and widespread threat" to current cryptography, and still called on industry and government to upgrade quickly ([joint statement](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)). They didn't say which algorithms are affected. Outside commentary splits two ways: a hidden weakness in 256-bit elliptic curves, or a restatement of older NSA policy ([Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-nsa-immediate-pqc-directive-private-disclo/)). I don't know which is right. The five steps hold either way.

The new algorithms get attacked too. An independent group reviewed one attack, published by Anthropic in November, and said it "falls far short of compromising the current NIST standards". It also expects the attack to improve ([CIRG](https://cirg.org/statements/1/)). That's the case for being able to swap algorithms without rebuilding everything.

## "Quantum encryption" means two things

Post-quantum cryptography is software that runs on the networks you already have. Quantum key distribution sends keys over special optical hardware, and the NSA reportedly doesn't recommend it for national security systems until its limits are solved (secondary source: [PostQuantum.com](https://postquantum.com/quantum-policy/nsa-qkd-guidance-rewrite/)). Everything on this page is about the first.

## What I'm watching

- **January 15, 2027:** comments close on the FDIC's questions about bank IT exams, which mention this transition ([FDIC](https://www.federalregister.gov/documents/2026/12/01/2026-24372/request-for-information-regarding-information-technology-exams)).
- **No date given:** NIST's revised, faster timeline for retiring RSA and elliptic curve ([NIST statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)).
- **Around March 19, 2027:** CISA and NIST are due to say what a cryptographic inventory should contain at minimum ([EO 14412](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)).

If you own compliance at an agency, MGA or small carrier, I'd like to know what you did about the December letter, including nothing. [Message me on LinkedIn](https://www.linkedin.com/in/pramodmisra/).
