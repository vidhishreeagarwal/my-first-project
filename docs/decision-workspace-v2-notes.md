# SPUR Decision Workspace V2 — Design Notes

## Status and boundaries

This is a separate, local-first experiment at [`decision-workspace-v2.html`](./decision-workspace-v2.html). It does not replace or modify the Version 1 experiment at [`decision-experiment.html`](./decision-experiment.html), and it does not change the saved research record at [`emami-shampoo-research-notes.txt`](./emami-shampoo-research-notes.txt).

The prototype uses plain HTML, CSS, JavaScript, and browser `localStorage`. It has no backend, paid service, AI API, or automatic data transmission. Browser data is profile-specific and is not confidential. JSON export/import is provided for backup and transfer.

This design is exploratory and **not validated**. Browser interaction checks can find implementation defects, but do not establish that the workflow improves real research or decisions. It must be tested with actual research tasks before making effectiveness claims.

## How Version 1 informed Version 2

| Version 1 observation | V2 design response | What remains unresolved |
| --- | --- | --- |
| Starting with a fixed set of evidence topics may miss the actual decision and relevant factors. | Begin with the decision brief and options; retain the four original topics as suggestions while allowing custom topics. | Whether people can state a useful decision question and choose categories without facilitation needs task-based testing. |
| The refill-pouch search did not produce an accessible, matching product page. | Preserve “access blocked / unable to verify” and unanswered questions explicitly. The refill option is an exploratory hypothesis, not a verified product. | The saved work does not establish whether the refill is available in the market. No new shampoo research was done for V2. |
| A company claim, a listing rating, a price, and purchase behavior do not support the same conclusions. | Store evidence type separately from source-check status. “Checked against cited source” is explicitly not independent validation. | Appropriate confidence language and whether users interpret these labels consistently need testing. |
| Ratings do not establish demand, while listed prices without comparable yield do not establish price per use. | Keep the source limitation beside the claim; avoid scores, inferred purchase behavior, and automatic winners. | The research does not resolve consumer acceptance, price comparability, or commercial viability. |
| Version 1 entries disappeared on reload. | Autosave workspace changes to `localStorage`, show save state/errors, and offer JSON backup and import. | Browser storage may be cleared, quota-limited, or unavailable; exports remain the recovery path. |
| The first AI flow only made a copy/paste prompt. | Generate a source-linked prompt that asks for a cautious synthesis, challenges assumptions, identifies conflicts and gaps, and proposes uncertainty-linked next investigations. Pasted AI notes stay separate from evidence. | AI output is not automatically checked for correctness; a human must inspect cited evidence and reject unsupported claims. |

## V2 design choices

- **Decision-first, not dashboard-first:** the decision brief comes before concepts and evidence.
- **Options, not rankings:** users select up to three concepts for a side-by-side view. The comparison reports recorded evidence, limitations, and missing topics without numerical scores or a winner.
- **Flexible but not unstructured:** suggested categories keep familiar entry points; custom categories support decision-specific evidence. Each evidence item still has a category, type, verification status, and optional source details.
- **Verification is narrowly defined:** “Checked against cited source” means the researcher checked that source page. It does not assert that a claim is true independently.
- **AI is optional and user-controlled:** the tool creates text only. It never sends the brief or source material. AI notes are stored in a separate field and never added to evidence.
- **No commercial or environmental conclusion is inferred from absence:** missing information remains missing, and unknowns can be tied to concepts and a next investigation.
- **Example data is qualified:** the saved Emami/Earth Rhythm research is preloaded as a starter workspace. The hypothetical Kesh King formats are clearly marked as hypotheses, and original source limitations are retained.

## Browser checks completed

The local prototype was checked in a browser using temporary test edits. The test edits were cleared and the example workspace was restored afterward. Checks covered:

- Initial example workspace rendering and autosave across page reload.
- Editing a concept and an evidence item, then confirming persistence across reload.
- Selecting two concepts and displaying a side-by-side comparison with an explicit missing-evidence state.
- JSON export generation and JSON import round-trip with confirmation.
- Blank-workspace empty states and comparison guidance when no options are selected.
- Custom category entry, concept-linked uncertainty, and next-investigation rendering.
- AI prompt generation with evidence IDs/source links, separate pasted AI notes, and persistence of review state.
- Visible errors for invalid imports and simulated `localStorage` write failure.
- A “checked against cited source” entry requires a source/citation; a missing source is blocked, and a source-backed entry can be saved.
- Removing a concept preserves linked uncertainty records as workspace-level items; the resulting workspace reloads successfully.
- A 390 px viewport with no page-level horizontal overflow; the wide comparison table scrolls within its own container.
- JavaScript syntax, HTML parsing, unique IDs, and clean whitespace checks.

### Technical functionality versus research validation

The checks above are implementation-level browser and static checks. They indicate that the tested controls and data flows worked in this environment. They do **not** show that users understand the labels, can complete a research task without help, find the comparison useful, or make better-supported decisions. No participants, independent reviewers, or real research tasks were used. No usability, accuracy, commercial, or sustainability claims are validated.

## Review findings and remaining limitations

- Code review found that deleting a concept could leave its linked uncertainties pointing to a removed concept, making the saved workspace fail its own load validation. The prototype now retains those uncertainties as workspace-level items when the concept is removed; this behavior was tested.
- Code review found that an evidence item could be labeled “Checked against cited source” without a source reference. The form now requires a source/citation for that status, and workspace validation rejects imported records that violate it; the form behavior was tested.
- The import path performs structural checks and has a 2 MB limit, but it is not a security boundary or a full schema-validation library. Keep imports to trusted workspace backups.
- Comparison selection is in-memory UI state and is not preserved through reload or export; selected options must be reselected.
- Source “verification” records only whether the researcher checked the cited page. The app does not fetch sources, validate truth, verify licensing, or assess source reuse rights.
- Autosave depends on the browser profile and available storage. Storage may be cleared or unavailable; use JSON export for backup. No sync, encryption, or confidential-data protection is provided.
- The AI workflow only drafts a prompt. It does not call an AI service, verify generated output, or guarantee that suggested investigations are appropriate. Researcher review remains necessary.
- The seeded case is based only on the existing saved notes. The refill option remains unverified, and V2 did not repeat or extend the shampoo research.

These remaining limitations should be considered before using the prototype with new research data. The design remains experimental and requires task-based user evaluation before any effectiveness claim.
