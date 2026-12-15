# Meeting 6 — Iteration 2 kickoff and work distribution

## 1. Meeting details
- Date: 15/11/2026
- Time: 9:00 pm - 9:30 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Close the work of Iteration 1 and split the analysis, design and testing tasks of Iteration 2 (CU10–CU18).

## 3. Topics discussed
- Closing Iteration 1: the tasks of Meetings 4 and 5, Theoretical Assignment 1, the architectural baseline and the coverage gate.
- Aligning the titles of the Iteration 2 use cases with the Requirements and use cases page.
- Splitting the communication diagrams of CU10–CU18.
- Assigning the client and server design class diagrams and the black-box test suites.

## 4. Questions raised

### Q1. What is left to close Iteration 1?
We checked the pull requests that were still open from the Elaboration tasks,
and what was needed before starting Iteration 2.

- Status: Resolved.
- Answer / conclusion: Theoretical Assignment 1 was delivered with release v0.1.0, and the general client diagram, the Physician → Patient generalization and the Maven Wrapper are already in develop. The architectural baseline is merged into develop tonight, the project moves to version 0.2.0-SNAPSHOT, and JaCoCo is added to the build with at least 75% line and 70% branch coverage.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/pull/51, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/53, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/54, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/56, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/58, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/60

### Q2. Which names do we use for the use cases of Iteration 2?
Some issues used titles that did not match
the Requirements and use cases page.

- Status: Resolved.
- Answer / conclusion: We use the titles of the Requirements and use cases page, for example CU11 periodic follow-up through the Timer, CU12 manage and cancel orders, CU14 manage diagnostic report and CU15 view medical images.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/63, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/64, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/65

### Q3. How do we split the work of Iteration 2?
We discussed how to share the analysis of the nine use cases of the Physician,
the design diagrams and the tests between the six members.

- Status: Resolved.
- Answer / conclusion: The communication diagrams are split three by three: Mina (CU10–CU12), Balota (CU13–CU15) and Ayça (CU16–CU18). Berke and Felipe make the client and server design class diagrams, and Hatim and Berke prepare the black-box test suites.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/72, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/74, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/75

## 5. Decisions made
- Iteration 1 is closed with release v0.1.0, the architectural baseline merged and the project moved to version 0.2.0-SNAPSHOT (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/58).
- Every build has to pass the JaCoCo coverage gate of 75% of lines and 70% of branches (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/60).
- The use cases of Iteration 2 keep the titles of the Requirements and use cases page.
- The communication diagrams of CU10–CU18 are split three by three between Mina, Balota and Ayça.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Communication diagrams of CU10, CU11 and CU12 | Mina | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/63, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/64, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/65 |
| Communication diagrams of CU13, CU14 and CU15 | Balota | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/77, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/66, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/67 |
| Communication diagrams of CU16, CU17 and CU18 | Ayça | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/68, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/69, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/78 |
| Client component design class diagram | Berke | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71 |
| Server component design class diagram | Felipe | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/72 |
| Black-box test suite for the examination order lifecycle | Hatim | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/74 |
| Black-box test suite for PACS images and diagnostic reports | Berke | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/75 |

## 7. Pending matters
- The JaCoCo pull request has to be reviewed and merged (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/76).

## 8. Next meeting
- Date and time: Friday 20/11/2026
- Agenda: State of Iteration 2 and start of the second delivery