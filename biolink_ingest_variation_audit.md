# Current-Practice Variation Audit

## Scope

This audit compares current ingest code, Resource Ingest Guides (RIGs), and
Biolink Model 4.4.3. It is the evidence companion to the
[Biolink Ingest Style Guide](biolink_ingest_style_guide.md).

The source repository snapshot was taken from
`NCATSTranslator/translator-ingests` `origin/main` at commit `762acc9b` on
2026-07-22. That repository pins Biolink Model 4.4.2, while this review also
checks the most recent release, 4.4.3, published 2026-06-27.

The audit distinguishes five kinds of variation:

| Classification | Meaning |
| --- | --- |
| Intentional | Different modeling is justified by different source semantics |
| Provisional | More than one plausible representation exists; a recommendation is made but needs project agreement |
| Code/RIG mismatch | Implementation and documented intent disagree |
| Model gap or drift | The pinned model lacks a useful representation or differs from the latest model |
| Conformance issue | A RIG or emitted term does not conform to the applicable schema |

Not every difference is a defect. The purpose of the audit is to make choices
visible, identify accidental divergence, and give future changes a known
baseline.

## Summary

| ID | Area | Observed variation | Classification | Recommended direction |
| --- | --- | --- | --- | --- |
| V01 | Gene-disease associations | `associated_with`, `genetically_associated_with`, and qualified causal patterns | Provisional | Distinguish statistical genetic evidence from curated causal or generic association claims |
| V02 | Statistical metadata | `data_analysis_pipeline`, `computational_model`, and `not_provided` for similar statistical edges | Provisional and likely inconsistency | Classify the generator of the final edge |
| V03 | Effects and regulation | Chemical-to-gene effects use both `affects` and `regulates` | Provisional | Reserve `regulates` for supported biological control; use `affects` for exogenous perturbation |
| V04 | Qualified effects | Both bare `affects` and `affects` qualified with `causes` | Mostly intentional | Add causal, aspect, and direction qualifiers only when the source supports them |
| V05 | Physical interaction | Direct binding maps to direct, physical, or generic interaction predicates | Provisional and mismatch | Preserve explicit directness |
| V06 | Treatment | Strong, studied, applied, and catch-all predicates vary by source | Mostly intentional | Match evidence and use context; do not upgrade to `treats` |
| V07 | Safety outcomes | `has_adverse_event` versus `has_side_effect` | Intentional | Preserve observation versus characteristic-effect semantics |
| V08 | Node granularity | Broad and specific chemical, disease, phenotype, and anatomy categories | Low-significance operational variation | Use a workable broad category; normalization supplies the definitive type |
| V09 | Gene versus protein | Gene and protein categories vary for similar biological relationships | Usually low-significance operational variation | Resolve only when it affects the predicate or association model |
| V10 | HPOA gene-phenotype | RIG says `has_phenotype`; code emits qualified `associated_with` | Code/RIG mismatch | Resolve explicitly; provisional recommendation favors claim-specific patterns |
| V11 | Association classes | Generic `Association` is used around typed-model constraints | Model gap or drift | Use the narrowest valid class; document generic fallbacks |
| V12 | RIG validation | 9 of 32 RIGs validate against the current RIG schema | Conformance issue | Repair schema conformance without erasing semantic notes |
| V13 | Additional RIG/code defects | Invalid predicate spelling and non-schema field shapes | Code/RIG mismatch and conformance | Fix high-confidence documentation defects |
| V14 | Pre- versus post-normalization | Ingest categories are approximate inputs to normalization | Established workflow | Treat normalized categories as definitive |
| V15 | Provenance roles | Primary, supporting, and aggregator roles are not uniformly documented | Provisional | Assign roles from assertion responsibility |
| V16 | Negated assertions | Some ingests filter negation, while GOA and HPOA emit `negated: true` | Compliance defect | Filter negated records; Translator does not ingest negated edges |
| V17 | Source assertions versus derived edges | Some ingests directly translate; others apply rules or combine evidence | Intentional, metadata risk | Change knowledge metadata when the ingest generates a new claim |
| V18 | GO biological-process predicates | GOA emits `biolink:involved_in`, which is not the canonical Biolink predicate | Model drift and conformance issue | Map the source relation to `biolink:actively_involved_in` |

## Detailed findings

### V01 Gene-disease association predicates

**Observed practice**

| Ingest | Current pattern | Interpretation |
| --- | --- | --- |
| GeneticsKP | `genetically_associated_with`; knowledge level `statistical_association`; agent type `computational_model` | A genetic study reports statistical association |
| HPOA | Core `associated_with`, qualified `causes` or `contributes_to`, with `genetic_variant_form` | A curated variant-level assertion supplies causal or contributory semantics |
| Gene2Phenotype | Core `associated_with`, qualified `causes`, with `genetic_variant_form` | Similar source meaning to the HPOA causal pattern |
| DISEASES | Plain `associated_with` for manually curated gene-disease relationships | The RIG explicitly questions whether weak statements should instead be `related_to` |
| CureID | Incoming `gene_associated_with_condition` is remapped to `associated_with` | The original predicate is deliberately generalized |

**Model tension**

Biolink defines `genetically_associated_with` for statistical associations
observed in genetic studies. It is not the general predicate for all
gene-disease relationships. At the same time, typed predicate enums do not
uniformly permit all semantically useful predicates. The
`GeneToDiseasePredicateEnum` permits `contributes_to`, `associated_with`, and
`affects`, but not `genetically_associated_with` or `causes`.

**Recommendation**

- Use `genetically_associated_with` for GWAS and comparable direct genetic
  association analyses.
- Use core `associated_with` plus qualified `causes` or `contributes_to` for a
  supported variant-level causal or contributory statement.
- Use plain `associated_with` when a source directly asserts association but
  supplies neither statistical-study nor causal semantics.
- Use `related_to` only when the relationship itself is unspecified, not as a
  substitute for an association that the source actually asserts.

**Status:** Provisional for vague curated associations and for association-class
selection. The statistical-versus-causal distinction is recommended now.

### V02 Statistical knowledge level and agent type

**Observed practice**

| Ingest | Predicate family | Knowledge level | Agent type |
| --- | --- | --- | --- |
| COHD | Correlation | `statistical_association` | `data_analysis_pipeline` |
| CTD enrichment | Chemical-to-GO or pathway association | `statistical_association` | `data_analysis_pipeline` |
| GeneticsKP | Genetic association | `statistical_association` | `computational_model` |
| ICEES | Positive or negative correlation | `knowledge_assertion` | `not_provided` |

The COHD and CTD patterns treat the final edge as the direct output of an
analysis pipeline. GeneticsKP treats its result as computational-model output.
ICEES emits statistical predicates without statistical knowledge metadata.

**Recommendation**

- Use `statistical_association` when the edge directly represents a statistical
  result.
- Use `data_analysis_pipeline` when an analysis workflow computes that result.
- Use `computational_model` when a model or rule system generates a broader
  conclusion from evidence, even if the evidence includes statistics.
- Reassess ICEES metadata and document why its correlation edges are
  `knowledge_assertion` if that choice is retained.
- Reassess whether GeneticsKP edges are direct study results or model-generated
  conclusions. The answer should determine agent type.

**Status:** Provisional pending source-pipeline review. ICEES is a
high-confidence inconsistency candidate.

### V03 Affects versus regulates

**Observed practice**

- CTD, DGIdb, DrugCentral, ChEMBL, and TTD predominantly represent
  chemical-to-gene or chemical-to-protein perturbations with `affects`.
- GTOPDB documents both `affects` and `regulates` for chemical-to-protein
  relationships and notes that endogenous status may determine the choice.
- SIGNOR uses `regulates` for gene, protein, and small-molecule-group subjects,
  but `affects` for chemical or drug subjects.

**Model interpretation**

Biolink describes `regulates` as an evolved biological control relationship and
explicitly distinguishes it from exogenous or environmental chemical effects,
for which `affects` or an interaction predicate is preferred.

**Recommendation**

- Use `regulates` for explicit endogenous or biological control relationships.
- Use `affects` for an exogenous chemical perturbation of a gene, protein,
  process, or property.
- Do not infer `regulates` from positive or negative direction alone.
- If source endogenous status controls the mapping, record that decision field
  in the RIG and test both branches.

**Status:** Provisional at the small-molecule/endogenous boundary; otherwise the
recommendation follows current model language.

### V04 Bare and qualified affects

**Observed practice**

- CTD adds qualified `causes` when direction is available and can emit bare
  `affects` when direction is absent.
- DGIdb, TTD, and DrugCentral map specific interaction types to `affects` plus
  causal, aspect, and direction qualifiers.
- Drug Repurposing Hub emits bare `affects`.
- SemMedDB preserves causal/aspect/direction patterns for relations such as
  stimulates, inhibits, and augments, while other effect relationships can
  remain less specific.

**Interpretation**

This variation is often intentional. A bare effect and a directional causal
effect are different claims. The presence of a source verb may support one or
more qualifiers, but not necessarily all of them.

**Recommendation**

- Add `qualified_predicate: causes` only when the source asserts causality.
- Add object aspect and direction independently according to source support.
- Use bare `affects` when the source gives only a generic effect.
- Do not manufacture `activity_or_abundance` simply to complete a template.

**Status:** Intentional when source semantics differ. Mapping tables should make
the distinction explicit.

### V05 Physical interaction specificity

**Observed practice**

| Ingest | Current pattern |
| --- | --- |
| BindingDB | `directly_physically_interacts_with` |
| CTD binding | `directly_physically_interacts_with` |
| ChEMBL | Direct physical and generic interaction patterns |
| IntAct | PSI-MI direct-interaction terms can map to `physically_interacts_with` |
| SIGNOR | Code emits `directly_physically_interacts_with` when the source marks an interaction direct; the RIG contains an invalid shortened spelling |

**Recommendation**

- Preserve direct binding or direct contact as
  `directly_physically_interacts_with`.
- Use `physically_interacts_with` when physical contact is supported but
  directness is not.
- Use `interacts_with` only when interaction type is genuinely unresolved.
- Revisit IntAct's mapping of direct-interaction terms to the weaker physical
  predicate.
- Correct the SIGNOR RIG spelling.

**Status:** Provisional for IntAct pending review of the exact PSI-MI term
semantics. The SIGNOR RIG spelling is a defect.

### V06 Treatment evidence and predicates

**Observed practice**

- TTD distinguishes established treatment, studied treatment, preclinical
  trials, and clinical trials.
- CureID uses `applied_to_treat` for reported interventions.
- CTD and PubTator use
  `treats_or_applied_or_studied_to_treat` where source semantics are broad or
  text-mined.
- DrugCentral uses specific predicates for treatment, prevention, diagnosis,
  and contraindication.
- DAKP maps text-mined clinical relationships to several treatment and
  contraindication predicates.

**Recommendation**

Retain the differentiated practice. Establish a source-specific evidence table
before mapping to `treats`. Case reports, trial records, predictions, and
text-mined mentions should not be promoted to established treatment. Use the
broad catch-all only when the source itself collapses the relevant meanings.

**Status:** Mostly intentional. DAKP and other text-mined mappings merit a
source-semantic review to ensure no evidence upgrade occurs.

### V07 Adverse events versus side effects

**Observed practice**

- SIDER emits `has_side_effect`.
- CureID emits `has_adverse_event`.

**Interpretation**

This is not necessarily inconsistent. An adverse event is an untoward occurrence
during treatment and need not be causal. A side effect is a characteristic or
predictable secondary effect.

**Recommendation**

Retain separate predicates when the sources have these distinct evidence
models. Document whether causality is asserted, suspected, or not required.

**Status:** Intentional.

### V08 Node category granularity

**Observed practice**

- Chemical nodes appear as `ChemicalEntity`, `SmallMolecule`, `Drug`, and
  mixture categories across ingests.
- Disease and phenotype inputs sometimes use the broad
  `DiseaseOrPhenotypicFeature`.
- Anatomy mappings range from broad `AnatomicalEntity` to concrete cell,
  component, and gross-anatomy classes.
- Some RIG values are unprefixed or use structures not accepted by the RIG
  schema.

**Recommendation**

Treat these as working input categories, not definitive node types.
Normalization is authoritative. Use a broad category in the correct family and
refine it only when refinement is needed to select the predicate, orientation,
or association class. Do not make close pre-normalization category differences
a review priority.

RIG term-formatting defects remain conformance issues even when the underlying
category granularity is not important.

**Status:** Low-significance operational variation.

### V09 Gene versus protein referents

**Observed practice**

- DISEASES records using ENSP identifiers are emitted as `Protein`, while its
  RIG permits both gene and protein subjects.
- BindingDB primarily models protein targets.
- DGIdb primarily models gene targets.
- TTD supports both gene and protein target categories.

**Recommendation**

Do not spend substantial effort resolving gene versus protein before
normalization unless it changes the intended relationship or is required by the
association model. A broad gene-or-gene-product-compatible working
representation is acceptable when normalization can resolve the identifier.

**Status:** Usually low-significance operational variation.

### V10 HPOA gene-phenotype code and RIG disagreement

**Observed practice**

The HPOA RIG describes gene-to-phenotype edges with `has_phenotype`. The
implementation emits `associated_with` with qualified `causes` and a
`genetic_variant_form` subject qualifier.

These are not equivalent:

- `has_phenotype` represents possession or manifestation.
- Qualified `associated_with` represents a variant-form causal claim.

**Recommendation**

Resolve this edge family according to the actual derivation:

- If HPOA directly reports that a gene, genotype, or allele has an observed
  phenotype, use `has_phenotype`.
- If the edge represents a variant-level causal assertion, use the qualified
  causal association pattern.
- If the ingest derives gene-to-phenotype by composing gene-disease and
  disease-phenotype assertions, document it as an ingest-generated inference
  and assign knowledge metadata accordingly.

Until the derivation is confirmed, the current code pattern is the provisional
recommendation because it records more of the claimed causal semantics, but the
RIG must not continue to describe a different edge.

**Status:** Code/RIG mismatch requiring source and derivation review.

### V11 Association class and model-version gaps

**Observed practice**

- GeneticsKP uses generic `Association` because its intended
  `genetically_associated_with` predicate is not accepted by the narrower typed
  predicate enum used in code.
- CTD under Biolink 4.4.2 uses generic `Association` for chemical-gene
  sensitivity edges because a suitable association class was unavailable.
- Biolink 4.4.3 adds `ChemicalGeneSensitivityAssociation`.
- Biolink 4.4.3 also adds `DiseaseToDiseaseAssociation`.

**Recommendation**

- Upgrade and migrate the CTD sensitivity edge to
  `ChemicalGeneSensitivityAssociation` after compatibility testing.
- Use the narrowest valid association class for new mappings.
- Keep a correct predicate in a generic association rather than substituting an
  incorrect predicate solely to satisfy a typed constructor.
- Document every generic fallback with the model version and intended
  replacement.

**Status:** Model gap or drift. The CTD fallback has a clear migration path in
4.4.3. The genetic-association enum tension remains.

### V12 RIG schema conformance

Running the source repository's RIG validation workflow against the current RIG
schema produced this baseline:

- 9 RIGs passed.
- 23 RIGs failed.
- 32 RIGs were checked.

Passing RIGs:

`alliance`, `ctd`, `ctkp`, `dgidb`, `diseases`, `gene2phenotype`,
`geneticskp`, `go_cam`, and `ttd`.

Failing RIGs:

`bgee`, `bindingdb`, `chembl`, `cohd`, `cureid`, `dakp`, `drug_rep_hub`,
`drugcentral`, `goa`, `gtopdb`, `hpoa`, `icees`, `intact`, `ncbi_gene`,
`panther`, `pathbank`, `pubtator`, `semmeddb`, `sider`, `signor`, `string`,
`tmkp`, and `ubergraph`.

Failure patterns include:

- Missing required provenance fields.
- Singular versus plural field-name drift.
- Null values where strings or lists are required.
- Non-schema custom fields.
- Predicate or category values represented as maps instead of strings.
- Unprefixed or invalid Biolink terms.
- YAML values whose parsed type differs from the intended string.

This count is a structural documentation baseline, not a claim that 23 ingests
have incorrect semantics. Some RIGs contain useful intent that no longer fits
the current schema.

**Recommendation**

Repair conformance in small, source-reviewed batches. Do not make a RIG validate
by deleting semantic detail. Extend the RIG schema deliberately when recurring
information has no supported field.

**Status:** Conformance issue.

### V13 Additional RIG and code defects

High-confidence examples found during the comparison:

- The SIGNOR RIG uses `biolink:directly_physically_interacts` in an active
  mapping, while the valid predicate and implementation use
  `biolink:directly_physically_interacts_with`.
- The Bgee RIG represents a predicate as a nested mapping rather than the string
  required by the RIG schema.
- The COHD RIG uses `subject` where the schema expects category fields.
- The CureID RIG uses `node_categories` where the schema expects
  `node_category`.
- Several RIGs omit required primary-source declarations.

**Recommendation**

Correct clear spelling and field-shape defects first. For semantic disagreements,
review source documentation and implementation together rather than assuming
the code or RIG is authoritative.

**Status:** Code/RIG mismatch and conformance issue.

### V14 Pre- versus post-normalization categories

**Observed practice**

The RIG template notes that assigned categories are pre-normalization and may
change downstream. This is expected: normalization is the definitive source of
node identifiers and categories.

**Recommendation**

- Require only a workable pre-normalization category in the correct broad
  family.
- Refine the ingest category when predicate choice, edge orientation, or
  association construction depends on it.
- Evaluate definitive category quality after normalization.
- Do not treat differences among nearby pre-normalization categories as
  substantive ingest variation.

**Status:** Established workflow clarification, not a semantic defect.

### V15 Provenance roles

**Observed practice**

RIGs and implementations vary in how completely they distinguish the resource
that asserted a claim, upstream evidence providers, and the ingest or
aggregation layer. RIG validation also finds missing primary-source fields.

**Recommendation**

- Assign `primary_knowledge_source` to the resource responsible for the final
  assertion.
- Assign `supporting_data_source` to upstream evidence resources.
- Assign `aggregator_knowledge_source` to resources that collect, transform, or
  republish assertions.
- Do not make the ingest repository primary merely because it emits the edge.
- Preserve publications, evidence codes, original predicates, and stable source
  records.

**Status:** Provisional across sources because assertion responsibility can be
source-specific.

### V16 Negated assertions

**Observed practice**

- Gene2Phenotype filters limited, disputed, and refuted records. This is
  compliant, although its RIG incorrectly presents future negation ingestion as
  an option.
- IntAct excludes negative interactions.
- GOA deliberately retains `NOT` annotations and emits `negated=True`. Its
  README, RIG, implementation, and tests encode this behavior.
- HPOA converts a source `NOT` qualifier to `negated=True`. Its RIG lists
  `negated` as an emitted edge property, and its tests expect a negated edge.
- The SemMedDB preprocessed input removes the source negation field, so the
  ingest cannot independently verify that negated statements were filtered
  upstream.

**Recommendation**

- Translator does not ingest negated edges. Filter negated source records before
  association construction.
- Remove negated-edge emission and corresponding RIG/test expectations from GOA
  and HPOA.
- Remove the Gene2Phenotype future consideration about ingesting negated
  records unless the Translator-wide agreement changes.
- Require an upstream guarantee that SemMedDB negated rows were removed, or
  restore enough source information to filter them in this ingest.
- Tests must assert that negated input produces no edge.

**Status:** GOA and HPOA are out of compliance. Gene2Phenotype and IntAct use
the required filtering pattern. SemMedDB has an input-contract verification
gap.

### V17 Source assertions versus derived edges

**Observed practice**

Some ingests perform direct field-to-edge translation. Others combine records,
interpret source rules, infer a broader relationship, or derive new edges from
multiple source assertions.

**Risk**

Copying the evidence source's knowledge metadata onto a newly inferred edge can
misrepresent who or what generated the final statement.

**Recommendation**

- For direct mappings, describe the source assertion and its production method.
- For composed or rule-derived mappings, preserve source evidence but classify
  the final edge as an ingest-generated inference.
- Use `computational_model`, `logical_entailment`, or `prediction` as appropriate
  rather than retaining direct-observation or direct-analysis metadata.
- Record the rule or derivation in the RIG and tests.

**Status:** Intentional variation with metadata risk.

### V18 GO biological-process predicate drift

**Observed practice**

- GOA maps both the source relation `involved_in` and the default biological
  process aspect to `biolink:involved_in`.
- GOA tests require that emitted value.
- The GOA RIG notes that normalization generalizes these edges to `related_to`
  because there is no direct current predicate mapping.
- The alternate Panther RIG uses `biolink:actively_involved_in`.

**Model interpretation**

Biolink 4.4.3 defines `actively_involved_in` as the canonical predicate and
lists "involved in" as an alias. It does not define
`biolink:involved_in` as a predicate CURIE.

**Recommendation**

- Map the source relation label `involved_in` to
  `biolink:actively_involved_in`.
- Preserve the more specific `acts_upstream_of` variants when supplied.
- Update GOA code, RIG, and tests together.
- Recheck downstream normalization after the change; it should not need to
  degrade a valid canonical predicate to `related_to`.

**Status:** Model drift and conformance issue with a clear migration target.

## Priority follow-up

### High priority

1. Remove negated-edge emission from GOA and HPOA and align their RIGs and
   tests with the Translator filtering rule.
2. Reconcile the HPOA gene-to-phenotype RIG and implementation.
3. Correct the invalid SIGNOR direct-interaction predicate in the RIG.
4. Replace GOA `biolink:involved_in` with
   `biolink:actively_involved_in`.
5. Review ICEES knowledge level and agent type for correlation edges.
6. Decide whether GeneticsKP reports direct statistical results or
   model-generated conclusions for agent-type assignment.
7. Plan the Biolink 4.4.3 upgrade and CTD sensitivity-association migration.

### Medium priority

1. Review IntAct direct-interaction mappings for lost specificity.
2. Review GTOPDB and SIGNOR small-molecule `regulates` mappings against
   endogenous status.
3. Review text-mined treatment mappings for evidence-strength upgrades.
4. Repair RIG schema conformance in source-reviewed batches.

### Ongoing

1. Require code, RIG, and tests to express the same SPOQ pattern.
2. Record each generic association fallback with a model version and migration
   target.
3. Add representative validation for qualifiers, knowledge level, agent type,
   provenance, and normalized categories.
4. Update this audit when a variation is resolved rather than deleting its
   history.
