# Meeting 4 — General client diagram, planning and Elaboration tasks

## 1. Meeting details
- Date: 06/11/2026
- Time: 9:00 pm - 9:30 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Discuss the general client diagram, the remaining sections of the Planification page and the first tasks of the Elaboration iteration.

## 3. Topics discussed
- Joining the four actor parts into the general client diagram.
- Representing the Physician as a specialization of the Patient.
- Splitting the remaining sections of the Planification page.
- Setting up the Maven multi-module structure.
- Preparing the domain entities and the mock adapters for the external systems.
- Publishing the minutes of the meetings on the wiki.

## 4. Questions raised

### Q1. How do we finish the general client diagram?
We discussed how to join the four actor parts into one diagram,
and how to show that the Physician also uses the Patient functionality.

- Status: Resolved.
- Answer / conclusion: Mina joins the four parts into the general client diagram, with the Physician as a specialization of the Patient. Ayça writes the justification table for this on #28 and reviews Mina's PR. Hatim coordinates the Administrative and System Administrator parts and does the final review and merge.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/35, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/36, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/37

### Q2. How do we finish the Planification page?
We raised the question of how to split the sections of the Planification page
that are still empty before Theoretical Assignment 1.

- Status: Resolved.
- Answer / conclusion: Balota fills in the team availability, the assumptions that are still "To confirm", the risk matrix and the links to the supporting documents. Berke writes the planning approach, the use-case priorities and phases, the effort estimates, the AI costs and budget, and the release calendar. Both edit the wiki directly, without PRs.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/38, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/39, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/40

### Q3. How do we start the Elaboration iteration?
We discussed the first technical tasks of the Elaboration iteration,
which ends with Theoretical Assignment 1 on 13/11/2026.

- Status: Resolved.
- Answer / conclusion: Hatim prepares the root pom.xml and the submodules, and Felipe checks that the build works on every operating system and adds the Maven Wrapper. Felipe creates the main domain entities, and Berke creates the interfaces and the mock adapters for SSO, EHR, Admissions and RIS/PACS. Hatim reviews the code and checks that the tests run.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/41, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/44

## 5. Decisions made
- Mina will join the four parts into the general client diagram, and the Physician will be a specialization of the Patient (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/35).
- Hatim will do the final review and merge of the general client diagram (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/35).
- Balota and Berke will split the remaining sections of the Planification page (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/38).
- Wiki pages will be edited directly, without PRs. Changes to the repository still go through reviewed PRs (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/38).
- The release calendar will follow the course dates: Theoretical Assignment 1 on 13/11, no in-person lab session during Santa Tecla week (30/10–06/11, remote asynchronous work continued) and the final lab deliverable on 15/12 (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/40).
- The Elaboration iteration will start with the Maven multi-module structure, the domain entities and the mock adapters for the external systems (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/41, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/44).
- Felipe will write and publish the minutes of the meetings on the wiki, and Hatim will review them (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/47).

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Physician–Patient justification table and review of Mina's PR | Ayça | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/36 |
| General client diagram (.vpp and .png) | Mina | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/37 |
| Coordination, final review and merge of the general client diagram | Hatim | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/35 |
| Team availability, assumptions, risk matrix and supporting documents on the Planification page | Balota | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/39 |
| Planning approach, priorities and phases, effort estimates, AI budget and release calendar on the Planification page | Berke | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/40 |
| Root pom.xml and submodule structure | Hatim | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/42 |
| Build check on every operating system and Maven Wrapper | Felipe | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/43 |
| Main domain entities: User, Role, Patient and MedicalRecord | Felipe | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/45 |
| Interfaces and mock adapters for SSO, EHR, Admissions and RIS/PACS | Berke | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/46 |
| Minutes of meetings 01 to 04 on the wiki | Felipe | Friday 13/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/48 |

## 7. Pending matters
- Hatim and Felipe still have to review each other's diagrams (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/30).
- The PR with the updated DECISIONS.md has to be reviewed (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/34).

## 8. Next meeting
- Date and time: 08/11/2026, 9:00 pm - 9:30 pm
- Agenda: Not yet agreed
