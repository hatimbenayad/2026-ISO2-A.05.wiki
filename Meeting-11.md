# Meeting 11 — Stage 1 closure, Stage 2 domain services kickoff, and Stage 3 assignments

## 1. Meeting details
- Date: 02/12/2026
- Time: 9:00 pm - 9:45 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Review the Stage 1 pull requests merged into `develop`, close the remaining communication diagrams, and start Stage 2 (domain services, Parent Issue #144) and Stage 3 (Swing views and black-box test suites, Parent Issue #151) of Iteration 3.

## 3. Topics discussed
- Review of the Stage 1 pull requests merged into `develop` on 01/12/2026:
  - Patient self-service diagrams CU01–CU04 (PRs #176–#179, Balota).
  - Notification, report and survey diagrams CU05–CU09 (PRs #166–#170, Berke).
  - Admissions diagrams CU19–CU23 (PRs #171–#175, Hatim) and billing diagrams CU24–CU25 (PRs #185–#186, Hatim).
  - SysAdmin diagrams CU28–CU29 (PRs #180–#181, Felipe).
  - In total, 18 of the 23 Iteration 3 diagrams are merged in `docs/diagrams/analysis/`, following the BCE template agreed in [[Meeting 10|Meeting-10]].
- Diagrams still open: CU26 and CU27 (PRs #187 and #188, Berke, in review) and CU30–CU32 (Issues #141–#143, Felipe).
- Stage 2 kickoff: one backend domain service with its in-memory repository per member, built only on the frozen contracts of PR #165:
  - **Hatim**: admissions booking, rescheduling and staff worklists (CU20–CU23, #145).
  - **Ayça**: tariffs, insurance and invoices (CU24–CU26, #146).
  - **Balota**: patient appointment self-service (CU01–CU04, #147). Her PR #182 is already open.
  - **Berke**: notifications dispatcher, report PDF generator and clinical history (CU05–CU09, #148).
  - **Mina**: user accounts, modality and exam-type catalogs (CU27–CU29, #149).
  - **Felipe**: immutable audit trail, backup trigger and adapter endpoint configuration (CU30–CU32, #150).
- Stage 3 assignments: each member also builds the Swing view of their domain and its black-box EP/BVA test suite (#152–#163); Hatim keeps the Iteration 3 release gate (#164).
- Delivery 2 status: the P2 theory PDF is finished (#90). Hatim and Felipe still have to deliver the P3 theory PDF (path, loop and MC/DC coverage).

## 4. Questions raised

### Q1. What is left to close Stage 1?
We checked which communication diagrams were merged on 01/12/2026 and which were still in review.

- Status: Resolved.
- Answer / conclusion: 18 of the 23 diagrams are merged. CU26 and CU27 are in review (PRs #187 and #188) and will be merged once a reviewer approves them. Felipe uploads CU30, CU31 and CU32 on their feature branches (`feature/CU30-analysis-communication` to `feature/CU32-analysis-communication`) before Stage 2 work on the audit service starts.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/119, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/187, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/188, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/141, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/142, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/143

### Q2. Can Stage 2 start before every Stage 1 diagram is merged?
Balota had already opened the pull request of the appointment service, while some diagrams of other domains were still in review.

- Status: Resolved.
- Answer / conclusion: Yes. Each service depends only on the interfaces and DTOs frozen in `common-contracts` (PR #165), not on the diagrams of other domains. Each member may start their service as soon as their own diagrams are merged.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/144, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/165, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/182

### Q3. How do we organize the Stage 3 test suites?
We discussed what each black-box test pull request has to contain so the release gate can check all six domains in the same way.

- Status: Resolved.
- Answer / conclusion: Each test suite pull request contains a test design document in `docs/testing/` (`it3-<domain>-test-design.md`) with the equivalence classes, boundary values and test case table, plus the JUnit suite that implements those cases. The suites must keep the JaCoCo gate green on `./mvnw clean verify`.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/151, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/164

## 5. Decisions made
- Stage 1 closes once CU26, CU27 and CU30–CU32 are merged; the other 18 diagrams of Iteration 3 are already in `develop`.
- Stage 2 starts now: each member implements one domain service and its in-memory repository on top of the frozen contracts of PR #165, without waiting for other domains.
- In Stage 3 each member delivers the Swing view and the black-box EP/BVA test suite of their own domain, with a test design document in `docs/testing/`.
- The Iteration 3 release gate (#164) is only run when all Stage 2 and Stage 3 pull requests are merged and `./mvnw clean verify` passes.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Review and merge the CU26 and CU27 communication diagrams | Hatim | 04/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/pull/187, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/188 |
| Author and submit the CU30, CU31 and CU32 communication diagrams | Felipe | 03/12/2026 | #141, #142, #143 |
| Admissions service, Swing views and EP/BVA suite (CU20–CU23) | Hatim | 11/12/2026 | #145, #152, #153 |
| Billing service, Swing views and EP/BVA suite (CU24–CU26) | Ayça | 11/12/2026 | #146, #154, #155 |
| Appointment service, patient Swing views and EP/BVA suite (CU01–CU04) | Balota | 11/12/2026 | #147, #156, #157 |
| Notifications, PDF export and history service, multi-role navigation and EP/BVA suite (CU05–CU09) | Berke | 11/12/2026 | #148, #158, #159 |
| Admin service, SysAdmin Swing console and EP/BVA suite (CU27–CU29) | Mina | 11/12/2026 | #149, #160, #161 |
| Audit, backup and adapter service, audit dashboard and EP/BVA suite (CU30–CU32) | Felipe | 11/12/2026 | #150, #162, #163 |
| Delivery 2: test design of P3 (theory PDF) | Hatim and Felipe | 05/12/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/91 |

## 7. Pending matters
- Review of the open Stage 1 pull requests (#187 and #188) and of the CU30–CU32 diagrams.
- Review of the appointment service pull request (#182).
- Iteration 3 release gate (#164) after all Stage 2 and Stage 3 pull requests are merged.

## 8. Next meeting
- Date and time: Friday 11/12/2026 at 9:00 pm
- Agenda: Iteration 3 closure and Release v0.3.0, Iteration 3 design class diagrams, and kickoff of Iteration 4 (Transition).