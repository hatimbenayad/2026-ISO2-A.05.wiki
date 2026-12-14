# Meeting 12 — Iteration 3 closure, Release v0.3.0, and Iteration 4 (Transition) kickoff

## 1. Meeting details
- Date: 11/12/2026
- Time: 9:00 pm - 9:45 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Verify and close Iteration 3 (Construction II), run the release gate and publish Release v0.3.0, and plan Iteration 4 (Transition) up to the final release v1.0.0 and the defense on 15/12/2026.

## 3. Topics discussed
- Verification of Stages 2 and 3, merged into `develop` between 04/12 and 09/12/2026:
  - Six domain services: appointments (PR #182), notifications and history (PR #189), admissions (PR #195), billing (PR #198), administration (PR #199) and audit, backup and adapters (PR #204).
  - Six Swing views and six black-box EP/BVA suites with their test design documents in `docs/testing/` (PRs #183–#184, #190–#191, #196–#197, #201–#203, #206 and #208).
  - Integration fixes: billing and admissions navigation (PR #205) and portability of `ClientSwingViewTest` between desktop and headless CI runs (PR #209).
- Iteration 3 design class diagrams (#207): server diagram by Felipe (PR #211) and client diagram by Berke (PR #213), both merged on 10/12/2026.
- Analysis diagram cleanup: CU14 file naming and folder (PR #210) and the missing CU17 diagram (PR #214), both by Ayça.
- Release gate (#164): `./mvnw clean verify` passes with 833 tests and the JaCoCo gate green; version bumped to 0.3.0 (PR #215), tag `v0.3.0`, and back-merge to `develop` with `0.4.0-SNAPSHOT` (PR #216).
- Iteration 4 (Transition) scope, tracked in Issues #217–#228:
  - README, time-tracking workbook and AI log update (#217) and Wiki Testing Part and Transition pages (#219, #228).
  - Decision log update (#224), maintenance and static-quality profile (#225), runnable desktop application with User Manual (#226), and aggregated Javadoc/JXR site with the Testing Plan (#227).
  - Final release v1.0.0 (#220).
- Delivery 2: the JUnit tests on the `hotfix` branches are due on 12/12/2026 (#88–#91).

## 4. Questions raised

### Q1. Is Iteration 3 ready to be released?
We checked that every Stage 2 and Stage 3 pull request was merged and that the release gate passed.

- Status: Resolved.
- Answer / conclusion: Yes. All 23 use cases of Iteration 3 (CU01–CU09 and CU20–CU32) are analysed, implemented, shown in Swing and covered by black-box suites, and the Iteration 3 design diagrams are merged. The build passes with 833 tests and the coverage gate, so Hatim tags `v0.3.0` and back-merges it into `develop`.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/164, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/215, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/216

### Q2. Do we still need a separate v0.4.0 (Construction III) release?
D-020 planned a Construction III tag `v0.4.0`, but all the remaining use cases were already delivered in `v0.3.0`.

- Status: Resolved.
- Answer / conclusion: No. `v0.4.0` would be an empty release. We go directly from `v0.3.0` to `v1.0.0` at the end of Transition, and `develop` stays at `0.4.0-SNAPSHOT` until then. Hatim records this as D-028.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/220, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/224, [DECISIONS.md · D-028](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-028--consolidation-of-remaining-construction-scope-cu01cu09-cu20cu32-into-v030-and-direct-transition-to-v100)

### Q3. How do we handle the different numbering of RF27–RF32 and CU27–CU32?
In Inception the System Administrator requirements were numbered in a different order from the use cases implemented in Iteration 3.

- Status: Resolved.
- Answer / conclusion: We do not rename the merged diagrams, services, views and tests of `v0.3.0`. Instead, the requirements traceability matrix in [[Requirements and use cases|Requirements-and-use-cases]] maps each requirement RF27–RF32 to its implemented use case CU27–CU32. Hatim records this as D-029.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/138, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/224, [DECISIONS.md · D-029](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-029--alignment-of-system-administrator-rf27rf32-requirements-to-implemented-cu27cu32-workflows)

### Q4. How do we deliver a runnable application without breaking D-017?
Transition asks for an executable desktop application wired to the real server services, but D-017 forbids `client` from depending on `server`.

- Status: Resolved.
- Answer / conclusion: We add a thin `app/` module to the root `pom.xml` that wires `client` to the in-memory `server` services, builds the executable JAR and holds the end-to-end tests. `client` keeps depending only on `common-contracts`. Hatim records this as D-030.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/223, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/226, [DECISIONS.md · D-030](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-030--thin-desktop-packaging--integration-testing-module-app-preserving-d-017-client-decoupling)

## 5. Decisions made
- Iteration 3 is closed and Release `v0.3.0` is published with all 32 use cases (CU01–CU32) implemented.
- No `v0.4.0` release is published: the next release is `v1.0.0` at the end of Transition (D-028).
- The RF27–RF32 to CU27–CU32 mapping is documented in the traceability matrix instead of renaming merged artifacts (D-029).
- A thin `app/` module provides the runnable desktop application and the end-to-end tests without breaking D-017 (D-030).
- Iteration 4 (Transition) is tracked in Issues #217–#228 and ends with Release `v1.0.0` on 15/12/2026.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Tag `v0.3.0` and back-merge it into `develop` | Hatim | 11/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/164 |
| Update README, time-tracking workbook and AI log | Hatim | 13/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/217 |
| Log D-028, D-029 and D-030 in `DECISIONS.md` and the Wiki | Hatim | 13/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/224 |
| Maintenance plan and static-quality profile | Hatim | 13/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/225 |
| Runnable desktop application, end-to-end tests and User Manual | Hatim | 13/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/226 |
| Aggregated Javadoc/JXR site and Testing Plan | Hatim | 13/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/227 |
| Wiki Testing Part and Transition pages | Hatim | 14/12/2026 | #219, #228 |
| Final review of the analysis diagrams of each member's own use cases | All members | 14/12/2026 | — |
| Final pass over the minutes and the Wiki Decisions page | Felipe | 14/12/2026 | — |
| Delivery 2: JUnit tests on the `hotfix` branches | All pairs | 12/12/2026 | #89, #90, #91 |
| Release `v1.0.0` | Hatim | 15/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/220 |

## 7. Pending matters
- Transition work of Issues #217–#228 before Release `v1.0.0`.
- AI usage rows of the last Iteration 3 and Transition pull requests in `docs/management/AI_TOKEN_LOG.md`.

## 8. Next meeting
- Date and time: Not scheduled; the next session is the final defense on Tuesday 15/12/2026.
- Agenda: Final defense of the project and Release `v1.0.0`.