# Meeting 01 — Initial Project Discussion

## 1. Meeting details
- Date: 19/10/2026
- Time: 9:00 pm - 9:30 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
The main objective of this session is to present the proyect between all the group members and the assigments of rolls.

## 3. Topics discussed
- How Maven will be used to organize the project.
- Which software to use for creating the use-case diagram.
- How to represent human actors and external systems, including their interactions with the application.
- Assigment of the functional requierements to each group member.

## 4. Questions raised

### Q1. How will we use Maven in our project?
We discussed how Maven should be used to organize the project
and its components.

- Status: Pending clarification.
- Answer / conclusion: Not yet recorded.

### Q2. Which software will we use to create the use-case diagram?
We raised the question of which diagramming tool to use,
taking the course requirements into account.

- Status: Pending clarification.
- Answer / conclusion: Not yet recorded.

### Q3. How should we represent interactions involving human actors
and external systems in the use-case diagram?
We raised doubts about how human actors and external systems
interact with our application, and whether interactions between
actors should appear in the diagram.

- Status: Pending clarification.
- Answer / conclusion: Not yet recorded.

## 5. Decisions made
The general use case diagram will be created by a selected group member (later on) by assembling the use cases each member was assigned once they are finished.


## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Use case diagram of the System administrators functional requierement  | FELIPE DIONISIO BECERRA SANGEORZAN | 27/10/2026 |https://github.com/hatimbenayad/2026-ISO2-A.05/issues/10 |
| Use case diagram of the Patients functional requierement  | MINA ÖZDOGAN | 27/10/2026  | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/7 |
| Use case diagram of the Administrative/admissions personnel functional requierement  | HATIM BEN AYAD | 27/10/2026  | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/9 |
| Use case diagram of the Physicians  functional requierement  | AYÇA GÖRGÜLÜ | 27/10/2026  | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/8 |


## 7. Pending matters
- Clarify how Maven will be used in the project.
- Confirm the software to use for the use-case diagram.
- Resolve the questions about human actors and external systems.

## 8. Next meeting
- Date and time: Not yet agreed
- Agenda: Not yet agreed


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
| Check client/server consistency | Berke and Hatim | Monday 26/10/2026 | To be added |
| Review Balota's planning draft | Whole team | Monday 26/10/2026 | To be added |
| Approve the final diagrams and the initial iteration allocation, and update issues and wiki links | Everyone | Monday 26/10/2026 | To be added |

## 7. Pending matters
- Create the GitHub issues for each task and add the links here.
- Berke has to confirm that the external actors E01–E04 are correct.
- Balota needs everyone's weekly availability to fill in the constraints/assumptions table.
  Anything we're not sure about stays marked as "To confirm".

## 8. Next meeting
- Date and time: Not yet agreed.
- Agenda: Approve the client and server diagrams, the RF → use-case mapping and the
  initial iteration allocation.

# Meeting 3 — Diagram reviews and planning constraints

## 1. Meeting details
- Date: 01/11/2026
- Time: 9:00 pm - 9:30 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Discuss the combined Patient–Physician diagram, the diagram reviews, the server diagram branch and the constraints and assumptions for the planning.

## 3. Topics discussed
- Joining the Patient and Physician parts into one combined client diagram.
- Changing the review pairs for the client diagrams.
- Creating a branch for the server diagram.
- Filling in the constraints and assumptions on the Planification page.

## 4. Questions raised

### Q1. How do we join the Patient and Physician parts of the client diagram?
We discussed how to put the Patient and Physician parts together,
since the Physician also uses part of the Patient functionality.

- Status: Resolved.
- Answer / conclusion: Ayça and Mina create one combined Patient–Physician diagram together.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28

### Q2. How do we review the diagrams and upload them to the repository?
We raised the question of who reviews each diagram before it is merged,
and how the server diagram gets into the repository, since it was only
attached to its issue.

- Status: Resolved.
- Answer / conclusion: Mina ↔ Ayça and Hatim ↔ Felipe review each other's diagrams. Berke creates his own branch for the server diagram, so it goes through a reviewed PR like the rest of the diagrams.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/30, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/29

### Q3. Who fills in the constraints and assumptions on the Planification page?
We discussed the constraints and assumptions table agreed in Meeting 2,
which was not on the wiki yet.

- Status: Resolved.
- Answer / conclusion: Balota populates the Planification wiki page with the constraints and assumptions, each one with its source. Anything we're not sure about stays marked as "To confirm".
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/31

## 5. Decisions made
- Ayça and Mina will create the combined Patient–Physician client diagram (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28).
- Mina and Ayça will review each other's diagrams, and Hatim and Felipe will review each other's diagrams (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/30).
- Berke will create his own branch for the server diagram and upload it through a reviewed PR (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/29).
- Balota will populate the Planification wiki page with the constraints and assumptions (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/31).

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Combined Patient–Physician client diagram | Ayça and Mina | Friday 06/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28 |
| Review each other's diagrams: Mina ↔ Ayça | Mina and Ayça | Friday 06/11/2026 | To be added |
| Create the branch for the server diagram and upload it through a PR | Berke | Friday 06/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/29 |
| Populate the Planification wiki page with the constraints and assumptions | Balota | Friday 06/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/31 |
| Review each other's diagrams: Hatim ↔ Felipe | Hatim and Felipe | Friday 06/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/30 |

## 7. Pending matters
- Create the GitHub issue for the Mina ↔ Ayça review and add the link here.
- Hatim has to join the combined Patient–Physician diagram with the Administrative and System Administrator parts into the general client diagram.
- Balota needs everyone's weekly availability to fill in the Planification page.

## 8. Notes
- Balota did not do her part agreed in Meeting 2: collecting everyone's availability and drafting the constraints/assumptions table (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18).

## 9. Next meeting
- Date and time: 06/11/2026, 9:00 pm - 9:30 pm
- Agenda: Not yet agreed
