# Meeting 7 — Second delivery kickoff and state of Iteration 2

## 1. Meeting details
- Date: 20/11/2026
- Time: 9:00 pm - 9:30 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Organize the second delivery (Theoretical Exercise 2 and the testing practicum) and check what is left to finish Iteration 2.

## 3. Topics discussed
- The second delivery: three problems, three pairs and three repositories, due on 15/12/2026.
- The rotation between pairs, so nobody tests their own code.
- The state of Iteration 2: what is merged and what is left to implement.
- The test reports of Lab S.04.02.

## 4. Questions raised

### Q1. How do we organize the second delivery?
Hatim presented the three problems of the second delivery
and the pairs that were communicated to the teacher.

- Status: Resolved.
- Answer / conclusion: We work in three pairs: Hatim and Felipe, Mina and Ayça, and Balota and Berke. Each problem has its own repository: P1 Parking Fee Calculator, P2 University Scholarships and P3 Smart Greenhouse Irrigation. The delivery is due on Tuesday 15/12/2026 and the tests must reach at least 80% coverage.
- Related issues: [Issue #88 (Delivery 2 Parent)](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/88), [#89 (Testing-P1)](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/89), [#90 (Testing-P2)](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/90), [#91 (Testing-P3)](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/91)

### Q2. How do we make sure that nobody tests their own code?
The subject asks that the developers who write the code
do not test it.

- Status: Resolved.
- Answer / conclusion: The pairs rotate. For each problem, one pair writes the code on develop, another pair designs the test cases in the theory PDF, and the third pair writes the JUnit tests on the hotfix branch. Hatim and Felipe code P1, design the tests of P3 and write the JUnit tests of P2.
- Related issues: [DECISIONS.md · D-022](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-022--delivery-2-cross-testing-architecture-and-independent-verification-p1-p2-p3), [[Home (Testing Part)|Home]], [Testing-P1](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1), [Testing-P2](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2), [Testing-P3](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3)

### Q3. What is left to finish Iteration 2?
We checked the work merged since Meeting 6
and the implementation tasks that are still open.

- Status: Resolved.
- Answer / conclusion: The coverage gate, the server design class diagram and the order test suite are merged, and the communication diagrams and the test report configuration are in review. What is left is the order service, the Swing client, the diagnostic report service, the mock PACS and EHR adapters, the PACS and report tests, the client design diagram, and the final check before tagging v0.2.0.
- Related issues: [PR #80](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/80) (`It2 diagram`), [Issue #71](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71), [Issue #82](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/82), [Issue #83](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/83), [Issue #84](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/84), [Issue #85](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/85)

## 5. Decisions made
- The second delivery is done in three pairs that rotate between coding, test design and JUnit testing, so no pair tests its own code.
- Each problem has its own repository: the code goes on develop and the JUnit tests on hotfix, with at least 80% coverage.
- The deadlines of the second delivery are 28/11/2026 for the code, 05/12/2026 for the theory PDF and 12/12/2026 for the JUnit tests.
- Iteration 2 is tagged as v0.2.0 when the open implementation tasks are merged and mvn clean verify passes the coverage gate.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Order service and in-memory order repository (CU10, CU11, CU12, CU16) | Balota | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/82 |
| Swing client for the Physician | Berke | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/83 |
| Diagnostic report service and in-memory report repository (CU14) | Ayça | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/84 |
| Mock PACS and EHR adapters | Mina | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/85 |

## 7. Pending matters
- The communication diagrams already uploaded have to be reviewed and merged (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/95 to https://github.com/hatimbenayad/2026-ISO2-A.05/pull/100).
- The test report configuration of Lab S.04.02 has to be reviewed and merged (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/94).
- The client design class diagram is still in progress (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71).
- The PACS and report test suite is still open (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/75).

## 8. Next meeting
- Date and time: Not yet agreed
- Agenda: Not yet agreed