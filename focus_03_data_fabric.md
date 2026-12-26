---
layout: page
title: Insurance Data Fabric
permalink: /focus-data-fabric
---
## Focus 03 — Insurance Data Fabric

> *Can you build the unified semantic layer my analytics, AI, and regulatory reporting all sit on top of?*

---

### Why this is hard

Every carrier and large agency has the same problem: **book-of-business truth is scattered** across Applied Epic / Vertafore / Guidewire / mainframes / Excel, with inconsistent entity resolution between policy, client, location, and exposure. A modern lakehouse (BigQuery / Snowflake / Databricks) with **deterministic entity resolution** and a **semantic layer** is the precondition for everything else — analytics, AI, regulatory reporting, and M&A integration.

### What I've shipped

- **Production agency data platform** — consolidated policy, client and finance models, refreshed daily with automated validation. Full case study: [Enterprise Data & AI Transformation](/01_insurance_snellings).
- **Business intelligence suite** — finance, retention, growth and service dashboards generated from YAML configs with star-schema relationships.
- **5gVector Coverage Intelligence (private beta)** — NFIP flood risk for 694 GA ZIPs + GA DOI bulletins (115 rows) + operator carrier overlays. Isolated subpackage, 133 tests.
- **EpicConnect MCP** — 18 tools spanning Applied Epic ↔ BigQuery, the canonical example of how an AMS exposes itself as a data-fabric source.
- **[Pharma Redshift Migration](/03_pharma_redshift)**, **[Pharma Merger Data Integration](/04_pharma_merger)**, **[Pharma Data Migration](/05_pharma_migration)** — earlier large-scale entity-resolution and semantic-layer work in pharma, transferable to insurance.
- **[Telecom Vodafone](/07_telecom_vodafone)**, **[Telecom Merger](/06_telecom_merger)** — book-of-business consolidation across carriers and country units, same pattern that carriers face during M&A.

### Working on

- An open index of insurance datasets, on Hugging Face and GitHub
- A semantic-layer template (dbt + Power BI / Looker)
- A public entity-resolution reference notebook

### Market signal I track

Guidewire, Duck Creek, Applied Epic, Vertafore, Majesco, EIS, Socotra roadmaps · Snowflake insurance vertical, Databricks Lakehouse for Insurance, BigQuery insurance solutions · IVANS, AMS360, Sagitta, ACORD Forms 25/27/28 · dbt Labs, Atlan, Collibra, Alation, Monte Carlo case studies · NAIC, FEMA, SERFF, state DOI rate filings.

---

For more details see [LinkedIn](https://www.linkedin.com/in/pramodmisra/) | [GitHub](https://github.com/pramodmisra)
