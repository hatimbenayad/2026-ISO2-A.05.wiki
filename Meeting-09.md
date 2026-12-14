# Meeting 9 — Iteration 3 (Construction II) planning, 3-Stage RADIT breakdown, and issue backlog

## 1. Meeting details
- Date: 26/11/2026
- Time: 9:00 pm - 9:45 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Plan the final Construction iteration (Iteration 3: Construction II, Milestone 4), structure the workload into three sequential RADIT discipline stages, establish parent-child issue traceability on GitHub, and balance deliverables across all six team members.

## 3. Topics discussed
- Full system requirements audit: covering all remaining 23 functional requirements (`RF01–RF09`, `RF19–RF32`) to achieve 100% RTM coverage before the final Transition phase.
- Structuring Iteration 3 into three distinct engineering stages following the RADIT disciplines:
  - **Stage 1 (Days 1–4): Analysis & Contracts** (Parent Issue #119, Sub-issues #120–#143) — 23 Visual Paradigm BCE communication diagrams + shared domain contracts baseline.
  - **Stage 2 (Days 5–9): Domain Implementation** (Parent Issue #144, Sub-issues #145–#150) — Six backend domain services and in-memory repositories.
  - **Stage 3 (Days 10–14): Testing & Presentation** (Parent Issue #151, Sub-issues #152–#164) — Six Desktop Swing views, six Black-box EP/BVA JUnit test suites, and Release v0.3.0 quality gate.
- GitHub issue hierarchy: Utilizing GitHub's native parent-child sub-issues for the three stage parents (#119, #144, #151) and strictly preserving the **zero-label rule** per Professor Ismael Caballero's kickoff guidelines.
- Workload balance across all six members:
  - **Hatim**: Admissions domain (CU19–CU23), shared contracts baseline (#120), and release gate (#164).
  - **Ayça**: Invoicing, tariffs, and occupancy reporting (CU24–CU26).
  - **Balota (Beyzanur)**: Patient appointment self-service and scheduling (CU01–CU04).
  - **Berke**: Automated notifications, diagnostic report PDF export, and satisfaction surveys (CU05–CU09).
  - **Mina**: User accounts, RBAC roles, and modality equipment catalog (CU27–CU29).
  - **Felipe**: Security audit logging, database backup trigger, and external adapter endpoints (CU30–CU32).
- Publishing the synchronized 46-issue Iteration 3 matrix (#119, #144, #151) natively in GitHub Milestone `it3-Construction-II`, the GitHub Project Kanban board, and the [[Planification]] Wiki page.

## 4. Questions raised

### Q1. Why do we need to cover all 23 remaining use cases in Iteration 3?
We discussed whether Iteration 3 should only implement a small subset of use cases or cover the entire remaining backlog.

- Status: Resolved.
- Answer / conclusion: Iteration 3 is the final Construction iteration before the final academic evaluation and defense on 15/12/2026. Professor Caballero explicitly evaluates Requirements Traceability: omitting any of the 32 functional requirements would leave unmapped gaps in our Requirements Traceability Matrix (RTM). By analyzing all 23 remaining use cases and bundling them into six coherent domain services, the team achieves 100% full coverage without overburdening any single member.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/119

### Q2. How should the GitHub issues be organized on the repository?
We discussed whether to create 46 flat issues or use hierarchical parent issues.

- Status: Resolved.
- Answer / conclusion: We created three Stage Parent Issues (#119 for Stage 1, #144 for Stage 2, and #151 for Stage 3) and linked their respective sub-issues natively using GitHub's sub-issue capability (`gh issue edit <parent> --add-sub-issue <id>`). Furthermore, all issues are created with **zero labels**, strictly adhering to the kickoff instructions.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/119, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/144, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/151

### Q3. How is the workload distributed among the six members?
We verified that each member has a balanced allocation of tasks across all three stages.

- Status: Resolved.
- Answer / conclusion: Each member is assigned exactly one functional domain:
  - Stage 1: Each member authors 3 to 5 BCE communication diagrams (Hatim 5, Ayça 3, Balota 4, Berke 5, Mina 3, Felipe 3).
  - Stage 2: Each member implements exactly 1 backend service PR.
  - Stage 3: Each member creates exactly 1 Swing view PR and 1 black-box test suite PR.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/119

## 5. Decisions made
- Iteration 3 (`it3-Construction-II`, Milestone 4) is structured into three sequential RADIT discipline stages (Stage 1: Days 1–4, Stage 2: Days 5–9, Stage 3: Days 10–14).
- The 46 issues are created with three native Stage Parent Issues (#119, #144, #151) and zero GitHub labels.
- The shared domain contracts baseline (Issue #120) will be implemented first by Hatim in `common-contracts/` to freeze all DTO records and service interfaces for the team.
- All 46 Iteration 3 issues (#119–#164) are tracked natively inside `2026-ISO2-A.05` via Milestone `it3-Construction-II`, the GitHub Project board, and the [[Planification]] Wiki page.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Create 46 GitHub issues with parent-child sub-issue links | Hatim | 26/11/2026 | #119–#164 |
| Implement shared contracts baseline in common-contracts | Hatim | 27/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/120 |
| Publish Iteration 3 issue matrix on GitHub Project board & [[Planification]] | Hatim | 26/11/2026 | [#119](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/119), [#144](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/144), [#151](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/151) |
| Review Visual Paradigm communication diagram standards | All members | 27/11/2026 | — |

## 7. Pending matters
- Execution of the common-contracts baseline implementation (Issue #120).
- Setting up the Visual Paradigm templates for Stage 1 communication diagrams.

## 8. Next meeting
- Date and time: Sunday 29/11/2026 at 7:00 pm
- Agenda: Review of contracts baseline PR #165, Visual Paradigm BCE modeling guidelines, and Stage 1 progress.