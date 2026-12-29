# UML Diagrams — THE SECRET SOCIETY

**Document:** UML Design  
**Project:** THE SECRET SOCIETY  
**SRS Reference:** SRS-TSS-1.0  
**Version:** 1.0

---

## 1. Introduction

This document presents the UML design of **THE SECRET SOCIETY**, a web-based
collaborative detective-investigation system. The diagrams are derived from
the user requirements, functional requirements, business rules, and technical
constraints defined in SRS-TSS-1.0.

The design covers the main actors and use cases, domain classes, important
interaction sequences, activity flows, state transitions, software
components, package organization, and deployment environment.

### 1.1 System scope

Version 1.0 supports public case information, email one-time-code and Google
authentication, member profiles, private teams, invitation codes, case-specific
investigation roles, investigation tools, persistent notes and messages, and
a collective final-verdict process.

The system is a responsive web application based on Next.js, React, and
TypeScript. PostgreSQL is used for persistent data and Prisma ORM provides
the data-access layer. Auth.js manages authentication and sessions.

### 1.2 Design decisions

- Investigation roles (Investigator, Analyst, Archivist, and Strategist) are
  assigned to a member for a particular case; they are not permanent user
  subtypes.
- Suspect interviews use predefined questions and case-authored responses.
  Free-form AI-generated dialogue is outside Version 1.0.
- Crime scenes are two-dimensional images with selectable hotspots.
- Each deduction-board snapshot belongs to one member and one case. Live
  shared-board synchronization is outside Version 1.0.
- Team messages are stored and retrieved from the database; real-time delivery
  is not guaranteed.
- The canonical case solution remains on the server and is evaluated only
  after all current team members confirm the submitted verdict.

---

## 2. Use Case Diagrams

### 2.1 Main system use cases (UC-01)

This diagram identifies the external actors and the principal services
provided by the system. Guests can access public information and authentication
pages. Private investigation features require an authenticated member.

```mermaid
flowchart LR
    Guest([Guest])
    Member([Registered Member])
    Leader([Team Leader])
    TeamMember([Team Member])

    subgraph TSS["THE SECRET SOCIETY"]
      Public([View landing page and public cases])
      SignIn([Sign in])
      Profile([View profile])
      Dashboard([View dashboard])
      Archive([Browse case archive])
      TeamCreate([Create private team])
      Invite([Generate invitation code])
      Join([Join team with invitation code])
      Role([Select case investigation role])
      Investigate([Perform investigation tasks])
      Journal([Manage personal journal])
      Message([Send and view team messages])
      Verdict([Submit and confirm final verdict])
      Result([View case result and Inspector letter])
    end

    Guest --> Public
    Guest --> SignIn
    Member --> SignIn
    Member --> Profile
    Member --> Dashboard
    Member --> Archive
    Member --> Join
    Member --> Journal
    Leader --> TeamCreate
    Leader --> Invite
    Leader --> Message
    TeamMember --> Role
    TeamMember --> Investigate
    TeamMember --> Message
    TeamMember --> Verdict
    TeamMember --> Result
    Leader -. "is a registered member" .-> Member
```

### 2.2 Role-specific investigation use cases (UC-02)

The four investigation roles represent responsibilities selected separately
for each case. The role assignment determines the member's principal
investigation tasks.

```mermaid
flowchart TB
    Member([Team Member])

    subgraph Investigation["Case Investigation"]
      SelectRole([Select investigation role])
      Investigator([Examine persons of interest and interview suspects])
      Analyst([Inspect crime scene and evidence archive])
      Archivist([Read historical documents and press records])
      Strategist([Review timeline and organize deductions])
      Board([Save personal deduction-board snapshot])
    end

    Member --> SelectRole
    SelectRole --> Investigator
    SelectRole --> Analyst
    SelectRole --> Archivist
    SelectRole --> Strategist
    Strategist --> Board
```

### 2.3 Team management use cases (UC-03)

A team leader creates a private team and shares an invitation code. A member
can join only when the invitation is valid and the team has available
capacity.

```mermaid
flowchart TD
    Leader([Team Leader])
    Member([Registered Member])
    Create([Create private team])
    Code([Generate invitation code])
    Join([Submit invitation code])
    Validate{Code valid and team has capacity?}
    Add([Create team membership])
    Reject([Reject join request])

    Leader --> Create --> Code
    Member --> Join --> Validate
    Validate -- Yes --> Add
    Validate -- No --> Reject
```

---

## 3. Class Diagrams

### 3.1 Core domain model (CD-01)

The core domain model describes users, teams, cases, memberships, and
case-specific role assignments. A user may belong to multiple teams, and
a team may participate in multiple cases. A role assignment connects a
member to a particular case.

```mermaid
classDiagram
direction LR

class User {
  +String id
  +String email
  +String displayName
  +DateTime createdAt
}

class Team {
  +String id
  +String name
  +DateTime createdAt
}

class TeamMembership {
  +String id
  +String userId
  +String teamId
  +String status
  +String teamRole
}

class TeamInvitation {
  +String id
  +String codeHash
  +DateTime expiresAt
  +String status
}

class Case {
  +String id
  +String title
  +String description
  +String publicationStatus
}

class CaseChapter {
  +String id
  +String caseId
  +String title
  +Int displayOrder
}

class TeamCase {
  +String id
  +String teamId
  +String caseId
  +String status
}

class CaseRoleAssignment {
  +String id
  +String userId
  +String caseId
  +String role
}

User "1" --> "0..*" TeamMembership : joins
Team "1" --> "1..*" TeamMembership : has members
Team "1" --> "0..*" TeamInvitation : issues
Team "1" --> "0..*" TeamCase : participates
Case "1" --> "0..*" TeamCase : selected by
Case "1" --> "1..*" CaseChapter : contains
User "1" --> "0..*" CaseRoleAssignment : receives
Case "1" --> "0..*" CaseRoleAssignment : defines roles for
```

### 3.2 Investigation content and records (CD-02)

A case contains suspects, evidence, documents, scene hotspots, and timeline
events. Members create investigation records within the context of a case.
Personal records remain associated with their owner.

```mermaid
classDiagram
direction LR

class Case {
  +String id
  +String title
}

class Suspect {
  +String id
  +String caseId
  +String name
  +String description
}

class InterviewQuestion {
  +String id
  +String suspectId
  +String questionText
  +String requiredEvidenceId
}

class InterviewResponse {
  +String id
  +String questionId
  +String responseText
}

class InterviewRecord {
  +String id
  +String userId
  +String caseId
  +DateTime createdAt
}

class Evidence {
  +String id
  +String caseId
  +String title
  +String description
}

class CaseDocument {
  +String id
  +String caseId
  +String title
  +String documentType
}

class SceneHotspot {
  +String id
  +String caseId
  +String observation
}

class SceneDiscovery {
  +String id
  +String userId
  +String hotspotId
  +Boolean discovered
}

class TimelineEvent {
  +String id
  +String caseId
  +DateTime eventTime
  +String description
}

Case "1" --> "0..*" Suspect : includes
Suspect "1" --> "0..*" InterviewQuestion : has
InterviewQuestion "1" --> "1" InterviewResponse : maps to
InterviewRecord "1" --> "0..*" InterviewQuestion : records
Case "1" --> "0..*" Evidence : contains
Case "1" --> "0..*" CaseDocument : contains
Case "1" --> "0..*" SceneHotspot : defines
User "1" --> "0..*" SceneDiscovery : records
SceneHotspot "1" --> "0..*" SceneDiscovery : discovery state
Case "1" --> "0..*" TimelineEvent : contains
```

### 3.3 Collaboration and final verdict (CD-03)

The team submits a verdict containing a conclusion, written reasoning, and
supporting evidence. Each current team member records a confirmation.
The result is finalized only after all required confirmations are complete.

```mermaid
classDiagram
direction LR

class Team {
  +String id
}

class User {
  +String id
}

class TeamMessage {
  +String id
  +String teamId
  +String senderId
  +String body
  +DateTime createdAt
}

class JournalEntry {
  +String id
  +String userId
  +String body
  +DateTime updatedAt
}

class BoardSnapshot {
  +String id
  +String userId
  +String caseId
  +Json boardState
  +DateTime savedAt
}

class FinalSubmission {
  +String id
  +String teamId
  +String caseId
  +String conclusion
  +String reasoning
  +String status
  +DateTime submittedAt
}

class SubmissionEvidence {
  +String submissionId
  +String evidenceId
}

class SubmissionConfirmation {
  +String id
  +String submissionId
  +String userId
  +String decision
  +DateTime confirmedAt
}

Team "1" --> "0..*" TeamMessage : stores
User "1" --> "0..*" TeamMessage : sends
User "1" --> "0..*" JournalEntry : owns
User "1" --> "0..*" BoardSnapshot : owns
Team "1" --> "0..*" FinalSubmission : submits
FinalSubmission "1" --> "1..*" SubmissionEvidence : cites
FinalSubmission "1" --> "0..*" SubmissionConfirmation : requires
User "1" --> "0..*" SubmissionConfirmation : records
```

### 3.4 Authentication model (CD-04)

Authentication supports email one-time-code verification and an optional
Google OAuth provider. A session is created only after successful
authentication.

```mermaid
classDiagram
direction LR

class User {
  +String id
  +String email
  +String displayName
}

class Session {
  +String id
  +String userId
  +DateTime expiresAt
}

class OAuthAccount {
  +String id
  +String userId
  +String provider
  +String providerAccountId
}

class VerificationCode {
  +String id
  +String email
  +String codeHash
  +DateTime expiresAt
  +DateTime consumedAt
  +Int attemptCount
}

User "1" --> "0..*" Session : has
User "1" --> "0..*" OAuthAccount : links
User "0..1" --> "0..*" VerificationCode : verifies email
```

---

## 4. Sequence Diagrams

### 4.1 Email one-time-code authentication (SD-01)

The email authentication flow validates the address, generates a temporary
code, stores protected verification data, and requests delivery through the
configured email provider. A session is created only after the submitted
code passes server-side validation.

```mermaid
sequenceDiagram
actor Member
participant UI as Web UI
participant API as Email API
participant VS as Verification Service
participant DB as PostgreSQL
participant Mail as Email Provider
participant Auth as Auth.js

Member->>UI: Enter email address
UI->>API: Request verification code
API->>VS: Validate address and generate code
VS->>DB: Store protected code data and expiry
VS->>Mail: Send verification code
Mail-->>VS: Delivery result
VS-->>API: Request result
API-->>UI: Show delivery status

Member->>UI: Submit received code
UI->>API: Verify code
API->>VS: Validate code, expiry and attempts
VS->>DB: Read and update verification record
DB-->>VS: Verification status
alt Code is valid
  VS-->>API: Verification successful
  API->>Auth: Create authenticated session
  Auth-->>API: Session created
  API-->>UI: Sign-in successful
else Code is invalid or expired
  VS-->>API: Verification rejected
  API-->>UI: Show validation error
end
```

### 4.2 Joining a private team (SD-02)

The server validates the invitation code and checks the team's capacity
before creating a membership record. Invalid invitations do not create
membership.

```mermaid
sequenceDiagram
actor Member
participant UI as Web UI
participant API as Team API
participant Service as Team Service
participant DB as PostgreSQL

Member->>UI: Enter invitation code
UI->>API: Submit join request
API->>Service: Validate join request
Service->>DB: Find invitation and team
DB-->>Service: Invitation and team data
Service->>Service: Check validity and capacity
alt Invitation valid and capacity available
  Service->>DB: Create team membership
  DB-->>Service: Membership saved
  Service-->>API: Join successful
  API-->>UI: Show team room
else Invalid, expired or full
  Service-->>API: Reject join request
  API-->>UI: Show reason for rejection
end
```

### 4.3 Suspect interrogation (SD-03)

The member selects a predefined question. The system checks whether any
evidence prerequisite is satisfied and returns the case-authored response.
The interaction is recorded for later retrieval.

```mermaid
sequenceDiagram
actor Member
participant UI as Interrogation UI
participant API as Interrogation API
participant Service as Interview Service
participant DB as PostgreSQL

Member->>UI: Select suspect and question
UI->>API: Request question response
API->>Service: Validate access and question
Service->>DB: Read question and evidence prerequisite
DB-->>Service: Question configuration
Service->>DB: Check member's relevant discoveries
DB-->>Service: Evidence state
alt Prerequisite satisfied
  Service->>DB: Read predefined response
  DB-->>Service: Case-authored response
  Service->>DB: Save interview record
  Service-->>API: Return response
  API-->>UI: Display suspect response
else Prerequisite not satisfied
  Service-->>API: Question is locked
  API-->>UI: Display prerequisite guidance
end
```

### 4.4 Saving a deduction-board snapshot (SD-04)

The board is personal to the authenticated member and selected case.
The server verifies access and stores the snapshot for later retrieval.
Live synchronization with other members is not part of Version 1.0.

```mermaid
sequenceDiagram
actor Member
participant UI as Deduction Board
participant API as Board API
participant Service as Board Service
participant DB as PostgreSQL

Member->>UI: Arrange cards and connections
Member->>UI: Select Save
UI->>API: Send board snapshot
API->>Service: Validate member, case and board data
Service->>DB: Save snapshot for member and case
DB-->>Service: Save result
alt Save successful
  Service-->>API: Snapshot saved
  API-->>UI: Show saved status
else Save failed
  Service-->>API: Persistence error
  API-->>UI: Show error; retain unsaved state
end
```

### 4.5 Final verdict and confirmation (SD-05)

The team submits a conclusion, reasoning, and supporting evidence. Every
current team member must confirm the same submission. Editing the verdict
invalidates previous confirmations. The canonical solution is evaluated
on the server only after confirmation is complete.

```mermaid
sequenceDiagram
actor Member
participant UI as Verdict UI
participant API as Verdict API
participant Service as Verdict Service
participant DB as PostgreSQL
participant Solution as Server-side Evaluator

Member->>UI: Complete verdict and evidence
UI->>API: Submit verdict
API->>Service: Validate and submit
Service->>DB: Save submission
DB-->>Service: Submission saved
Service-->>API: Awaiting confirmations
API-->>UI: Display pending status

loop Each current team member
  Member->>UI: Confirm or reject submission
  UI->>API: Record confirmation
  API->>Service: Validate membership and decision
  Service->>DB: Save confirmation
  DB-->>Service: Confirmation saved
end

Service->>DB: Check all current-member confirmations
DB-->>Service: Confirmation status
alt All required members confirmed
  Service->>Solution: Evaluate submitted verdict
  Solution-->>Service: Evaluation result
  Service->>DB: Finalize result
  Service-->>API: Result is available
  API-->>UI: Show result and Inspector letter
else Confirmation is incomplete or rejected
  Service-->>API: Keep result hidden
  API-->>UI: Show pending or revision status
end
```

---

## 5. Activity Diagrams

### 5.1 Email authentication activity (AD-01)

The activity starts with an email request and ends either with an authenticated
session or a reported failure. No authenticated session is created before
successful verification.

```mermaid
flowchart TD
    Start([Start]) --> Email[Enter email address]
    Email --> ValidEmail{Email valid?}
    ValidEmail -- No --> EmailError[Show email validation error]
    ValidEmail -- Yes --> Generate[Generate temporary code]
    Generate --> Store[Store protected code data]
    Store --> Send[Request email delivery]
    Send --> Delivered{Delivery successful?}
    Delivered -- No --> DeliveryError[Show delivery error]
    Delivered -- Yes --> EnterCode[Enter received code]
    EnterCode --> Verify{Code valid, active and unused?}
    Verify -- No --> CodeError[Show error and enforce attempt limit]
    Verify -- Yes --> Consume[Mark code as consumed]
    Consume --> Session[Create Auth.js session]
    Session --> Success([Sign-in complete])
    EmailError --> End([End])
    DeliveryError --> End
    CodeError --> End
```

### 5.2 Investigation of a crime-scene hotspot (AD-02)

An authorized member opens the two-dimensional scene and selects a hotspot.
The observation is displayed and the discovery state is saved for that
member and case.

```mermaid
flowchart TD
    Start([Start]) --> Open[Open case scene]
    Open --> Select[Select a scene hotspot]
    Select --> Access{Member authorized?}
    Access -- No --> Denied[Show access error]
    Access -- Yes --> Observation[Display hotspot observation]
    Observation --> Save[Save member discovery state]
    Save --> Saved{Save successful?}
    Saved -- No --> Error[Show save error]
    Saved -- Yes --> Share{Share finding with team?}
    Share -- Yes --> Publish[Share with authorized team members]
    Share -- No --> Finish([End])
    Publish --> Finish
    Denied --> Finish
    Error --> Finish
```

### 5.3 Final verdict workflow (AD-03)

The final verdict is validated before submission. The result remains hidden
until all current team members have confirmed the same version of the
submission.

```mermaid
flowchart TD
    Start([Start]) --> Complete[Enter conclusion, reasoning and evidence]
    Complete --> Valid{Required fields complete?}
    Valid -- No --> Correct[Show validation errors]
    Correct --> Complete
    Valid -- Yes --> Submit[Save team submission]
    Submit --> Pending[Wait for member confirmations]
    Pending --> Confirm[Record member confirmation]
    Confirm --> Edited{Submission edited?}
    Edited -- Yes --> Reset[Invalidate previous confirmations]
    Reset --> Pending
    Edited -- No --> All{All current members confirmed?}
    All -- No --> Pending
    All -- Yes --> Evaluate[Evaluate canonical solution on server]
    Evaluate --> Finalize[Persist final result]
    Finalize --> Reveal[Display result and Inspector letter]
    Reveal --> End([End])
```

---

## 6. State Machine Diagrams

### 6.1 Verification-code lifecycle (SM-01)

A verification code can be delivered, rejected, expired, or consumed.
A consumed or expired code cannot be used to create a session.

```mermaid
stateDiagram-v2
    [*] --> Generated
    Generated --> DeliveryPending
    DeliveryPending --> Delivered: Provider accepts delivery
    DeliveryPending --> DeliveryFailed: Provider error
    Delivered --> Verified: Valid code submitted
    Delivered --> Expired: Expiry time reached
    Delivered --> Rejected: Invalid attempt limit reached
    Verified --> Consumed: Mark code as used
    DeliveryFailed --> [*]
    Expired --> [*]
    Rejected --> [*]
    Consumed --> [*]
```

### 6.2 Final submission lifecycle (SM-02)

The submission remains pending while confirmations are outstanding. An edit
resets prior confirmations. Finalization occurs only after every current
team member confirms the same submission.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: Required fields valid
    Submitted --> AwaitingConfirmation
    AwaitingConfirmation --> AwaitingConfirmation: Member confirms; others pending
    AwaitingConfirmation --> RevisionRequired: Member rejects or submission edited
    RevisionRequired --> Draft: Team revises verdict
    AwaitingConfirmation --> ReadyForEvaluation: All current members confirm
    ReadyForEvaluation --> Finalized: Server evaluates and stores result
    Finalized --> [*]
```

---

## 7. Component Diagram

### 7.1 Application components (CO-01)

The browser communicates with the Next.js application over HTTPS. The
application contains the user interface and server-side API logic. Domain
services enforce business rules and use Prisma to access PostgreSQL.
Authentication and email delivery are provided through configured external
services.

```mermaid
flowchart TB
    Browser[Web Browser]
    subgraph Application["Next.js Application"]
      UI[React User Interface]
      API[Route Handlers / Server Actions]
      Auth[Auth.js Integration]
      Domain[Domain Services]
      Prisma[Prisma Data Access]
    end
    DB[(PostgreSQL)]
    Google[Google OAuth]
    Email[Email Provider]

    Browser <-->|HTTPS| UI
    UI --> API
    API --> Auth
    API --> Domain
    Auth --> Prisma
    Domain --> Prisma
    Prisma <-->|SQL| DB
    Auth <-->|OAuth| Google
    Domain -->|Verification email request| Email
```

---

## 8. Package Diagram

### 8.1 Logical package organization (PK-01)

The packages separate authentication, team management, case content, and
investigation features. Shared infrastructure provides database access and
common validation. The user interface depends on application services rather
than accessing the database directly.

```mermaid
flowchart TB
    subgraph Presentation["presentation"]
      Pages[Pages and Layouts]
      Components[Reusable UI Components]
    end
    subgraph Application["application"]
      AuthService[Authentication Service]
      TeamService[Team Service]
      CaseService[Case Service]
      InvestigationService[Investigation Services]
      VerdictService[Verdict Service]
    end
    subgraph Domain["domain"]
      Users[Users and Memberships]
      Cases[Cases and Roles]
      Records[Investigation Records]
      Verdicts[Submissions and Confirmations]
    end
    subgraph Infrastructure["infrastructure"]
      Prisma[Prisma Repository Layer]
      Providers[External Provider Adapters]
      Database[(PostgreSQL)]
    end

    Pages --> Components
    Pages --> AuthService
    Pages --> TeamService
    Pages --> CaseService
    Pages --> InvestigationService
    Pages --> VerdictService
    AuthService --> Users
    TeamService --> Users
    CaseService --> Cases
    InvestigationService --> Records
    VerdictService --> Verdicts
    AuthService --> Providers
    AuthService --> Prisma
    TeamService --> Prisma
    CaseService --> Prisma
    InvestigationService --> Prisma
    VerdictService --> Prisma
    Prisma --> Database
```

---

## 9. Deployment Diagram

### 9.1 Version 1.0 deployment environment (DP-01)

The user accesses the application through a supported browser using HTTPS.
The Next.js application executes server-side logic and connects to
PostgreSQL through Prisma. External authentication and email services are
accessed from the server-side application.

```mermaid
flowchart TB
    subgraph Client["Client Device"]
      Browser[Supported Web Browser]
    end
    subgraph Hosting["Application Hosting Environment"]
      Runtime[Node.js Runtime]
      Next[Next.js Application]
      Auth[Auth.js]
      Prisma[Prisma ORM]
    end
    subgraph Data["Data Environment"]
      DB[(PostgreSQL Database)]
    end
    subgraph External["External Services"]
      Google[Google OAuth]
      Mail[Configured Email Provider]
    end

    Browser <-->|HTTPS| Next
    Next --> Runtime
    Next --> Auth
    Next --> Prisma
    Auth --> Prisma
    Prisma <-->|Database connection| DB
    Auth <-->|OAuth flow| Google
    Next -->|Email verification request| Mail
```

---

## 10. Requirements Traceability

The following mapping connects the diagrams to the principal SRS requirement
groups. It is intended as a navigation aid; detailed acceptance criteria
remain defined in SRS-TSS-1.0.

- **UC-01 — Main system use cases:** UR-1.x, UR-2.x, UR-3.x, UR-4.x and UR-9.x.
- **UC-02 — Investigation roles:** UR-5.x, UR-6.x, UR-7.x and UR-8.x.
- **UC-03 — Team management:** UR-3.x and UR-4.x; FR-4.1.x to FR-4.5.x.
- **CD-01 — Core domain model:** FR-2.x, FR-4.x and FR-5.x.
- **CD-02 — Investigation content:** FR-6.x, FR-7.x, FR-8.x and FR-9.1.x.
- **CD-03 — Collaboration and verdict:** FR-9.2.x, FR-10.x and FR-11.x.
- **CD-04 — Authentication model:** FR-2.1.x, FR-2.2.x and FR-2.3.x.
- **SD-01 and AD-01 — Email authentication:** FR-2.1.x, NFR-SEC4, NFR-E2 and NFR-E3.
- **SD-02 — Team joining:** FR-4.2.x and the team-capacity business rules.
- **SD-03 — Interrogation:** FR-6.2.x.
- **SD-04 — Deduction board:** FR-9.2.5 to FR-9.2.7 and NFR-SEC3.
- **SD-05 and AD-03 — Final verdict:** FR-11.1.x to FR-11.3.x and NFR-REL2.
- **AD-02 — Scene investigation:** FR-7.1.x and FR-7.2.x.
- **SM-01 — Verification-code lifecycle:** FR-2.1.x and NFR-SEC4.
- **SM-02 — Submission lifecycle:** FR-11.1.x to FR-11.3.x and BR-12 to BR-16.
- **CO-01, PK-01 and DP-01 — Architecture:** C-1 to C-12 and Section 6.4.

---

## 11. Conclusion

The diagrams describe the main structure and behavior of THE SECRET SOCIETY
Version 1.0. They cover user interaction, case-specific responsibilities,
persistent investigation records, team collaboration, authentication, and
the controlled final-verdict process. The design follows the boundaries and
constraints established in SRS-TSS-1.0 and leaves explicitly excluded
features outside the Version 1.0 model.
