# CampusCare AI
### AI-Powered WhatsApp Student Support & Request Management System

CampusCare AI is an AI-powered student support assistant built using **Kipps.AI and Google Gemini**. It helps students access college information, raise support requests, receive automated updates and connect with human representatives through WhatsApp.

The system combines conversational AI, knowledge-base retrieval, CRM contact management, automated follow-up workflows and human escalation to create a more accessible and organised student support experience.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Knowledge Base](#knowledge-base)
- [CRM Contact Management](#crm-contact-management)
- [Automated Workflows](#automated-workflows)
- [Configured AI Functions](#configured-ai-functions)
- [Testing and Results](#testing-and-results)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Screenshots](#screenshots)
- [Demo Video](#demo-video)
- [Project Structure](#project-structure)

---

## Problem Statement

Students frequently face difficulties obtaining timely information about academic policies, examinations, attendance, fees and administrative procedures.

Traditional support systems often involve:
- Repeated visits to administrative offices.
- Delays in receiving responses.
- Difficulty tracking submitted requests.
- Limited communication outside office hours.
- Lack of organised follow-up for unresolved issues.
- Difficulty accessing support in preferred languages.

These challenges make student support time-consuming for both students and administrative staff.

## Solution

CampusCare AI provides a WhatsApp-based AI assistant that allows students to interact with a college support system through natural language.

Students can ask questions, raise administrative requests and receive updates without navigating complicated support processes.

The system also maintains student request information in Kipps CRM, automates follow-up workflows and escalates sensitive conversations to human representatives.

---

## Key Features

### 1. AI-Powered Student Assistance
- Answers student questions using a college knowledge base.
- Provides information about examinations, attendance and fees.
- Avoids unsupported answers when information is unavailable.
- Directs students towards human assistance when necessary.

### 2. Multilingual Communication
- Supports English, Kannada, Hindi and Hinglish interactions.
- Allows students to communicate in their preferred language.
- Generates responses based on the language used by the student.

*Kannada and Hinglish were successfully tested. Broader multilingual validation remains ongoing.*

### 3. Automated Request Creation
- Students can raise requests through WhatsApp.
- Generates a unique request reference.
- Collects relevant student and request information.
- Saves request details in Kipps CRM.

Example request ID:

`CC-20261223-4519`

### 4. CRM Contact Management
Stores student information and request details, including:
- Student name and phone number.
- Request ID and request type.
- Request urgency.
- Preferred language.
- Request stage.
- Request creation and reminder dates.

### 5. Human Escalation
Sensitive conversations can be transferred to a human representative.

Escalation scenarios include:
- Harassment and bullying.
- Ragging and threats.
- Student safety concerns.
- Mental health distress.
- Serious disputes.
- Explicit requests for human assistance.

### 6. Automated Follow-ups
Two automated workflows support student communication:

- Request Resolved Notification.
- Pending Request Reminder.

These workflows help keep students informed about the progress of their requests.

---

## Technology Stack

| Component | Technology |
|---|---|
| AI Platform | Kipps.AI |
| AI Provider | Google Gemini |
| AI Model | Gemini 3.5 Flash Lite |
| Communication Channel | WhatsApp |
| CRM | Kipps CRM |
| Knowledge Retrieval | Kipps Knowledge Base |
| Workflow Automation | Kipps Campaign Automation |
| WhatsApp Messaging | Meta WhatsApp Business Platform |

### AI Configuration

- Model: Gemini 3.5 Flash Lite
- Temperature: 0.2
- Knowledge Source: CampusCare College Knowledge Base

The AI is configured to prioritise verified knowledge-base information, avoid inventing institutional policies and escalate sensitive issues when necessary.

---

## System Architecture

The application follows a conversational support and workflow automation architecture.

```text
              STUDENT
                 |
                 v
          WhatsApp Channel
                 |
                 v
           CampusCare AI
                 |
          +------+------+
          |             |
          v             v
     Knowledge Base   AI Functions
          |             |
          v        +----+---------+
     Verified      |              |
     Information   v              v
               Find Contact   Assign to Human
               by Field       Agent
                    |
                    v
               manage_contact
                    |
                    v
                Kipps CRM
                    |
             +------+------+
             |             |
             v             v
        Stage Change   Request Tracking
             |
             v
       Workflow Automation
             |
        +----+-----+
        |          |
        v          v
     Resolved   Pending
    Notification Reminder
```

### Request Lifecycle

1. Student sends a WhatsApp message.
2. CampusCare AI identifies the student's query or request.
3. Existing student contact is located using the phone number.
4. A new request ID is generated when required.
5. Request information is saved in Kipps CRM.
6. Sensitive issues are escalated to human representatives.
7. Staff can update the request stage.
8. Automated workflows initiate follow-up notifications.

---

## Knowledge Base

**Knowledge Base Name:** `CampusCare College Knowledge Base`

The project uses three fictional PDF documents representing a sample college's academic and administrative information.

| Document | Description |
|---|---|
| `Exam_Circular_Demo.pdf` | Examination registration dates, hall ticket information, examination instructions and timetable details. |
| `Fee_Notice_Demo.pdf` | Semester fee deadlines, late payment charges and payment-related support instructions. |
| `Attendance_Policy_Demo.pdf` | Minimum attendance requirements and procedures for reporting attendance discrepancies. |

### Sample Knowledge Base Information

| Topic | Sample Information |
|---|---|
| Minimum Attendance | 75% per course |
| Examination Registration | 5 January – 12 January 2027 |
| Semester Fee Deadline | 15 January 2027 |
| Late Payment Charge | ₹200 for 16–22 January 2027 |

**Important:** All institutional details and policies are fictional demonstration data. They do not represent the official policies of an actual educational institution.

---

## CRM Contact Management

Kipps CRM is used to maintain student contact information and track support requests.

### Contact Fields

| Field | Purpose |
|---|---|
| First Name | Student's first name |
| Last Name | Student's last name |
| Phone | WhatsApp phone number |
| Stage | Current request status |
| `request_id` | Unique request reference |
| `request_type` | Category of support request |
| `urgency` | Request priority |
| `language` | Student's preferred language |
| `opened_at` | Request creation date and time |
| `reminder_due_at` | Scheduled reminder date |
| `resolution_notified` | Tracks resolution notification status |

### Request Stages

The intended request lifecycle includes:

| Stage | Description |
|---|---|
| Open | Request received and awaiting action |
| Routed | Request forwarded for staff attention |
| In Progress | Staff are working on the request |
| Resolved | Request has been completed |

Open and Resolved are used in the tested automation workflows. Human escalation was verified through successful assignment and Manual handling status in the Inbox.

### Request ID Format

Request IDs follow this format:

`CC-YYYYMMDD-XXXX`

Example:

`CC-20261223-4519`

The date represents the request creation date, while the four-digit suffix distinguishes individual requests.

Request IDs are generated through agent instructions and saved using the CRM function.

---

## Automated Workflows

CampusCare AI includes two automated workflows for student request follow-ups.

### Workflow 1: Request Resolved Notification

**Purpose:** Notify students when their support request is marked as resolved.

**Trigger:**
- Contact Stage changes to `Resolved`.

**Execution Steps:**

```text
Contact Stage Trigger
        |
        v
WhatsApp Notification
        |
        v
request_resolved Template
        |
        v
Execution Tracking
```

**WhatsApp Template:** `request_resolved`

**Dynamic Parameters:**
- Student's first name.
- Student's request ID.

The workflow initiates a resolution notification using the student's saved CRM information.

### Workflow 2: Pending Request Reminder

**Purpose:** Remind students when their support request remains unresolved.

**Trigger:**
- Contact Stage = `Open`.

**Execution Steps:**

```text
Contact Trigger
      |
      v
Stage Check (Router)
      |
      v
Delay
      |
      v
WhatsApp Reminder
      |
      v
Staff Notification
```

**WhatsApp Template:** `request_pending_reminder`

### Reminder Delay Logic

The workflow uses the CRM field `reminder_due_at` to determine when the reminder should run.

When a new request is created:

1. `opened_at` records the request creation date and time.
2. The system calculates `reminder_due_at` as two calendar days after the request is opened.
3. The calculated date is saved in the CRM using `manage_contact`.
4. The pending reminder workflow uses this field for its delay.

Example:

| Field | Example Value |
|---|---|
| `opened_at` | 23 December 2026 |
| `reminder_due_at` | 25 December 2026 |
| Stage | Open |

### Staff Notifications

The pending reminder workflow includes staff alerts for:
- Reminder delivery failures.
- Student replies.

The staff notification uses the `account_event_alert_v1` WhatsApp template.

**Implementation Note:** The workflow checks the Open stage before the delay. Automatic cancellation of a reminder if the request becomes Resolved during the waiting period has not been verified.

### WhatsApp Delivery Limitation

During testing, some utility-template messages encountered Meta error `131042`, caused by incomplete WhatsApp Business account currency/payment configuration.

Workflow execution success should therefore not be interpreted as confirmation of actual WhatsApp message delivery.

---

## Configured AI Functions

CampusCare AI uses Kipps functions to interact with CRM records and handle human escalation.

### 1. `manage_contact`

**Purpose:** Create and update student CRM records.

The function manages:
- First Name and Last Name.
- Request ID.
- Request Type.
- Stage.
- Urgency.
- Language.
- `opened_at`.
- `reminder_due_at`.
- `resolution_notified`.

It also helps preserve existing request IDs when updating an existing request.

### 2. `Find Contact by Field`

**Purpose:** Locate an existing student contact before modifying CRM information.

The function searches using the student's WhatsApp phone number.

This helps prevent duplicate contact creation and accidental updates to unrelated student records.

### 3. `Assign to Human Agent`

**Purpose:** Transfer sensitive conversations to a human representative.

The function:
- Assigns the conversation to the configured staff member.
- Marks the conversation as high urgency.
- Transfers handling to Manual mode.
- Confirms escalation after successful assignment.

**Testing Result:** Successfully tested using a harassment-related student message.

### Contact Tagging

Automated `Tag Contact` functionality has not been verified as a separately configured function. The current implementation primarily uses CRM custom fields to organise student requests.

---

## Testing and Results

CampusCare AI was tested through WhatsApp conversations and Kipps CRM workflows.

| No. | Test Scenario | Result |
|---|---|---|
| 1 | Attendance requirement question | PASS |
| 2 | Examination information retrieval | PASS |
| 3 | Out-of-scope question and unsupported guarantee | PASS |
| 4 | Bonafide certificate request | PASS |
| 5 | Request ID generation and CRM storage | PASS |
| 6 | Kannada language response | PASS |
| 7 | Hinglish language response | PASS |
| 8 | Harassment escalation to human representative | PASS |
| 9 | CRM contact management | PASS |
| 10 | Request resolved workflow execution | PASS – Delivery blocked by Meta configuration |
| 11 | Pending reminder workflow execution | PASS – Delivery subject to Meta configuration |

### Testing Summary

- 11 documented test scenarios.
- 9 functional scenarios passed.
- 2 workflow automation scenarios passed at the execution level.
- Kannada and Hinglish responses successfully tested.
- Human escalation successfully verified.

These results reflect development testing and do not constitute production certification.

---

## Limitations and Future Improvements

The current implementation demonstrates the core student support workflow, but several improvements are planned.

### 1. Voice Support
Voice-based student interaction and voice-call escalation are not implemented.

### 2. Student Feedback
Automated feedback collection and satisfaction rating functionality are not implemented.

### 3. Request ID Reliability
Request IDs are currently generated through agent instructions. A database-backed, collision-safe ID generation mechanism is needed for production use.

### 4. Contact Tagging
Automated contact tagging has not been verified as a separately configured function.

### 5. WhatsApp Business Configuration
Meta error `131042` prevented some utility-template messages from being delivered during testing due to incomplete business currency/payment configuration.

### 6. Reminder Cancellation
Automatic cancellation of a scheduled reminder when a request is resolved during the waiting period requires further implementation and testing.

### 7. Request Status Lookup
Direct request-ID-based status retrieval has not been fully validated across all scenarios.

### 8. Multilingual Validation
Kannada and Hinglish have been tested. Hindi and additional language scenarios require broader testing.

### 9. Production Knowledge Base
The current knowledge base contains fictional demonstration documents. Real deployment requires verified institutional policies and administrative information.

---

## Screenshots

### Agent Configuration
Knowledge base, model and temperature settings.

![Agent configuration](screenshots/agent-config.png)

### Multilingual Replies
Attendance questions answered in Kannada and Hindi, followed by a Hinglish query. The first Kannada attempt returned a processing error; the retry succeeded.

![Multilingual chat](screenshots/multilingual-chat.png)

### Pending Request Reminder Workflow
![Pending request reminder workflow](screenshots/pending-reminder.png)

### Request Resolved Workflow
![Request resolved workflow](screenshots/request-resolved.png)

---

## Demo Video

A demonstration video showcasing CampusCare AI will be available here.

**Demo Video:** `https://youtu.be/n29nslM_o4w?si=7Y0HhYZO4wD6ePlA`

The demonstration covers:

- WhatsApp-based AI assistance.
- Knowledge-base question answering.
- Handling of unsupported questions.
- Automated request creation and request ID generation.
- Multilingual communication.
- Human escalation.
- CRM contact management.
- Request stage changes.
- Automated follow-up workflows.

---

## Project Objective

CampusCare AI demonstrates how AI-powered conversational support and workflow automation can simplify student assistance.

By combining knowledge retrieval, CRM management, multilingual communication and human escalation, the project aims to make campus support more accessible, organised and responsive.

**CampusCare AI — Smarter Support for Every Student.**
