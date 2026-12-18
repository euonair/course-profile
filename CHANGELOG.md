# Changelog

## 0.9.8 — 9 December 2026

Outcome categories (report v24, Annex A.6). Element A02 is renamed from outcome competence category to outcome category, with the property `euonair:outcomeCategory` (was `euonair:competenceCategory`) and at most one category per outcome. Its values are categories from open lists referenced by IRI: the EQF categories (`euvoc:eqf-category/`, the values of the former `euvoc:competence-category/`), the German DQR categories (`euvoc:dqr-category/`), the Polish PRK categories (`euvoc:prk-category/`) or an institution's own list. Each list states how its categories correspond to the EQF categories, where a correspondence exists. New files: `vocab/outcome-categories.jsonld` (the three lists as `DefinedTermSet` and SKOS concept schemes) and `vocab/outcome-category-template.jsonld`. The JSON Schema and the SHACL shapes check categories as IRIs and require a category described in the record to name its list. Full example: DQR categories and British spelling (tokenisation). The JSON Schema also accepts cognitive levels as full IRIs. Element list: the approval date of R10 (`dcterms:dateAccepted`) is named, "ECTS share" is removed from C15 (no property), and the approximate mapping of R13 to `isBasedOn` is removed. Validator with tests of the published category lists. The vocabulary page is also kept under `profile/0.9/vocab/`. Review of report v24: the JSON Schema accepts `euonair:none` also as a full IRI, the JSON Schema and the SHACL shapes require a permission level and a disclosure requirement in every course-level policy and assessment condition, and the vocabulary page states the revised definitions of `scaffolding-only`, `required`, `guided`, `detailed-log` and `verify-and-be-able-to-explain`. Full example: the course rule also permits summarisation, language editing and translation, the mini-projects exclude AI-written submitted code, and the placeholder ESCO IRI is removed. Core-level example: generation method `ai-assisted`. Learning guidance per outcome (report v24, Section 6.5, Annex C.2): new optional element A22 with the property `euonair:aiLearningGuidance` on a learning outcome and the class `euonair:AiLearningGuidance`. It states which AI use serves learning the outcome during study and preparation (permission level, purposes, interaction-mode hint, verification expectation, note), does not apply to assessed work and takes no disclosure, input of course materials, tools, institutional policy or gates, which stay with the course rule (precedence rule 11). The JSON Schema and the SHACL shapes require a permission level and reject the excluded properties. Full example: learning guidance for LO1 and LO5. Rules for learning guidance refined after review (report v26). Before the gate of a gated course rule, a purpose is allowed for study directed at an outcome only if both the rule before the gate and the guidance allow it. For several outcomes, the strictest verification expectation applies. The guidance of the specification takes precedence over a course rule of the offering (scope outweighs timing), and guidance counts only in an authoritative record (rules 2, 6, 11). The element definition of A22 names the assessment AI class among the excluded attributes. Validator: 94 tests. Until version 1.0, 0.9.x releases may still contain changes that are not backward compatible. The IRIs under `euvoc:competence-category/` are no longer defined.

## 0.9.7 — 1 November 2026

Links to programme-level goals (report v22, Section 6.7). A03 names programme outcomes, competency goals or learning objectives as targets. Optional `euonair:assessmentPointFor` in the programme placement (X30), optional `euonair:rubric` links per assessment component (A06) and optional `euonair:permittedAids` per assessment component (C15). Full example: permitted aids of the oral examination, a rubric link and an assessment point. JSON Schema accepts the two new optional properties of assessment components. Value lists and context are unchanged.

## 0.9.6 — 1 November 2026

Element list and website: the definition of C13 (learning outcomes) states that learning objectives written as statements of what students can do are recorded there. Nothing else changed.

## 0.9.5 — 31 October 2026

Full example: the German title of the course is "Natural Language Processing", as German programmes commonly use the English title. Nothing else changed.

## 0.9.4 — 31 October 2026

Decisions on the review of report v20. Full example: the AI condition of the team mini-projects states that the team selects and justifies the metrics, interprets the results and makes the release decision itself (note and new assessment criteria). JSON Schema and SHACL shapes require `schemaVersion` on the course unit (R02 is mandatory). Element list: curriculum positions outside a semester calendar are stated in the content description (X30, D07), reviewed and approved translations may be approved language versions (A.0, R14), approved accommodations remain under the institution's authority (precedence rule 7). Value lists and context are unchanged.

## 0.9.3 — 31 October 2026

Corrections after the review of report v20. Workbook: expectation codes E1–E4 in the candidate fields (were A1–A4) and a note on the inferred E3 link of F53. Descriptive SHACL shapes (severity Warning or Info) for properties that Annex A names but the shapes lacked: `copyrightHolder`, `copyrightNotice`, `dcterms:dateCopyrighted` (A13), `euonair:synchronicity`, `euonair:pace` (X32), `courseMode` and `euonair:synchronicity` on the offering (O01). Sub-properties of programme placement (X30) and recognition decisions (X19) are listed as `euonair:` terms. Full example: accessibility summary as a language-tagged string. Website: status of each value scheme on the vocabulary page, citation, `CITATION.cff`, and `profile/0.9/` described as following the current 0.9.x release (each release is a git tag). Value lists, context and JSON Schema are unchanged.

## 0.9.2 — 31 October 2026

Wording of the element definitions, conventions and AI-use rules on the website and in the element list aligned with report v20 (cognitive level and competence category stated as closed lists, expectation codes E1–E4 in the element evidence, clearer precedence rules, revised definition of `ai-free` on the vocabulary page). Value lists, context, schema, shapes and examples are unchanged.

## 0.9.1 — 30 October 2026

Full example record only: the AI condition of the team mini-projects now sets a guided interaction hint and names the outcomes its exclusion of AI-written submitted text protects (LO4, LO5). Vocabulary, context, schema and shapes are unchanged. Profile IRIs stay at version 0.9.

## 0.9 — 2026

First public release, published with EUonAIR Milestone MS10 *AI-Ready Course Descriptions*: 78 elements in four tiers, JSON-LD context, JSON Schema for the core, SHACL shapes, two example records and seed vocabularies.
