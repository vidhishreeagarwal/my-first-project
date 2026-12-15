# BACKLOG: Sustainable Product Innovation Decision-Support Tool

> **Purpose of this document:** the living, ordered list of work. One line per item,
> small enough to finish in a sitting, traceable back to the specification.
> **Input:** `SPECIFICATION.md` (what) + `PLAN.md` (order).
> **Rule:** the top of `Now` is always the next thing you pick up. If you can't tell what
> to work on next, the backlog isn't prioritised yet.

| Field | Value |
| --- | --- |
| Last groomed | 2026-11-06 |
| Status | Draft — reconciled; pending approval |
| Current milestone | M0 → M1 (Draft pending approval) |

---

## How to read this file

- **ID** — stable identifier; IDs are never reused.
- **Ref** — the spec requirement, story, or explicitly labelled infrastructure item this serves.
- **Size** — `S` (< 1 h), `M` (a few hours), `L` (a day or more — split before scheduling).
- **Status** — `todo` / `doing` / `blocked` / `review` / `done`.
- Items in `Now` must have acceptance criteria.

---

## 🔥 Now — M0 and M1

| ID | Task | Ref | Size | Status | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| T-001 | Configure GitHub Pages to publish the existing repository's `main` branch from `/docs`. | Infrastructure (M0) | M | todo | Given the repository contains a real `docs/index.html`, when Pages is configured for `main` / `/docs`, then the production URL loads that page and reports the project name without a second repository. |
| T-002 | Add and deploy the M0 project shell with no application features. | Infrastructure (M0) | S | todo | Given `docs/index.html` is published, when the production URL is opened in a desktop browser, then it displays the SPUR project title and a plain loading-safe page in under one minute; Given the page is opened, then it contains no broken asset links. |
| T-003 | Record the two-product public-source eligibility check for M0. | FR-18 | S | todo | Given two candidate beauty or personal-care products are chosen, when both are checked against public URLs and source-access rules, then a repository record names both products, links their sources, records licensing/terms, collection method, permitted reuse, publication and capture dates, confidence, and limitations; uncertain reuse is marked ineligible. |
| T-004 | Create the static navigation shell and dashboard containers in `src/`. | Infrastructure (M0) | M | todo | Given `src/index.html` is opened locally, when the shell renders, then concept-library, concept-detail, and placeholder dashboard containers are identifiable; Given an image or script asset is requested, when it is requested, then it loads or has an explicit text fallback. |
| T-005 | Build the new-concept form for required identity fields. | FR-01 / US-01 | M | todo | Given the researcher opens the new-concept screen, when they enter name, description, and beauty-or-personal-care category and save, then a concept record exists and the detail view opens; Given any required field is blank, when save is attempted, then its inline error is shown and no record is created; screen-reader and focus behavior follow the basic accessibility checks. |
| T-006 | Preserve required concept fields and show save failures without losing input. | FR-01 | S | todo | Given a local save succeeds, when the page closes and refreshes, then the concept remains; Given browser storage rejects a save, when save is attempted, then the form keeps entered values and displays a retryable storage error. |
| T-007 | Load and list saved concepts on the concept-library screen. | US-01 | S | todo | Given one or more concepts exist in browser storage, when the concept library opens, then each saved concept appears by name and category; Given no concepts exist, when the library opens, then it displays “No concepts yet” and an Add concept action. |
| T-008 | Load an existing concept in the detail screen and its edit form. | FR-02 / US-01 | S | todo | Given a saved concept exists, when the researcher opens it and chooses Edit, then name, description, and category match the stored values; Given the researcher changes a field and saves successfully, when detail renders again, then the changed value is shown. |
| T-009 | Block invalid concept edits and preserve entered values. | FR-02 | S | todo | Given an edit clears a required field, when save is attempted, then an inline field error appears and the stored concept is unchanged; Given storage saving fails, then the attempted values remain visible with a retryable error. |
| T-010 | Add confirmed deletion for a concept and its associated local records. | FR-03 / US-01 | S | todo | Given a saved concept is selected, when Delete is chosen and confirmation is cancelled, then all stored concept and associated records remain; Given confirmation is accepted after the deletion dialog offers Export before deletion, when deletion finishes, then the concept and associated evaluations, scores, and evidence references are removed and the library's empty state is shown if appropriate; previously downloaded exports remain independent. |
| T-011 | Show concept and completed-section counts on the dashboard. | FR-15 / US-01 | M | todo | Given saved concepts are loaded, when the dashboard opens, then it shows total concept count and a completed-section count for each concept; Given section evidence is incomplete, when counts are calculated, then the missing sections are not counted as complete. |
| T-012 | Add the dashboard empty state and total counts for a new browser profile. | FR-15 | S | todo | Given browser storage has no concepts, when the dashboard opens, then it shows “No concepts yet,” zero total concepts, zero completed assessments, and a working Add concept action; Given concept storage cannot be read, then a retryable storage error appears instead of fabricated counts. |
| T-013A | Verify basic keyboard and visual accessibility before M1 closes. | Infrastructure (M1) | S | todo | Given the new-concept, dashboard, edit, and delete flows are shown, when keyboard-only operation, visible focus, 320 px mobile layout, desktop layout, contrast, and form-error announcement are checked, then every primary action is reachable, visible, usable, and the remaining limitations are recorded. |

---

## ⏭️ Next — M2

| ID | Task | Ref | Size | Notes |
| --- | --- | --- | --- | --- |
| T-013 | M2A: add source eligibility fields for URL/citation, licensing/terms, collection method, reuse permission, dates, confidence, and limitations. | FR-06 / US-04 | M | Public accessibility alone must not be treated as permitted reuse. |
| T-014 | M2B: label survey intention separately from purchase outcomes. | FR-05 / US-02 | S | Show the stated-intention limitation without presenting preference as a purchase. |
| T-015 | M2A: add evidence-source validation and plain-language limitations. | FR-06 / US-04 | S | Store URL/citation, capture date when available, source type, confidence, and limitations. |
| T-016 | Add the profitability assessment form and missing-input state. | FR-07 / US-03 | M | Save only complete required fields and display “not estimated” when inputs are unavailable. |
| T-017 | M2B: add competitor-information records to a concept. | FR-08 / US-03 | S | Preserve required name, positioning, differentiator, and source limitations. |
| T-018 | M2C: add partial sustainability indicators with explicit LCA limitations. | FR-09 / US-03 | S | Label records with the required partial-indicator, not a life-cycle-assessment wording. |
| T-019 | M2D: render all four required dimensions and their empty states in concept detail. | FR-10 / US-03 | M | Include demand, profitability, competitor positioning, and sustainability. |
| T-020 | M2D: record and display dimension assessment status and rationale. | FR-12 / US-02 | S | Use “Not assessed” when required evidence is insufficient. |
| T-021 | M2D: add concept selection and a two-concept side-by-side comparison. | FR-13 / US-05 | M | Include each concept's four dimensions, evidence, and limitations. |
| T-022 | M2D: prevent unsupported comparison winners and duplicate selections. | FR-14 / US-05 | S | Show missing evidence and ask for different concepts instead of creating a winner. |
| T-023 | Add a four-dimension concept/comparison text export with fixed observed, interpretation, source-limitations, and missing-evidence fields. | FR-16 / US-06 | M | Include sources, limitations, dimensions, and the no-purchase-prediction disclaimer; surface export failure without losing data. |

---

## 🧊 Later — ideas and later milestones

Anything that arrives mid-milestone lands here rather than in `Now`.

| ID | Task | Ref | Why not now |
| --- | --- | --- | --- |
| T-024 | Display stored evidence-supported synthesis when every dimension has evidence. | FR-11 / US-04 | M2 follow-on after the four evidence screens exist. |
| T-025 | Produce a public-data source-selection record for five required beauty/personal-care concepts. | FR-18 / US-08 | M3 deliverable after concept and dashboard foundation are complete. |
| T-026 | Save source, permitted-use status, capture date, and unavailable/proprietary status for each required concept. | FR-18 | M3 concrete public-evidence dataset, not a research conclusion. |
| T-027 | Complete evidence verification for the five-record dataset and mark missing ground truth explicitly. | FR-18 / Infrastructure (M4) | M4 depends on the public-data records from M3. |
| T-028 | Record one manual and one pasted, reviewed AI evaluation against the same evidence set in separate fields. | FR-19 / US-08 | M5 depends on a verified common dataset. |
| T-029 | Add ground-truth-or-no-ground-truth handling to research comparisons. | FR-19 | Validate against independent public reference data only; otherwise store `No ground truth available`. |
| T-030 | Block incomplete manual/AI research comparisons and preserve any completed method. | FR-19 | Required fields and method completeness depend on M5 records. |
| T-031 | Export manual and AI research results in separate sections. | FR-20 / US-08 | M6 uses verified evidence and separate research records. |
| T-032 | Include observed differences, limitations, evidence gaps, responsible-AI notes, and exploratory disclaimer in comparison export. | FR-20 | Export integrity depends on the M6 separation task. |
| T-033 | Complete the responsible-AI limitations and uncertainty review document. | Infrastructure (M7) | M7 review depends on the evaluation dataset and export. |
| T-034 | Run the one-minute novice production walkthrough and document release-blocking findings. | Infrastructure (M7) | Release review follows M6. |
| T-035 | Reserve and record repairs for deployment, browser storage, accessibility, or debugging blockers. | Infrastructure (R) | Use only for demonstrated contingency, not new features. |
| T-036 | Optional: document five additional concepts for a ten-concept stretch dataset. | FR-18 / US-08 | Stretch only after required five concepts and release work fit the plan. |
| T-037 | Optional: document another FMCG category against the same evidence structure. | FR-17 / US-07 | Explicit Could requirement and excluded from Version 1 until baseline scope is complete. |

---

## ⛔ Blocked

| ID | Task | Blocked by | Since | Who can unblock |
| --- | --- | --- | --- | --- |
| | | | | |

---

## ✅ Done

Keep this — it is your progress log and your demo script.

| ID | Task | Ref | Completed | PR |
| --- | --- | --- | --- | --- |
| | | | | |

---

## 🐞 Bugs

| ID | Symptom | Steps to reproduce | Severity | Status |
| --- | --- | --- | --- | --- |
| | | | | |

---

## ❓ Questions for the reviewer

Park things here between review sessions instead of blocking.

| ID | Question | Asked | Answered |
| --- | --- | --- | --- |
| | | | |

---

## Grooming checklist (run this weekly)

- [ ] Everything in `Now` is sized `S` or `M` and has acceptance criteria
- [ ] Every item in `Now` traces to a spec requirement — or is explicitly infrastructure
- [ ] Finished work is moved to `Done` with its PR number
- [ ] Blocked items have a named person and a date
- [ ] New ideas are in `Later`, not silently in `Now`
- [ ] The top item in `Now` is genuinely the most valuable next thing
