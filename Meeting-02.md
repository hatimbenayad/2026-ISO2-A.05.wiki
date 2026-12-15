# Meeting 2 — Clarifications about the use case diagrams

## 1. Meeting details
- Date: 23/10/2026
- Time: 9:00 - 9:40 pm
- Location / platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Discuss the client/server side use case diagrams.

## 3. Topics discussed
- Splitting the RF → use-case mapping between the requirement owners.
- Drafting each actor's part of the client diagram and joining them into the general client diagram.
- Preparing the separate server use-case diagram.
- Planning: availability, constraints/assumptions, use-case priorities and UP iterations.
- Reviewing and approving everything before Monday.

## 4. Questions raised

### Q1. How do we split the RF → use-case mapping and the client diagram?
- Status: Resolved.
- Answer / conclusion: Each requirement owner maps their own RFs (RF → use-case ID →
  use-case name) and drafts their actor's part of the client diagram: Mina (Patient),
  Ayça (Physician, agreeing the inherited Patient functionality with Mina), Hatim
  (Administrative/Admissions) and Felipe (System Administrator). Hatim joins the four
  parts into the general client diagram.

### Q2. Who prepares the server diagram and what goes in it?
- Status: Resolved.
- Answer / conclusion: Berke. It uses a boundary called "SESCAM Radiodiagnostics Server",
  with the server use cases inside and the client application, the external systems
  (SSO, EHR, Admissions, RIS/PACS) and the timer outside as actors. Each server use case
  is linked to its RF IDs.

### Q3. How do we prepare the planning?
- Status: Resolved.
- Answer / conclusion: Balota collects everyone's availability, drafts the
  constraints/assumptions table and proposes priorities, dependencies and UP
  phase/iteration assignments once the mapping is ready. Anything uncertain is marked
  as "To confirm".

### Q4. How do we review and approve the work?
- Status: Resolved.
- Answer / conclusion: Mina ↔ Felipe and Hatim ↔ Ayça review each other's client parts,
  Berke checks client/server consistency with Hatim, and the whole team reviews Balota's
  draft. Everyone approves the final diagrams and the initial iteration allocation by
  Monday, and repository changes go through reviewed PRs.

## 5. Decisions made
- Visual Paradigm will be used for the diagrams.
- The client and server use-case diagrams will be separate.
- Each requirement owner maps their own RFs to use cases (RF → use-case ID → use-case name)
  and drafts their actor's part of the client diagram.
- Hatim will join the four parts into the general client diagram.
- Every portion is reviewed by another member before approval, and any change to repository
  files goes through a reviewed PR.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| RF01–RF09 mapping table and Patient part of the client diagram | Mina | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/14 |
| RF10–RF18 mapping table and Physician part of the client diagram (agree inherited Patient functionality with Mina) | Ayça | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/15 |
| RF19–RF26 mapping table, Administrative/Admissions part, and combine the four parts into the general client diagram | Hatim | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/13 |
| RF27–RF32 mapping table, System Administrator part, and finish the effort-estimation update in use-case.md | Felipe | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/16 |
| General server use-case diagram: check E01–E04, list the server use cases linked to their RFs, draw the diagram and upload the editable file and a readable export to GitHub, linked from the wiki | Berke | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/17 |
| Collect everyone's availability, draft the constraints/assumptions table and propose use-case priorities, dependencies and UP phase/iteration assignments | Balota | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18 |
| Review client portions: Mina ↔ Felipe, Hatim ↔ Ayça | Mina, Felipe, Hatim, Ayça | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/12 |
| Check client/server consistency | Berke and Hatim | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/12, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/29 |
| Review Balota's planning draft | Whole team | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/31 |
| Approve the final diagrams and the initial iteration allocation, and update issues and wiki links | Everyone | Monday 26/10/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/12, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/24 |

## 7. Pending matters
- Create the GitHub issues for each task and add the links here.
- Berke has to confirm that the external actors E01–E04 are correct.
- Balota needs everyone's weekly availability to fill in the constraints/assumptions table.
  Anything we're not sure about stays marked as "To confirm".

## 8. Next meeting
- Date and time: Not yet agreed.
- Agenda: Approve the client and server diagrams, the RF → use-case mapping and the
  initial iteration allocation.