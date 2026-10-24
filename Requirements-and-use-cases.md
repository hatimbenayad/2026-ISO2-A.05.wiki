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
|---|---|---| 
<!-- Add RF01–RF09. --> 
### 2.2 Physician 
Responsible member: Ayça 
| ID | Description | Actor | 
|---|---|---| 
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
| RF19 | CU19 | Manage patient demographics |
| RF20 | CU20 | Allocate appointment slots and finalize bookings |
| RF21 | CU21 | Reschedule appointment |
| RF22 | CU22 | Cancel appointment |
| RF23 | CU23 | Manage daily schedules and worklists |
| RF24 | CU24 | Manage waiting lists and triage priorities |
| RF25 | CU25 | Manage calendar schedule openings |
| RF26 | CU26 | Generate operational reports |
## 5. General use-case diagrams 
### 5.1 Client diagram 
Status: To be prepared. 
<!-- Add the diagram and links to editable source files. --> 
### 5.2 Server diagram 
Status: To be prepared. 
<!-- Add the diagram and links to editable source files. -->