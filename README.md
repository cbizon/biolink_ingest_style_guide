# Biolink Ingest Style Guide

This repository contains Biolink modeling guidance for Biomedical Data
Translator ingests, together with an evidence-based audit of variation in
current practice.

The initial review compares:

1. Translator ingest implementations and tests.
2. Resource Ingest Guides (RIGs), which record modeling intent.
3. Biolink Model definitions, constraints, and examples.

The initial audit is based on
`NCATSTranslator/translator-ingests@762acc9b` and reviews Biolink Model 4.4.3.

## Documents

- [Biolink Ingest Style Guide](biolink_ingest_style_guide.md) gives normative
  recommendations for predicates, qualifiers, association classes, KL/AT,
  provenance, filtering, and related ingest decisions.
- [Current-Practice Variation Audit](biolink_ingest_variation_audit.md) records
  intentional differences, provisional choices, code/RIG mismatches, model
  gaps, conformance problems, and Translator compliance defects.

The documents are intentionally separate. The style guide recommends a
practice even where current usage varies and links to the audit for supporting
evidence.

## Translator Rules

Two project rules shape the guidance:

- Normalization is the definitive source of node identifiers and categories.
  Ingest categories are operational inputs needed for relationship modeling and
  normalization.
- Translator does not ingest negated edges. Source records that negate a
  relationship must be filtered before association construction.

## Reusable Skill

[`skill/build-biolink-ingest-guide`](skill/build-biolink-ingest-guide/SKILL.md)
contains a Codex skill for reproducing or updating this review process in a
Translator ingest repository. It defines the evidence workflow, comparison
matrix, deliverable structure, recommendation labels, and validation steps.

To install it as a personal Codex skill, place the
`skill/build-biolink-ingest-guide` directory under `~/.codex/skills/`.
