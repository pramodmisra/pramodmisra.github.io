---
layout: page
title: Document Intelligence at Scale
permalink: /focus-document-intelligence
---
## Focus 01 — Document Intelligence at Scale

> *Can you build the pipeline that turns COIs, dec pages, endorsements, loss runs, SOVs, and medical records into governed data my underwriters and adjusters can actually trust?*

---

### Why this matters

More than **80% of the information that drives underwriting, claims, and servicing** lives in COIs, dec pages, endorsements, loss runs, SOVs, and medical records. Owning this means deploying extraction pipelines with **ACORD-aligned schemas**, full lineage from raw page to decision, and **E&O-grade accuracy thresholds**. The work is measurable on cycle time, straight-through processing rate, and re-keying labor eliminated.

### What I've shipped

- **COI Compliance Scanner** — LlamaParse + Claude Vision extract structured fields from a Certificate of Insurance, then a deterministic Python rules engine returns a coverage verdict.
- **[unifi.ai](https://unifi.ai)** — rate intelligence for P&C pricing, built on public rate filings. Its filing reader extracts the elements of the actuarial justification with the page each came from.
- **[DocuScan AI — Enterprise Document Intelligence](https://docuscan.5gvector.com)** — full-stack document intelligence platform replacing the paper-to-system pipeline for insurance agencies. 5-factor confidence scoring, 8-stage processing pipeline, multi-org RBAC, data-warehouse integration.
- **5gVector Endorsement Analyzer** — 17 ISO forms, 16 rules, E&O scorer, pdfplumber + Claude extraction. 4 API routers, 5 frontend pages, 81 tests.
- **Six-layer architecture** — Intake / Understanding / Decision / Action / Truth / Guardrail. Used in production and reusable across document types. See [Focus 02](/focus-reference-architecture) for the architecture detail.
- **[Enterprise Data & AI Transformation](/01_insurance_snellings)** — full case study.
- **ACORD Student Challenge** — runner-up. Recognition from the standards body whose forms power the entire industry.

### Working on

- Loss runs and SOVs as new document types, with a medical-record extraction pilot to follow
- A published accuracy scorecard and an open benchmark for insurance document extraction
- An MCP server for COI parsing

### Market signal I track

Hyperscience · Indico Data · Roots Automation · Send · Convr · Cytora · Federato · Ushur · Sixfold · ACORD Forms Working Group · IVANS releases · NAIC SERFF · Applied Epic, Vertafore AMS360/Sagitta, EZLynx, HawkSoft document capabilities · Verisk and CCC Intelligent Solutions earnings on document AI.

---

For more details see [LinkedIn](https://www.linkedin.com/in/pramodmisra/) · [GitHub](https://github.com/pramodmisra)
