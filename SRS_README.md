# THE SECRET SOCIETY
## Software Requirements Specification (SRS)

> **A private register for collaborative Victorian mystery investigations.**  

| Document information | Value |
|---|---|
| Document ID | `SRS-TSS-1.0` |
| Product name | THE SECRET SOCIETY |
| Document version | 1.0 — Initial SRS |
| Target software version | 1.0 |
| Document status | Initial version |
| Prepared by | Saba Nouri |
| Date | 2 December 2026 |

## Table of Contents

- [2. Introduction](#2-introduction)
  - [2.1 Need for the System](#21-need-for-the-system)
  - [2.2 Objectives and Scope](#22-objectives-and-scope)
  - [2.3 Stakeholders](#23-stakeholders)
  - [2.4 Product Vision](#24-product-vision)
  - [2.5 Constraints](#25-constraints)
  - [2.6 Assumptions for Version 1.0](#26-assumptions-for-version-10)
- [3. Glossary](#3-glossary)
- [4. User Requirements](#4-user-requirements)
  - [4.1 Guest User](#41-guest-user)
  - [4.2 Registered Member](#42-registered-member)
  - [4.3 Team Leader](#43-team-leader)
  - [4.4 Team Member](#44-team-member)
  - [4.5 Investigator](#45-investigator)
  - [4.6 Analyst](#46-analyst)
  - [4.7 Archivist](#47-archivist)
  - [4.8 Strategist](#48-strategist)
  - [4.9 General Requirements](#49-general-requirements)
- [6. System Requirements](#6-system-requirements)
  - [6.1 Business Rules](#61-business-rules)
  - [6.2 Functional Requirements](#62-functional-requirements)
  - [6.3 Non-Functional Requirements](#63-non-functional-requirements)
  - [6.4 Interface Requirements](#64-interface-requirements)

---

# 2. Introduction

## 2.1 Need for the System

Mystery and detective games are most engaging when players do more than follow a story: they examine evidence, compare statements, identify contradictions, and form explanations from information discovered throughout an investigation. In many games, however, investigation is primarily an individual activity. Players may share a story or a final answer, but the investigation itself is not necessarily organized around collaboration and distinct responsibilities.

A group investigation offers a different experience. One member may examine the statements and motives of suspects, another may inspect the crime scene and physical evidence, while others study archival documents or organize the chronology of events. The group must then combine its findings and agree on a final explanation. This experience requires a system that can manage cases, team membership, role-specific tasks, investigation records, and the final submission in one environment.

**THE SECRET SOCIETY** is a web-based system for collaborative detective investigations. Members can create a private team or join an existing team using an invitation code. For each case, members select investigation roles and use dedicated investigation areas to read the story, examine evidence, review documents, question suspects through predefined dialogue, maintain notes, and organize deductions.

The system preserves important investigation information, including interview records, personal notes, team messages, task progress, and saved deduction-board snapshots. At the end of a case, the team submits a final verdict with written reasoning and supporting evidence. The verdict becomes final only after every current team member has confirmed it. The system then reveals the case result and the Inspector's letter.

The system addresses the need for a structured, persistent, and role-based collaborative investigation experience in which the work of individual members contributes to a shared case outcome.

## 2.2 Objectives and Scope

### Objectives

The main objectives of THE SECRET SOCIETY are:

1. To provide a web-based environment for collaborative mystery and detective investigations.
2. To allow users to create accounts and access their personal member area.
3. To support private teams and invitation-based membership.
4. To assign investigation roles separately for each case.
5. To provide story chapters, suspects, evidence, documents, and interactive investigation scenes.
6. To provide role-specific tasks and investigation tools, including suspect interviews, an evidence archive, a timeline, and a deduction board.
7. To preserve investigation records so that members can continue their work in later sessions.
8. To support a controlled team-verdict process with written reasoning, supporting evidence, and confirmation from all current team members.
9. To establish a reusable structure for adding further cases.

### In Scope — Version 1.0

The following capabilities are included in the scope of Version 1.0:

- Public product landing page and member sign-in interface.
- Email one-time-code authentication and Google sign-in, subject to the required external service configuration.
- Authenticated member dashboard, profile area, and case archive.
- Case introduction and chapter-based story reading.
- Private team creation, invitation-code generation, and joining a team by invitation code.
- Case-specific role selection and role-specific field tasks.
- Investigation areas for the crime scene, evidence archive, persons of interest, interrogation, deduction board, timeline, documents and press, private journal, and team communication.
- A two-dimensional crime-scene image with selectable investigation hotspots.
- Predefined suspect questions, evidence-gated follow-up questions, and saved interview transcripts.
- A deduction board with draggable cards, personal notes, image pins, and visual connections.
- Timeline display for the events defined in a case.
- Personal journal entries.
- Persistent text messages within a private team.
- Collective final-verdict submission, including suspect selection, written reasoning, and supporting evidence.
- Confirmation of the submitted verdict by every current team member.
- Display of the Inspector's letter after the final-verdict conditions have been satisfied.
- Responsive web pages for desktop and smaller screens.
- The opening case, **The Last Manuscript**, as the initial case dataset.

### Out of Scope — Version 1.0

The following capabilities are not included in Version 1.0:

- Native Android or iOS applications.
- Three-dimensional crime-scene exploration or virtual-reality environments.
- Free-form, AI-generated conversations with suspects.
- Automatic generation of cases, characters, or canonical solutions by artificial intelligence.
- Live synchronization of deduction-board changes between team members.
- Real-time message delivery through WebSocket or Server-Sent Events; messages are stored and can be retrieved, but live updates are not guaranteed.
- Online payments, subscriptions, premium-case purchases, or paid hints.
- A complete medal, badge, and reward economy.
- A complete in-application administration and content-moderation console.
- Voice or video calls between team members.
- Live competitions between multiple teams.

## 2.3 Stakeholders

| Stakeholder | Interest and expectations |
|---|---|
| Guest user | Understand the purpose of the product and view public information about available cases. |
| Registered member | Access a personal account, case archive, and previously saved investigation information. |
| Team leader | Create a private team, invite members, and manage the team's basic case participation. |
| Team member | Complete role-specific tasks, examine case information, record findings, and collaborate with the team. |
| Case writer / content designer | Define the story, characters, suspects, evidence, questions, canonical solution, and investigation flow. |
| Product owner | Ensure that the system's capabilities support the product vision and intended member experience. |
| Development and maintenance team | Implement, test, maintain, and extend the system. |
| Software tester | Verify authentication, access control, team workflows, data persistence, investigation activities, and verdict processing. |

## 2.4 Product Vision

THE SECRET SOCIETY is designed as a private society for members who investigate fictional mysteries together. Its presentation draws on the atmosphere of Victorian detective records, archival documents, private correspondence, and classical investigation rooms. The interface should feel like an investigation environment rather than a generic administrative dashboard, while keeping all essential information readable and accessible.

Cases are the central units of the product. Each case contains a narrative, chapters, persons of interest, evidence, documents, and investigation activities. Team members approach the same case through different roles and use their findings to build a shared explanation.

The opening case, **The Last Manuscript**, establishes the content structure and investigation workflow for Version 1.0. The long-term product vision is to expand the experience through additional cases within a connected fictional world called **The Black Ledger**. New cases should be addable without redesigning the core team and investigation workflows.

The visual identity uses a restrained Victorian-inspired style, archival textures, readable typography, and a consistent visual language for documents and investigation tools. Visual styling must support the investigation and must not reduce the readability or accessibility of case information.

## 2.5 Constraints

| ID | Constraint |
|---|---|
| C-1 | Version 1.0 shall be delivered as a web application; a native mobile application is not part of this release. |
| C-2 | The application is developed using Next.js, React, and TypeScript. |
| C-3 | PostgreSQL shall be used for persistent application data, with Prisma ORM as the data-access layer. |
| C-4 | Auth.js shall be used to manage authentication and user sessions. Google sign-in depends on valid OAuth credentials and provider configuration. |
| C-5 | Real email-code delivery depends on a configured email service and a verified sender identity. |
| C-6 | Suspect interactions in Version 1.0 shall use predefined questions and case-authored responses; free-form AI-generated responses are excluded. |
| C-7 | Crime-scene investigation in Version 1.0 shall use two-dimensional scenes and selectable hotspots. |
| C-8 | Deduction-board data shall be saved as a member-specific snapshot for a case; shared live board synchronization is excluded. |
| C-9 | Team messages shall be persisted in the database; real-time message delivery is excluded from Version 1.0. |
| C-10 | External authentication and email services require valid environment configuration and network availability. |
| C-11 | Initial case content is provided as structured application data; a complete in-application content-management console is excluded from Version 1.0. |
| C-12 | Application secrets and service credentials shall be stored outside the source repository and shall not be exposed to users. |

## 2.6 Assumptions for Version 1.0

| ID | Assumption |
|---|---|
| A-1 | A user must have a valid account and authenticated session to access private member areas and participate in investigations. |
| A-2 | A user can create a private team or join an existing team using a valid invitation code. |
| A-3 | An investigation role is selected for a particular case and is not a permanent attribute of the user's account. |
| A-4 | The four investigation roles in Version 1.0 are Investigator, Analyst, Archivist, and Strategist. |
| A-5 | Team capacity is enforced by the application. The exact numerical capacity must be confirmed as a product decision before final acceptance. |
| A-6 | The opening case, The Last Manuscript, is authored before release and contains its narrative, suspects, evidence, documents, scene hotspots, timeline events, dialogue, and canonical solution. |
| A-7 | The initial performance target is evaluated with 25 concurrent authenticated users and the Version 1.0 case dataset in an agreed test environment. |
| A-8 | Team messages remain stored after successful submission, but members may need to reload the team area to retrieve messages sent from another browser session. |
| A-9 | Each member's deduction-board snapshot is stored independently for each case. |
| A-10 | The canonical solution is stored and evaluated on the server and is not exposed through public case data or client-side application code. |
| A-11 | Google sign-in and production email delivery are available only after the required external credentials and configuration have been provided. |
| A-12 | Users access the system through a modern web browser and an internet connection; full offline use is not required. |
| A-13 | Payment, subscription, premium content, and paid hints are not provided in Version 1.0. |

---

# 3. Glossary

| Term | Definition |
|---|---|
| SRS | Software Requirements Specification: the document describing user and system requirements. |
| Guest user | A visitor who is not authenticated and can access only public information. |
| Registered member | A user with an account who can access private system features after authentication. |
| Team | A group of members who collaborate on the investigation of a case. |
| Team leader | The member who creates a team and performs its basic management activities. |
| Invitation code | A code used by a user to request membership in a private team. |
| Case | The main content unit of the game, containing a story, chapters, characters, suspects, evidence, documents, and a canonical solution. |
| Chapter | A defined part of a case narrative that is presented to members as part of the investigation. |
| Investigation room | A dedicated area of the application that presents information or tools for a particular investigation activity. |
| Investigator | The role responsible for examining persons of interest, statements, motives, relationships, and contradictions. |
| Analyst | The role responsible for examining investigation scenes, observable details, and evidence. |
| Archivist | The role responsible for examining historical records, documents, newspapers, and background information. |
| Strategist | The role responsible for organizing events, connecting clues, and preparing the team's final theory. |
| Suspect | A fictional character whose statements, information, or motives may be relevant to solving a case. |
| Evidence | A document, record, object, or other case information that can support or challenge an explanation. |
| Clue | A piece of information that may contribute to solving a case, independently or in combination with other information. |
| Hotspot | A selectable area of a scene image that displays an observation or information related to that area. |
| Interrogation | The interaction in which a member selects predefined questions and views the corresponding suspect responses. |
| Deduction board | A visual tool for organizing cards, notes, and connections between clues. |
| Timeline | A chronological presentation of events defined for a case. |
| Private journal | A member's personal notes, which are not automatically shared with the team. |
| Team message | A text message stored in the communication area of a private team. |
| Field task | An activity assigned to a member based on the investigation role selected for a case. |
| Final verdict | The team's submitted conclusion, including the selected suspect, written reasoning, and supporting evidence. |
| Confirmation | A current team member's recorded approval of the submitted final verdict. |
| Inspector's letter | The narrative report displayed after the final-verdict requirements have been satisfied. |
| Snapshot | A saved representation of one member's deduction board for a particular case. |
| OTP | One-Time Password: a temporary code used to verify an email sign-in request. |
| OAuth | An authorization protocol used to authenticate a user through an external identity provider such as Google. |
| API | Application Programming Interface: an interface through which software components exchange requests and responses. |
| PostgreSQL | The relational database management system used for persistent application data. |
| Prisma ORM | The object-relational mapping tool used to define data models and access the database. |
| Auth.js | The authentication library used to manage application authentication and sessions. |
| UR | User Requirement identifier. |
| FR | Functional Requirement identifier. |
| BR | Business Rule identifier. |
| NFR | Non-Functional Requirement identifier. |
| C | Constraint identifier. |
| A | Assumption identifier. |

---

# 4. User Requirements

This section describes the services and limitations of the system from the users' point of view. Requirements are expressed in natural language and are independent of implementation details. Their corresponding system-level specifications are provided in Section 6.

**Priority definitions:**

- **Essential:** must be included in Version 1.0.
- **Important:** expected in Version 1.0, but may be scheduled after essential requirements when delivery constraints require prioritization.
- **Optional:** an enhancement that is not required for acceptance of the Version 1.0 core system.

## 4.1 Guest User

| ID | Requirement | Priority |
|---|---|---|
| UR-1.1 | A guest user shall be able to view the product landing page and a general description of THE SECRET SOCIETY. | Essential |
| UR-1.2 | A guest user should be able to view public guidance explaining the general purpose and basic flow of the game. | Important |
| UR-1.3 | A guest user shall be able to view public information about released cases, including their titles and introductory descriptions. | Essential |
| UR-1.4 | A guest user shall be able to access the registration and sign-in pages. | Essential |

## 4.2 Registered Member

| ID | Requirement | Priority |
|---|---|---|
| UR-2.1 | A member shall be able to sign in using an email address and a valid one-time verification code. | Essential |
| UR-2.2 | A member should be able to sign in using a Google account. | Important |
| UR-2.3 | A member shall be able to sign out of the current account. | Essential |
| UR-2.4 | A member shall be able to view their profile information and display name. | Essential |
| UR-2.5 | A member shall be able to view a personal dashboard containing the teams and cases associated with the account. | Essential |
| UR-2.6 | A member shall be able to view the case archive and the introductory page of each accessible case. | Essential |
| UR-2.7 | A member shall be able to read the chapters of a case they are authorized to access. | Essential |
| UR-2.8 | A member should be able to create, view, edit, and delete personal journal entries. | Important |
| UR-2.9 | A member should be able to view the status and result of cases in which they have participated. | Important |

## 4.3 Team Leader

| ID | Requirement | Priority |
|---|---|---|
| UR-3.1 | A team leader shall be able to create a private team. | Essential |
| UR-3.2 | A team leader shall be able to obtain an invitation code and share it with prospective team members. | Essential |
| UR-3.3 | A team leader shall be able to view the current members of the team. | Essential |
| UR-3.4 | A team leader shall be able to select a case for the team. | Essential |
| UR-3.5 | A team leader should be able to view the team's overall investigation progress. | Important |

## 4.4 Team Member

| ID | Requirement | Priority |
|---|---|---|
| UR-4.1 | A team member shall be able to join a private team using a valid invitation code. | Essential |
| UR-4.2 | A team member shall be able to select an investigation role for the current case. | Essential |
| UR-4.3 | A team member shall be able to view the field tasks associated with the selected role. | Essential |
| UR-4.4 | A team member shall be able to send text messages in the team's communication area. | Essential |
| UR-4.5 | A team member shall be able to retrieve and view messages stored for the team. | Essential |
| UR-4.6 | A team member shall be able to share relevant investigation findings with authorized team members. | Essential |
| UR-4.7 | A team member shall be able to view the completion status of assigned tasks and main investigation stages. | Essential |
| UR-4.8 | A team member shall be able to review a submitted final verdict and record approval or rejection. | Essential |

## 4.5 Investigator

| ID | Requirement | Priority |
|---|---|---|
| UR-5.1 | An Investigator shall be able to view the persons of interest and suspects associated with a case. | Essential |
| UR-5.2 | An Investigator shall be able to examine the available background information, relationships, motives, and statements of each suspect. | Essential |
| UR-5.3 | An Investigator shall be able to select questions from the questions available for a suspect. | Essential |
| UR-5.4 | An Investigator shall be able to view the response associated with a selected question. | Essential |
| UR-5.5 | An Investigator should be able to retrieve previously saved interview records. | Important |

## 4.6 Analyst

| ID | Requirement | Priority |
|---|---|---|
| UR-6.1 | An Analyst shall be able to view the investigation scene associated with a case. | Essential |
| UR-6.2 | An Analyst shall be able to select interactive areas of the scene and examine the information associated with them. | Essential |
| UR-6.3 | An Analyst shall be able to view the case evidence archive and the details associated with each evidence item. | Essential |
| UR-6.4 | An Analyst shall be able to record discovered evidence and observations. | Essential |
| UR-6.5 | An Analyst shall be able to share relevant findings with the team. | Essential |

## 4.7 Archivist

| ID | Requirement | Priority |
|---|---|---|
| UR-7.1 | An Archivist shall be able to view and examine archival documents associated with a case. | Essential |
| UR-7.2 | An Archivist shall be able to examine information contained in letters, newspapers, records, and other case documents. | Essential |
| UR-7.3 | An Archivist should be able to record important information extracted from documents. | Important |
| UR-7.4 | An Archivist shall be able to share relevant document findings with the team. | Essential |

## 4.8 Strategist

| ID | Requirement | Priority |
|---|---|---|
| UR-8.1 | A Strategist shall be able to view the events of a case in a timeline. | Essential |
| UR-8.2 | A Strategist shall be able to organize clue cards and personal notes on the deduction board. | Essential |
| UR-8.3 | A Strategist shall be able to create visual connections between cards and clues on the deduction board. | Essential |
| UR-8.4 | A Strategist shall be able to save and later retrieve their own deduction-board state for a case. | Essential |
| UR-8.5 | A Strategist should be able to review and organize the collected information when preparing the team's final reasoning. | Important |

## 4.9 All Users

| ID | Requirement | Priority |
|---|---|---|
| UR-9.1 | The user interface shall be readable, organized, and consistent with the detective identity of the product. | Essential |
| UR-9.2 | The web interface shall be usable on desktop and smaller screens. | Essential |
| UR-9.3 | Each member shall only access information and operations authorized for their account, team membership, and case role. | Essential |
| UR-9.4 | Successfully saved user, team, and case information shall remain available after sign-out and subsequent sign-in. | Essential |
| UR-9.5 | The system shall display understandable messages when invalid input, errors, or unauthorized operations occur. | Essential |
| UR-9.6 | A final case verdict shall include the selected conclusion, written reasoning, and supporting evidence. | Essential |
| UR-9.7 | The Inspector's letter and final case result shall be displayed only after all required team confirmations have been completed. | Essential |

---

# 6. System Requirements

This section refines the user requirements in Section 4 into more detailed and verifiable system specifications. The **Reference** column in the functional-requirement tables identifies the user requirement or requirements addressed by each system requirement. Requirement identifiers are used for traceability, testing, and change management.

## 6.1 Business Rules

| ID | Business Rule |
|---|---|
| BR-1 | Each user account shall have a unique and persistent identifier. Linking an account to an authentication provider shall not create a duplicate identity for the same account. |
| BR-2 | Access to the dashboard, private teams, personal journal, and private investigation areas shall require a valid authenticated session. |
| BR-3 | Private team content shall be accessible only to current members of that team. |
| BR-4 | A user shall join a private team only through a valid invitation code and when the team has available capacity. |
| BR-5 | An investigation role shall be selected for each case and shall not be treated as a permanent property of the user's account. |
| BR-6 | Field tasks and role-specific information shall be determined by the role selected by the member for the current case. |
| BR-7 | Suspect responses shall be retrieved from case-defined content based on the selected question. Free-form AI-generated suspect responses are not part of Version 1.0. |
| BR-8 | Each team message shall be associated with a team and shall be retrievable only by authorized members of that team. |
| BR-9 | Persisting a team message shall not imply that a live notification or real-time update has been delivered to other members. |
| BR-10 | Each deduction-board snapshot shall be associated with one member and one case. Saving one member's snapshot shall not overwrite another member's snapshot. |
| BR-11 | A private journal entry shall belong to its author and shall not be automatically shared with the team. |
| BR-12 | Each final verdict shall be associated with one team and one case and shall include the selected conclusion and the team's reasoning. |
| BR-13 | A final verdict shall not be considered confirmed until every current team member has recorded their confirmation. |
| BR-14 | If the submitted verdict is changed after confirmations have been recorded, the previous confirmations shall be invalidated and the confirmation process shall be repeated. |
| BR-15 | The Inspector's letter and canonical solution shall be revealed to authorized team members only after the final-verdict conditions have been satisfied. |
| BR-16 | The canonical solution of a case shall remain server-side and shall not be exposed through public case data, ordinary API responses, or client-side application code. |
| BR-17 | Investigation progress, messages, findings, interview records, and verdicts shall be isolated between different teams. |
| BR-18 | Payments, subscriptions, premium content purchases, and paid hints shall not be treated as available transactions in Version 1.0. |

## 6.2 Functional Requirements

### 6.2.1 General System Functions and Access Control

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-0.1.1 | The system shall validate the user's session before processing any private operation. | Essential | UR-9.3 |
| FR-0.1.2 | The system shall verify access permissions on the server for every private resource and shall not rely only on client-side visibility controls. | Essential | UR-9.3 |
| FR-0.1.3 | The system shall validate required input fields and reject missing or invalid values. | Essential | UR-9.5 |
| FR-0.1.4 | The system shall display understandable error messages without exposing confidential technical details. | Essential | UR-9.5 |
| FR-0.1.5 | The system shall report the result of an operation after the corresponding data has been successfully saved. | Essential | UR-9.4 |
| FR-0.1.6 | The system shall prevent data belonging to one team from being written to or retrieved as data belonging to another team. | Essential | UR-9.3, UR-9.4 |
| FR-0.1.7 | The system shall retrieve the authorized user's saved case and account information after a subsequent sign-in. | Essential | UR-9.4 |

### 6.2.2 Guest Access and Authentication

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-1.1.1 | The system shall display the public product landing page without requiring authentication. | Essential | UR-1.1 |
| FR-1.2.1 | The system should display general guidance describing the purpose and basic flow of the game. | Important | UR-1.2 |
| FR-1.3.1 | The system shall display the titles and public introductory descriptions of released cases to guest users. | Essential | UR-1.3 |
| FR-1.3.2 | The system shall not expose canonical solutions or role-restricted evidence in public guest views. | Essential | UR-1.3 |
| FR-1.4.1 | The system shall provide access to registration and sign-in interfaces for guest users. | Essential | UR-1.4 |
| FR-2.1.1 | The system shall accept an email address and provide an option to request a one-time verification code. | Essential | UR-2.1 |
| FR-2.1.2 | The system shall generate a time-limited verification code and deliver it through the configured email service. | Essential | UR-2.1 |
| FR-2.1.3 | The system shall reject invalid, expired, or previously consumed verification codes. | Essential | UR-2.1 |
| FR-2.1.4 | After successful code verification, the system shall establish an authenticated session for the member. | Essential | UR-2.1 |
| FR-2.2.1 | The system should support Google sign-in through the configured OAuth flow. | Important | UR-2.2 |
| FR-2.2.2 | The system should accept Google authentication only when the identity provider reports a verified email address. | Important | UR-2.2 |
| FR-2.3.1 | The system shall allow a member to sign out and terminate the current authenticated session. | Essential | UR-2.3 |
| FR-2.4.1 | The system shall display the profile information and display name of the authenticated member. | Essential | UR-2.4 |
| FR-2.4.2 | The system should allow a member to update profile fields that are designated as editable. | Important | UR-2.4 |

### 6.2.3 Member Dashboard and Case Archive

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-3.1.1 | The system shall display a personal dashboard after a member signs in. | Essential | UR-2.5 |
| FR-3.1.2 | The dashboard shall retrieve and display only the teams and cases associated with the authenticated member. | Essential | UR-2.5 |
| FR-3.2.1 | The system shall display the archive of accessible cases with each case's title, introductory description, and publication status. | Essential | UR-2.6 |
| FR-3.2.2 | The system shall provide a separate introductory page for each accessible case. | Essential | UR-2.6 |
| FR-3.3.1 | The system shall display the chapters of a case in their defined order. | Essential | UR-2.7 |
| FR-3.3.2 | The system shall verify the member's publication and access permissions before displaying a case chapter. | Essential | UR-2.7 |
| FR-3.4.1 | The system should retrieve and display the saved status and result of cases previously completed by the member. | Important | UR-2.9 |

### 6.2.4 Team Management and Membership

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-4.1.1 | The system shall allow an authenticated member to create a private team. | Essential | UR-3.1 |
| FR-4.1.2 | The system shall register the creator of a team as its team leader. | Essential | UR-3.1 |
| FR-4.2.1 | The system shall generate an invitation code associated with the team. | Essential | UR-3.2 |
| FR-4.2.2 | The system shall validate the invitation code and available team capacity before adding a new member. | Essential | UR-3.2, UR-4.1 |
| FR-4.2.3 | The system shall reject an invalid invitation code or a join request that exceeds the configured team capacity. | Essential | UR-4.1 |
| FR-4.3.1 | The system shall display the current team-member list to authorized team members. | Essential | UR-3.3 |
| FR-4.3.2 | The system should display the permitted profile information and membership status of each team member. | Important | UR-3.3 |
| FR-4.4.1 | The system shall display the cases available for selection to the team leader. | Essential | UR-3.4 |
| FR-4.4.2 | The system shall associate the selected case with the team and save the case participation state. | Essential | UR-3.4 |
| FR-4.5.1 | The system should display the team's overall case and task progress. | Important | UR-3.5 |

### 6.2.5 Investigation Roles and Field Tasks

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-5.1.1 | The system shall define the Investigator, Analyst, Archivist, and Strategist roles for the Version 1.0 cases. | Essential | UR-4.2 |
| FR-5.1.2 | The system shall allow a team member to select an investigation role for the current case. | Essential | UR-4.2 |
| FR-5.1.3 | The system shall save the selected role as an assignment associated with the member and the case. | Essential | UR-4.2 |
| FR-5.1.4 | The system shall keep a member's role assignment for one case independent of that member's assignments in other cases. | Essential | UR-4.2 |
| FR-5.2.1 | The system shall display the field tasks defined for the member's selected role. | Essential | UR-4.3 |
| FR-5.2.2 | The system shall save the completion state of each field task for the corresponding member and case. | Essential | UR-4.3, UR-4.7 |
| FR-5.2.3 | The system shall restrict access to role-specific information according to the permissions defined for the case. | Essential | UR-4.2, UR-9.3 |

### 6.2.6 Investigator Functions and Interrogation

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-6.1.1 | The system shall display the persons of interest and suspects defined for a case. | Essential | UR-5.1 |
| FR-6.1.2 | The system shall display the available background information, relationships, motives, and statements for each person of interest. | Essential | UR-5.2 |
| FR-6.2.1 | The system shall display the questions available for each suspect. | Essential | UR-5.3 |
| FR-6.2.2 | The system shall retrieve and display the case-defined response associated with the selected suspect question. | Essential | UR-5.3, UR-5.4 |
| FR-6.2.3 | The system shall associate each saved interview exchange with the relevant case, suspect, and member. | Essential | UR-5.5 |
| FR-6.2.4 | The system should retrieve previously saved interview records when the member returns to the interrogation area. | Important | UR-5.5 |
| FR-6.2.5 | The system shall not generate suspect responses through free-form AI conversation in Version 1.0. | Essential | UR-5.3, UR-5.4 |

### 6.2.7 Analyst Functions, Investigation Scene, and Evidence Archive

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-7.1.1 | The system shall display the two-dimensional investigation-scene image defined for the case. | Essential | UR-6.1 |
| FR-7.1.2 | The system shall make the defined investigation hotspots selectable on the scene image. | Essential | UR-6.2 |
| FR-7.1.3 | When a hotspot is selected, the system shall display the observation or information associated with that hotspot. | Essential | UR-6.2 |
| FR-7.1.4 | The system shall save the discovery or observation state of a hotspot for the relevant member and case. | Essential | UR-6.4 |
| FR-7.2.1 | The system shall display the case evidence archive, including the title, description, tags, and explanatory information for each record. | Essential | UR-6.3 |
| FR-7.2.2 | The system shall display the details of a selected evidence record. | Essential | UR-6.3 |
| FR-7.2.3 | The system shall allow a member to save evidence-related observations associated with the member and case. | Essential | UR-6.4 |
| FR-7.2.4 | The system shall allow a member to share a selected finding with authorized members of the team. | Essential | UR-6.5 |

### 6.2.8 Archivist Functions and Case Documents

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-8.1.1 | The system shall list the archival documents defined for the case. | Essential | UR-7.1 |
| FR-8.1.2 | The system shall display the text or image of a selected document together with its description and related information. | Essential | UR-7.1, UR-7.2 |
| FR-8.1.3 | The system shall provide access to the case documents and press records authorized for the Archivist role. | Essential | UR-7.2 |
| FR-8.2.1 | The system should allow an Archivist to record important information extracted from a document. | Important | UR-7.3 |
| FR-8.2.2 | The system shall allow relevant document findings to be shared with authorized team members. | Essential | UR-7.4 |

### 6.2.9 Strategist Functions, Timeline, and Deduction Board

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-9.1.1 | The system shall display the events defined for the case in chronological order. | Essential | UR-8.1 |
| FR-9.1.2 | The system shall display the available event classifications and descriptions associated with the timeline. | Essential | UR-8.1 |
| FR-9.2.1 | The system shall display the deduction-board workspace for the selected case. | Essential | UR-8.2 |
| FR-9.2.2 | The system shall allow a member to add and move cards on their deduction board. | Essential | UR-8.2 |
| FR-9.2.3 | The system shall allow a member to create personal note cards on the deduction board. | Essential | UR-8.2 |
| FR-9.2.4 | The system shall allow a member to create visual connections between cards on the deduction board. | Essential | UR-8.3 |
| FR-9.2.5 | The system shall save the deduction-board snapshot for the authenticated member and selected case. | Essential | UR-8.4 |
| FR-9.2.6 | The system shall retrieve the saved snapshot for the same member and case when the member returns to the deduction board. | Essential | UR-8.4 |
| FR-9.2.7 | The system shall keep each member's saved board snapshot independent; live shared-board synchronization is not required in Version 1.0. | Essential | UR-8.4 |

### 6.2.10 Personal Journal and Team Communication

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-10.1.1 | The system should allow a member to create a personal journal entry associated with the authenticated account. | Important | UR-2.8 |
| FR-10.1.2 | The system should allow a member to retrieve and edit their own saved journal entries. | Important | UR-2.8 |
| FR-10.1.3 | The system should allow a member to delete their own journal entries. | Important | UR-2.8 |
| FR-10.2.1 | The system shall provide a text-based communication area for each private team. | Essential | UR-4.4 |
| FR-10.2.2 | The system shall accept and save a text message submitted by an authenticated current team member. | Essential | UR-4.4 |
| FR-10.2.3 | The system shall retrieve and display saved messages for authorized members of the corresponding team. | Essential | UR-4.5 |
| FR-10.2.4 | The system shall record the sender and team association of each saved message. | Essential | UR-4.5 |
| FR-10.2.5 | The system shall allow a member to share eligible investigation findings with the team. | Essential | UR-4.6 |
| FR-10.2.6 | The system shall not represent stored messages as real-time delivered messages when live message transport is unavailable. | Essential | UR-4.5 |

### 6.2.11 Final Verdict, Confirmations, and Case Result

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| FR-11.1.1 | The system shall provide a final-verdict form for the team to select a suspect or conclusion for the case. | Essential | UR-9.6 |
| FR-11.1.2 | The system shall allow the team to enter written reasoning for the selected conclusion. | Essential | UR-9.6 |
| FR-11.1.3 | The system shall allow the team to associate supporting evidence records with the final verdict. | Essential | UR-9.6 |
| FR-11.1.4 | The system shall validate that the required verdict fields have been completed before accepting the submission. | Essential | UR-9.6 |
| FR-11.2.1 | The system shall display the submitted final verdict to current team members. | Essential | UR-4.8 |
| FR-11.2.2 | The system shall allow each current team member to record confirmation or rejection of the submitted verdict. | Essential | UR-4.8 |
| FR-11.2.3 | The system shall save the confirmation state for each current team member. | Essential | UR-4.8 |
| FR-11.2.4 | The system shall prevent the final result from being revealed while any required team confirmation is outstanding. | Essential | UR-9.7 |
| FR-11.2.5 | If the submitted verdict is edited, the system shall require the team to repeat the confirmation process. | Essential | UR-4.8 |
| FR-11.3.1 | After all required confirmations are completed, the system shall evaluate the submitted verdict against the canonical solution stored on the server. | Essential | UR-9.7 |
| FR-11.3.2 | The system shall display the case result and the Inspector's letter after successful finalization. | Essential | UR-9.7 |
| FR-11.3.3 | The system shall preserve the finalized verdict and its associated confirmations for later retrieval by authorized team members. | Essential | UR-9.7 |

## 6.3 Non-Functional Requirements

Non-functional requirements specify quality attributes and constraints that apply to the system as a whole. They are divided into product requirements, organizational requirements, and external requirements.

### 6.3.1 Product Requirements

| ID | Category | Requirement | Priority |
|---|---|---|---|
| NFR-PU1 | Usability | The main navigation shall identify the principal member areas and investigation rooms using consistent labels throughout the application. | Essential |
| NFR-PU2 | Usability | A user shall be able to identify the current case, selected role, and current investigation area from the page context without returning to the dashboard. | Important |
| NFR-PU3 | Usability | Validation errors and failed operations shall be reported using a message that identifies the affected action or field. | Essential |
| NFR-PU4 | Usability | The main case text, evidence descriptions, and form labels shall remain readable at supported desktop and mobile viewport sizes without requiring browser zoom. | Essential |
| NFR-PR1 | Performance | Under the Version 1.0 reference load in Assumption A-7, at least 95% of internal read requests for case, team, and list data shall complete within 2 seconds. | Essential |
| NFR-PR2 | Performance | Under the Version 1.0 reference load in Assumption A-7, at least 95% of internal write operations, including saving a message, journal entry, task state, or board snapshot, shall complete within 3 seconds, excluding external-provider response time. | Essential |
| NFR-PR3 | Performance | Under the reference test conditions, the main dashboard and case-introduction page should display their primary content and become usable within 4 seconds. | Important |
| NFR-PR4 | Responsiveness | The main application pages shall remain usable at viewport widths from 360 pixels to 1440 pixels without horizontal scrolling of the entire page. | Essential |
| NFR-PR5 | Responsiveness | Primary touch controls should provide a touch target of at least 44 by 44 CSS pixels. | Important |
| NFR-REL1 | Reliability | Data reported to the user as successfully saved shall remain available after normal sign-out, subsequent sign-in, and application restart. | Essential |
| NFR-REL2 | Reliability | Multi-step operations for final-verdict submission and confirmation shall preserve a consistent state if an operation fails. | Essential |
| NFR-REL3 | Reliability | The system shall not display a success state when the corresponding database operation has failed. | Essential |
| NFR-REL4 | Recoverability | Database backup and restoration procedures shall be documented for the deployment environment. | Important |
| NFR-SEC1 | Security | Every private page and write operation shall require a valid authenticated session. | Essential |
| NFR-SEC2 | Security | Every team operation shall verify the user's current membership in the corresponding team on the server. | Essential |
| NFR-SEC3 | Security | Journal entries and deduction-board snapshots shall be accessible only to their authorized owner and case context. | Essential |
| NFR-SEC4 | Security | Email verification codes shall be stored in a protected form, expire after a configured period, be consumed after successful verification, and have a limited number of verification attempts. | Essential |
| NFR-SEC5 | Security | OAuth secrets, authentication secrets, email-provider keys, and database credentials shall not be committed to the source repository or exposed in client responses. | Essential |
| NFR-SEC6 | Security | The canonical case solution shall remain server-side and shall not be included in public case data or client-side bundles. | Essential |
| NFR-SEC7 | Security | User-provided input shall be validated, and stored text shall be rendered in a way that prevents unintended HTML or JavaScript execution. | Essential |
| NFR-SEC8 | Security | Production browser-to-application communication shall use HTTPS. | Essential |
| NFR-COMP1 | Compatibility | The main user workflows shall operate in the two most recent stable releases of Chrome, Edge, Firefox, and Safari. | Essential |
| NFR-COMP2 | Compatibility | A member shall be able to use the application through a supported web browser without installing a dedicated desktop application. | Essential |
| NFR-MNT1 | Maintainability | Database access shall be managed through the Prisma data-access layer rather than being implemented directly in user-interface components. | Essential |
| NFR-MNT2 | Maintainability | Application functionality shall be organized into maintainable modules for authentication, teams, cases, and investigation activities. | Important |
| NFR-MNT3 | Testability | Automated tests should cover authentication, team membership, access control, persistence, and final-verdict confirmation workflows. | Important |
| NFR-MNT4 | Testability | Changes to business rules for membership, role access, evidence visibility, and verdict finalization shall be accompanied by corresponding tests. | Essential |

### 6.3.2 Organizational Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-O1 | The source code shall be maintained in a Git repository with changes recorded through commits. | Essential |
| NFR-O2 | The repository shall provide an example environment-configuration file containing required variable names but no real secrets. | Essential |
| NFR-O3 | Changes to major product capabilities or business rules should be reflected in an updated version of this SRS. | Important |
| NFR-O4 | Type checking, linting, and production build validation shall be executable through documented project commands. | Essential |
| NFR-O5 | Database schema changes intended for production deployment shall be reviewed and applied through the project's database-change process. | Important |
| NFR-O6 | Case content should be organized in a structured form so that additional cases can be introduced without rewriting the core team and investigation workflows. | Important |

### 6.3.3 External Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-E1 | Google sign-in shall use the configured OAuth integration and shall accept only an identity for which the provider reports a verified email address. | Important |
| NFR-E2 | Production email verification codes shall be delivered through the configured email provider; an unavailable provider shall not cause a verification code to be returned in a public API response. | Essential |
| NFR-E3 | Failures or unavailability of Google or the email provider shall be handled without reporting an authentication or delivery operation as successful. | Essential |
| NFR-E4 | Version 1.0 shall not depend on an external payment provider for its core investigation workflows. | Essential |
| NFR-E5 | The core investigation workflow shall not depend on an external AI service to generate suspect responses or determine the canonical solution. | Essential |

## 6.4 Interface Requirements

### 6.4.1 API Interfaces

Server-side interfaces receive application requests, validate input, enforce access control, and read or write persistent data. The following API areas are used by the application.

**General interface requirements:**

- Structured request and response data shall use JSON encoded as UTF-8 where applicable.
- Private operations shall require an authenticated session.
- Team operations shall verify the user's current membership in the relevant team.
- Input data shall be validated before it is processed or stored.
- Errors shall be returned using appropriate HTTP status codes and understandable messages.
- API responses shall not expose authentication secrets, provider credentials, or the canonical case solution.

| API area | Purpose | Related requirements |
|---|---|---|
| `/api/auth/*` | Authentication and session-management operations handled through Auth.js. | FR-2.1.x, FR-2.2.x, FR-2.3.1 |
| `/api/email/*` | Requesting and verifying email sign-in codes. | FR-2.1.1–FR-2.1.4 |
| `/api/teams/*` | Team creation, invitation, membership, and team-related operations. | FR-4.1.x–FR-4.5.1 |
| `/api/board/*` | Saving and retrieving a member's deduction-board snapshot. | FR-9.2.5–FR-9.2.7 |
| `/api/interrogation/*` | Recording and retrieving suspect-interview interactions and transcripts. | FR-6.2.1–FR-6.2.4 |
| `/api/journal/*` | Creating, retrieving, editing, and deleting personal journal entries. | FR-10.1.1–FR-10.1.3 |
| `/api/scene/*` | Saving or retrieving the state of investigated scene hotspots. | FR-7.1.1–FR-7.1.4 |

**External provider interfaces:**

| External service | Purpose | Conditions for use |
|---|---|---|
| Google OAuth | Signing in with a Google account. | OAuth client credentials and an authorized callback URL must be configured. |
| Resend | Delivering email verification codes. | A valid API key and verified sender identity must be configured. |

If an external service is unavailable or incorrectly configured, the system shall handle the error and shall not report the related authentication or email-delivery operation as successful.

### 6.4.2 Web UI

The web interface shall present the main product areas in a consistent navigation structure. Private pages and controls shall be displayed according to the authenticated member, team membership, selected case, and investigation role.

| Page or interface area | Intended user | Related requirements |
|---|---|---|
| Product landing page | Guest user | UR-1.1, UR-1.2 |
| Sign-in and registration | Guest user and registered member | UR-1.4, UR-2.1, UR-2.2 |
| Member dashboard | Registered member | UR-2.5 |
| Case archive | Guest user and registered member | UR-1.3, UR-2.6 |
| Case introduction page | Authorized member | UR-2.6 |
| Case reading room and chapters | Authorized member | UR-2.7 |
| Team room and invitation interface | Team leader and team members | UR-3.1–UR-3.5, UR-4.1 |
| Role selection and field tasks | Team member | UR-4.2, UR-4.3 |
| Persons of interest and interrogation room | Investigator | UR-5.1–UR-5.5 |
| Crime-scene interface | Analyst | UR-6.1, UR-6.2, UR-6.4 |
| Evidence archive | Analyst | UR-6.3–UR-6.5 |
| Documents and press | Archivist | UR-7.1–UR-7.4 |
| Timeline | Strategist and authorized team members | UR-8.1 |
| Deduction board | Strategist and snapshot owner | UR-8.2–UR-8.4 |
| Private journal | Registered member | UR-2.8 |
| Final-verdict interface | Team members | UR-4.8, UR-9.6 |
| Inspector's letter and case result | Team members after finalization | UR-9.7 |
| Profile and settings | Registered member | UR-2.4 |

### 6.4.3 Database Interface

The system shall use PostgreSQL for persistent data storage and Prisma ORM for data modeling and database access. The data model shall support at least the following conceptual entities.

| Conceptual entity | Main information to be stored |
|---|---|
| User and Account | User identifier, profile information, and authentication-provider association. |
| Session and Verification | Authenticated sessions and information required for one-time email-code verification. |
| Team | Team identifier, team leader, and basic team information. |
| Team Membership | Association between a user and a team, including membership status. |
| Team Invitation | Invitation code, destination team, and invitation validity state. |
| Case | Case identifier, title, description, publication status, and introductory information. |
| Case Chapter | Case narrative chapters and their defined display order. |
| Case Role Assignment | The role selected by a member for a particular case. |
| Field Task | Role-specific tasks and their completion state. |
| Evidence and Document | Case evidence, archival documents, descriptions, and display information. |
| Scene Observation | The state of observations made at interactive scene hotspots. |
| Interrogation and Transcript | Selected suspect questions, responses, and saved interview records. |
| Journal Entry | Personal notes owned by a member. |
| Team Message | Text messages associated with a team and their sender. |
| Deduction Board Snapshot | A saved board state associated with one member and one case. |
| Case Submission | The team's final verdict, written reasoning, and supporting evidence. |
| Submission Confirmation | The confirmation state of each member for a submitted verdict. |

The following data constraints shall be maintained:

- Primary identifiers shall be unique.
- Relationships between teams, members, cases, and submissions shall be enforced through database relations or equivalent integrity constraints.
- Each message shall be associated with a valid team and sender.
- Each deduction-board snapshot shall have a defined owner and case.
- Each confirmation shall be associated with a specific submission and confirming member.
- Multi-step verdict and confirmation operations shall preserve a consistent database state.
- Data changes shall not leave invalid references in dependent records.

