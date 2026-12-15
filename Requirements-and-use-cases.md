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

- Diagram export: [sysadmin-use-cases.png](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/System%20Administrator/sysadmin-use-cases.png)
- Editable Visual Paradigm project: [sysadmin-use-cases.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/client/System%20Administrator/sysadmin-use-cases.vpp)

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

- **Editable Visual Paradigm Source (`.vpp`):** [server-use-case-diagram.vpp](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/server/server-use-case-diagram.vpp)
- **Readable Diagram Export (`.jpg`):** [server-use-case-diagram.jpg](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/use-cases/server/server-use-case-diagram.jpg)

---

## 6. Master Requirements Traceability Matrix (RTM)

In accordance with ISO/IEC 12207 standards and the Unified Process (UP), this matrix establishes complete bidirectional traceability from customer requirements (`RF01–RF32`) through analysis diagrams, shared contracts (`common-contracts`), implementation classes (`server` / `client`), automated test suites, and delivered releases. *(Notes: Per Decision **[D-029](Decisions)**, during `It3` implementation — Issues `#138–#143` — System Administrator `CU27–CU32` IDs were aligned to `CU27` Users/Roles, `CU28` Modalities, `CU29` Exam Catalogue, `CU30` Backups, `CU31` Integrations, and `CU32` Audit Logs while satisfying all `RF27–RF32` requirements. Per Decision **[D-032](Decisions)**, `RF24–RF26` schedule/triage allocation is satisfied across `AdmissionsService` (`CU20–CU23`) and `BillingService` (`CU24–CU26` tariffs, insurance, invoicing, and delay/admission incidents).)*

| Req ID | Functional Requirement Summary | Actor Scope | Use Case (Analysis) | Communication Diagram (`docs/diagrams/analysis/`) | Design Contract / DTO (`common-contracts`) | Implementation Class (`server` / `client`) | Automated Test Suite (`server` / `client` test) | Delivered Release |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :---: |
| **RF01** | Consult scheduled appointments | Patient (own care, D-018) | `CU01` | `CU01-communication.png` | `AppointmentDto`, `IAppointmentService` | `AppointmentService`, `PatientAppointmentView` | `PatientAppointmentBlackBoxTest`, `AppointmentServiceTest`, `PatientAppointmentViewTest` | `v0.3.0` |
| **RF02** | Confirm scheduled appointments | Patient | `CU02` | `CU02-communication.png` | `AppointmentDto`, `IAppointmentService` | `AppointmentService`, `AppointmentConfirmationPanel` | `PatientAppointmentBlackBoxTest`, `AppointmentServiceTest`, `ClientAppointmentControllerTest` | `v0.3.0` |
| **RF03** | Request appointment reschedule | Patient | `CU03` | `CU03-communication.png` | `RescheduleRequestDto`, `IAppointmentService` | `AppointmentService`, `PatientAppointmentView` | `PatientAppointmentBlackBoxTest`, `AppointmentServiceTest` | `v0.3.0` |
| **RF04** | Cancel scheduled appointments | Patient | `CU04` | `CU04-communication.png` | `AppointmentDto`, `IAppointmentService` | `AppointmentService`, `PatientAppointmentView` | `PatientAppointmentBlackBoxTest`, `AppointmentServiceTest` | `v0.3.0` |
| **RF05** | Automated notification alerts | Patient (shared, D-018) | `CU05`, `SCU04` | `CU05-communication.png` | `NotificationDto`, `NotificationType`, `INotificationService` | `NotificationDispatcher`, `NotificationHistoryService`, `ClinicalHistoryPanel` | `NotificationsAndPdfBlackBoxTest`, `NotificationDispatcherTest`, `ClientNotificationControllerTest` | `v0.3.0` |
| **RF06** | Consult completed procedure history | Patient (own care, D-018) | `CU06`, `SCU07` | `CU06-communication.png` | `ClinicalHistoryRecordDto`, `INotificationService` | `NotificationHistoryService`, `ReportPdfGenerator`, `ClinicalHistoryPanel`, `PdfExportViewerPanel` | `NotificationsAndPdfBlackBoxTest`, `NotificationHistoryServiceTest`, `ReportPdfGeneratorTest` | `v0.3.0` |
| **RF07** | Submit incident report | Patient | `CU07`, `SCU09` | `CU07-communication.png` | `ClinicalIncidentDto`, `INotificationService` | `NotificationHistoryService`, `ClinicalHistoryPanel` | `NotificationsAndPdfBlackBoxTest`, `MultiRoleNavigationAndHistoryUiTest` | `v0.3.0` |
| **RF08** | Complete satisfaction surveys | Patient | `CU08`, `SCU09` | `CU08-communication.png` | `SatisfactionSurveyDto`, `INotificationService` | `NotificationHistoryService`, `ClinicalHistoryPanel` | `NotificationsAndPdfBlackBoxTest`, `NotificationHistoryServiceTest` | `v0.3.0` |
| **RF09** | Clinical preparation guidelines | Patient (own care, D-018) | `CU09`, `SCU05` | `CU09-communication.png` | `PreparationGuidelineDto`, `INotificationService` | `NotificationHistoryService`, `ClinicalHistoryPanel` | `NotificationsAndPdfBlackBoxTest`, `NotificationHistoryServiceTest` | `v0.3.0` |
| **RF10** | Order diagnostic procedures | Physician | `CU10`, `SCU05` | `CU10-communication.png` | `ExaminationOrderCreationRequest`, `ExaminationOrderDto`, `IExaminationOrderService` | `ExaminationOrderService`, `InMemoryOrderRepository`, `OrderPrescriptionView` | `ExaminationOrderServiceTest`, `InMemoryOrderRepositoryTest`, `ClientOrderControllerTest` | `v0.2.0` |
| **RF11** | Order recurring follow-up procedures | Physician | `CU11`, `SCU05` | `CU11-communication.png` | `ExaminationOrderRequest`, `IExaminationOrderService` | `ExaminationOrderService`, `PeriodicFollowUp`, `OrderPrescriptionView` | `ExaminationOrderServiceTest`, `ClientOrderControllerTest` | `v0.2.0` |
| **RF12** | Track order fulfillment status | Physician | `CU12`, `SCU05` | `CU12-communication.png` | `ExaminationOrderDto`, `OrderStatus`, `IExaminationOrderService` | `ExaminationOrderService`, `OrderManagementView`, `PhysicianWorkspacePanel` | `ExaminationOrderServiceTest`, `InMemoryOrderRepositoryTest`, `ClientSwingViewTest` | `v0.2.0` |
| **RF13** | Consult staff execution schedules | Physician | `CU13`, `SCU06` | `CU13-communication.png` | `ExaminationOrderDto`, `IExaminationOrderService` | `ExaminationOrderService`, `PhysicianWorkspacePanel` | `ExaminationOrderServiceTest`, `ClientSwingViewTest` | `v0.2.0` |
| **RF14** | Create and edit diagnostic reports | Physician | `CU14`, `SCU07` | `CU14-communication.png` | `DiagnosticReport`, `DiagnosticReportDto`, `IDiagnosticReportService` | `DiagnosticReportService`, `InMemoryReportRepository`, `PhysicianWorkspacePanel` | `DiagnosticReportServiceTest`, `InMemoryReportRepositoryTest`, `DiagnosticReportTest` | `v0.2.0` |
| **RF15** | View PACS medical images | Physician | `CU15`, `SCU08` | `CU15-communication.png` | `DicomSeriesDto`, `IDiagnosticReportService` | `PacsIntegrationService`, `MockPacsAdapter`, `PhysicianWorkspacePanel` | `PacsIntegrationServiceTest`, `MockPacsAdapterTest` | `v0.2.0` |
| **RF16** | Record procedure execution details | Physician | `CU16`, `SCU07` | `CU16-communication.png` | `ExaminationOrderDto`, `IExaminationOrderService` | `ExaminationOrderService`, `ProcedureExecutionLog`, `PhysicianWorkspacePanel` | `ExaminationOrderServiceTest` | `v0.2.0` |
| **RF17** | Document clinical incidents | Physician | `CU17`, `SCU09` | `CU17-communication.png` | `ClinicalIncidentDto`, `IDiagnosticReportService` | `DiagnosticReportService`, `InMemoryReportRepository` | `DiagnosticReportServiceTest` | `v0.2.0` |
| **RF18** | Consult order metrics and SLA | Physician | `CU18`, `SCU10` | `CU18-communication.png` | `ExaminationOrderDto`, `IExaminationOrderService` | `ExaminationOrderService`, `PhysicianWorkspacePanel` | `ExaminationOrderServiceTest` | `v0.2.0` |
| **RF19** | Patient registration and discharge | Admin | `CU19`, `SCU02` | `CU19-communication.png` | `Patient`, `PatientDto`, `MedicalRecord`, `IPatientRegistryService` | `PatientRegistryService`, `InMemoryPatientRepository`, `AdmissionsWorkspacePanel` | `PatientRegistryServiceTest`, `InMemoryPatientRepositoryTest`, `PatientTest` | `v0.1.0` |
| **RF20** | Slot allocation and booking | Admin | `CU20`, `SCU03` | `CU20-communication.png` | `AdmissionDto`, `RoomScheduleDto`, `IAdmissionsService` | `AdmissionsService`, `InMemoryAdmissionsRepository`, `AdmissionsWorkspacePanel` | `AdmissionsBlackBoxTest`, `AdmissionsServiceTest`, `AdmissionsWorkspacePanelTest` | `v0.3.0` |
| **RF21** | Reschedule appointments | Admin | `CU21`, `SCU03` | `CU21-communication.png` | `AdmissionDto`, `IAdmissionsService` | `AdmissionsService`, `AdmissionsRescheduleQueue`, `AdmissionsWorkspacePanel` | `AdmissionsBlackBoxTest`, `AdmissionsRescheduleQueueTest`, `ClientAdmissionsControllerTest` | `v0.3.0` |
| **RF22** | Cancel appointments | Admin | `CU22`, `SCU03` | `CU22-communication.png` | `AdmissionDto`, `AdmissionStatus`, `IAdmissionsService` | `AdmissionsService`, `InMemoryAdmissionsRepository`, `AdmissionsWorkspacePanel` | `AdmissionsBlackBoxTest`, `AdmissionsServiceTest` | `v0.3.0` |
| **RF23** | Manage medical staff worklists | Admin | `CU23`, `SCU06` | `CU23-communication.png` | `WorklistDto`, `IAdmissionsService` | `AdmissionsService`, `AdmissionsWorkspacePanel` | `AdmissionsBlackBoxTest`, `AdmissionsServiceTest`, `ClientAdmissionsControllerTest` | `v0.3.0` |
| **RF24** | Waiting list, triage & tariff rules (`D-032`) | Admin | `CU24` (`SCU06`) | `CU24-communication.png` | `TariffDto`, `InsuranceAuthorizationDto`, `IBillingService` | `BillingService`, `InMemoryBillingRepository`, `BillingWorkspacePanel` | `BillingBlackBoxTest`, `BillingServiceTest`, `ClientBillingControllerTest` | `v0.3.0` |
| **RF25** | Schedule slots & procedure invoicing (`D-032`) | Admin | `CU25` (`SCU06`) | `CU25-communication.png` | `InvoiceDto`, `InvoiceStatus`, `IBillingService` | `BillingService`, `InsurancePolicy`, `BillingWorkspacePanel` | `BillingBlackBoxTest`, `InsurancePolicyTest`, `BillingWorkspacePanelTest` | `v0.3.0` |
| **RF26** | Operational occupancy & delay incidents (`D-032`) | Admin | `CU26` (`SCU10`) | `CU26-communication.png` | `AdmissionIncidentDto`, `IBillingService` | `BillingService`, `BillingWorkspacePanel` | `BillingBlackBoxTest`, `BillingNavigationTest`, `NoOpBillingServiceTest` | `v0.3.0` |
| **RF27** | Maintain exam catalog (`RF27` → `CU29`, `D-029`) | SysAdmin | `CU29` (`#140`) | `CU29-communication.png` | `ExaminationTypeDto`, `IAdminService` | `ExamTypeCatalogService`, `SystemAdminWorkspacePanel` | `AdminManagementBlackBoxTest`, `ExamTypeCatalogServiceTest`, `SystemAdminWorkspacePanelTest` | `v0.3.0` |
| **RF28** | Configure policies (`RF28` → `CU28`, `D-029`) | SysAdmin | `CU28` (`#139`), `SCU11` | `CU28-communication.png` | `ModalityConfigDto`, `MaintenanceWindowDto`, `IAdminService` | `ModalityCatalogService`, `InMemoryModalityRepository`, `SystemAdminWorkspacePanel` | `AdminManagementBlackBoxTest`, `ModalityCatalogServiceTest`, `ClientAdminControllerTest` | `v0.3.0` |
| **RF29** | Manage user roles (`RF29` → `CU27`, `D-029`) | SysAdmin | `CU27` (`#138`), `SCU01` | `CU27-communication.png` | `Role`, `AuthSessionDto`, `UserAccountDto`, `IAdminService` | `UserAccountService`, `SystemAdminWorkspacePanel` | `AdminManagementBlackBoxTest`, `RoleTest`, `AuthSessionTest`, `UserAccountServiceTest` | `v0.3.0` |
| **RF30** | Audit activity (`RF30`) / Backups (`CU30`) | SysAdmin | `CU30` (`#141`), `SCU12` | `CU30-communication.png` | `AuditEntryDto`, `UserDto` | `BackupService`, `AuditTrailService`, `AuditDashboardPanel` | `AuditMetricsBlackBoxTest`, `BackupServiceTest`, `AuditTrailServiceTest` | `v0.3.0` |
| **RF31** | External SSO/EHR/PACS integrations (`CU31`) | SysAdmin | `CU31` (`#142`), `SCU13` | `CU31-communication.png` | `AdapterEndpointConfigDto` | `AdapterConfigurationService`, `MockEhrAdapter`, `MockPacsAdapter`, `AuditDashboardPanel` | `AuditMetricsBlackBoxTest`, `AdapterConfigurationServiceTest`, `MockEhrAdapterTest`, `MockPacsAdapterTest` | `v0.3.0` |
| **RF32** | Global statistics & audit logs (`CU32`) | SysAdmin | `CU32` (`#143`), `SCU10` | `CU32-communication.png` | `AuditEntryDto` | `AuditTrailService`, `ThroughputMetrics`, `InMemoryAuditRepository`, `AuditDashboardPanel` | `AuditMetricsBlackBoxTest`, `AuditTrailServiceTest`, `ClientAuditControllerTest`, `AuditDashboardPanelTest` | `v0.3.0` |

> **Desktop Launcher Scope Note (`RadiodiagnosticsDesktopApp`, `v1.0.0`):** All 32 use cases (`CU01–CU32`) are fully implemented in `common-contracts`/`server` and verified by `843` automated tests. The unified Swing launcher (`MultiRoleNavigationContainer`) wires the 6 primary demonstration cards (`PHYSICIAN`, `BILLING`, `ADMISSIONS`, `PATIENT_HISTORY`, `PDF_VIEWER`, and `AUDIT_DASHBOARD` for `CU30–CU32`); standalone secondary panels `PatientAppointmentView` (`CU01–CU04`) and `SystemAdminWorkspacePanel` (`CU27–CU29`, along with `ExamTypeCatalogService` / `ClientAdminController`) are verified directly via their headless Swing and black-box JUnit suites (`PatientAppointmentBlackBoxTest`, `AdminManagementBlackBoxTest`, `SystemAdminWorkspacePanelTest`).

---

## 7. Analysis & Design Diagrams Index (`docs/diagrams/`)

All Visual Paradigm editable project sources (`.vpp`) and rendered image exports (`.png` / `.svg` / `.jpg`) are stored inside [`docs/diagrams/`](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams) on `develop`:

### 7.1 Use-Case & Master Diagrams
- **Master Client Use-Case Diagram:** [`GeneralClientDiagram.png`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/GeneralClientDiagram.png) · [`GeneralClientDiagram.vpp`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/GeneralClientDiagram.vpp)
- **Actor & Server Use-Case Diagrams:** [`use-cases/client/`](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams/use-cases/client) · [`use-cases/server/`](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams/use-cases/server)

### 7.2 BCE Analysis Communication Diagrams (`CU01–CU32`)
All 32 use cases have paired `.png` and `.vpp` Boundary-Control-Entity (BCE) communication diagrams in [`docs/diagrams/analysis/`](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams/analysis):
- **Patient & Physician (`CU01–CU18`):** `CU01-communication.{png,vpp}` through `CU18-communication.{png,vpp}` (including corrected `CU17-communication.{png,vpp}` via PR `#214`).
- **Admissions, Billing & SysAdmin (`CU19–CU32`):** `CU19-communication.{png,vpp}` (plus detailed [`design/CU19-register-patient-communication.{png,vpp}`](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams/design)) through `CU32-communication.{png,vpp}`.

### 7.3 Iteration Component & Class Design Models (`It1`–`It3`)
| Model | Client / Baseline Design | Server Design | Source PR |
| :--- | :--- | :--- | :---: |
| **It1 Baseline (`CU19` & Core)** | [`It1-baseline-design.svg`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It1-baseline-design.svg) · [`.vpp`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It1-baseline-design.vpp) | Included in `It1-baseline-design` | `#52` |
| **It2 Construction I (`CU10–CU18`)** | [`It2-client-design.png`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It2-client-design.png) · [`.vpp`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It2-client-design.vpp) | [`It2-server-design.svg`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It2-server-design.svg) · [`.vpp`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It2-server-design.vpp) | `#71`, `#72` |
| **It3 Construction II (`CU01–CU32`)** | [`It3-client-design.png`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It3-client-design.png) · [`.vpp`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It3-client-design.vpp) | [`It3-server-design.svg`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It3-server-design.svg) · [`.vpp`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/diagrams/design/It3-server-design.vpp) | `#211`, `#213` |

