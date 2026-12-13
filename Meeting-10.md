# Meeting 10 — Contracts baseline delivery, Visual Paradigm BCE modeling standards, and Stage 1 execution

## 1. Meeting details
- Date: 29/11/2026
- Time: 7:00 pm - 7:45 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Review the completed contracts baseline (Issue #120, PR #165), establish unified Visual Paradigm BCE modeling procedures for Stage 1 communication diagrams, and resolve team architectural questions regarding patient data isolation and non-destructive entity lifecycles.

## 3. Topics discussed
- Review of Pull Request #165 (`feature/It3-common-contracts-baseline` closing Issue #120):
  - 31 immutable Java 21 record DTOs, domain models, and service interfaces implemented strictly in `common-contracts/` with zero external dependencies.
  - Five unit test suites covering 100% of constructor invariants, null checks, defensive copying (`List.copyOf`), and range validations.
  - Verification with `./mvnw clean verify -am -Djava.awt.headless=true` passing with zero test errors and green JaCoCo coverage gates.
  - Successful execution of GitHub Actions CI workflow (passed in 21 seconds). The review goes to Felipe (@Felipe-Dionisio) instead of Ayça, because she is travelling.
- Visual Paradigm Community Edition authoring standards:
  - Creating separate `.vpp` project files and high-resolution `.png` exports in `docs/diagrams/analysis/` for each use case to avoid Git binary merge conflicts.
  - Applying Robustness analysis stereotypes (`<<boundary>>`, `<<control>>`, `<<entity>>`) so lifelines display the standardized BCE circle icons (`┫○`, `🔄○`, `_○_`).
  - Standardizing visual styling: Light Sky Blue fill (`#64B5F6`), black 1px borders, white canvas background, and hiding the outer frame (`sd Communication Diagram1`).
  - Requiring two light blue notes per diagram:
    1. Precondition note attached via dashed anchor to the initiating actor (`precondition: logged in with ... role (SCU01)`).
    2. Control logic note attached to the control object detailing validation checks, error exit codes, and entity state changes.
- Resolving team architectural questions (raised by Balota):
  - **Contracts scope in Stage 1:** Individual team members do **not** write contracts in Stage 1; all contracts are centralized and frozen in PR #165. Stage 1 deliverables for members are strictly the Visual Paradigm communication diagrams.
  - **Decision D-015:** Reaffirming that appointment cancellation is non-destructive; the control calls `markCancelled(reason, timestamp)` on the `Appointment` entity rather than performing a database deletion.
  - **Decision D-018:** Extending the patient data isolation check across all patient self-service diagrams (`CU01–CU04`) so patients can strictly consult, confirm, reschedule, or cancel only their own appointments (`patientId == session.patientId`).
- Redistribution of the Stage 1 diagrams, because Ayça and Mina are travelling:
  - Hatim takes CU24 and CU25 (#126, #127).
  - Berke takes CU26 and CU27 (#128, #138).
  - Felipe takes CU28 and CU29 (#139, #140).
- Admissions domain progress:
  - Standardizing CU19 (#125) by relocating the baseline diagram from `docs/diagrams/design/` to `docs/diagrams/analysis/CU19-communication.png` and `.vpp`.
  - Modeling progress on CU20 (booking), CU21 (reschedule), CU22 (cancellation), and CU23 (worklists).

## 4. Questions raised

### Q1. Do individual developers need to write Java contracts for their assigned use cases in Stage 1?
Balota asked whether developers assigned to use cases (e.g. CU01–CU04) need to implement contracts during Stage 1.

- Status: Resolved.
- Answer / conclusion: No. The shared contracts baseline was completed by Hatim in Issue #120 and submitted in PR #165. All DTO records (`AppointmentDto`, `TariffDto`, `UserAccountDto`, `AuditEntryDto`, etc.) and service interfaces (`IAppointmentService`, `IBillingService`, `IAdmissionsService`, `IAdminService`, `INotificationService`) are already written and tested in `common-contracts`. Individual developers focus strictly on authoring their BCE communication diagrams in Stage 1, and will implement the backend services in Stage 2.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/120, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/165

### Q2. How should team members manage Visual Paradigm files to prevent Git merge conflicts?
The team discussed whether to use a single shared `.vpp` project or individual `.vpp` files per use case.

- Status: Resolved.
- Answer / conclusion: Visual Paradigm `.vpp` files are binary SQLite databases that cannot be merged by Git text merge drivers. Therefore, each use case must have its own separate project file (e.g., `CU01-communication.vpp`, `CU20-communication.vpp`) committed to its dedicated feature branch (`feature/CU01-analysis-communication`, etc.). This guarantees zero merge conflicts when opening individual pull requests targeting `develop`.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/119

### Q3. How should Decision D-018 (patient privacy) and Decision D-015 (non-destructive cancellation) be shown in the diagrams?
We examined how to document authorization and soft deletion in the communication diagrams.

- Status: Resolved.
- Answer / conclusion:
  - For D-018: In all patient diagrams (CU01–CU04), the Control Note explicitly specifies: `Before 3, the control verifies that the appointment belongs to the authenticated patient (patientId == session.patientId) per D-018; otherwise flow stops (UNAUTHORIZED_ACCESS)`.
  - For D-015: In cancellation flows (CU04, CU22), the message to the `Appointment` entity is `markCancelled(reason, timestamp)` which sets status to `CANCELLED` and stamps the cancellation audit timestamp, strictly forbidding destructive deletion.
- Related issues: [DECISIONS.md · D-015](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-015--clinical-records-deactivation-and-cancellation-instead-of-destructive-deletion), [DECISIONS.md · D-018](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-018--scope-and-clinical-exclusions-of-physicianpatient-actor-generalization)

## 5. Decisions made
- PR #165 (`feature/It3-common-contracts-baseline`) is submitted for peer review. Felipe reviews it, because Ayça is travelling.
- All 23 communication diagrams must follow the standardized BCE robustness template with Light Sky Blue (`#64B5F6`) styling, separate `.vpp` project files, and high-res `.png` exports in `docs/diagrams/analysis/`.
- Every communication diagram must include an Actor Precondition Note and a Control Business Logic Note reflecting D-015, D-018, and role-based access control.
- Feature branches for Stage 1 diagrams must strictly adhere to the naming scheme `feature/CUXX-analysis-communication`.
- While Ayça and Mina are travelling, their Stage 1 diagrams are redistributed: CU24–CU25 to Hatim, CU26–CU27 to Berke and CU28–CU29 to Felipe.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Peer review and approve PR #165 (common-contracts baseline) | Felipe | 30/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/pull/165 |
| Standardize CU19 diagram in analysis directory | Hatim | 30/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/125 |
| Author and submit Admissions diagrams (CU20–CU25) | Hatim | 01/12/2026 | #121, #122, #123, #124, #126, #127 |
| Author and submit Patient self-service diagrams (CU01–CU04) | Balota | 01/12/2026 | #129, #130, #131, #132 |
| Author and submit Notification/Survey diagrams (CU05–CU09) and CU26–CU27 | Berke | 01/12/2026 | #133, #134, #135, #136, #137, #128, #138 |
| Author and submit Admin, Audit and Backup diagrams (CU28–CU32) | Felipe | 01/12/2026 | #139, #140, #141, #142, #143 |

## 7. Pending matters
- Peer review of PR #165 before merging into `develop`.
- Completion of Stage 1 communication diagrams across all six domains.

## 8. Next meeting
- Date and time: Wednesday 02/12/2026 at 9:00 pm
- Agenda: Review of Stage 1 pull requests, merging of analysis diagrams into develop, and kickoff of Stage 2 backend domain implementations.