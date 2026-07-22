# Deliverable Structure

Use this structure as a starting point. Remove sections that are not supported
by the repository and add source-specific sections when needed.

## Evidence matrix

Build this matrix before drafting:

| Field | Content |
| --- | --- |
| Finding or pattern ID | Stable temporary identifier |
| Ingest | Source or ingest name |
| Source claim | Plain-language source meaning |
| Code | Exact implementation location |
| RIG | Exact intent/documentation location |
| Tests | Exact expected behavior location |
| Subject and object | Orientation and relevant working categories |
| Predicate | Core predicate |
| Qualifiers | Qualified predicate, aspect, direction, form, and context |
| Association class | Typed class or generic fallback |
| KL/AT | Knowledge level and agent type |
| Provenance | Primary, supporting, and aggregator roles |
| Filtering | Negation, evidence, quality, and exclusion rules |
| Model status | Valid current form, model gap, or migration target |
| Interpretation | Why the pattern differs |

The matrix is working material. Do not commit it unless it provides independent
value.

## Style guide outline

```markdown
# Biolink Ingest Style Guide

## Status and Scope
State the repository snapshot and model version. Link the variation audit.

## Decision Principles
Explain source fidelity, model validity, and documented fallbacks.

## Modeling Workflow
Provide the repeatable SPOQ, association, KL/AT, and provenance sequence.

## Translator Rules
State normalization authority, negation filtering, and other project agreements.

## Relationship Guidance
Organize by source claim family, not alphabetically by predicate.

### Generic and Statistical Relationships
### Gene-Disease and Gene-Phenotype
### Effects and Regulation
### Physical Interactions
### Treatment and Clinical Use
### Functional and Process Annotations

## Qualifiers
Use the full-statement test and examples.

## Association Classes
Explain typed classes and documented generic fallbacks.

## Knowledge Level and Agent Type
Classify final-edge generation.

## Provenance and Evidence
Define assertion responsibility.

## Filtering
Require negated records to produce no edge.

## RIG, Test, and Review Requirements
Provide checklists.
```

Keep node-category guidance concise:

- Normalization supplies definitive identifiers and categories.
- Use a workable broad pre-normalization category.
- Refine only when predicate, orientation, association construction, or
  normalization depends on it.

## Variation audit outline

```markdown
# Current-Practice Variation Audit

## Scope
Record repository commit, review date, pinned model, and reviewed model.

## Classification
Define intentional, provisional, mismatch, model drift, conformance,
compliance, and low-significance operational variation.

## Summary
Use one row per stable finding ID.

## Detailed Findings

### V01 Short Finding Name

**Observed practice**
Name ingests and exact alternatives.

**Interpretation**
Explain whether source semantics justify the difference.

**Recommendation**
Give a concrete direction.

**Status:** Classification and remaining decision.

## Priority Follow-Up
Separate compliance defects from lower-priority cleanup.
```

## Recommendation labels

Use labels consistently:

- **Recommended:** supported by source semantics and current model.
- **Provisional:** best current choice, but project agreement or model work is
  still needed.
- **Source-dependent:** different mappings are correct for different source
  claims.
- **Out of compliance:** violates an established Translator rule.

Every provisional recommendation should link to an audit item. Every compliance
finding should name the code, RIG, or test behavior that violates the rule.

## Review checklist

- Does the guide recommend relationships rather than merely inventory terms?
- Does every recommendation preserve the source claim?
- Are qualifiers evaluated as a complete statement?
- Is KL/AT based on final-edge generation?
- Are provenance roles based on assertion responsibility?
- Are node types treated as normalization output rather than an ingest curation
  endpoint?
- Are all negated source records filtered?
- Are structural RIG failures separated from semantic defects?
- Are current invalid terms confined to the audit?
- Are unresolved choices explicit and few?
