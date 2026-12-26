---
layout: page
title: Reference Architecture for Regulated AI
permalink: /focus-reference-architecture
---
## Focus 02 — Reference Architecture for Regulated AI

> *How do we get the speed of LLMs without the E&O exposure of probabilistic decisions?*

---

### The technical wedge

The core technical problem in insurance AI is separating **probabilistic understanding** (LLMs reading documents, classifying intent) from **deterministic action** (coverage triggers, eligibility, pricing). Standing up a reference architecture — `Intake` · `Understanding` · `Decision` · `Action` · `Truth` · `Guardrail` — with **auditable rules engines** is what makes AI deployable in a regulated, E&O-exposed environment.

This is the sharpest differentiator versus generalist CAIO candidates: most ship demos that work in the happy path. The hard part is documenting *why* a coverage decision happened, in a form a department of insurance, a plaintiff's lawyer, or an internal MRM committee can audit.

### What I've shipped

- **Six-layer architecture** — documented and used in production across multiple insurance workflows. Pattern lives behind the COI compliance scanner, the 5gVector endorsement analyzer, and the carrier-accounting MCP.
- **GIA — Georgia Insurance AI** — three-LOB FastAPI agent serving as a working reference implementation.
- **5gVector EpicConnect MCP** — 18-tool MCP server bridging Applied Epic AMS and BigQuery. Under Anthropic directory review.
- **[ClaimSense AI](https://github.com/pramodmisra/claimsense-ai)** + **[Claims-Env](https://huggingface.co/spaces/pramodmisra/claims-env)** — RL environment for insurance claims workflows. Working example of the *Decision* layer with explicit reward signals.
- **[Nova Insurance Claims AI](https://huggingface.co/spaces/pramodmisra/nova-insurance-claims-ai)** — Amazon Nova Hackathon entry showing the same six-layer pattern under a different foundation model.
- **Power of 15** — assertion-based coding standard whose safety primitives crosswalk cleanly to MRM controls. See [Focus 04](/focus-governance) for the governance crosswalk.

### Working on

- An open-source reference implementation in Python and TypeScript
- A whitepaper: *A Reference Architecture for Regulated AI in P&C Insurance*
- A public GIA sandbox
- Extending Power of 15 into an insurance AI coding standard

### Market signal I track

Anthropic, OpenAI, Google insurance case studies and partnerships · Federato, Akur8, Coalition, Sixfold, Indico, Tractable, Lemonade engineering blogs · NAIC AI Model Bulletin adoption · NIST AI RMF Insurance Profile · ICAIF, NeurIPS Workshop on AI in Finance · LangChain / LlamaIndex insurance integrations.

---

For more details see [LinkedIn](https://www.linkedin.com/in/pramodmisra/) · [GitHub](https://github.com/pramodmisra)
