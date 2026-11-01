# Requirements and use cases 
## 1. Actors 
### 1.1 Human actors 
| ID  | Actor | Responsibilities |
|------|--------|------------------|
| A01 | Patient | Consult and manage their appointments, receive notifications, consult procedure history, submit incidents and surveys, and access follow-up information. |
| A02 | Physician | Order diagnostic procedures and follow-ups, track orders, manage diagnostic reports and images for assigned patients, record execution details, and consult metrics. Also has applicable patient functionality. |
| A03 | Administrative/Admissions Personnel | Manage patient demographics, finalize appointment bookings, manage schedules and waiting lists, and generate operational reports. |
| A04 | System Administrator | Configure the system, manage roles and permissions, audit activity, manage external integrations, and generate global statistics. |
### 1.2 External system actors 
| ID  | External Actor | Interaction Described in the Specification |
|------|---------------|-------------------------------------------|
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
<!-- Add RF01–RF09. --> 
### 2.2 Physician 
Responsible member: Ayça 
| ID | Description | Actor | 
|----|-------------|-------|
|RF10|The system shall allow physicians to order diagnostic procedures, specifying clinical indication, clinical justification, and priority level (urgent/stat, preferential, routine).|Physician| 
|RF11|The system shall allow physicians to order periodic follow-up procedures with defined recurrence intervals, from which the system automatically generates the corresponding future scheduling requirements.|Physician|
|RF12|The system shall allow physicians to manage and track the fulfillment status of their procedure orders.|Physician|
|RF13|The system shall allow physicians to consult available clinical execution schedules.|Physician|
|RF14|The system shall allow physicians to create, edit, and review diagnostic reports for their assigned patients.|Physician|
|RF15|The system shall allow physicians to view the medical images associated with a diagnostic report of their assigned patients.|Physician; RIS/PACS (E04) as secondary actor|
|RF16|The system shall allow physicians to record procedure execution details.|Physician|
|RF17|The system shall allow physicians to document clinical or operational incidents.|Physician|
|RF18|The system shall allow physicians to consult metrics about their orders, including waiting times, technical resource utilization, and follow-up protocol adherence.|Physician|
<!-- Add RF10–RF18. --> 
### 2.3 Administrative / Admissions Personnel 
Responsible member: Hatim 
| ID | Functional Requirement | Actor |
|----|------------------------|--------|
| RF19 | The system shall allow administrative personnel to register, modify, and discharge patients within the system. | Administrative/Admissions Personnel |
| RF20 | The system shall allow administrative personnel to allocate appointment slots and finalize bookings for physician-ordered procedures. | Administrative/Admissions Personnel |
| RF21 | The system shall allow administrative personnel to reschedule appointments. | Administrative/Admissions Personnel |
| RF22 | The system shall allow administrative personnel to cancel appointments. | Administrative/Admissions Personnel |
| RF23 | The system shall allow administrative personnel to manage daily schedules and worklists for medical staff. | Administrative/Admissions Personnel |
| RF24 | The system shall allow administrative personnel to manage patient waiting lists and triage priority tiers. | Administrative/Admissions Personnel |
| RF25 | The system shall allow administrative personnel to manage calendar schedule openings. | Administrative/Admissions Personnel |
| RF26 | The system shall allow administrative personnel to generate operational reports on schedule occupancy, patient waiting times, and appointment cancellations. | Administrative/Admissions Personnel |
<!-- Add RF19–RF26. --> 
### 2.4 System Administrator 
Responsible member: Felipe 
| ID | Description | Actor |
|---|---|---|  
|RF27|The system shall allow administrators to maintain the examination-type catalogue, including modality, required equipment/room, estimated duration, preparation instructions, contrast requirements, informed consent protocols, safety constraints, clinical priority, and follow-up eligibility.|System administrator| 
|RF28|The system shall allow administrators to configure protocols, schedules, appointment-booking policies, and priorities. |System administrator| 
|RF29|The system shall allow administrators to manage user roles and permissions.|System administrator| 
|RF30|The system shall provide auditing of activities and access to clinical data. |System administrator| 
|RF31|The system shall support administrator management of integrations with SSO, EHR, admissions, and RIS/PACS. |System administrator; relevant external systems | 
|RF32|The system shall allow administrators to generate global statistics and usage reports. |System administrator | 
<!-- Add RF27–RF32. --> 
## 3. Requirement identification decisions 
<!-- Explain splitting/grouping decisions and link to 
DECISIONS.md. --> 
## 4. Requirement-to-use-case mapping 
Status: To be prepared. 
| Requirement ID | Use-case ID | Use-case Name |
|----------------|-------------|---------------|
| RF01 | CU01 | Consult scheduled appointments |
| RF02 | CU02 | Confirm appointment |
| RF03 | CU03 | Request appointment rescheduling |
| RF04 | CU04 | Cancel appointment |
| RF05 | CU05 | Receive notifications and reminders |
| RF06 | CU06 | Consult procedure history |
| RF07 | CU07 | Submit incident report |
| RF08 | CU08 | Complete satisfaction survey |
| RF09 | CU09 | Consult follow-up information and guidelines |
| RF10 | CU10 | Order diagnostic procedure |
| RF11 | CU11 | Order periodic follow-up |
| RF12 | CU12 | Manage procedure orders |
| RF13 | CU13 | Consult execution schedules |
| RF14 | CU14 | Manage diagnostic report |
| RF15 | CU15 | View medical images |
| RF16 | CU16 | Record procedure execution |
| RF17 | CU17 | Document incident |
| RF18 | CU18 | Consult order metrics |
| RF19 | CU19 | Manage patient demographics |
| RF20 | CU20 | Allocate appointment slots and finalize bookings |
| RF21 | CU21 | Reschedule appointment |
| RF22 | CU22 | Cancel appointment |
| RF23 | CU23 | Manage daily schedules and worklists |
| RF24 | CU24 | Manage waiting lists and triage priorities |
| RF25 | CU25 | Manage calendar schedule openings |
| RF26 | CU26 | Generate operational reports |
| RF27 | CU27 | Maintain examination-type catalogue |
| RF28 | CU28 | Configure protocols, schedules and booking policies |
| RF29 | CU29 | Manage user roles and permissions |
| RF30 | CU30 | Audit activity and clinical data access |
| RF31 | CU31 | Manage external system integrations |
| RF32 | CU32 | Manage external system integrations |
## 5. General use-case diagrams 
### 5.1 Client diagrams

#### General client diagram
Status: Pending assembly and team review.

#### Patient
Responsible member: Mina
Coverage: RF01–RF09 / CU01–CU09
Status: Uploaded to working branch — pending PR review and merge.

- Diagram export: [[Diagram Image]](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/feature/patient-use-case-diagram/docs/diagrams/use-cases/client/patient/patient-use-cases.png)
- Editable Visual Paradigm project: [[Diagram Vpp file]](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/feature/patient-use-case-diagram/docs/diagrams/use-cases/client/patient/patient-use-cases.vpp)
- Related issue: [[Diagram issue link for mina]](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/14)
- Pull request: [[Diagram PR done by mina]](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/20)

#### Physician
Responsible member: Ayça
Status: Pending

#### Administrative / Admissions Personnel
Responsible member: Hatim
Coverage: RF19–RF26 / CU19–CU26
Status: Uploaded to working branch — pending PR review and merge.

- Diagram export: [[Diagram Image]](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/feature/admin-use-case-diagram/docs/diagrams/use-cases/client/administrative/administrative-use-cases.png)
- Editable Visual Paradigm project: [[Diagram Vpp file]](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/feature/admin-use-case-diagram/docs/diagrams/use-cases/client/administrative/administrative-use-cases.vpp)
- Related issue: [[Diagram issue link for hatim]](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/13)
- Pull request: [[Diagram PR done by hatim]](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/19)

#### System Administrator
Responsible member: Felipe
Status: Pending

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
<!-- Add the diagram and links to editable source files. -->