# SPECIFICATION: Sustainable Product Innovation Decision-Support Tool

> **Purpose of this document:** define *what the system does* precisely enough that two
different people (or two different AI agents) would build roughly the same thing.
> **Input:** a Draft `CONCEPT-IDEA.md`.
> **Output:** the source of truth for `PLAN.md` and `BACKLOG.md`.
> **Rule:** describe behaviour, data, and rules — not implementation details you have not decided yet.

| Field | Value |
| --- | --- |
| Status | Draft — revised; pending approval |
| Concept doc | [CONCEPT-IDEA.md](./CONCEPT-IDEA.md) |
| Author | |
| Reviewer(s) | |
| Version | 0.1.0 |
| Last updated | 2026-11-04 |

---

## 1. Summary

The Sustainable Product Innovation Decision-Support Tool is a free, interactive proof-of-concept for beauty and personal care teams that need to compare sustainable product ideas. It organizes available evidence about consumer demand, estimated profitability, competitor positioning, and environmental indicators so teams can identify trade-offs, inspect supporting evidence, and prioritize concepts for further testing.

The prototype does not predict sales with a custom model, perform a full life-cycle assessment, or make commercial guarantees. It uses transparent criteria, openly documented sources, and visible limitations to support research rather than replace professional judgment.

## 2. Goals and non-goals

**Goals (v1 must achieve):**

1. A researcher can create, save, review, edit, and compare beauty and personal care product concepts.
2. Every concept evaluation shows consumer demand, competitor positioning, estimated profitability, and environmental indicators on one concept view.
3. Each criterion is presented with evidence, confidence, and limitations so recommendations remain interpretable rather than definitive.
4. The prototype shall document five public-data beauty and personal care concepts using eligible public sources, compare at least two concepts, and export or capture results for research analysis; ten concepts are an optional stretch target.
5. The research compares AI-assisted and manual evaluations using the same data and records differences in accuracy, usefulness, limitations, and responsible AI considerations.
6. The dashboard provides transparent research observations without claiming that an AI recommendation proves commercial success.
7. The prototype and its required data sources remain within a $0 budget and free resources.

**Non-goals (explicitly not in v1):**

1. No paid, live, real-time, or proprietary market-data integrations.
2. No custom sales-prediction model or guarantee that a concept will sell.
3. No full life-cycle assessment, exact product carbon footprint, formulation, packaging design, or manufacturing specification.
4. No commercial product launch, customer acquisition, team accounts, collaboration service, proprietary-system integration, or enterprise security.
5. No required support for categories outside beauty and personal care. Another category is only an optional stretch goal.

## 3. Users and permissions

For Version 1 there is one local prototype operator/researcher role. No sign-in is included.

| Role | Can do | Cannot do |
| --- | --- | --- |
| Prototype researcher (no sign-in) | Create and edit concepts; enter evidence; run a supported AI-assisted assessment; compare concepts; export saved results; delete concepts | Manage other users, connect paid services, deploy multi-user collaboration, or claim confirmed commercial predictions |
| External reader with a link or local copy | Read information they can access in exported output | Edit concepts in the prototype or access unsaved data |
| Admin / owner | None separate from the prototype researcher | — |

Permission behavior applies to a local prototype session. Public deployment is intentionally open and unauthenticated. Browser-local records are not confidential because another person using the browser profile, browser data, or repository deployment may gain access.

## 4. User stories

| ID | Story | Priority |
| --- | --- | --- |
| US-01 | As a prototype researcher, I want to create a structured sustainable product concept, so that I can evaluate it consistently. | Must |
| US-02 | As a prototype researcher, I want to enter or review consumer-demand evidence, so that I can assess likely customer interest without treating survey intent as a confirmed sale. | Must |
| US-03 | As a prototype researcher, I want to compare competitive positioning, estimated profitability, and sustainability indicators, so that I can see commercial and environmental trade-offs together. | Must |
| US-04 | As a prototype researcher, I want the prototype to show its supporting sources and uncertainty, so that I can judge whether an assessment is reliable. | Must |
| US-05 | As a prototype researcher, I want to compare two or more concepts side by side, so that I can prioritize which concepts deserve further testing. | Must |
| US-06 | As a prototype researcher, I want to export or download the concept evidence and comparison, so that I can share and analyze it during my research. | Should |
| US-07 | As a prototype researcher, I want the system to adapt the same evaluation structure to another FMCG category later, so that the approach can be tested beyond beauty and personal care. | Could |
| US-08 | As a research lead, I want to compare AI-assisted and manual evaluations on the same public product data, so that I can document accuracy, usefulness, limitations, and responsible AI considerations. | Must |

## 5. Functional requirements

| ID | Requirement | Story | Acceptance criteria |
| --- | --- | --- | --- |
| FR-01 | The system shall let the local prototype researcher create a beauty or personal care concept by entering its required identity, description, and category fields. | US-01 | Given the researcher has opened the new-concept screen, when they enter the required fields and save, then the concept is added to the concept library and opens on its detail page. Given any required field is blank, when they save, then the form identifies the missing field and does not create a concept. |
| FR-02 | The system shall allow a saved concept to be viewed and edited. | US-01 | Given a saved concept exists, when the researcher opens it and selects Edit, then the current values appear in the form. Given the researcher changes a field and saves, when the save succeeds, then the concept detail page shows the new value. Given a required field is cleared, when save is attempted, then the field error is shown and no change is saved. |
| FR-03 | The system shall allow a saved concept to be deleted only after confirmation. | US-01 | Given a saved concept exists, when the researcher selects Delete and confirms, then the concept and its associated evaluations, scores, and evidence references are removed. Given the researcher cancels confirmation, then the concept remains unchanged. |
| FR-04 | The system shall record consumer-demand evidence for a concept, including source, source type, observed measure, summary, and confidence. | US-02 | Given a concept is open, when the researcher adds a demand-evidence item with required evidence fields, then the item appears under Consumer demand. Given required evidence fields are missing, when save is attempted, then the item is not added and the missing fields are identified. |
| FR-05 | The system shall prohibit treatment of an expressed consumer preference or survey intention as a confirmed purchase. | US-02 | Given an evidence item contains a consumer-intention measure, when it is shown in consumer demand, then the interface labels it as stated intention or willingness and displays a limitation stating it does not confirm purchase behavior. Given historical purchase outcome data is present, when it is shown, then it is displayed separately from stated intention. |
| FR-06 | The system shall record an evidence item only with its source reference and plain-language limitations. | US-04 | Given a researcher supplies evidence, when they save a source reference without required limitations, then the system blocks saving and asks for them. Given a saved evidence item is opened, then its URL or citation, publication date or capture date if available, summary, source type, confidence, and limitations are visible. |
| FR-07 | The system shall let a researcher enter an estimated profitability assessment with the available cost inputs, expected price, and source limitations. | US-03 | Given a concept is open, when the researcher enters expected price, estimated unit cost, and supporting notes, then a commercial assessment is saved. Given required commercial fields are missing, when save is attempted, then the form identifies them and does not save the incomplete assessment. Given inputs are unavailable, then the system displays the profit assessment as not estimated and does not present a misleading result. |
| FR-08 | The system shall let a researcher record available competitor information for a concept. | US-03 | Given a concept is open, when the researcher adds a competitor product, name, positioning summary, price when known, differentiator, and source limitation, then the competitor appears in the concept detail. Given required competitor fields are missing, when save is attempted, then the item is not added. |
| FR-09 | The system shall let a researcher record sustainability indicators and their limitations without presenting them as a complete life-cycle assessment. | US-03 | Given a concept is open, when the researcher records available indicators, source, and limitation, then the indicators appear under Sustainability with the wording “Partial indicator evidence, not a life-cycle assessment.” Given required environmental fields or limitations are missing, when save is attempted, then the item is not saved. |
| FR-10 | The system shall present consumer demand, profitability, competitor positioning, and sustainability in every concept detail view. | US-03 | Given a concept exists, when the researcher opens its detail page, then four labeled sections—Consumer demand, Profitability, Competitor positioning, and Sustainability—are visible and show saved data or each section's empty state. |
| FR-11 | The system shall support an AI-assisted structured synthesis based only on evidence already stored for the concept. | US-04 | Given at least one evidence item exists in each of four evaluation dimensions, when the researcher requests a synthesis, then the system produces a visible summary that identifies supporting evidence, trade-offs, limitations, and unverified claims. Given any dimension has no evidence, when synthesis is requested, then the system reports the missing dimensions and does not invent a score or recommendation. |
| FR-12 | The system shall assign an assessment status for each dimension and show unknown status when evidence is insufficient. | US-02 | Given evidence is available, when the researcher saves an assessment status and rationale, then it appears in the concept detail. Given required inputs are absent, then status is displayed as Not assessed rather than favorable or unfavorable. |
| FR-13 | The system shall allow comparison of two or more saved concepts. | US-05 | Given at least two concepts are saved, when the researcher selects two concepts and starts a comparison, then the comparison displays the four required dimensions, known evidence, and limitations for both concepts side by side. Given fewer than two concepts exist, when comparison is requested, then the system explains that at least two concepts are required. |
| FR-14 | The system shall prevent a comparison from converting weak or missing evidence into a winner. | US-05 | Given two concepts have unequal or missing evidence, when the comparison is shown, then missing evidence is labeled and no overall winner is assigned unless all required evidence and limitations are present for the concepts. Given the researcher selects the same concept twice, when compare is requested, then the system asks them to choose different concepts. |
| FR-15 | The dashboard shall summarize how many concepts exist and how many sections are complete. | US-01 | Given concepts are saved, when the dashboard loads, then it shows concept count and completion counts by concept. Given no concepts exist, then the empty state appears as specified in Section 6.1. |
| FR-16 | The system shall export the selected concept or comparison in a portable text-based format with evidence references and limitations. | US-06 | Given one concept or a comparison is visible, when the researcher chooses Export, then a downloadable file contains the concept name and dimensions, evidence summaries, source references, limitations, and a disclaimer that results are not purchase predictions. Given export generation fails, when the researcher remains on the screen, then the system displays an error and leaves the current data unchanged. |
| FR-17 | The system shall allow optional scaling to an additional category without changing the required v1 beauty and personal care flow. | US-07 | Given beauty and personal care concepts exist, when category support is added, then existing concepts remain unchanged and the new category uses the same evidence and trade-off structure. If the optional category is not implemented, the category list remains beauty and personal care and this requirement is not part of v1 acceptance. |
| FR-18 | The system shall support reproducible research evaluations based on publicly available beauty and personal care product data. | US-08 | Given a concept has a public source reference and saved evidence, when the researcher records the evaluation method and data used, then the research record identifies the concept, source references, capture date, method, and evidence available. Given a source is unavailable or proprietary, then the concept cannot be marked as supported by public-data evidence. |
| FR-19 | The system shall record separate manual and AI-assisted evaluation results for the same concept and evidence set. | US-08 | Given equivalent public evidence is available, when the researcher records a manual result and requests or records an AI-assisted result, then each method stores its own method description, timestamp, result, limitations, and usefulness observation. Given independently verifiable public reference data exists, when accuracy is recorded, then the comparison stores the observed accuracy; otherwise it stores the exact value `No ground truth available`. Given either result's required research fields are missing, then the system does not mark the comparison as complete. |
| FR-20 | The system shall export the research comparison without mixing manual and AI-assisted results together. | US-08 | Given manual and AI-assisted evaluations exist, when the researcher exports the research record, then the output labels each method separately, records observed differences, limitations, evidence gaps, and responsible AI considerations, and states that the comparison is exploratory research rather than a commercial validation. |

Every user-story priority in the template should be treated as scope by priority; every `Must` story maps to at least one functional requirement above.

## 6. Screens / interface

### 6.1 Dashboard / Concept library

- **Purpose:** Orient the researcher and access saved concepts.
- **Key elements:** Concept count; concepts and their names; category; date last updated; completion status for the four dimensions; primary action to create a concept.
- **Actions available:** Create, open, select for comparison, export when supported, delete after confirmation.
- **Permissions:** Prototype researcher can view and manage concepts. External readers can only read exported or otherwise shared static output, not this local screen.
- **Empty state:** “No concepts yet. Create a beauty or personal care concept to begin.” A single Create Concept action is visible; no synthesized recommendation is shown.
- **Error state:** If saved concepts cannot be loaded, show “Concepts could not be loaded” with Retry and Export if possible. Do not present stale cached concepts as current after a failed load. If localStorage is unavailable or full, preserve the form input and explain that browser-local data cannot be saved; previously exported files remain the only recovery path.

### 6.2 New / edit concept

- **Purpose:** Capture the identity and basic scope of an innovation.
- **Key elements:** Name, category, short description, sustainability objective, innovation type, and notes. Required fields are name, category, and description. Category options are beauty and personal care for v1.
- **Actions available:** Save, cancel, and delete only from an existing concept edit view after confirmation.
- **Permissions:** Only the prototype researcher may save changes; external readers cannot access edit controls.
- **Empty state:** Required fields are blank and labeled; a neutral illustration or text explains each required field. No example fact is inserted automatically.
- **Error state:** Inline errors identify missing or invalid fields. If saving fails, preserve entered values and show a retryable save error.

### 6.3 Concept detail

- **Purpose:** Present all available evidence and trade-offs for one concept.
- **Key elements:** Concept summary; Consumer demand; Profitability; Competitor positioning; Sustainability; evidence lists; assessment status; uncertainty and limitations; AI-assisted synthesis when requested.
- **Actions available:** Edit concept; add/edit/delete evidence; request synthesis; compare; export.
- **Permissions:** Prototype researcher may edit and request synthesis. External reader sees only an exported static copy.
- **Empty state:** If no evidence exists, each required dimension says “Not assessed yet” and offers an Add evidence action. A synthesis is unavailable until supported evidence exists in all four dimensions.
- **Error state:** If an evidence source or synthesis cannot be loaded, preserve saved content and show the affected section's retry action. Do not silently mark the concept as assessed.

### 6.4 Evidence / assessment editor

- **Purpose:** Add structured evidence to one of the four dimensions.
- **Key elements:** Dimension; source reference; source type; observed measure; summary; confidence; publication or capture date when available; limitations; assessment status and rationale.
- **Actions available:** Save, cancel, edit, delete evidence, add another item.
- **Permissions:** Prototype researcher only.
- **Empty state:** “No evidence in this dimension.” Required fields are visibly marked; no defaults imply evidence quality.
- **Error state:** Inline validation identifies missing fields, and failed saves preserve input. If an external source cannot be accessed, saving manually entered citation details remains possible only with an identified limitation.

### 6.5 Comparison

- **Purpose:** Compare sustainable product concepts across commercial and environmental dimensions.
- **Key elements:** Selected concept names; four required dimension rows; evidence summaries; completeness indicators; source limitations; optional researcher notes.
- **Actions available:** Select concepts, remove a concept, compare, export, and open an individual concept.
- **Permissions:** Prototype researcher can create comparisons. External readers receive only intentionally exported static output; the deployed application does not promise private content or server-side access control.
- **Empty state:** If no concept is selected, prompt the researcher to select at least two concepts and explain that only concepts with comparable evidence can be meaningfully examined.
- **Error state:** If a selected concept fails to load, identify it and remove or retry it without changing other selections. If export is unavailable, keep the comparison on screen and show a retryable error.

### 6.6 Research comparison

- **Purpose:** Document and review a manual-versus-AI evaluation on one common public-data evidence set.
- **Key elements:** Concept; public source references; evidence capture date; separate manual method, timestamp, result, limitations, and usefulness observation; separate AI-assisted method, timestamp, result, limitations, and usefulness observation; accuracy observation; responsible AI notes.
- **Actions available:** Record a manual result; record or request an AI-assisted result; edit comparison fields; save; export; return to the concept.
- **Permissions:** Prototype researcher can create and edit the comparison. Optional professor or industry-professional feedback may be kept as separate qualitative notes, but the prototype does not require accounts or shared editing. Qualitative feedback may not support claims about accuracy, prediction quality, or commercial viability.
- **Empty state:** “No research comparison yet. Confirm that common public evidence is available before recording manual and AI-assisted results.”
- **Error state:** If one method cannot be completed or saved, clearly mark that method as incomplete and preserve the other result. Do not mark accuracy or completion as established.

### 6.7 Research notes / export preview

- **Purpose:** Give the researcher a reviewable record of what the prototype found.
- **Key elements:** Selected concept or comparison; source references; limitations; time of export; research disclaimer.
- **Actions available:** Download export, return to source screen, print a simple document if supported by the environment.
- **Permissions:** Prototype researcher may export; external readers only read the output shared with them.
- **Empty state:** Export preview is unavailable until at least one concept has basic identity data. Explain how to create or select a concept.
- **Error state:** Show that the export could not be generated and retain the source screen data.

## 7. Data model

### Entity: Concept

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique identifier used by every linked record. |
| name | string | yes | Displayed concept name. |
| category | string | yes | Beauty and personal care in Version 1. |
| description | string | yes | Plain-language concept description. |
| sustainability_objective | string | no | Intended sustainability benefit. |
| innovation_type | string | no | Packaging, ingredient, formulation, or another descriptive type. |
| notes | string | no | Researcher context, not evidence. |
| created_at | timestamp | yes | Concept creation time. |
| updated_at | timestamp | yes | Last concept change. |

### Entity: EvidenceItem

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique evidence identifier. |
| concept_id | string | yes | Related Concept. |
| dimension | enum | yes | Consumer demand, profitability, competitor positioning, or sustainability. |
| source_reference | string | yes | URL or citation needed to locate the source. |
| source_type | enum | yes | Public report, public dataset, article, survey, product listing, user research, or other; exact allowed values are open to implementation review. |
| observed_measure | string | yes for measured evidence | Number or named measure reported by the source. |
| summary | string | yes | Plain-language description of what the source shows. |
| publication_or_capture_date | date/string | no | Source publication date or date captured. |
| confidence | enum | yes | High, medium, or low. |
| limitations | string | yes | Explicit limits, gaps, or possible bias. |
| created_at | timestamp | yes | Evidence creation time. |
| updated_at | timestamp | yes | Last evidence change. |

### Entity: Assessment

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique assessment identifier. |
| concept_id | string | yes | Related Concept. |
| dimension | enum | yes | One of the four required concept dimensions. |
| status | enum | yes | Favorable, unfavorable, mixed, or not assessed. |
| rationale | string | yes when assessed | Explains the status using current evidence. |
| evidence_item_ids | string array | no | Evidence items used for this assessment, including when none are used. |
| updated_at | timestamp | yes | Last assessment change. |

### Entity: ProfitabilityEstimate

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique estimate identifier. |
| concept_id | string | yes | Related Concept. |
| expected_price | decimal | no | User-entered expected consumer price. |
| estimated_unit_cost | decimal | no | User-entered expected unit cost. |
| currency | string | no | Currency used by the two estimates. |
| calculation_summary | string | no | Plain-language explanation of what the numbers mean. |
| limitations | string | yes | Required assumptions, missing inputs, and estimate limitations. |
| evidence_item_ids | string array | no | Supporting evidence used by the estimate. |
| updated_at | timestamp | yes | Last estimate change. |

### Entity: Competitor

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique competitor identifier. |
| concept_id | string | yes | Related Concept. |
| name | string | yes | Product or brand offered. |
| positioning_summary | string | yes | Plain-language description of market position. |
| price | decimal | no | Known observed price. |
| currency | string | no | Price currency. |
| differentiator | string | yes | Main difference relevant to the concept. |
| source_reference | string | yes | Public product listing or source. |
| limitations | string | yes | Limitations of the comparison. |
| created_at | timestamp | yes | Record creation time. |
| updated_at | timestamp | yes | Last record change. |

### Entity: SustainabilityIndicator

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique indicator identifier. |
| concept_id | string | yes | Related Concept. |
| indicator | string | yes | Name of the available public indicator. |
| value | string | yes | Indicator result or qualitative finding. |
| unit | string | no | Unit, when numeric. |
| source_reference | string | yes | Public source supporting the indicator. |
| limitations | string | yes | Required statement of scope and uncertainty. |
| created_at | timestamp | yes | Record creation time. |
| updated_at | timestamp | yes | Last record change. |

### Entity: Synthesis

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique synthesis identifier. |
| concept_id | string | yes | Related Concept. |
| summary | string | yes | Plain-language trade-off summary. |
| supporting_evidence_ids | string array | yes | Evidence used in the synthesis. |
| limitations | string | yes | Missing evidence and uncertainty. |
| generated_at | timestamp | yes | Synthesis creation time. |
| status | enum | yes | Current or superseded. |

### Entity: EvaluationComparison

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| id | string | yes | Unique comparison identifier. |
| concept_id | string | yes | Related Concept evaluated under both methods. |
| public_source_references | string array | yes | Public beauty and personal care sources used by both methods. |
| capture_date | date | yes | Date the common evidence set was captured. |
| manual_method | string | yes | Manual evaluation process used. |
| manual_completed_at | timestamp | yes | When the manual evaluation was completed. |
| manual_result | string | yes | Evaluation produced by the manual process using the common evidence. |
| manual_limitations | string | yes | Method, data, and execution limitations observed for manual evaluation. |
| manual_usefulness_observation | string | yes | Researcher's observation of the manual process's usefulness. |
| ai_method | string | yes | AI-assisted evaluation process used. |
| ai_completed_at | timestamp | yes | When the AI-assisted evaluation was completed. |
| ai_result | string | yes | Evaluation produced by the AI-assisted process using the common evidence. |
| ai_limitations | string | yes | Method, data, and execution limitations observed for AI-assisted evaluation. |
| ai_usefulness_observation | string | yes | Researcher's observation of the AI-assisted process's usefulness. |
| accuracy_observation | string | yes | For independently verifiable public reference data, the observed accuracy; otherwise the exact value `No ground truth available`. |
| responsible_ai_notes | string | yes | Bias, source transparency, privacy, overconfidence, and misuse considerations observed. |
| recorded_at | timestamp | yes | Comparison creation time. |

**Relationships:** Concept has many EvidenceItems, Assessments, ProfitabilityEstimates, Competitors, SustainabilityIndicators, Syntheses, and EvaluationComparisons. Concept has at most one current Assessment per dimension; EvidenceItem may support an Assessment, ProfitabilityEstimate, or Synthesis through reference.

**Retention / deletion:** Saved concepts and related records persist for the local prototype session or until deleted. Deleting a concept removes it and all of its related records. Exported files remain wherever the researcher saves them and are not automatically deleted by the prototype. Public deployment does not itself delete browser-local records; clearing browser data, changing profiles, or opening another device requires the documented export and recovery limitations.

## 7A. Evaluation framework and source provenance

Each concept assessment uses four dimensions:

1. **Consumer demand:** the strongest available observed measure, source, confidence, and an explicit limitation distinguishing stated intention from observed behavior.
2. **Commercial feasibility:** expected price and estimated unit cost where available; otherwise mark Profitability as **Not estimated** and retain missing inputs.
3. **Competitive positioning:** identifiable competitor products, their stated positioning, available price, differentiator, source, and limitations.
4. **Environmental sustainability:** available partial indicators and source limitations, always labelled "Partial indicator evidence, not a life-cycle assessment." 

A dimension is **complete** only when its required observed fields, provenance, confidence, and plain-language limitation are present. A dimension is **Not assessed** when evidence is missing or the source cannot be used reproducibly. No overall score or winner may be shown until the required evidence rules for all compared dimensions are met. The interface must keep four fixed output fields per assessment: `observed evidence`, `interpretation`, `source limitations`, and `missing evidence`. `interpretation` is AI-generated only when the source workflow identifies it as AI-generated; otherwise it is researcher-authored. Unverified claims must be visibly labelled rather than treated as facts.

Source eligibility records must cover: source URL or citation; licensing or reuse status; relevant terms or restrictions; collection method; permitted reuse status; publication date when available; capture date; confidence; and evidence limitations. Public accessibility alone does not establish permitted reuse.

## 8. Business rules and edge cases

- A concept cannot have a required identity field left blank or be assigned an unsupported category in v1. Browser storage read/write failure must produce a clear retryable message rather than silently inserting defaults or losing entered values.
- Duplicate concept names are allowed unless a duplicate is explicitly confirmed as separate; duplicate evidence may be kept only when it has a distinct source or capture context.
- Deleting a concept requires confirmation. Before irreversible deletion is available, the interface warns that only exported files survive deletion and offers Export before deletion; confirmed deletion removes associated records while leaving previously downloaded exports untouched.
- Assessment status is Not assessed unless the researcher can select another status and supply a rationale.
- Accuracy may be calculated or recorded only against independently verifiable public reference data. If reliable ground truth is unavailable, the accuracy observation must be the exact value `No ground truth available`; the prototype may not infer accuracy from usefulness, expert feedback, model confidence, or participant agreement.
- Optional professor or industry-professional feedback is qualitative only. It may inform limitations or future research directions, but it may not be used as evidence of accuracy, prediction quality, or commercial viability.
- No “overall winner” or definitive recommendation may be displayed while any four required dimensions are missing evidence or limitations.
- Profitability is not estimated when price or unit cost is missing; units and currency must agree for a comparison to be meaningful.
- AI-assisted synthesis must identify missing dimensions and evidence gaps; it must not fill unsupported facts or present stated intention as purchasing behavior.
- Evidence from sources not available to the prototype may be entered manually only with a source reference and limitations.
- If an external service is unavailable, the prototype preserves locally entered and previously saved data, identifies that synthesis or source lookup is unavailable, and offers retry without claiming an AI result.
- Practical data limits and upload limits are to be selected within free-resource constraints. These details remain open until implementation feasibility is tested.
- No user-removal workflow exists for v1 because multi-user accounts are not included.

## 9. Non-functional requirements

| Category | Requirement |
| --- | --- |
| Performance | The researcher can navigate between saved screens without manually reloadable workflow failures; for the proof-of-concept target, basic create, save, compare, and export actions should complete without an unexplained delay. Numeric latency targets remain open until the implementation is selected. |
| Accessibility | Use semantic labels and keyboard-operable controls. Acceptance checks must verify: all primary actions are reachable by keyboard in a logical order; focus is visible; form errors are associated with their fields and announced to assistive technology; text contrast remains readable; the layout reflows without horizontal scrolling on a roughly 320 px mobile viewport and a desktop viewport; and no information is conveyed only by color. |
| Devices / browsers | The prototype should be usable in current desktop Chrome, Edge, and Safari when accessed through the available environment. |
| Privacy | Store no social identity, health, payment, or other sensitive personal data. Uploaded or entered evidence should be limited to public or permitted research material. Browser-local records are private only by staying in the browser profile; GitHub Pages publication does not confer confidentiality or access protection. |
| Security | Do not commit API keys, credentials, or private data. Browser-local write actions are available in the local browser profile and have no server-side authentication; public deployment has no confidential content or access control. |
| Cost | Development and operation must use $0 resources and must not require paid upgrades or services. |
| Availability | Best-effort local research prototype; no commercial uptime commitment. |
| Maintainability | Screens, fields, labels, and evidence structure should be understandable by a researcher with no engineering background and documented enough for the project backlog. |

## 10. External dependencies

| Service | Used for | Account needed | Cost | Fallback if unavailable |
| --- | --- | --- | --- | --- |
| Free public sources or manually entered source references | Consumer demand, prices, competitor, and sustainability evidence | Sometimes no; depends on source | $0 at expected use | Manual entry and explicit limitations |
| NYU-provided or existing free AI tooling | AI-assisted structured synthesis | As provided by NYU or the existing account | Must remain free within allowance | Structured human synthesis using saved evidence |
| Free local storage or free project-compatible storage supplied by the environment | Save concepts and evidence | Not established | $0 | Researcher export and rebuild from exported text if persistence fails |
| Public or free hosting only, if selected | Optional access to the prototype | Not established | $0 | Run only in the local development environment |

No frameworks, libraries, paid APIs, proprietary datasets, or specific hosting provider are selected in this specification.

## 11. Definition of done (for the whole v1)

- [ ] All `Must` stories implemented and demonstrated
- [ ] A public GitHub Pages URL is deployed from the existing repository; browser-local records are not assumed confidential or protected
- [ ] Project documentation explains how to run it and how to save/export concepts
- [ ] No secrets are committed
- [ ] A novice user can create, assess, compare, and export one concept without another person explaining each screen
- [ ] Five documented public-data beauty and personal care test concepts have been entered, with source eligibility and limitations recorded; ten concepts may be completed only as an optional stretch.
- [ ] AI-assisted and manual evaluations have been compared on the same evidence for the completed test concepts
- [ ] Accuracy, usefulness, limitations, and responsible AI considerations are documented for each completed comparison
- [ ] Optional professor or industry-professional feedback, if collected, is clearly separated from public-data evaluation results and labelled qualitative only, without use as accuracy, prediction-quality, or commercial-viability evidence
- [ ] Every exported concept identifies sources, limitations, and the research status of demand evidence

## 12. Open questions carried forward

| ID | Question | Owner | Needed by |
| --- | --- | --- | --- |
| OQ-01 | Which current workflow problems are significant enough in practice to justify this prototype? | User / research lead | Before final prototype prioritization |
| OQ-02 | Which existing tools already solve which parts of the workflow? | User / research lead | Before final backlog and user testing |
| OQ-03 | Which sources and metrics can establish consumer demand without overstating purchase intent? | User / research lead | Before evidence collection |
| OQ-04 | Which public environmental indicators are suitable for beauty and personal care concepts, and how should their uncertainty be displayed? | User / research lead | Before data and field completion |
| OQ-05 | Which financial and pricing inputs can be collected legally and reliably under the $0 constraint? | User / research lead | Before profitability testing |
| OQ-06 | [Resolved for required testing] Industry-professional or professor feedback is optional and may supplement, but not replace, the public-data comparison. | User / research lead | Optional extension |
| OQ-07 | What independently verifiable public reference data can support accuracy measurement? If none is reliable, comparisons must record `No ground truth available` rather than claiming accuracy or commercial validity. | User / research lead | Before research protocol |
| OQ-08 | How should time and usefulness be compared between the AI-assisted and manual processes without adding participant recruitment as a requirement? | User / research lead | Before baseline testing |
| OQ-09 | Is public historical sales or outcome data available for suitable test concepts? | User / research lead | Before commercial-potential testing |
| OQ-10 | What existing evidence supports the attitude–behavior gap for the selected categories, and what are its limits? | User / research lead | Before interpreting demand evidence |
| OQ-11 | [Resolved] Version 1 will be a public GitHub Pages demonstration. Browser-local records are private only to the browser profile; no confidential data, accounts, or server-side access controls will be used. | User / project advisor | Before deployment |
| OQ-12 | How should data persist locally, and what are the practical limits for concepts, evidence items, imports, and export size within free resources? | User / implementation lead | Before PLAN.md |
| OQ-13 | Which AI-assisted synthesis behavior is permitted under NYU or existing account policies, and what happens if its free allowance is exhausted? | User / project advisor | Before implementation |
| OQ-14 | Which source types and confidence labels are appropriate for the evidence expected in beauty and personal care research? | User / research lead | Before test data entry |
| OQ-15 | How should estimated profitability be explained when only price and unit cost are available, especially if currency or units differ? | User / research lead | Before profitability testing |

## 13. Constraint and scope warning

**Larger-than-stated scope:** The concept targets a working five-concept prototype, AI-assisted and manual evaluations, four-dimension comparisons, evidence exports, and research analysis within a 12–15-week semester, three hours per week, with no budget. Optional professor or industry feedback should not drive required scope. The remainder is feasible only as a proof-of-concept if implementation is aggressively simplified.

**Recommended cuts if execution is tight:**

1. Remove stretch research work before reducing the required public GitHub Pages demonstration.
2. Remove accounts, collaboration, advanced data management, imports, and automated source discovery.
3. Treat comparison as a manual table plus structured AI-assisted text rather than a ranking system.
4. Limit the stretch dataset to ten concepts; five concepts remain required.
5. Do not add a recruitment-based study; use optional feedback only if it is available without creating project-critical dependencies.
6. Use text export rather than adding print/PDF and complex file-management features.
7. If free AI assistance is unavailable or policy-limited, use a reviewed, rule-guided human summary and clearly label it as manually produced.
8. Postpone expansion into another FMCG category until after v1 research findings.

These cuts preserve the core concept: structured, evidence-based trade-offs for sustainable beauty and personal care concepts using free, transparent tooling.

---

## Reviewer sign-off

- [ ] Every `Must` story has at least one functional requirement
- [ ] Every functional requirement has testable acceptance criteria
- [ ] The data model covers everything the screens display
- [ ] Empty states, error states, and edge cases are specified
- [ ] Non-functional requirements are realistic for the time and budget available
- [ ] Nothing here contradicts the Draft `CONCEPT-IDEA.md`
- [ ] Scope still fits the stated constraints — if not, say what gets cut

**Verdict:** `Draft` / `Needs rework`

**Reviewer notes:**

>
