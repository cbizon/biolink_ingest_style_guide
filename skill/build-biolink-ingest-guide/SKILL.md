---
name: build-biolink-ingest-guide
description: Generate or revise evidence-backed Biolink modeling style guides and separate current-practice variation audits for Translator ingest repositories by comparing implementation code, Resource Ingest Guides (RIGs), tests, and the current Biolink Model schema and examples. Use when Codex needs to document ingest modeling practice, recommend predicates or qualifiers, reconcile code and RIG intent, review KL/AT or provenance choices, identify inconsistent mappings, or audit code/RIG/model divergence.
---

# Build Biolink Ingest Guide

## Outcome

Produce two cross-linked deliverables by default:

1. A normative style guide that recommends how new or revised ingests should
   model claims.
2. A current-practice variation audit that records alternatives, mismatches,
   model gaps, and compliance defects.

Keep them separate. The guide should remain usable without reading a long defect
catalog. The audit should preserve the evidence behind provisional guidance.

Read [references/deliverable-structure.md](references/deliverable-structure.md)
before drafting.

## Evidence layers

Compare at least these layers:

1. **Implementation code and tests:** what the ingest emits and enforces now.
2. **RIGs and local design documentation:** what the ingest authors intended.
3. **Current Biolink Model:** definitions, constraints, examples, permissible
   predicates, qualifiers, association classes, KL/AT values, and model changes.

Consult source documentation when a source field's meaning is ambiguous. Do not
infer source semantics from a column name alone.

Do not impose a simplistic authority order. Resolve each choice by:

1. Preserving the source claim without strengthening it.
2. Finding a valid, coherent Biolink representation.
3. Using code and RIGs as evidence of current practice and intent.
4. Documenting any unavoidable model gap.

## Translator constraints

Apply these project rules even when Biolink technically permits another form:

- **Normalization is authoritative for node identifiers and categories.**
  Treat ingest-time categories as working inputs. Require only enough category
  accuracy to select predicates, orient edges, construct associations, and
  reach normalization successfully. Do not spend substantial review effort on
  nearby pre-normalization types.
- **Translator does not ingest negated edges.** Filter source records that
  negate the relationship before constructing an association. Any RIG, code
  path, or test that intentionally emits `negated: true` is out of compliance.
  A predicate such as `negatively_correlated_with` is a positive assertion of a
  negative correlation and is not a negated edge.

Treat additional user-provided Translator agreements as higher-priority project
constraints. Record them explicitly in the guide and audit.

## Workflow

### 1. Establish the review snapshot

- Check the repository branch, commit, and working-tree state.
- Locate the pinned Biolink Model version.
- Verify the latest official Biolink release and obtain its
  `biolink_model.yaml`.
- Record the review date, repository commit, pinned version, and reviewed model
  version in the audit.
- Preserve unrelated user changes.

If current model access is unavailable, state which cached or pinned version is
being used and do not call it the latest.

### 2. Discover the repository's evidence

Locate:

- Ingest modules and mapping tables.
- RIG files and the RIG schema.
- Tests that assert categories, predicates, qualifiers, association classes,
  KL/AT, provenance, filtering, and deduplication.
- Local READMEs or issue links explaining modeling decisions.
- Documentation build configuration and navigation.

Use `rg` and small schema-aware parsers instead of manually opening every file.
Enumerate all canonical RIGs before sampling.

### 3. Inventory semantic edge families

Group records by source meaning, not merely by predicate string. Cover the
families present in the repository, commonly:

- Generic, statistical, and genetic associations.
- Gene-disease and gene-phenotype claims.
- `affects`, `regulates`, and qualified causal effects.
- Physical and generic interactions.
- Treatment, study, application, prevention, diagnosis, and contraindication.
- Adverse events and side effects.
- GO functions, biological processes, locations, pathways, and reactions.
- Association-class selection and generic fallbacks.
- Knowledge level and agent type.
- Provenance roles and evidence.
- Negation and record filtering.
- Direct source assertions versus ingest-derived inferences.
- Node-category choices only where they affect relationship modeling.

For each family, extract:

- Source relationship and source fields.
- Subject and object orientation.
- Working categories where relevant.
- Predicate and qualifiers.
- Association class.
- Knowledge level and agent type.
- Primary, supporting, and aggregator sources.
- Filtering rules.
- Code, RIG, and test locations.

### 4. Build an evidence matrix

Create a temporary matrix with one row per distinct mapping pattern. Include
exact file references or line locations. Use it to compare ingests before
writing prose.

Do not count identical strings as identical practice until their source meaning,
qualifiers, KL/AT, and provenance are compared.

### 5. Classify variation

Classify each difference as one of:

- **Intentional:** different source semantics justify different modeling.
- **Provisional:** multiple plausible representations remain.
- **Code/RIG mismatch:** implementation and documented intent disagree.
- **Model gap or drift:** the pinned or current model lacks the needed form.
- **Conformance issue:** a term or RIG structure is invalid.
- **Compliance defect:** practice violates an established Translator rule.
- **Low-significance operational variation:** the difference is normalized away
  and does not affect relationship semantics.

Do not label every difference a defect. Conversely, do not excuse repeated
practice merely because several ingests use it.

### 6. Make a recommendation

Make a recommendation even when practice varies:

- Label unsettled choices **Provisional**.
- Point from the guide to the corresponding audit item.
- Explain the source claim that the recommendation represents.
- Prefer the most specific supported relationship, not the most specific term
  available.
- Do not strengthen association into causation, chemical effect into biological
  regulation, trial evidence into established treatment, or co-occurrence into
  interaction.
- Preserve weaker core predicates when qualifiers carry stronger semantics.
- Use a generic association class only as a documented model fallback; do not
  distort the predicate to satisfy a typed constructor.

### 7. Apply qualifier and KL/AT tests

For qualifiers, read the full SPOQ statement aloud. Require the combined
subject, predicate, object, and qualifiers to be grammatical and
source-supported.

For knowledge level and agent type:

- Classify how the final edge was generated, not only how its evidence was
  generated.
- Use `data_analysis_pipeline` for direct analysis output.
- Use `computational_model` when rules or models generate a broader conclusion.
- Reserve `logical_entailment` for conclusions that necessarily follow from
  stated premises.
- Treat text extraction, manual curation, observation, prediction, and
  statistical association according to their actual production process.
- Write KL/AT permissible values without a `biolink:` prefix.

### 8. Draft the two deliverables

Write the style guide first from the recommended patterns. Then write the audit
from the evidence matrix.

In the style guide:

- Focus on relationship decisions.
- Keep category guidance short and operational because normalization determines
  definitive types.
- Include decision tables and full-statement examples.
- State hard project rules without provisional language.

In the audit:

- Assign stable finding identifiers such as `V01`.
- Name the affected ingests.
- Separate observation, interpretation, recommendation, and status.
- Record structural RIG failures separately from semantic modeling defects.
- Preserve resolved findings with their resolution rather than deleting them.

### 9. Validate

Before delivery:

- Recheck each high-impact claim against code, RIG, and tests.
- Resolve every recommended `biolink:` CURIE against the reviewed model.
- Allow invalid terms only when explicitly quoted as current audit findings.
- Confirm KL/AT values are unprefixed enum values.
- Run RIG validation across all canonical RIGs and report pass/fail counts.
- Do not interpret every schema-validation failure as a semantic defect.
- Build the documentation and inspect link or anchor warnings.
- Run spelling and whitespace checks.
- Verify generated documentation pages exist.
- Check that only intended files changed.

Treat pre-existing build warnings as baseline issues and identify them clearly.

### 10. Return decisions and next actions

Summarize:

- Deliverables created or updated.
- Validation performed.
- Existing baseline failures.
- The few unresolved project decisions that materially change recommendations.
- High-confidence compliance or code/RIG fixes that should be handled
  separately.

Do not modify ingest behavior merely because the audit found a defect unless
the user also asked for implementation fixes.

## Tool guidance

- Use `rg` for mapping, qualifier, KL/AT, provenance, and negation searches.
- Use the repository virtual environment for YAML and LinkML validation.
- Use official Biolink repositories or releases for current schema checks.
- Prefer primary technical sources.
- Parallelize independent file searches and validations.
- Keep temporary evidence matrices outside the repository unless the user wants
  them committed.

## Completion criteria

Finish only when:

- The guide and audit are separate and cross-linked.
- Recommendations are source-faithful and model-valid.
- Variations are evidenced and classified.
- Normalization and negation rules are stated correctly.
- Documentation and term validation pass, apart from explicitly reported
  baseline failures.
