# Overview of supplementary materials

These materials accompany the paper “Human-in-the-Loop Generative AI for KOS Registry Publishing: Designing a Dual-Automation Workflow” and document the artifacts used to implement and assess a two-track publishing workflow for a MediaWiki-based KOS registry.

Workflow summary

- Phase 1 (structured): A scripted, rule-based transformation renders curated database properties into MediaWiki-ready wikitext aligned with a standardized page skeleton.

- Phase 2 (narrative): Slot-based structured summarization produces publishable drafts for recurring narrative elements (e.g., Tasks, Methods, Deliverables) under a fixed slot template, with bounded regeneration and expert review before release.

What is included

- Field mappings and transformation rules (mapping/)

- Prompt materials for slot-based summarization (prompts/)

- Public, redacted Apps Script supporting Phase 1 (code/)

- Result schemas and small samples (data/), with full deposits on Zenodo

How this maps to the paper

- Section 3 (Workflow and governance design): docs/ and mapping/ and code/

- Section 4 (Results and operational findings): data/ (schema + samples; full data on Zenodo)

- Section 5 (Implications and limitations): docs/ (operational definitions and redaction notes)
