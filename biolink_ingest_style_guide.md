# Biolink Ingest Style Guide

## Status and scope

This guide describes recommended Biolink modeling practice for Translator
ingests, based initially on a review of
[NCATSTranslator/translator-ingests](https://github.com/NCATSTranslator/translator-ingests).
It compares three evidence layers:

1. Ingest code, which records what is emitted now.
2. Resource Ingest Guides (RIGs), which record the intended mapping.
3. The examples, definitions, constraints, and permissible values in
   [Biolink Model 4.4.3](https://github.com/biolink/biolink-model/releases/tag/v4.4.3),
   which are the normative model reference for this review.

These layers do not always agree. This guide makes a recommendation even where
current practice varies. Such recommendations are labeled **Provisional** and
link to the [Current-Practice Variation Audit](biolink_ingest_variation_audit.md).
The audit records the observed alternatives and the evidence for them.

This guide applies primarily to the relationships emitted by an ingest.
Normalization is the definitive source of node identifiers and categories.
Pre-normalization categories still need to be close enough to support predicate
selection and association construction, but they are not the final typing
decision. This guide does not replace source-specific modeling notes in a RIG.

## How to resolve modeling choices

Use the following order of reasoning rather than treating any one artifact as
automatically correct:

1. **Preserve the source claim.** Do not strengthen an association into
   causation, a trial into an established treatment, or co-occurrence into
   interaction.
2. **Use a valid Biolink reading.** The subject, predicate, object, qualifiers,
   association class, knowledge level, and agent type must form a coherent
   statement.
3. **Prefer the most specific supported relationship.** Predicate and qualifier
   specificity is useful only when the source supports it.
4. **Use current code as implementation evidence.** Repeated practice is a
   useful precedent, but not proof that the practice is semantically correct.
5. **Use the RIG as an intent check.** A disagreement between code and RIG must
   be resolved, not silently inherited.
6. **Document an unavoidable fallback.** When the model cannot represent a
   source claim cleanly, use the least misleading valid representation and
   record the gap in the RIG and variation audit.

## Modeling workflow

For each edge family:

1. Write the source claim in plain language.
2. Identify the subject and object well enough to choose a workable
   pre-normalization category.
3. Confirm that the working categories support the intended predicate,
   orientation, and association class.
4. Choose the canonical edge orientation.
5. Select a predicate that does not imply more than the source.
6. Add qualifiers only when they produce a supported full-statement reading.
7. Choose an association class that permits the complete SPOQ pattern.
8. Assign knowledge level and agent type from how the final edge was generated.
9. Record provenance, publications, source identifiers, and the original
   relationship.
10. Put the same mapping in the RIG and representative tests.

SPOQ means subject, predicate, object, and qualifiers.

## General rules

### Model the claim, not the row label

Source labels are evidence, not automatically Biolink predicates. Interpret the
source documentation and the meaning of the endpoints. A label such as
`association`, `target`, `inhibitor`, or `treatment` can map differently across
resources.

### Do not silently strengthen evidence

Use a stronger predicate or qualifier only when the source supports the stronger
reading. In particular:

- Do not convert `associated_with` to `causes` because the subject is a gene.
- Do not convert `affects` to `regulates` because a direction is available.
- Do not convert `studied_to_treat` to `treats` because a drug and disease are
  present.
- Do not convert text co-occurrence to a mechanistic interaction.
- Do not emit an edge for a refuted, disputed, or explicitly negated source
  assertion.

### Prefer a specific valid predicate over a generic one

Use `directly_physically_interacts_with` instead of `interacts_with` when direct
physical contact is asserted. Use `positively_correlated_with` instead of
`associated_with` when a positive statistical correlation is reported. Do not,
however, infer specificity from an identifier namespace or an ingest author's
expectation.

### Separate source assertions from ingest inferences

If the ingest combines records, applies a rule, or generalizes beyond a source
assertion, the final edge is an ingest-generated inference. Preserve the source
evidence, but assign the knowledge level and agent type to the final statement,
not merely to its inputs.

### Fail visibly on unmapped semantics

An unknown source relationship should fail validation or be recorded for
curation. Do not silently map unknown values to `related_to`,
`associated_with`, or another catch-all predicate.

## Node categories

Normalization determines definitive node types. Ingest-time category selection
is therefore an operational choice, not a curation endpoint.

Choose a category that is in the right broad family and is sufficient to:

- Select a semantically appropriate predicate and orientation.
- Construct a valid association.
- Send a usable identifier and category into normalization.

Do not spend substantial effort choosing among nearby categories that
normalization will resolve, unless the choice changes relationship semantics or
causes association validation to fail. For example, gene versus protein can
matter for a typed association or a gene-specific predicate, while distinctions
among nearby chemical subclasses often do not affect the ingest mapping.

Broad working categories such as `ChemicalEntity`,
`DiseaseOrPhenotypicFeature`, or `AnatomicalEntity` are acceptable when they are
sufficient for the edge model. A clearly incompatible category should still be
fixed, but pre-normalization category precision is not an ingest quality goal.
See [V08](biolink_ingest_variation_audit.md#v08-node-category-granularity),
[V09](biolink_ingest_variation_audit.md#v09-gene-versus-protein-referents), and
[V14](biolink_ingest_variation_audit.md#v14-pre-versus-post-normalization-categories).

## Relationship specificity

### Generic relationship ladder

These predicates are not interchangeable.

| Predicate | Use when | Do not use when |
| --- | --- | --- |
| `biolink:related_to` | The source supports a relationship but gives no more specific association semantics | A statistical, genetic, causal, mechanistic, or treatment relationship is known |
| `biolink:associated_with` | The source asserts an association, but a more specific association type is not justified | The only evidence is that two entities appear in the same source record |
| `biolink:correlated_with` | A statistical correlation is reported without a supported direction | The source reports a non-statistical curated relationship |
| `biolink:positively_correlated_with` | A positive statistical relationship is reported | The direction is inferred rather than reported |
| `biolink:negatively_correlated_with` | A negative statistical relationship is reported | The source means inhibition or negative regulation rather than correlation |
| `biolink:genetically_associated_with` | A genetic study reports a statistical association between a genetic entity and a disease, phenotype, or trait | A curated source asserts causation or contribution without a genetic association analysis |

`associated_with` is the default only for a real association claim, not for an
unknown relationship. Use `related_to` for a deliberately weak, unspecified
relationship.

### Gene-disease and gene-phenotype relationships

Current practice contains several gene-condition patterns. Use the following
recommendations.

| Source claim | Recommended modeling | Status |
| --- | --- | --- |
| A GWAS or comparable genetic analysis reports an association | Gene `genetically_associated_with` disease or phenotype; knowledge level `statistical_association` | Recommended |
| A curated genetic variant causes a disease | Gene `associated_with` disease, qualified predicate `causes`, subject form or variant qualifier when supported | Recommended, subject to association-class constraints |
| A curated genetic variant contributes to a disease | Gene `associated_with` disease, qualified predicate `contributes_to`, subject form or variant qualifier when supported | Recommended, subject to association-class constraints |
| A source directly states a gene-disease association but supplies no statistical or causal semantics | Gene `associated_with` disease | **Provisional.** See [V01](biolink_ingest_variation_audit.md#v01-gene-disease-association-predicates). |
| A model-organism or genotype source directly annotates an observed phenotype | Gene or genotype `has_phenotype` phenotypic feature | Recommended when the source assertion is possession or manifestation |
| A variant-level assertion says a gene causes a phenotypic feature | Gene `associated_with` phenotype, qualified predicate `causes`, with the supported subject-form or variant qualifier | **Provisional.** See [V10](biolink_ingest_variation_audit.md#v10-hpoa-gene-phenotype-code-and-rig-disagreement). |

Use `genetically_associated_with` for the result of a genetic association study,
not as a generic label for every relationship involving a gene and disease.

The core-plus-qualified representation is intentional. The complete statement
"gene, in a genetic variant form, causes disease" is stronger and more precise
than the core predicate `associated_with` alone. Consumers that ignore
qualifiers will see only the weaker association.

### Effects, regulation, and causal qualifiers

Use `biolink:affects` for a change to an existing entity, attribute, or process.
Use `biolink:regulates` only for a supported biological control relationship.

| Source claim | Recommended predicate and qualifiers |
| --- | --- |
| A chemical changes a gene or protein property | `affects`, with supported object aspect and direction |
| A chemical causes increased expression | Core `affects`; qualified predicate `causes`; object aspect `expression`; object direction `increased` |
| A chemical inhibits molecular activity | Core `affects`; qualified predicate `causes` when causality is asserted; object aspect `activity`; object direction `decreased` |
| A gene or endogenous product controls another biological entity or process | `regulates`, or a more specific positive or negative regulatory predicate |
| The source reports an effect but not its direction or aspect | Bare `affects`, or `affects` with only the supported qualifier |

Do not use `regulates` solely because an effect is activating or inhibiting.
Biolink specifically distinguishes evolved biological regulation from an
exogenous or environmental chemical effect. For most chemical-to-gene
perturbation data, `affects` is the safer representation. See
[V03](biolink_ingest_variation_audit.md#v03-affects-versus-regulates).

#### When to use qualified `causes`

Add `qualified_predicate: biolink:causes` when the source supports the reading:

> subject causes the stated change to the object aspect

For example:

```yaml
subject: CHEBI:example
predicate: biolink:affects
object: HGNC:example
qualified_predicate: biolink:causes
object_aspect_qualifier: expression
object_direction_qualifier: increased
```

The qualifiers must be read as a unit. Do not add `causes` merely because a
direction qualifier is present, and do not invent a direction to make a causal
template complete. Bare `affects` is valid when the source gives only a generic
effect. See [V04](biolink_ingest_variation_audit.md#v04-bare-and-qualified-affects).

Use `activity_or_abundance` only when the source truly combines or fails to
distinguish those aspects. Prefer `activity`, `abundance`, or `expression` when
the source is specific.

### Physical and generic interactions

| Predicate | Recommended use |
| --- | --- |
| `biolink:directly_physically_interacts_with` | Direct contact, binding, or another direct physical mechanism is asserted |
| `biolink:physically_interacts_with` | Physical interaction is asserted, but directness is not established |
| `biolink:interacts_with` | Interaction is asserted, but the source does not establish whether it is physical, genetic, pharmacologic, or another supported subtype |

Do not map every source term containing "interaction" to a physical predicate.
Conversely, do not discard explicit direct-binding evidence by mapping it to
generic `interacts_with`. See
[V05](biolink_ingest_variation_audit.md#v05-physical-interaction-specificity).

### Treatment and clinical-use predicates

Treatment predicates encode evidence and use context, not merely a
chemical-disease pairing.

| Source meaning | Recommended predicate |
| --- | --- |
| Established treatment with strong clinical evidence | `biolink:treats` |
| Investigational use with unspecified study phase | `biolink:studied_to_treat` |
| Active clinical investigation | `biolink:in_clinical_trials_for` |
| Preclinical investigation | `biolink:in_preclinical_trials_for` |
| A case report or observational record says an intervention was applied | `biolink:applied_to_treat` |
| The source collapses established, applied, and studied uses | `biolink:treats_or_applied_or_studied_to_treat` |
| Prevention | `biolink:preventative_for_condition` |
| Diagnosis | `biolink:diagnoses` |
| Contraindication | `biolink:contraindicated_in` |

Do not upgrade trial, case-report, text-mined, or predictive evidence to
`treats`. Use the broad catch-all only when the source itself does not permit a
more precise distinction. See
[V06](biolink_ingest_variation_audit.md#v06-treatment-evidence-and-predicates).

### Adverse events and side effects

Use `biolink:has_adverse_event` for an untoward event observed during treatment
without requiring a causal claim. Use `biolink:has_side_effect` for a
predictable or characteristic secondary effect associated with a treatment.
The source's evidence model should decide between them. See
[V07](biolink_ingest_variation_audit.md#v07-adverse-events-versus-side-effects).

### Gene Ontology and functional annotations

Follow the relation supplied by the annotation rather than mapping all
gene-to-GO edges to one predicate.

| Annotation meaning | Typical Biolink predicate |
| --- | --- |
| Gene product carries out a molecular activity | `biolink:enables` |
| A complex contributes to a molecular activity | `biolink:contributes_to` |
| Gene product participates in a biological process | `biolink:actively_involved_in`, or a supported more specific upstream relation |
| Gene product performs its activity in a location | `biolink:active_in` |
| Gene product is present in a location | `biolink:located_in` |
| Gene product is observed near a location | `biolink:colocalizes_with` |

Preserve the source evidence code and qualifiers as attributes or provenance
where supported. The source relation label `involved_in` is not itself the
Biolink predicate CURIE; use the canonical `biolink:actively_involved_in`. See
[V18](biolink_ingest_variation_audit.md#v18-go-biological-process-predicate-drift).

### Expression and anatomical context

Use `biolink:expressed_in` for gene or gene-product expression in an anatomical
entity. If expression level or differential expression is the source claim,
represent the comparison, direction, and context explicitly rather than
collapsing it into an unqualified location edge.

### Pathways, reactions, and complexes

Use predicates such as `has_participant`, `has_input`, `has_output`,
`catalyzes`, and `occurs_in` according to the source's process model. Do not
replace an n-ary reaction with a direct pairwise causal edge unless the source
or a documented ingest rule supports that inference.

## Qualifiers

Qualifiers refine the complete statement. They are not independent decorations.

### Full-statement test

Read the edge aloud using all qualifiers. The result must be grammatical,
source-supported, and more specific than the core triple. If removing a
qualifier does not change the intended claim, the qualifier may be unnecessary.
If adding it changes the source claim, it is wrong.

### Common qualifier uses

- `qualified_predicate` supplies the relationship needed for the complete
  statement, commonly `causes` with an `affects` core.
- `object_aspect_qualifier` identifies the affected property, such as
  expression, activity, abundance, or sensitivity.
- `object_direction_qualifier` identifies an increase or decrease in that
  property.
- `subject_form_or_variant_qualifier` distinguishes a genetic variant form,
  modified form, or other supported form of the subject.
- Context qualifiers identify a population, life stage, disease context, or
  other scope only when the source records that scope.

Do not infer qualifiers from a source name, identifier namespace, or expected
biology.

## Association classes

Choose the narrowest Biolink association class that accurately constrains the
subject category, predicate, object category, and qualifiers.

Use a generic `biolink:Association` only when:

1. No suitable specific association class permits the intended SPOQ pattern.
2. The intended predicate and qualifiers are valid in the model.
3. The fallback is documented in the RIG.
4. A model issue or future migration is recorded when appropriate.

Do not change a correct predicate to an incorrect one merely to satisfy an
association constructor. Current examples include the generic association used
for `genetically_associated_with` and the sensitivity-association gap in
Biolink 4.4.2. Biolink 4.4.3 adds
`ChemicalGeneSensitivityAssociation`; see
[V11](biolink_ingest_variation_audit.md#v11-association-class-and-model-version-gaps).

Instantiate a BMT Toolkit once per module and reuse it when runtime model checks
are needed.

## Knowledge level and agent type

Assign these from the generation of the final edge.

### Knowledge level

| Final edge generation | Recommended knowledge level |
| --- | --- |
| Direct result of a statistical analysis | `statistical_association` |
| Statistically significant co-mention in a text corpus, without a more specific extracted claim | `text_co_occurrence` |
| Direct reported occurrence without analysis or generalization | `observation` |
| Curated assertion treated as established knowledge | `knowledge_assertion` |
| Probabilistic inferred possible fact | `prediction` |
| Deductive conclusion that necessarily follows from stated premises | `logical_entailment` |

### Agent type

| Final statement generator | Recommended agent type |
| --- | --- |
| An analysis workflow computes the reported result | `data_analysis_pipeline` |
| A computational model or rule system generates a broader conclusion | `computational_model` |
| A human curator creates the assertion | `manual_agent` |
| A text-mining system creates the assertion | `text_mining_agent` |
| The source does not provide enough information | `not_provided` |

A statistical input does not require `data_analysis_pipeline` when the ingest's
final statement is generated by a distinct computational model. Conversely, a
direct statistical result should not be labeled `computational_model` merely
because software performed the analysis. A rule that generates a broader
conclusion normally produces a prediction or assertion through a computational
model, not a logical entailment. See
[V02](biolink_ingest_variation_audit.md#v02-statistical-knowledge-level-and-agent-type).

## Provenance and evidence

Every edge should make it possible to determine:

- Which resource asserted the final edge.
- Which upstream resources supplied supporting evidence.
- Which aggregator or ingest passed through or combined the assertion.
- Which publications or evidence records support it.
- Which source record or stable URL can be inspected.
- Which original relationship was mapped to Biolink.

Use `RetrievalSource` roles consistently:

- `primary_knowledge_source` is the resource responsible for the assertion
  represented by the edge.
- `supporting_data_source` supplies evidence but is not the final asserting
  source.
- `aggregator_knowledge_source` collects, transforms, or republishes assertions.

An ingest repository or pipeline is not automatically the primary knowledge
source. Preserve source-specific evidence codes, confidence values, and
publications when they are meaningful to consumers.

## Negation, refutation, and filtering

Translator does not ingest negated edges. Filter any source record that negates
the relationship before constructing an association.

- Never emit an edge with `negated: true`.
- A RIG or ingest that intentionally emits `negated: true` is out of compliance
  with Translator rules.
- Document the source negation marker and filtering rule in the RIG.
- Test that a negated input record produces no edge.
- Filter refuted or disputed assertions rather than representing them as
  positive edges.

A predicate such as `negatively_correlated_with` is not a negated edge. It is a
positive assertion that a negative correlation exists and may be ingested when
supported by the source.

See [V16](biolink_ingest_variation_audit.md#v16-negated-assertions).

## RIG and implementation requirements

Each ingest must keep code, RIG, and tests aligned.

### RIG requirements

The RIG should record:

- Source claim and source field meanings.
- Approximate subject and object categories used before normalization.
- Canonical orientation.
- Predicate and qualifier mapping.
- Association class.
- Knowledge level and agent type.
- Provenance roles.
- Filtering and deduplication rules.
- Known model gaps or provisional choices.
- One representative source row and emitted edge for each semantic pattern.

RIGs should validate against the source repository's RIG schema. The current
validation baseline is recorded in
[V12](biolink_ingest_variation_audit.md#v12-rig-schema-conformance).

### Test requirements

Tests should:

- Cover each relationship mapping and each qualifier combination.
- Verify predicate, qualifier, association class, knowledge level, agent type,
  and provenance together.
- Verify a pre-normalization category only to the level needed for association
  construction and successful normalization.
- Include unknown or unsupported source values and require visible failure.
- Verify that negated, refuted, disputed, or otherwise excluded records produce
  no edge.
- Compare representative output with the RIG example.
- Validate emitted associations against the pinned Biolink version.

## Pull request checklist

- [ ] The source claim is written plainly in the RIG.
- [ ] Working categories are sufficient for predicate and association
      selection; normalization supplies definitive types.
- [ ] Orientation follows Biolink and repository conventions.
- [ ] Predicate specificity is justified without strengthening the source.
- [ ] Qualifiers pass the full-statement test.
- [ ] The association class permits the complete SPOQ pattern.
- [ ] Knowledge level and agent type describe final-edge generation.
- [ ] Primary, supporting, and aggregator provenance roles are correct.
- [ ] Negated, refuted, or disputed records produce no edge.
- [ ] Code, RIG, and tests describe the same mapping.
- [ ] The RIG validates against the current schema.
- [ ] Model-version fallbacks and provisional choices are documented.

## Maintaining this guide

Update this guide and the variation audit together when:

- A recurring practice changes.
- A model release resolves a documented fallback.
- A RIG and implementation disagreement is resolved.
- Translator adopts a project-wide interpretation for a provisional choice.

The variation audit is a historical and diagnostic companion. Resolved
variations should remain recorded with their resolution and effective version.
