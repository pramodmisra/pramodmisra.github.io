---
layout: page
title: AI in insurance
description: How I build AI for insurance, where models read the documents and auditable rules make the decisions.
permalink: /ai-in-insurance
section: ai
---
# AI in insurance

Language models are good at reading documents. They're a poor place to put a coverage, eligibility or pricing decision that someone may have to defend later. So I split the work: models read, rules decide, and every step leaves a record.

My [reference architecture](/focus-reference-architecture) separates six layers: intake, understanding, decision, action, truth and guardrail.

## Five areas I work in

{% include link-list.html items=site.data.focus %}

## Systems you can look at

- **[DocuScan AI](https://docuscan.5gvector.com)** reads agency documents and scores its confidence in each field. The link opens a sign-in page.
- **[unifi.ai](https://unifi.ai)** reads public rate filings for property and casualty pricing teams, and shows the page each figure came from.
- **[Claims-Env](https://huggingface.co/spaces/pramodmisra/claims-env)** is an open training environment for AI agents that handle claims workflows.

There's more on the [Work](/work) page.
