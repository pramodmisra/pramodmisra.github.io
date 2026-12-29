---
layout: page
title: Is quantum-safe encryption on by default in Windows Server, AWS, Azure and Cloudflare?
description: Where quantum-safe key exchange is already on, where it's off, and what to change on Windows Server, AWS, Azure, Cloudflare and browsers.
permalink: /quantum-readiness-settings
section: quantum
date: 2026-12-28
last_modified_at: 2026-12-28
seo:
  type: Article
---
# Is quantum-safe encryption on by default in Windows Server, AWS, Azure and Cloudflare?

*Last verified December 24 to 28, 2026. I read the documentation. I haven't tested these products.*

**It depends on the product.** It's off in Windows Server 2025, a policy choice on AWS load balancers, and automatic for visitors on Azure App Service and on Cloudflare sites that use TLS 1.3. Chrome and Edge already use it. The table below has the source for each.

The part of encryption you can move today is key exchange, the step where two computers agree on a secret. The new standard combines an old method with a quantum-safe one, so the connection holds if either does ([RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)). Its most common form is called X25519MLKEM768. It needs TLS 1.3, and **both ends** have to support it.

## Where it stands

| Where | Today | What to do |
|---|---|---|
| Chrome 131 and later | On | Keep browsers updated ([Google](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html?m=1)) |
| Microsoft Edge | On. Can't be turned off from version 147 | Keep browsers updated ([Microsoft](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/postquantumkeyagreementenabled)) |
| **Windows Server 2025 and Windows 11 24H2** | **Off** | Turn it on through group policy (the ECC Curve Order setting) or the TLS PowerShell commands ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-supported-groups-in-windows-11-24h2-and-later)), or through [Intune](https://blogs.windows.com/windowsexperience/2026/12/18/moving-to-post-quantum-cryptography-with-windows/). The Windows Server 2028 preview turns it on in some new installs (secondary source: [PostQuantum.com](https://postquantum.com/security-pqc/windows-post-quantum-tls/)) |
| OpenSSL 3.5 and later | On | Check which version your web server or appliance uses ([OpenSSL](https://openssl-library.org/news/openssl-3.5-notes)) |
| **AWS load balancers and API Gateway** | **Your choice** | Pick a TLS policy that includes it ([AWS](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/), vendor claim) |
| AWS CloudFront | On for visitors | Nothing for visitors. The link back to your own server isn't covered yet ([AWS](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/), vendor claim) |
| Azure App Service | On for incoming connections | Nothing to change ([Microsoft](https://learn.microsoft.com/en-us/azure/app-service/overview-tls)) |
| Azure Front Door | Set by policy, visitor side only | Check your domain's key exchange policy, then check your own server separately ([Microsoft](https://learn.microsoft.com/en-us/azure/frontdoor/tls-key-exchange-policy)) |
| Cloudflare | On for sites using TLS 1.3 | Make sure your own server supports it too ([Cloudflare](https://developers.cloudflare.com/ssl/post-quantum-cryptography/index.md), vendor claim). Cloudflare is rolling out [automatic checks](https://blog.cloudflare.com/automatic-key-exchange-for-origins/) that use it wherever your server can |
| Public website certificates | Not available yet | Automate renewal. The longest allowed life falls to 100 days in March 2027 and 47 days in March 2029 ([CA/Browser Forum](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)) |

If a vendor runs the system, you can't change these yourself. Ask, using the letter in the [free kit](/quantum-readiness-kit).

## Before you turn it on

Test with a few users first. The new messages are larger, and Microsoft warns that network devices that don't handle TLS correctly may drop the connection ([Microsoft](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/postquantumkeyagreementenabled)). Older firewalls are the first place to look.

## Check it worked

Open your site in Chrome, open Developer Tools and find the Security panel. If the connection line includes "MLKEM", the exchange was quantum-safe.

## What this doesn't cover

It protects data while it moves between two computers. It doesn't protect stored files, signatures, or what a vendor does with the data after it arrives. Keep those on your [inventory](/quantum-readiness-kit) as separate lines.
