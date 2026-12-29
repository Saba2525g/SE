# UML Diagrams — THE SECRET SOCIETY

**Document:** UML Design\
**Project:** THE SECRET SOCIETY\
**SRS Reference:** SRS-TSS-1.0\
**Version:** 1.0

---

## 1. Introduction

This document presents the UML design of **THE SECRET SOCIETY**, a web-based collaborative detective-investigation system. The diagrams are derived from the user requirements, functional requirements, business rules, and technical constraints defined in SRS-TSS-1.0.

The design covers the main actors and use cases, domain classes, important interaction sequences, activity flows, state transitions, software components, package organization, and deployment environment.

### 1.1 System scope

Version 1.0 supports public case information, email one-time-code and Google authentication, member profiles, private teams, invitation codes, case-specific investigation roles, investigation tools, persistent notes and messages, and a collective final-verdict process.

The system is a responsive web application based on Next.js, React, and TypeScript. PostgreSQL is used for persistent data and Prisma ORM provides the data-access layer. Auth.js manages authentication and sessions.

### 1.2 Design decisions

- Investigation roles (Investigator, Analyst, Archivist, and Strategist) are assigned to a member for a particular case; they are not permanent user subtypes.
- Suspect interviews use predefined questions and case-authored responses. Free-form AI-generated dialogue is outside Version 1.0.
- Crime scenes are two-dimensional images with selectable hotspots.
- Each deduction-board snapshot belongs to one member and one case. Live shared-board synchronization is outside Version 1.0.
- Team messages are stored and retrieved from the database; real-time delivery is not guaranteed.
- The canonical case solution remains on the server and is evaluated only after all current team members confirm the submitted verdict.

---

## 2. Use Case Diagrams

### 2.1 Main system use cases (UC-01)

This diagram identifies the external actors and the principal services provided by the system. Guests can access public information and authentication pages. Private investigation features require an authenticated member.


```mermaid
flowchart LR
    Guest([Guest])
    Member([Registered Member])
    Leader([Team Leader])
    TeamMember([Team Member])

    subgraph TSS["THE SECRET SOCIETY"]
      PublicPage([View landing page<br/>and public cases])
      SignIn([Sign in])
      Profile([View profile])
      Dashboard([View dashboard])
      Archive([Browse case archive])
      TeamCreate([Create private team])
      Invite([Generate invitation code])
      Join([Join team with<br/>invitation code])
      Role([Select case<br/>investigation role])
      Investigate([Perform investigation tasks])
      Journal([Manage personal journal])
      Message([Send and view<br/>team messages])
      Verdict([Submit and confirm<br/>final verdict])
      Result([View case result<br/>and Inspector letter])
    end

    Guest --> PublicPage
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
    Leader -.->|is a registered member| Member
    TeamMember -.->|is a registered member| Member

```

### 2.2 Role-specific investigation use cases (UC-02)

The four investigation roles represent responsibilities selected separately for each case. The role assignment determines the member's principal investigation tasks.


```mermaid
flowchart TB
    Member([Team Member])

    subgraph Investigation["Case Investigation"]
      SelectRole([Select investigation role])
      Investigator([Examine persons of interest<br/>and interview suspects])
      Analyst([Inspect crime scene<br/>and evidence archive])
      Archivist([Read historical documents<br/>and press records])
      Strategist([Review timeline<br/>and organize deductions])
      Board([Save personal<br/>deduction-board snapshot])
    end

    Member --> SelectRole
    SelectRole --> Investigator
    SelectRole --> Analyst
    SelectRole --> Archivist
    SelectRole --> Strategist
    Strategist --> Board

```

### 2.3 Team management use cases (UC-03)

A team leader creates a private team and shares an invitation code. A member can join only when the invitation is valid and the team has available capacity.


```mermaid
flowchart TD
    Leader([Team Leader])
    Member([Registered Member])
    Create([Create private team])
    Code([Generate invitation code])
    Join([Submit invitation code])
    Validate{Code valid and<br/>team has capacity?}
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

The core domain model describes users, teams, cases, memberships, and case-specific role assignments. A user may belong to multiple teams, and a team may participate in multiple cases. A role assignment connects a member to a particular case.


```mermaid
classDiagram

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

A case contains suspects, evidence, documents, scene hotspots, and timeline events. Members create investigation records within the context of a case. Personal records remain associated with their owner.


```mermaid
classDiagram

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
Case "1" --> "0..*" InterviewRecord : has records
Case "1" --> "0..*" Evidence : contains
Case "1" --> "0..*" CaseDocument : contains
Case "1" --> "0..*" SceneHotspot : defines
User "1" --> "0..*" SceneDiscovery : records
SceneHotspot "1" --> "0..*" SceneDiscovery : discovery state
Case "1" --> "0..*" TimelineEvent : contains

```

### 3.3 Collaboration and final verdict (CD-03)

The team submits a verdict containing a conclusion, written reasoning, and supporting evidence. Each current team member records a confirmation. The result is finalized only after all required confirmations are complete.


```mermaid
classDiagram

class Team {
  +String id
}

class User {
  +String id
}

class Case {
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
Case "1" --> "0..*" BoardSnapshot : has
Team "1" --> "0..*" FinalSubmission : submits
Case "1" --> "0..*" FinalSubmission : evaluated in
FinalSubmission "1" --> "1..*" SubmissionEvidence : cites
FinalSubmission "1" --> "0..*" SubmissionConfirmation : requires
User "1" --> "0..*" SubmissionConfirmation : records

```

### 3.4 Authentication model (CD-04)

Authentication supports email one-time-code verification and an optional Google OAuth provider. A session is created only after successful authentication.


```mermaid
classDiagram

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

User "1" --> "0..*" Session : has

```

---

## 4. Sequence Diagrams

### 4.1 Email one-time-code authentication (SD-01)

This sequence shows how a guest authenticates by requesting a one-time code, receiving it by email, and exchanging it for a session.


```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Web
    participant Auth
    participant Mail
    participant DB

    User->>Browser: Enter email address
    Browser->>Web: POST /auth/otp
    Web->>Auth: requestOtp(email)
    Auth->>DB: lookup user by email
    DB-->>Auth: user record or null
    Auth->>Auth: generate one-time code
    Auth->>Mail: sendCode(email, code)
    Mail-->>User: Email containing code
    User->>Browser: Enter received code
    Browser->>Web: POST /auth/verify
    Web->>Auth: verifyOtp(email, code)
    Auth->>Auth: validate code and expiry
    alt code valid
        Auth->>DB: create session record
        DB-->>Auth: session
        Auth-->>Web: session cookie
        Web-->>Browser: redirect to /dashboard
    else code invalid or expired
        Auth-->>Web: error response
        Web-->>Browser: show error message
    end

```

### 4.2 Team creation and invitation (SD-02)

A team leader creates a private team and generates an invitation code. Another member redeems the code to join.


```mermaid
sequenceDiagram
    actor Leader
    actor Member
    participant Browser
    participant Web
    participant DB

    Leader->>Browser: Create team (name)
    Browser->>Web: POST /teams
    Web->>DB: insert Team
    DB-->>Web: team id
    Web->>DB: insert TeamMembership (leader)
    DB-->>Web: membership
    Web-->>Browser: team created

    Leader->>Browser: Generate invitation code
    Browser->>Web: POST /teams/invitations
    Web->>Web: generate code and hash
    Web->>DB: insert TeamInvitation
    DB-->>Web: invitation
    Web-->>Browser: return plain code to leader
    Leader-->>Member: share code

    Member->>Browser: Enter invitation code
    Browser->>Web: POST /teams/join
    Web->>DB: lookup invitation by code hash
    DB-->>Web: invitation record
    alt invitation valid and team has capacity
        Web->>DB: insert TeamMembership (member)
        DB-->>Web: membership
        Web->>DB: mark invitation used
        Web-->>Browser: join success
    else invalid, expired, or full
        Web-->>Browser: rejection message
    end

```

### 4.3 Role selection and investigation (SD-03)

A team member selects a case-specific investigation role, then performs role-appropriate investigation actions.


```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: Open case page
    Browser->>Web: GET /cases/{id}
    Web->>DB: fetch case, chapters, roles
    DB-->>Web: case data
    Web-->>Browser: render case view

    Member->>Browser: Choose role
    Browser->>Web: POST /cases/role
    Web->>DB: upsert CaseRoleAssignment
    DB-->>Web: assignment
    Web-->>Browser: confirm role

    Member->>Browser: Perform investigation action
    Browser->>Web: POST /cases/action
    Web->>DB: persist record
    DB-->>Web: saved
    Web-->>Browser: render updated view

```

### 4.4 Final verdict submission and confirmation (SD-04)

The team submits a collective verdict. Each current team member must confirm before the server evaluates the canonical solution.


```mermaid
sequenceDiagram
    actor Member
    participant Server
    participant Web
    participant DB

    Member->>Web: Submit verdict
    Web->>DB: insert FinalSubmission
    Web->>DB: insert SubmissionEvidence rows
    DB-->>Web: submission id
    Web->>DB: create pending confirmations
    Web-->>Member: verdict pending confirmation

    loop each team member
        Member->>Web: Confirm or reject verdict
        Web->>DB: update confirmation decision
        DB-->>Web: updated confirmation
    end

    Web->>DB: check all confirmations
    DB-->>Web: all confirmed?
    alt all confirmed
        Web->>Server: evaluate canonical solution
        Server-->>Web: result
        Web->>DB: mark submission finalized
        Web-->>Member: show result and letter
    else any rejection or pending
        Web->>DB: mark submission draft
        Web-->>Member: return to editing
    end

```

---

## 5. Activity Diagrams

### 5.1 Member investigation workflow (AD-01)

The overall workflow a member follows when investigating a case with a team.


```mermaid
flowchart TD
    Start([Start]) --> Auth{Authenticated?}
    Auth -- No --> SignIn[Sign in with<br/>email OTP or Google]
    SignIn --> Auth
    Auth -- Yes --> Archive[Browse case archive]
    Archive --> ChooseCase[Select a case]
    ChooseCase --> JoinTeam{Already in a team<br/>for this case?}
    JoinTeam -- No --> JoinOrCreate[Join team via code<br/>or create team]
    JoinOrCreate --> JoinTeam
    JoinTeam -- Yes --> SelectRole[Select<br/>investigation role]
    SelectRole --> Investigate[Perform<br/>investigation tasks]
    Investigate --> Record[Record findings:<br/>interviews, scenes,<br/>journal, board]
    Record --> More{More<br/>investigation?}
    More -- Yes --> Investigate
    More -- No --> Ready{Team ready to<br/>submit verdict?}
    Ready -- No --> Investigate
    Ready -- Yes --> Submit[Submit final verdict]
    Submit --> Confirm[All members confirm]
    Confirm --> Evaluate[Server evaluates<br/>solution]
    Evaluate --> Result[View result and<br/>Inspector letter]
    Result --> End([End])

```

### 5.2 Final verdict process (AD-02)

The detailed flow of reaching a collective verdict.


```mermaid
flowchart TD
    Start([Start]) --> Draft[Draft verdict:<br/>conclusion, reasoning,<br/>evidence]
    Draft --> Submit[Submit verdict]
    Submit --> Notify[Notify all current<br/>team members]
    Notify --> Confirm{Each member<br/>confirms?}
    Confirm -- Reject --> Draft
    Confirm -- Pending --> Wait[Wait for remaining<br/>confirmations]
    Wait --> Confirm
    Confirm -- All confirmed --> Evaluate[Evaluate against<br/>canonical solution]
    Evaluate --> Finalize[Finalize submission]
    Finalize --> ShowResult[Show result and<br/>Inspector letter]
    ShowResult --> End([End])

```

---

## 6. State Diagrams

### 6.1 FinalSubmission lifecycle (SM-01)

The state machine of a final verdict submission.


```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted : submit verdict
    Submitted --> AwaitingConfirmations : create pending confirmations
    AwaitingConfirmations --> AwaitingConfirmations : partial confirmations
    AwaitingConfirmations --> Confirmed : all members confirm
    AwaitingConfirmations --> Draft : any member rejects
    Confirmed --> Finalized : evaluate canonical solution
    Finalized --> [*]
    Draft --> [*] : abandoned

```

### 6.2 TeamInvitation lifecycle (SM-02)

The state machine of an invitation code.


```mermaid
stateDiagram-v2
    [*] --> Active : generate code
    Active --> Used : member joins with code
    Active --> Expired : expiresAt reached
    Active --> Revoked : leader revokes
    Used --> [*]
    Expired --> [*]
    Revoked --> [*]

```

### 6.3 TeamMembership lifecycle (SM-03)

The state machine of a team membership record.


```mermaid
stateDiagram-v2
    [*] --> Active : join team or create team
    Active --> Inactive : removed from team
    Active --> Active : role change
    Inactive --> [*]

```

---

## 7. Component Diagram

### 7.1 System components (COMP-01)

The main software components and their dependencies.


```mermaid
flowchart TB
    subgraph Client["Client (Browser)"]
        UI[React UI Components]
        ClientAuth[Auth.js Client]
    end

    subgraph Server["Next.js Server"]
        Routes[App Router /<br/>API Routes]
        Actions[Server Actions]
        Domain[Domain Services]
        Auth[Auth.js Server]
        ORM[Prisma ORM]
    end

    subgraph External["External Services"]
        Google[Google OAuth<br/>Provider]
        Mail[Email Provider]
    end

    DB[(PostgreSQL)]

    UI --> Routes
    UI --> Actions
    UI --> ClientAuth
    Routes --> Domain
    Actions --> Domain
    Domain --> ORM
    Routes --> Auth
    Auth --> ORM
    Auth --> Google
    Auth --> Mail
    ORM --> DB

```

---

## 8. Package Diagram

### 8.1 Application package organization (PKG-01)

The package structure of the Next.js application.


```mermaid
flowchart TB
    subgraph app["app/"]
        AppRouter["app/(routes)/"]
        AppApi["app/api/"]
    end

    subgraph components["components/"]
        UIComp["ui/"]
        CaseComp["case/"]
        TeamComp["team/"]
        BoardComp["board/"]
    end

    subgraph lib["lib/"]
        AuthLib["auth/"]
        DomainLib["domain/"]
        DbLib["db/"]
        ValidationLib["validation/"]
    end

    subgraph prisma["prisma/"]
        Schema["schema.prisma"]
        Migrations["migrations/"]
    end

    AppRouter --> components
    AppApi --> lib
    components --> lib
    AuthLib --> DbLib
    DomainLib --> DbLib
    DbLib --> Schema

```

---

## 9. Deployment Diagram

### 9.1 Deployment environment (DEP-01)

The deployment topology of Version 1.0.


```mermaid
flowchart TB
    subgraph UserDevice["User Device"]
        Browser[Web Browser]
    end

    subgraph Hosting["Cloud Hosting (Next.js Runtime)"]
        NextJS[Next.js Application]
    end

    subgraph Data["Managed Data Services"]
        PG[(PostgreSQL Database)]
    end

    subgraph External["Third-Party Services"]
        Google[Google OAuth]
        Mail[Email Service]
    end

    Browser -->|HTTPS| NextJS
    NextJS -->|TLS / Prisma| PG
    NextJS -->|OAuth 2.0| Google
    NextJS -->|SMTP or API| Mail

```
