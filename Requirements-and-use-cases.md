# Requirements and use cases

## 1. Actors

### 1.1 Human actors

| ID | Actor | Responsibilities |
|---|---|---|
| A01 | Patient | Consult and manage their appointments, receive notifications, consult procedure history, submit incidents and surveys, and access follow-up information. |
| A02 | Physician | Order diagnostic procedures and follow-ups, track orders, manage diagnostic reports and images for assigned patients, record execution details, and consult metrics. Also has applicable patient functionality (`D-007`, `D-018`). |
| A03 | Administrative/Admissions Personnel | Manage patient demographics, finalize appointment bookings, manage schedules and waiting lists, and generate operational reports. |
| A04 | System Administrator | Configure the system, manage roles and permissions, audit activity, manage external integrations, and generate global statistics. |

### 1.2 External system actors

| ID | External Actor | Interaction Described in the Specification |
|---|---|---|
| E01 | Corporate SSO Service | Supports corporate sign-on integration. |
| E02 | Electronic Health Records (EHR) System | Exchanges clinical information with the application. |
| E03 | Patient Administration/Admissions System | Integrates with patient administration and admission services. |
| E04 | RIS/PACS Platform | Integrates departmental radiology information and medical imaging services. |

## 2. Functional requirements

### 2.1 Patient

Responsible member: Mina

| ID | Description | Actor |
|----|-------------|-------|
| RF01 | The system shall allow patients to consult their scheduled appointments. | Patient |
| RF02 | The system shall allow patients to confirm scheduled appointments. | Patient |
| RF03 | The system shall allow patients to request appointment rescheduling. | Patient |
| RF04 | The system shall allow patients to cancel scheduled appointments. | Patient |
| RF05 | The system shall automatically notify patients about appointments, preparation instructions, and diagnostic report availability, including appointment reminders. | Patient |
| RF06 | The system shall allow patients to consult the history of their completed diagnostic procedures. | Patient |
| RF07 | The system shall allow patients to submit incident reports. | Patient |
| RF08 | The system shall allow patients to complete and submit satisfaction surveys. | Patient |
| RF09 | The system shall allow patients to access clinical guidelines and scheduling information for follow-up examinations and periodic checkups. | Patient |

### 2.2 Physician

Responsible member: Ayça

| ID | Description | Actor |
|----|-------------|-------|
| RF10 | The system shall allow physicians to order diagnostic procedures, specifying clinical indication, clinical justification, and priority level (urgent/stat, preferential, routine). | Physician |
| RF11 | The system shall allow physicians to order periodic follow-up procedures with defined recurrence intervals, from which the system automatically generates the corresponding future scheduling requirements. | Physician |
| RF12 | The system shall allow physicians to manage and track the fulfillment status of their procedure orders. | Physician |
| RF13 | The system shall allow physicians to consult available clinical execution schedules. | Physician |
| RF14 | The system shall allow physicians to create, edit, and review diagnostic reports for their assigned patients. | Physician |
| RF15 | The system shall allow physicians to view the medical images associated with a diagnostic report of their assigned patients. | Physician |
| RF16 | The system shall allow physicians to record procedure execution details. | Physician |
| RF17 | The system shall allow physicians to document clinical or operational incidents. | Physician |
| RF18 | The system shall allow physicians to consult metrics about their orders, including waiting times, technical resource utilization, and follow-up protocol adherence. | Physician |

### 2.3 Administrative / Admissions Personnel

Responsible member: Hatim

| ID | Functional Requirement | Actor |
|----|------------------------|-------|
| RF19 | The system shall allow administrative personnel to register, modify, and discharge patients within the system. | Administrative/Admissions Personnel |
| RF20 | The system shall allow administrative personnel to allocate appointment slots and finalize bookings for physician-ordered procedures. | Administrative/Admissions Personnel |
| RF21 | The system shall allow administrative personnel to reschedule appointments. | Administrative/Admissions Personnel |
| RF22 | The system shall allow administrative personnel to cancel appointments. | Administrative/Admissions Personnel |
| RF23 | The system shall allow administrative personnel to manage daily schedules and worklists for medical staff. | Administrative/Admissions Personnel |
| RF24 | The system shall allow administrative personnel to manage patient waiting lists and triage priority tiers. | Administrative/Admissions Personnel |
| RF25 | The system shall allow administrative personnel to manage calendar schedule openings. | Administrative/Admissions Personnel |
| RF26 | The system shall allow administrative personnel to generate operational reports on schedule occupancy, patient waiting times, and appointment cancellations. | Administrative/Admissions Personnel |

### 2.4 System Administrator

Responsible member: Felipe

| ID | Description | Actor |
|----|-------------|-------|
| RF27 | The system shall allow administrators to maintain the examination-type catalogue, including modality, required equipment/room, estimated duration, preparation instructions, contrast requirements, informed consent protocols, safety constraints, clinical priority, and follow-up eligibility. | System administrator |
| RF28 | The system shall allow administrators to configure protocols, schedules, appointment-booking policies, and priorities. | System administrator |
| RF29 | The system shall allow administrators to manage user roles and permissions. | System administrator |
| RF30 | The system shall provide auditing of activities and access to clinical data. | System administrator |
| RF31 | The system shall support administrator management of integrations with SSO, EHR, admissions, and RIS/PACS. | System administrator; relevant external systems |
| RF32 | The system shall allow administrators to generate global statistics and usage reports. | System administrator |

## 3. Requirement identification decisions

The identification, structuring, and granularity of the project's requirements were guided by the official course specification and formalized through team decisions documented in [DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md):

### 3.1 Source and Granularity (32 Functional Requirements)
- **Direct Extraction from Specification:** The 32 functional requirements (RF01–RF32) were directly derived from the course specification (pages 1–3), treating each individual bullet point under the actor interaction sections as an independent functional requirement.
- **Scope & Boundaries:** Requirements are strictly focused on functional interactions within the SESCAM Radiodiagnostics system. Non-functional and quality constraints (ISO/IEC 25010 compliance, response times, security standards) are separated into project constraints and assumptions.

### 3.2 1:1 Mapping between Requirements and Use Cases (Assumption A01)
- **Principle:** In accordance with course guidelines (Spec p.5) and project planning assumption **A01**, each functional requirement maps to exactly one client use case (1:1):  
  `RF(i) ⟷ CU(i)` for all `i ∈ {01, ..., 32}`.
- **Justification:** Prevents scope ambiguity, guarantees bidirectional traceability from requirements to code and test cases, and establishes a predictable baseline for effort estimation (RADIT).

### 3.3 Work Partitioning by Actor (Decision D-001)
- **Decision:** As agreed in [Meeting 01](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Minutes-of-meetings) (Decision [D-001](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-001--division-of-functional-requirements-and-use-case-diagrams-by-actor-mina-ay%C3%A7a-hatim-felipe)), both the requirements review and the use-case modeling were divided among four team members by user profile:
  - **Mina:** Patient requirements (RF01–RF09) and Patient use case diagram ([Issue #7](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/7)).
  - **Ayça:** Physician requirements (RF10–RF18) and Physician use case diagram ([Issue #8](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/8)).
  - **Hatim:** Administrative/Admissions requirements (RF19–RF26) and Administrative use case diagram ([Issue #9](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/9)).
  - **Felipe:** System Administrator requirements (RF27–RF32) and System Administrator use case diagram ([Issue #10](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/10)).
- **Justification:** Enables parallel progress so the team finishes both requirements validation and diagramming much faster while establishing clear individual ownership.

### 3.4 Actor Inheritance and Functional Reuse (Decisions D-007 & D-018)
- **Decision:** To model the specification rule granting physicians *"all applicable Patient features"* (Spec p. 2) without visual duplication, the `Physician` actor inherits from (`specializes`) the `Patient` actor in the combined client use-case diagram (Decisions [D-007](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-007--actor-inheritance-physician-specializes-patient) and **D-018**, tracked in [Issue #28](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28) and [Issue #36](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/36)).
- **Scope & Exclusions:** Inherited `CU01–CU09` apply strictly to the physician's **own personal care as a patient** (plus shared notifications `CU05` and follow-up guidelines `CU09`), whereas patient-exclusive clinical flows (`CU02–CU04`, `CU07` replaced by `CU17`, and `CU08` Satisfaction survey) are excluded from the physician's professional workflow; assigned patient clinical access uses `CU12–CU15`.

### 3.5 Separation of Client and Server Concerns (Decisions D-006 & D-008)
- **Decision:** The team established a strict architectural separation between client UI interactions (CU01–CU32) and backend server orchestrations (SCU01–SCU13) (Decisions [D-006](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-006--separate-client-and-server-use-case-diagrams) and [D-008](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-008--server-system-boundary-and-external-system-actors-e01e04)).
- **External Integration:** Interactions with external hospital platforms (E01 Corporate SSO, E02 EHR, E03 Admissions, E04 RIS/PACS) and the automated background Timer are encapsulated within the server boundary, keeping client interfaces lightweight and decoupled from backend healthcare protocol adaptations.

### 3.6 Non-Destructive Operations & Audit Traceability (Decision D-015)
- **Decision:** In accordance with clinical compliance (Decision [D-015](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-015--clinical-records-deactivation-and-cancellation-instead-of-destructive-deletion)), cancellation and patient discharge requirements (RF04, RF19, RF22) are modeled as logical status updates (`CANCELLED`, `INACTIVE`) rather than permanent database deletions.
- **Justification:** Complies with Spanish and European healthcare regulations (LOPD/GDPR) and SESCAM clinical audit logging requirements (RF30 / CU30).

## 4. Requirement-to-use-case mapping

Status: Completed (`RF01–RF32` mapped 1:1 to `CU01–CU32` per Assumption A01).

| Requirement ID | Use-case ID | Use-case Name | Actor |
|---|---|---|---|
| RF01 | CU01 | Consult scheduled appointments | Patient (inherited by Physician for own care, D-018) |
| RF02 | CU02 | Confirm appointment | Patient |
| RF03 | CU03 | Request appointment rescheduling | Patient |
| RF04 | CU04 | Cancel appointment | Patient |
| RF05 | CU05 | Receive notifications and reminders | Patient (shared alert mechanism, D-018) |
| RF06 | CU06 | Consult procedure history | Patient (inherited by Physician for own care, D-018) |
| RF07 | CU07 | Submit incident report | Patient |
| RF08 | CU08 | Complete satisfaction survey | Patient |
| RF09 | CU09 | Consult follow-up information and guidelines | Patient (inherited by Physician, D-018) |
| RF10 | CU10 | Order diagnostic procedure | Physician |
| RF11 | CU11 | Order periodic follow-up | Physician |
| RF12 | CU12 | Manage procedure orders | Physician |
| RF13 | CU13 | Consult execution schedules | Physician |
| RF14 | CU14 | Manage diagnostic report | Physician |
| RF15 | CU15 | View medical images | Physician |
| RF16 | CU16 | Record procedure execution | Physician |
| RF17 | CU17 | Document incident | Physician |
| RF18 | CU18 | Consult order metrics | Physician |
| RF19 | CU19 | Manage patient demographics | Administrative/Admissions Personnel |
| RF20 | CU20 | Allocate appointment slots and finalize bookings | Administrative/Admissions Personnel |
| RF21 | CU21 | Reschedule appointment | Administrative/Admissions Personnel |
| RF22 | CU22 | Cancel appointment | Administrative/Admissions Personnel |
| RF23 | CU23 | Manage daily schedules and worklists | Administrative/Admissions Personnel |
| RF24 | CU24 | Manage waiting lists and triage priorities | Administrative/Admissions Personnel |
| RF25 | CU25 | Manage calendar schedule openings | Administrative/Admissions Personnel |
| RF26 | CU26 | Generate operational reports | Administrative/Admissions Personnel |
| RF27 | CU27 | Maintain examination-type catalogue | System Administrator |
| RF28 | CU28 | Configure protocols, schedules and booking policies | System Administrator |
| RF29 | CU29 | Manage user roles and permissions | System Administrator |
| RF30 | CU30 | Audit activity and clinical data access | System Administrator |
| RF31 | CU31 | Manage external system integrations | System Administrator |
| RF32 | CU32 | Generate global statistics and usage reports | System Administrator |

## 5. General use-case diagrams

### 5.1 Client diagrams

#### Patient
Responsible member: Mina  
Coverage: `RF01–RF09` / `CU01–CU09`  
Status: Merged into `develop` (Issue [#14](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/14), PR [#20](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/20)).

- Diagram export: [patient-use-cases.png](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/patient/patient-use-cases.png)
- Editable Visual Paradigm project: [patient-use-cases.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/patient/patient-use-cases.vpp)

#### Physician
Responsible member: Ayça  
Coverage: `RF10–RF18` / `CU10–CU18`  
Status: Merged into `develop` (Issue [#15](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/15), PR [#21](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/21)).

- Diagram export: [physician-use-cases-diagram.jpg](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/Physician/physician-use-cases-diagram.jpg)
- Editable Visual Paradigm project: [physician-use-cases-diagram.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/Physician/physician-use-cases-diagram.vpp)

#### Combined Patient & Physician Client Diagram (Actor Inheritance)
Responsible members: Mina & Ayça  
Coverage: `CU01–CU18` with UML Generalization (`Physician ──▷ Patient`, per D-007 & D-018)  
Status: Initial diagram merged in PR [#33](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/33) (Issue [#28](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28)); generalization fix merged via PR [#51](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/51) (Issue [#36](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/36)).

- Diagram export: [patient-physician-use-cases.png](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/patient-physician/patient-physician-use-cases.png)
- Editable Visual Paradigm project: [patient-physician-use-cases.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/patient-physician/patient-physician-use-cases.vpp)

#### Administrative / Admissions Personnel
Responsible member: Hatim  
Coverage: `RF19–RF26` / `CU19–CU26`  
Status: Merged into `develop` (Issue [#13](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/13), PR [#19](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/19)).

- Diagram export: [administrative-use-cases.png](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/administrative/administrative-use-cases.png)
- Editable Visual Paradigm project: [administrative-use-cases.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/administrative/administrative-use-cases.vpp)

#### System Administrator
Responsible member: Felipe  
Coverage: `RF27–RF32` / `CU27–CU32`  
Status: Merged into `develop` (Issues [#16](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/16), [#30](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/30)).

- Diagram export: [Screenshot_1.png](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/System%20Administrator/Screenshot_1.png)
- Editable Visual Paradigm project: [diagram.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/System%20Administrator/diagram.vpp)

### 5.2 Server diagram
Responsible member: Berke

#### 1. Verification of External System Actors (E01–E04) and Server Context Actors
| Actor ID / Name | Role in the Server Use-Case Diagram |
|---|---|
| **Client Application** | Front-end client application mediating requests from human actors (A01–A04) to the server. |
| **Timer** | Time-based trigger for automated patient notifications/reminders (RF05) and automatic generation of periodic follow-up scheduling requirements (RF11). |
| **E01 — Corporate SSO Service** | Supports corporate single sign-on authentication and integration management (RF29, RF31). |
| **E02 — Electronic Health Records (EHR) System** | Exchanges clinical information, diagnostic orders, and diagnostic reports with the server (RF10, RF11, RF12, RF14, RF16, RF31). |
| **E03 — Patient Administration/Admissions System** | Integrates patient demographics, admissions, appointments, and scheduling/waiting list services (RF01–RF04, RF19–RF25, RF31). |
| **E04 — RIS/PACS Platform** | Integrates departmental radiology execution/reporting data and medical imaging retrieval (RF14, RF15, RF16, RF31). |

#### 2. Server Use-Case to Functional Requirement (RF01–RF32) Mapping
| Server Use-Case ID | Server Use-Case Name | Linked Functional Requirements (RF IDs) | Participating External / Server Actors |
|---|---|---|---|
| **SCU01** | Authenticate and authorize user | RF29, RF31 | Client Application, E01 (Corporate SSO Service) |
| **SCU02** | Manage patient demographics and admissions | RF19 | Client Application, E03 (Patient Administration/Admissions System) |
| **SCU03** | Process appointment bookings and changes | RF01, RF02, RF03, RF04, RF20, RF21, RF22 | Client Application, E03 (Patient Administration/Admissions System) |
| **SCU04** | Send automated notifications and reminders | RF05 | Timer, Client Application |
| **SCU05** | Manage diagnostic orders and periodic follow-ups | RF09, RF10, RF11, RF12 | Client Application, E02 (Electronic Health Records System), Timer |
| **SCU06** | Manage schedules, worklists, and waiting lists | RF13, RF23, RF24, RF25 | Client Application, E03 (Patient Administration/Admissions System) |
| **SCU07** | Manage diagnostic reports and procedure execution | RF06, RF14, RF16 | Client Application, E02 (Electronic Health Records System), E04 (RIS/PACS Platform) |
| **SCU08** | Retrieve and consult medical images | RF15 | Client Application, E04 (RIS/PACS Platform) |
| **SCU09** | Record incidents and satisfaction surveys | RF07, RF08, RF17 | Client Application |
| **SCU10** | Generate operational, clinical, and global reports | RF18, RF26, RF32 | Client Application |
| **SCU11** | Configure catalogue, protocols, and policies | RF27, RF28 | Client Application |
| **SCU12** | Audit clinical data access and system activity | RF30 | Client Application |
| **SCU13** | Manage external system integrations | RF31 | Client Application, E01, E02, E03, E04 |

#### 3. SESCAM Radiodiagnostics Server Use-Case Diagram
![SESCAM Radiodiagnostics Server Use-Case Diagram](https://github.com/user-attachments/assets/ed50c516-53c4-460f-b8fc-2fcf2a6b303b)

- **Editable Visual Paradigm Source (`.vpp`):** [server-use-case-diagram.zip](https://github.com/user-attachments/files/33927425/server-use-case-diagram.zip)
- **Readable Diagram Export (`.png`):** [server-use-case-diagram.png](https://github.com/user-attachments/assets/ed50c516-53c4-460f-b8fc-2fcf2a6b303b)

# Master Requirements Traceability Matrix (RTM)
Target Page in Wiki: Requirements and Use Cases (https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Requirements-and-use-cases)
Location to place: At the bottom of the page, under a new header: `## 4. Master Requirements Traceability Matrix (RTM)`

---

## 4. Master Requirements Traceability Matrix (RTM)

In accordance with ISO/IEC 12207 standards and the Unified Development Process (UDP), this matrix establishes complete bidirectional traceability from customer requirements through analysis models, design contracts, server/client implementation classes, automated test suites, and target product release milestones.

| Req ID | Functional Requirement Summary | Actor Scope | Use Case (Analysis) | Communication Diagram | Design Contract / DTO (common-contracts) | Implementation Class (server / client) | Automated Test Suite (server / client test) | Release Target |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **RF01** | Consult scheduled appointments | Patient | CU01 | `CU01-communication.png` | `AppointmentDTO` | `AppointmentService` | `AppointmentServiceTest` | `v0.1.0` |
| **RF02** | Confirm scheduled appointments | Patient | CU02 | `CU02-communication.png` | `AppointmentStatusUpdateDTO` | `AppointmentService` | `AppointmentServiceTest` | `v0.1.0` |
| **RF03** | Request appointment reschedule | Patient | CU03 | `CU03-communication.png` | `RescheduleRequestDTO` | `RescheduleService` | `RescheduleServiceTest` | `v0.2.0` |
| **RF04** | Cancel scheduled appointments | Patient | CU04 | `CU04-communication.png` | `CancellationDTO` | `AppointmentService` | `AppointmentServiceTest` | `v0.1.0` |
| **RF05** | Automated notification alerts | Patient | CU05, SCU01 | `CU05-communication.png` | `NotificationDTO` | `NotificationService` | `NotificationServiceTest` | `v0.3.0` |
| **RF06** | Consult completed procedure history | Patient | CU06 | `CU06-communication.png` | `ClinicalHistoryDTO` | `ClinicalRecordService` | `ClinicalRecordServiceTest` | `v0.2.0` |
| **RF07** | Submit incident report | Patient | CU07 | `CU07-communication.png` | `IncidentReportDTO` | `IncidentService` | `IncidentServiceTest` | `v0.3.0` |
| **RF08** | Complete satisfaction surveys | Patient | CU08 | `CU08-communication.png` | `SurveyResponseDTO` | `SurveyService` | `SurveyServiceTest` | `v0.4.0` |
| **RF09** | Clinical preparation guidelines | Patient | CU09 | `CU09-communication.png` | `GuidelineDTO` | `GuidelineService` | `GuidelineServiceTest` | `v0.2.0` |
| **RF10** | Order diagnostic procedures | Physician | CU10 | `CU10-communication.png` | `ExaminationOrderCreationRequest` | `ExaminationOrderService` | `ExaminationOrderServiceTest` | `v0.1.0` |
| **RF11** | Order recurring follow-up procedures | Physician | CU11 | `CU11-communication.png` | `RecurrenceScheduleDTO` | `ExaminationOrderService` | `ExaminationOrderServiceTest` | `v0.2.0` |
| **RF12** | Track order fulfillment status | Physician | CU12 | `CU12-communication.png` | `ExaminationOrderRequest` | `ExaminationOrderService` | `ExaminationOrderServiceTest` | `v0.2.0` |
| **RF13** | Consult staff execution schedules | Physician | CU13 | `CU13-communication.png` | `ScheduleQueryDTO` | `ScheduleService` | `ScheduleServiceTest` | `v0.2.0` |
| **RF14** | Create and edit diagnostic reports | Physician | CU14 | `CU14-communication.png` | `DiagnosticReportDto` | `DiagnosticReportService` | `DiagnosticReportServiceTest` | `v0.3.0` |
| **RF15** | View PACS medical images | Physician | CU15 | `CU15-communication.png` | `DicomSeriesDto` | `PacsIntegrationService` | `PacsIntegrationServiceTest` | `v0.3.0` |
| **RF16** | Record procedure execution details | Physician | CU16 | `CU16-communication.png` | `ExecutionLogDTO` | `ProcedureService` | `ProcedureServiceTest` | `v0.3.0` |
| **RF17** | Document clinical incidents | Physician | CU17 | `CU17-communication.png` | `ClinicalIncidentDto` | `DiagnosticReportService` | `DiagnosticReportServiceTest` | `v0.3.0` |
| **RF18** | Consult order metrics and SLA | Physician | CU18 | `CU18-communication.png` | `MetricsSummaryDTO` | `AnalyticsService` | `AnalyticsServiceTest` | `v0.4.0` |
| **RF19** | Patient registration and discharge | Admin | CU19 | `CU19-communication.png` | `PatientDTO` | `PatientService` | `PatientServiceTest` | `v0.1.0` |
| **RF20** | Slot allocation and booking | Admin | CU20 | `CU20-communication.png` | `BookingConfirmationDTO` | `BookingService` | `BookingServiceTest` | `v0.1.0` |
| **RF21** | Reschedule appointments | Admin | CU21 | `CU21-communication.png` | `AdminRescheduleDTO` | `BookingService` | `BookingServiceTest` | `v0.2.0` |
| **RF22** | Cancel appointments | Admin | CU22 | `CU22-communication.png` | `AdminCancelDTO` | `BookingService` | `BookingServiceTest` | `v0.1.0` |
| **RF23** | Manage medical staff worklists | Admin | CU23 | `CU23-communication.png` | `WorklistAssignmentDTO` | `WorklistService` | `WorklistServiceTest` | `v0.2.0` |
| **RF24** | Waiting list and triage priorities | Admin | CU24 | `CU24-communication.png` | `TriageQueueDTO` | `WaitingListService` | `WaitingListServiceTest` | `v0.2.0` |
| **RF25** | Open calendar schedule slots | Admin | CU25 | `CU25-communication.png` | `CalendarTemplateDTO` | `ScheduleService` | `ScheduleServiceTest` | `v0.2.0` |
| **RF26** | Operational occupancy reports | Admin | CU26 | `CU26-communication.png` | `OccupancyReportDTO` | `ReportingService` | `ReportingServiceTest` | `v0.4.0` |
| **RF27** | Manage user accounts and roles | SysAdmin | CU27 | `CU27-communication.png` | `UserAccountDTO` | `UserSecurityService` | `UserSecurityServiceTest` | `v0.1.0` |
| **RF28** | Configure department modalities | SysAdmin | CU28 | `CU28-communication.png` | `ModalityConfigDTO` | `ConfigurationService` | `ConfigurationServiceTest` | `v0.2.0` |
| **RF29** | Manage clinical exam types | SysAdmin | CU29 | `CU29-communication.png` | `ExamCatalogDTO` | `CatalogService` | `CatalogServiceTest` | `v0.2.0` |
| **RF30** | Database backup and recovery | SysAdmin | CU30, SCU02 | `CU30-communication.png` | `BackupStatusDTO` | `BackupRecoveryService` | `BackupRecoveryServiceTest` | `v0.4.0` |
| **RF31** | Integration with SSO, EHR, and PACS | SysAdmin | CU31, SCU03 | `CU31-communication.png` | `IntegrationEndpointDTO` | `MockEhrAdapter` / `MockPacsAdapter` | `MockEhrAdapterTest` / `MockPacsAdapterTest` | `v0.3.0` |
| **RF32** | Consult system audit logs | SysAdmin | CU32 | `CU32-communication.png` | `AuditEntryDTO` | `AuditLogService` | `AuditLogServiceTest` | `v0.2.0` |

