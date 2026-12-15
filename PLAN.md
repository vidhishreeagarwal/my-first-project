# PLAN: Sustainable Product Innovation Decision-Support Tool

> **Purpose of this document:** decide *how* and *in what order* the specification gets built.  
> **Input:** `SPECIFICATION.md`, currently Draft, version 0.1.0.  
> **Companion:** `BACKLOG.md` holds the changing task list once implementation begins. `PLAN.md` holds the shape, architecture, sequence, and milestones.

| Field | Value |
| --- | --- |
| Status | Draft — materially revised pending approval |
| Spec version | 0.1.0 |
| Author | |
| Reviewer(s) | |
| Last updated | 2026-11-05 |

---

## 1. Approach in one paragraph

Build one small, local-first dashboard in plain HTML, CSS, and browser JavaScript. The dashboard will compare sustainable beauty and personal care concepts across consumer demand, commercial feasibility, environmental sustainability, and competitive differentiation. Development will start with the required production deployment, then add concept records and the four-dimension view, side-by-side comparison, text export, and a separate manual-versus-reviewed-AI research record. The project is scoped as exploratory academic research, not commercial software development: it will use five public-data concepts, document uncertainty, remain free, and avoid paid services, frameworks, accounts, and backend infrastructure unless a later conflict with the specification requires explicit approval.

## 2. Technical decisions

| # | Decision | Chosen option | Why | Alternatives rejected |
| --- | --- | --- | --- | --- |
| D-01 | Hosting | GitHub Pages from the existing repository's `main` branch and `/docs` folder | Free, already part of the repository, and supplies the required production URL without another repository | GitHub Actions, Netlify, Vercel, custom hosting, and another repository; rejected because they add setup, cost risk, or unnecessary repositories |
| D-02 | Application technology | Plain HTML, CSS, and browser JavaScript | Lowest learning cost for a beginner and sufficient for one local dashboard; no dependency installation | React, Vue, and server frameworks; rejected as unnecessary framework overhead for this scope |
| D-03 | Data storage | Browser `localStorage` | Free, simple, and sufficient for a single local researcher and five concepts | IndexedDB and a cloud database; rejected because neither is needed for the initial data volume |
| D-04 | Authentication | None in v1 | Specification defines a single local prototype researcher and excludes collaboration accounts | Login services; rejected because they add cost, privacy work, and accounts not required by the specification |
| D-05 | AI-assisted workflow | Manually paste reviewed AI output into a labeled record; provide a structured human fallback | No API key, provider account, network integration, or cost is required; results remain visibly reviewed and separate from manual work | Automatic API calls and embedded paid/free API integrations; rejected because they add credentials, availability risk, and unneeded setup |
| D-06 | Evidence entry | Researcher-entered public URL/citation with source date, summary, source type, confidence, and limitations | Preserves reproducibility and keeps evidence checking under the researcher's control | Scrapers, search APIs, and proprietary-data integrations; rejected because they add cost, permission, and reliability risks |
| D-07 | Export | Browser text download | Directly satisfies the specification's portable text export without extra libraries | CSV export and PDF generation; CSV is removed from v1 because it adds file-format work beyond a demonstrated text export, and PDF tools add dependencies |
| D-08 | Testing and review | Manual browser checks against acceptance criteria plus focused checks of validation, exports, persistence, accessibility, and responsible-AI fields | Appropriate for a beginner and the small research prototype; has no infrastructure or tooling cost | Automated frameworks, browser infrastructure, CI suites, and GitHub Actions; rejected because they are not needed for this milestone set |
| D-09 | Repository structure | Application files maintained in `src/` and manually copied to the existing `docs/` publishing folder | Keeps `main`/`docs` deployment simple and preserves the same repository | GitHub Actions build, duplicate repositories, and root-folder publishing; rejected to avoid automation and publishing ambiguity |

## 3. Architecture

```text
[ Researcher browser ] --> [ Static dashboard ] --> [ localStorage ]
                                  |
                                  +--> [ Text export / comparison download ]
                                  |
                                  +--> [ Review/paste AI output -> separate research record ]

Production: GitHub Pages serves main branch /docs.
```

**Components:**

| Component | Responsibility | Notes |
| --- | --- | --- |
| Dashboard shell | One-page navigation between concept library, concept detail, comparison, export, and research records | Keep screens small and readable |
| Concept and evidence records | Store identities, evidence, sources, confidence, limitations, profitability, competitors, and sustainability indicators | Five concepts are the required dataset; localStorage is browser-specific |
| Four-dimension view | Display consumer demand, commercial feasibility, competitor differentiation, and environmental sustainability with incomplete states | Missing evidence is never converted into an overall winner |
| Comparison view | Compare two or more concepts side by side and export the result | Start with a text comparison; advanced ranking is excluded |
| Research comparison | Record manual and reviewed pasted-AI work separately with methods, timestamps, results, limitations, usefulness, accuracy, and responsible-AI observations | Manual and AI fields must not be combined |
| Exporter | Create portable text export for concepts and research comparisons | Include sources, limitations, status, and research disclaimers |
| Production deployment | Serve the application from `/docs` on `main` | Manual copy from `src/` to `docs/` for milestones |

## 4. Repository layout

```text
repo/
├─ README.md
├─ CONCEPT-IDEA.md
├─ SPECIFICATION.md
├─ PLAN.md
├─ BACKLOG.md                 # created during implementation
├─ src/
│  ├─ index.html
│  ├─ styles.css
│  └─ app.js
├─ docs/
│  └─ index.html            # GitHub Pages output for main branch
└─ tests/                    # only small, dependency-free checks if useful
```

BACKLOG.md and implementation may be created later. For this plan, the production deployment is the existing repository's `main` branch configured to publish `/docs`; changes are copied manually. No GitHub Actions workflow or second repository is planned.

## 5. Milestones

Every outcome below can be demonstrated to another person in under one minute.

| # | Milestone | Demonstrable outcome | Covers | Development hours | Research/data hours | Direct / 50% buffer / scheduled |
| --- | --- | --- | --- | ---: | ---: | ---: |
| M0 | Walking skeleton and early data feasibility | Production `/docs` page identifies the project on the real GitHub Pages URL, and two candidate public beauty/personal-care concepts pass a quick permitted-source and citation check | Deployment foundation; required M0; early public-data feasibility gate | 2 | 1 | 3 / 1.5 / 4.5 |
| M1 | One functional dashboard | Create, save, refresh, edit, delete after confirmation, see dashboard counts, preserve input on storage failure, and navigate empty states for one concept | US-01, FR-01–FR-03, FR-15 | 4 | — | 4 / 2 / 6 |
| M2 | Four-dimension concept view | Independently show source validation, demand/competitor evidence, profitability/sustainability states, comparison, and export; complete the milestone with a one-minute concept-comparison demo | US-02–US-06, FR-04–FR-14, FR-16 | 5 | — | 5 / 2.5 / 7.5 |
| M3 | Public-data collection | Show five well-documented beauty/personal care concepts with source links/citations and permitted-use notes; 10 concepts remain a stretch goal | US-08, FR-18, research dataset | — | 2 | 2 / 1 / 3 |
| M4 | Evidence verification | Review and label the five-record evidence set, distinguish public evidence from unavailable/proprietary evidence, and identify ground truth or `No ground truth available` | FR-18, accuracy rule | — | 2 | 2 / 1 / 3 |
| M5 | Manual-versus-AI evaluation | Record one comparison with separate manual and pasted-output method, timestamp, result, limitations, and usefulness fields using the same evidence set | US-08, FR-19 | — | 2 | 2 / 1 / 3 |
| M6 | Separate research export | Export one complete comparison showing separate methods, responsible-AI notes, and an exploratory-research disclaimer; optional professional feedback remains separate and qualitative | FR-20, research transparency | 2 | — | 2 / 1 / 3 |
| M7 | Responsible AI review and release | Run a one-minute novice walkthrough across create, four dimensions, compare, export, and responsible-AI documentation; repair only release-blocking issues | Definition of done | — | 2 | 2 / 1 / 3 |
| R | Contingency | Reserve for debugging, accessibility, deployment, and browser-storage recovery; deploy a documented fix or fallback if needed | Cross-cutting | 1 | 1 | 2 / 1 / 3 |

Milestone allocation totals 24 direct hours: 14 software/deployment hours and 10 research/data hours. Milestones include the following direct allocation: M0 3 h, M1 4 h, M2 5 h, M3 2 h, M4 2 h, M5 2 h, M6 2 h, M7 2 h, and R 2 h. Applying the required 50% buffer to the 24 direct hours adds 12 hours, producing 36 scheduled hours. This fits the 36 hours available in a 12-week semester without additional contingency capacity.

Public-data feasibility is tested in M0 before dashboard construction proceeds: at least two candidate concepts must have accessible, permitted public sources and a reproducible citation. If that gate fails, the project stops and records the source-access problem rather than assuming it can be solved later.

### M2 sub-slices

The M2 work is split into independently demonstrable slices:

- M2A — evidence provenance and source eligibility (1 direct hour): save URLs/citations, licensing/terms, collection method, reuse status, dates, confidence, and limitations.
- M2B — demand and competitive evidence plus empty states (1.25 direct hours): record FR-04–FR-06 and FR-08 fields and show missing evidence.
- M2C — profitability and sustainability states (1 direct hour): record FR-07 and FR-09, and explicitly show `Not estimated` or partial-evidence states.
- M2D — four-dimension view, comparison, and export (1.75 direct hours): deliver FR-10, FR-13–FR-14, and FR-16 with missing-evidence handling and text export.

Each slice is a demoable vertical increment; unresolved provenance or evidence gaps remain visible rather than being converted into a score.

## 6. Sequence and dependencies

```text
M0 --> M1 --> M2 --> M3 --> M4 --> M5 --> M6 --> M7
                               |
                               +--> M6 export depends on the verified evidence and separate records

Software core and research work proceed in parallel after M1 only where browser checks and public-data collection do not depend on each other.
```

- M0 blocks feature work until both the production page and the two-source public-data feasibility gate are demonstrated. It establishes the real Pages URL and tests whether public evidence collection is realistic.
- M1 blocks M2 and M6 because concepts, persistence, dashboard empty states, and deletion behavior provide their data foundation.
- M2 blocks reliable comparison and export because the four dimension records must exist.
- M3 must produce permitted public evidence before FR-18 eligibility can be demonstrated.
- M4 blocks M5 where an accuracy claim depends on independently verifiable public reference data.
- M5 blocks M6 because the separate manual and AI records are exported together only after completion.
- M6 should use the same text exporter developed in M2 rather than introducing a second export format.
- Public deployment is unauthenticated GitHub Pages. Browser-local records are private only within the browser profile, not protected by permissions; the prototype must not store confidential data.
- Optional professor or professional feedback is not a milestone dependency and cannot establish accuracy, prediction quality, or commercial viability.

## 7. Environments and deployment

| Environment | URL | Deployed from | Who can deploy |
| --- | --- | --- | --- |
| Local | http://localhost:<port> | `src/` working copy | Prototype researcher |
| Production | https://vidhishreeagarwal.github.io/my-first-project/ | Existing repository's `main` branch and `/docs` folder | Repository owner |

**Deployment steps:**

1. Add a real `docs/index.html` page and enable GitHub Pages for the existing repository using `main` and `/docs`.
2. Verify the production URL for M0; do not create a new repository.
3. Keep development files in `src/` and manually copy tested static files into `docs/` at each demo milestone.
4. Verify the production deployment in a browser, with keyboard and basic mobile/desktop rendering checks.
5. Do not add GitHub Actions, custom domains, analytics, paid hosting, API keys, or another repository for v1.

M0 deploys static content only. It does not require a database, service account, framework package, API, analytics, or paid service.

## 8. Quality bar

- **Definition of ready:** a backlog item has spec acceptance criteria, one demonstrable result, and its applicable empty/error behavior.
- **Definition of done:** local and production behavior meet the acceptance criteria, sources and limitations remain visible, data persists or recovery is clear, exports preserve disclaimers, and the change stays within $0.
- **Manual checks:** create/edit/delete, refresh persistence, browser storage failure, source validation, dashboard empty states, profitability missing-input handling, four-dimension incomplete states, and separate comparison export.
- **Research checks:** verify each public source/citation, mark proprietary or unavailable evidence as ineligible, record ground truth only with independently verifiable public reference data, and otherwise store exactly `No ground truth available`.
- **Accessibility checks:** semantic labels and keyboard operation; verify every primary action is reachable in a logical Tab order, visible focus is present, form errors are associated and announced, text contrast is readable, the layout works at approximately 320 px and desktop widths without horizontal scrolling, and meaning is not conveyed by color alone. Reserve time for fixes rather than assuming no issues.
- **Responsible-AI review:** check source transparency, unsupported inference, uncertainty, biases, overconfidence, misuse, and the separation of qualitative feedback from accuracy evidence.

## 9. Risks

| # | Risk | Likelihood | Impact | Mitigation | Trigger to act |
| --- | --- | --- | --- | --- | --- |
| R-01 | 12-week capacity leaves little debugging time | M | H | Keep the explicit contingency milestone and stop work that exceeds its current milestone estimate | Actual work exceeds the buffered estimate by more than 25% |
| R-02 | Browser storage is cleared or data size grows | M | H | Test refresh and clear-storage paths, keep data compact, warn the researcher, and export frequently | Any record is lost in a manual test |
| R-03 | Public sources are unavailable or lack reliable ground truth | H | M | Use permitted public references, record source gaps, and use exactly `No ground truth available`; avoid accuracy claims | Five concepts cannot all be documented with source links/citations |
| R-04 | A beginner underestimates JavaScript or GitHub Pages troubleshooting | H | M | Keep plain files, avoid framework setup, and reserve M0/M7/accessibility/deployment contingency | One milestone blocks twice or requires unfamiliar tooling |
| R-05 | Reviewed pasted AI output may be inconsistent between runs | H | M | Record method and version/prompt context when available, and use the same evidence set | Output includes unsupported claims or differs across required dimensions |
| R-06 | Optional feedback may be mistaken for validation | M | H | Store it only as separate qualitative notes and prohibit use for accuracy, prediction-quality, or commercial claims | Feedback is added to an evaluation or comparison as evidence |

## 10. Rough effort and schedule

The project is constrained to 3 focused hours per week for 12–15 weeks. The milestone effort separates software work from research/data work; source eligibility is a research-data gate, not an assumption based on public availability. A 50% buffer is applied to direct estimates, plus explicit contingency time for debugging, accessibility, and deployment issues.

| Group | Direct estimate | 50% buffer | Scheduled estimate |
| --- | ---: | ---: | ---: |
| Software development and deployment | 14 h | 7 h | 21 h |
| Research and public-data work | 10 h | 5 h | 15 h |
| **Total** | **24 h** | **12 h** | **36 h** |

At 3 focused hours per week, 12 weeks provide exactly 36 hours and 15 weeks provide 45 hours. The plan therefore schedules 36 hours for a 12-week semester, with no unallocated capacity. The explicit contingency milestone allocates 2 direct hours plus a proportional buffer across debugging, accessibility, deployment, and storage recovery. Research/data hours are separated from implementation hours so public-source collection does not silently consume software capacity.

## 11. What we will do if we run out of time

Ordered cuts, selected without changing any existing specification requirement unless separately approved:

1. Stop at 5 concepts; do not begin the 10-concept stretch goal.
2. Keep the single dashboard, one four-dimension view, text export, and one manual-versus-reviewed-AI record; defer advanced ranking or dashboards.
3. Remove optional category expansion and any additional FMCG category.
4. Remove optional professor/professional feedback collection from the project.
5. Defer nonessential visual polish and advanced browser-state recovery while preserving the required GitHub Pages deployment and one-minute production demonstration.
6. Use a reviewed rule-guided human synthesis fallback instead of additional AI paste work, while preserving separate manual and AI method records.
7. Defer sophisticated storage recovery and nonessential screen polish; keep validation, source limitations, exports, and responsible-AI safeguards.

## 12. Specification conflict check

The plan keeps the specification's required dashboard, four dimensions, public evidence, text export, manual-versus-AI research, source limitations, deletion confirmation, dashboard states, separate export, and $0 budget. It treats CSV export, framework work, automatic API integration, GitHub Actions, and category expansion as later/non-v1 choices rather than changing the specification. No existing requirement is changed in this PLAN.md. If an implementation choice proves inconsistent with a `Must` requirement, work on that conflict stops and the user must approve a specification change before documents are edited.

---

## Reviewer sign-off

- [ ] Every milestone ends in something demonstrable in under one minute
- [ ] Every `Must` user story appears in a milestone
- [ ] FR-03, FR-15, FR-18, and FR-20 are explicitly covered
- [ ] Technical decisions include reasons and rejected alternatives
- [ ] Development and research/data effort are separated
- [ ] 50% effort buffers and debugging/accessibility/deployment contingency are included
- [ ] The schedule fits 3 hours per week for 12–15 weeks
- [ ] Strict $0 requirements are preserved
- [ ] The verdict remains Draft until explicit user approval

**Verdict:** `Draft — revised; pending approval`

**Reviewer notes:**

>
