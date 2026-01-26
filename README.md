# Human-in-the-Loop Generative AI for KOS Registry Publishing: Designing a Dual-Automation Workflow

This repository provides supplementary materials for the paper:

Human-in-the-Loop Generative AI for KOS Registry Publishing: Designing a Dual-Automation Workflow

It supports reproducibility and transparent reporting for a human-in-the-loop (HITL) registry publishing workflow that separates:

- Phase 1: scripted transformation of structured fields to MediaWiki-ready wikitext, and

- Phase 2: slot-based structured summarization of narrative RFP text with bounded regeneration and expert review.

Repository structure

- docs/
Workflow documentation, operational definitions (phase/round/run), and redaction notes.

- mapping/
Notion-to-MediaWiki field mapping tables used for scripted transformation.

- prompts/
Slot-based summarization instructions and prompt versions used for narrative drafting.

- code/
Public, redacted Apps Script and supporting notes for Phase 1 transformation.

- data/
Schemas and small samples for reported results. Full datasets are deposited via Zenodo.

Data and materials availability

- Zenodo DOI: (to be added after first release)

- GitHub releases: tagged versions aligned with the Zenodo deposit.

Redaction and ethics
This public release excludes sensitive identifiers, API tokens, and any non-redistributable source texts. See docs/REDACTION_AND_LIMITS.md for details.

How to cite
See CITATION.cff (GitHub “Cite this repository”).
