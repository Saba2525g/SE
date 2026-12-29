# UML Guide for THE SECRET SOCIETY

**Document:** UML Design
**Reference:** SRS-TSS-1.0
**Version:** 1.0

---

## Table of Contents

- [Use Cases](#use-cases)
  - [Overview (UC-01)](#overview-uc-01)
  - [Guest (UC-02)](#guest-uc-02)
  - [Registered Member (UC-03)](#registered-member-uc-03)
  - [Team Leader (UC-04)](#team-leader-uc-04)
  - [Team Member (UC-05)](#team-member-uc-05)
  - [Investigation Roles (UC-06)](#investigation-roles-uc-06)
- [Classes](#classes)
  - [Domain Model (CD-01)](#domain-model-cd-01)
  - [Case Content (CD-02)](#case-content-cd-02)
  - [Investigation Records (CD-03)](#investigation-records-cd-03)
  - [Collaboration and Final Verdict (CD-04)](#collaboration-and-final-verdict-cd-04)
  - [Authentication (CD-05)](#authentication-cd-05)
  - [Storage (CD-06)](#storage-cd-06)
  - [API Data (CD-07)](#api-data-cd-07)
- [Message Sequences](#message-sequences)
  - [Sign-in with One-Time Code (SD-01)](#sign-in-with-one-time-code-sd-01)
  - [Sign-in with Google (SD-02)](#sign-in-with-google-sd-02)
  - [Team Creation and Invitation (SD-03)](#team-creation-and-invitation-sd-03)
  - [Joining a Team (SD-04)](#joining-a-team-sd-04)
  - [Role Selection (SD-05)](#role-selection-sd-05)
  - [Suspect Interrogation (SD-06)](#suspect-interrogation-sd-06)
  - [Scene Investigation (SD-07)](#scene-investigation-sd-07)
  - [Personal Journal Entry (SD-08)](#personal-journal-entry-sd-08)
  - [Deduction Board Snapshot (SD-09)](#deduction-board-snapshot-sd-09)
  - [Send Team Message (SD-10)](#send-team-message-sd-10)
  - [Submit Final Verdict (SD-11)](#submit-final-verdict-sd-11)
  - [Confirm Final Verdict (SD-12)](#confirm-final-verdict-sd-12)
  - [Evaluation and Result Display (SD-13)](#evaluation-and-result-display-sd-13)
- [Activities](#activities)
  - [Authentication (AD-01)](#authentication-ad-01)
  - [Team Lifecycle (AD-02)](#team-lifecycle-ad-02)
  - [Investigation Lifecycle (AD-03)](#investigation-lifecycle-ad-03)
  - [Final Verdict Lifecycle (AD-04)](#final-verdict-lifecycle-ad-04)
- [State Machines](#state-machines)
  - [Final Verdict Lifecycle (SM-01)](#final-verdict-lifecycle-sm-01)
  - [Invitation Lifecycle (SM-02)](#invitation-lifecycle-sm-02)
  - [Team Membership Lifecycle (SM-03)](#team-membership-lifecycle-sm-03)
- [Components](#components)
  - [System Components (CO-01)](#system-components-co-01)
- [Packages](#packages)
  - [Application Packages (PK-01)](#application-packages-pk-01)
- [Deployment](#deployment)
  - [Runtime Environment (DP-01)](#runtime-environment-dp-01)

---

## Use Cases

### Overview (UC-01)

Shows how the four roles — Guest, Member, Team Leader, and Team Member — connect to shared and role-specific features.
To compare access, follow each role's lines to its ovals. For example, both the Team Leader and the Team Member are registered members, so they share the common member capabilities.

```mermaid
flowchart LR
    Guest([Guest])
    Member([Registered Member])
    Leader([Team Leader])
    TeamMember([Team Member])

    subgraph TSS["THE SECRET SOCIETY"]
      PublicPage([View landing page<br/>and public cases])
      SignIn([Sign in])
      Profile([View and edit<br/>profile])
      Dashboard([View dashboard])
      Archive([Browse case archive])
      TeamCreate([Create private team])
      Invite([Generate invitation code])
      Join([Join team with<br/>invitation code])
      TeamProgress([View team<br/>investigation progress])
      Role([Select case<br/>investigation role])
      Tasks([View role field tasks])
      Investigate([Perform investigation tasks])
      Share([Share finding<br/>with team])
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
    Leader --> TeamProgress
    Leader --> Message
    TeamMember --> Role
    TeamMember --> Tasks
    TeamMember --> Investigate
    TeamMember --> Share
    TeamMember --> Message
    TeamMember --> Verdict
    TeamMember --> Result
    Leader -.->|is a registered member| Member
    TeamMember -.->|is a registered member| Member
```

### Guest (UC-02)

A guest can access the landing page, public introductions to released cases, and the sign-in/registration pages without signing in.
Only the title and introductory description of a case are shown to a guest; the canonical solution and role-restricted evidence are not displayed in this view.

```mermaid
flowchart TB
    Guest([Guest])

    subgraph Public["Public Access"]
      Landing([View landing page])
      Guidance([Read game guidance])
      Cases([View case list])
      AuthPages([Access sign-in<br/>and registration])
    end

    Guest --> Landing
    Guest --> Guidance
    Guest --> Cases
    Guest --> AuthPages
```

### Registered Member (UC-03)

After authenticating, a member has access to the personal dashboard, case archive, profile, and personal journal, and can participate in teams.
The dashboard shows only the teams and cases associated with the member's account. Personal journal entries are not automatically shared with the team.

```mermaid
flowchart TB
    Member([Registered Member])

    subgraph MemberArea["Member Area"]
      SignIn([Sign in with code<br/>or Google])
      SignOut([Sign out])
      ProfileView([View profile])
      ProfileEdit([Edit profile])
      Dashboard([Personal dashboard])
      Archive([Case archive])
      Chapters([Read case chapters])
      Journal([Personal journal])
      Results([View past<br/>case results])
      Join([Join a team])
    end

    Member --> SignIn
    Member --> SignOut
    Member --> ProfileView
    Member --> ProfileEdit
    Member --> Dashboard
    Member --> Archive
    Member --> Chapters
    Member --> Journal
    Member --> Results
    Member --> Join
```

### Team Leader (UC-04)

A team leader creates a private team, generates an invitation code, and selects the case that the team will investigate.
The invitation code is shown to the leader as plain text only once. The leader can view the current members of the team and the team's overall progress.

```mermaid
flowchart TB
    Leader([Team Leader])

    subgraph LeaderArea["Team Management"]
      Create([Create private team])
      Generate([Generate invitation code])
      Members([View team members])
      SelectCase([Select case for team])
      Progress([View team progress])
      SendMsg([Send team message])
    end

    Leader --> Create
    Leader --> Generate
    Leader --> Members
    Leader --> SelectCase
    Leader --> Progress
    Leader --> SendMsg
```

### Team Member (UC-05)

A team member joins the team using an invitation code, selects an investigation role for the case, and performs the role's field tasks.
Findings can be shared with other team members. The final verdict becomes final only after every current team member has confirmed it.

```mermaid
flowchart TB
    TeamMember([Team Member])

    subgraph Investigation["Team Investigation"]
      Join([Join with invitation code])
      SelectRole([Select case role])
      ViewTasks([View role field tasks])
      DoTask([Perform task])
      Share([Share finding])
      Message([Send team message])
      Verdict([Submit final verdict])
      Confirm([Confirm final verdict])
      Result([View result])
    end

    TeamMember --> Join
    TeamMember --> SelectRole
    TeamMember --> ViewTasks
    TeamMember --> DoTask
    TeamMember --> Share
    TeamMember --> Message
    TeamMember --> Verdict
    TeamMember --> Confirm
    TeamMember --> Result
```

### Investigation Roles (UC-06)

The four roles Investigator, Analyst, Archivist, and Strategist are selected separately for each case and carry distinct responsibilities.
A member's role is independent of their roles in other cases. For example, the same member can be Analyst on one case and Archivist on another.

```mermaid
flowchart TB
    Member([Team Member])

    subgraph Roles["Investigation Roles"]
      SelectRole([Select case role])
      Investigator([Interview suspects<br/>and examine motives])
      Analyst([Inspect crime scene<br/>and evidence archive])
      Archivist([Read documents<br/>and press records])
      Strategist([Review timeline<br/>and organize deductions])
      Board([Save personal<br/>deduction board])
      Tasks([View and complete<br/>role tasks])
    end

    Member --> SelectRole
    SelectRole --> Investigator
    SelectRole --> Analyst
    SelectRole --> Archivist
    SelectRole --> Strategist
    Investigator --> Tasks
    Analyst --> Tasks
    Archivist --> Tasks
    Strategist --> Tasks
    Strategist --> Board
```

---

## Classes

### Domain Model (CD-01)

Shows users, teams, cases, membership, and role assignments. Each team may participate in multiple cases, and each member has a separate role per case.
Role-specific tasks are defined in the FieldTask class, and each member's completion state for a task is stored in TaskProgress.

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

class FieldTask {
  +String id
  +String caseId
  +String role
  +String title
  +String description
}

class TaskProgress {
  +String id
  +String taskId
  +String userId
  +String caseId
  +Boolean completed
  +DateTime updatedAt
}

User "1" --> "0..*" TeamMembership : joins
Team "1" --> "1..*" TeamMembership : has members
Team "1" --> "0..*" TeamInvitation : issues
Team "1" --> "0..*" TeamCase : participates in
Case "1" --> "0..*" TeamCase : selected by
Case "1" --> "1..*" CaseChapter : contains
User "1" --> "0..*" CaseRoleAssignment : receives
Case "1" --> "0..*" CaseRoleAssignment : defines roles for
Case "1" --> "0..*" FieldTask : defines tasks
FieldTask "1" --> "0..*" TaskProgress : tracked by
User "1" --> "0..*" TaskProgress : completes
```

### Case Content (CD-02)

A case contains suspects, evidence, documents, interactive scene hotspots, and timeline events.
Each suspect has predefined questions, and each question maps to a fixed response and, when needed, a required supporting evidence. Responses are read from case content; no AI-driven generation is used.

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

class Evidence {
  +String id
  +String caseId
  +String title
  +String description
  +String tags
}

class CaseDocument {
  +String id
  +String caseId
  +String title
  +String documentType
  +String body
}

class SceneHotspot {
  +String id
  +String caseId
  +String observation
  +Float x
  +Float y
}

class TimelineEvent {
  +String id
  +String caseId
  +DateTime eventTime
  +String description
  +String category
}

Case "1" --> "0..*" Suspect : includes
Suspect "1" --> "0..*" InterviewQuestion : has
InterviewQuestion "1" --> "1" InterviewResponse : maps to
Case "1" --> "0..*" Evidence : contains
Case "1" --> "0..*" CaseDocument : contains
Case "1" --> "0..*" SceneHotspot : defines
Case "1" --> "0..*" TimelineEvent : contains
```

### Investigation Records (CD-03)

Records produced by members are stored in the context of a case. Interview records, hotspot discoveries, and personal journal entries each have a defined owner.
Personal journal entries are not automatically shared with the team. Interview records are associated with the case, the suspect, and the producing member.

```mermaid
classDiagram

class Case {
  +String id
}

class User {
  +String id
}

class InterviewRecord {
  +String id
  +String userId
  +String caseId
  +String suspectId
  +DateTime createdAt
}

class SceneDiscovery {
  +String id
  +String userId
  +String hotspotId
  +Boolean discovered
  +DateTime observedAt
}

class JournalEntry {
  +String id
  +String userId
  +String body
  +DateTime updatedAt
}

Case "1" --> "0..*" InterviewRecord : interview records
User "1" --> "0..*" InterviewRecord : produces
Case "1" --> "0..*" SceneDiscovery : scene discoveries
User "1" --> "0..*" SceneDiscovery : records
User "1" --> "0..*" JournalEntry : owns
```

### Collaboration and Final Verdict (CD-04)

Shows team messages, deduction boards, final verdicts, and their confirmations. Each deduction board belongs to one member and one case and contains cards and visual connections.
A final verdict becomes final only after every current team member has confirmed it. If the verdict is edited, previous confirmations are invalidated and the confirmation process is repeated.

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

class BoardSnapshot {
  +String id
  +String userId
  +String caseId
  +Json boardState
  +DateTime savedAt
}

class BoardCard {
  +String id
  +String snapshotId
  +String kind
  +String content
  +Float x
  +Float y
}

class BoardConnection {
  +String id
  +String snapshotId
  +String fromCardId
  +String toCardId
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

Team "1" --> "0..*" TeamMessage : stores messages
User "1" --> "0..*" TeamMessage : sender
User "1" --> "0..*" BoardSnapshot : owns
Case "1" --> "0..*" BoardSnapshot : case boards
BoardSnapshot "1" --> "0..*" BoardCard : contains cards
BoardSnapshot "1" --> "0..*" BoardConnection : contains connections
BoardCard "1" --> "0..*" BoardConnection : source
BoardCard "1" --> "0..*" BoardConnection : target
Team "1" --> "0..*" FinalSubmission : submits
Case "1" --> "0..*" FinalSubmission : evaluated in
FinalSubmission "1" --> "1..*" SubmissionEvidence : cites
FinalSubmission "1" --> "0..*" SubmissionConfirmation : requires
User "1" --> "0..*" SubmissionConfirmation : confirms
```

### Authentication (CD-05)

Email one-time-code sign-in and Google sign-in are supported. Each user account can be linked to one or more identity providers.
The one-time code is stored as a hash, has an expiry time and an attempt limit, and is invalidated after use.

```mermaid
classDiagram

class User {
  +String id
  +String email
  +String displayName
}

class Account {
  +String id
  +String userId
  +String provider
  +String providerAccountId
}

class Session {
  +String id
  +String userId
  +DateTime expiresAt
}

class Verification {
  +String id
  +String email
  +String codeHash
  +DateTime expiresAt
  +Int attempts
  +Boolean consumed
}

User "1" --> "0..*" Account : linked to
User "1" --> "0..*" Session : has sessions
User "1" --> "0..*" Verification : requests code
```

### Storage (CD-06)

The Repository interface defines read and write operations; the PrismaRepository implementation performs them through Prisma on PostgreSQL.
Database access is performed only through the Prisma layer, and UI components do not interact with the database directly.

```mermaid
classDiagram

class Repository {
  <<interface>>
  +findById(id)
  +save(entity)
  +delete(id)
}

class PrismaRepository {
  +prismaClient
  +findById(id)
  +save(entity)
  +delete(id)
}

class PrismaClient {
  +user
  +team
  +case
  +submission
}

Repository <|.. PrismaRepository : implements
PrismaRepository --> PrismaClient : uses
```

### API Data (CD-07)

Public responses return only non-sensitive data such as the case title and introductory description.
Private responses include more detail after a valid session and team membership check. The canonical case solution is never included in public responses or client-side bundles.

```mermaid
classDiagram

class PublicCaseView {
  +String id
  +String title
  +String description
  +String publicationStatus
}

class MemberCaseView {
  +String id
  +String title
  +String description
  +String publicationStatus
  +Chapter[] chapters
  +RoleAssignment role
}

class AuthError {
  +String code
  +String message
}

PublicCaseView <|-- MemberCaseView : extends
```

---

## Message Sequences

### Sign-in with One-Time Code (SD-01)

The user enters an email address; the system stores the one-time code and sends it through Resend.
If the code is valid, a session is created and the code is consumed. If the code is invalid or expired, the attempt counter is incremented and an error message is returned.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Web
    participant Mail as Resend
    participant DB

    User->>Browser: Enter email
    Browser->>Web: POST /api/email/request-code
    Web->>DB: Insert Verification<br/>codeHash, expiresAt, attempts=0
    Web->>Mail: Send code by email
    Mail-->>User: Email with code
    User->>Browser: Enter code
    Browser->>Web: POST /api/email/verify-code
    Web->>DB: Lookup Verification
    Web->>Web: Check code, expiry, attempts
    alt code valid
        Web->>DB: Set consumed=true
        Web->>DB: Insert Session
        Web-->>Browser: Redirect to dashboard
    else code invalid or expired
        Web->>DB: Increment attempts
        Web-->>Browser: Show error message
    end
```

### Sign-in with Google (SD-02)

The user signs in with Google, and the system accepts only an identity whose email has been verified by the provider.
On success, an account linked to the Google provider is created or found and a session is created. If the identity is invalid or the email is unverified, the sign-in is rejected.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Web
    participant Google as Google OAuth
    participant DB

    User->>Browser: Click sign in with Google
    Browser->>Web: GET /api/auth/signin/google
    Web-->>Browser: Redirect to Google
    Browser->>Google: Request authorization
    Google-->>Browser: Return with code
    Browser->>Web: GET /api/auth/callback/google
    Web->>Google: Exchange code for token
    Google-->>Web: User profile
    Web->>Web: Check email_verified
    alt email verified
        Web->>DB: Insert or find Account
        Web->>DB: Insert Session
        Web-->>Browser: Session and redirect
    else email not verified
        Web-->>Browser: Reject sign-in
    end
```

### Team Creation and Invitation (SD-03)

A member creates a private team, and the system records the creator as the team leader. An invitation code is then generated and its hash is stored in the database.
The raw code is shown to the leader only once. The leader shares it with prospective members.

```mermaid
sequenceDiagram
    actor Leader
    participant Browser
    participant Web
    participant DB

    Leader->>Browser: Create team
    Browser->>Web: POST /api/teams
    Web->>DB: Insert Team
    Web->>DB: Insert TeamMembership (leader)
    Web-->>Browser: Team created

    Leader->>Browser: Generate invitation code
    Browser->>Web: POST /api/teams/{id}/invitations
    Web->>Web: Generate code and hash
    Web->>DB: Insert TeamInvitation
    DB-->>Web: Code stored
    Web-->>Browser: Show raw code to leader
    Leader-->>Leader: Share code with members
```

### Joining a Team (SD-04)

A member enters an invitation code, and the system validates the code, expiry, and team capacity.
If all conditions hold, a membership is created and the code is marked as used. Otherwise, the request is rejected.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: Enter invitation code
    Browser->>Web: POST /api/teams/join
    Web->>DB: Lookup TeamInvitation by codeHash
    DB-->>Web: Invitation record
    alt code valid and capacity available
        Web->>DB: Insert TeamMembership
        Web->>DB: Mark invitation used
        Web-->>Browser: Join succeeded
    else invalid, expired, or full
        Web-->>Browser: Rejection message
    end
```

### Role Selection (SD-05)

A member selects their investigation role for the case, and the system stores the role assignment.
The allowed roles are Investigator, Analyst, Archivist, and Strategist. Field tasks for the role are shown after selection.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: Open case page
    Browser->>Web: GET /api/teams/{teamId}/cases/{caseId}
    Web->>DB: Read case, chapters, role assignment
    DB-->>Web: Data
    Web-->>Browser: Render case page

    Member->>Browser: Choose role
    Browser->>Web: POST /api/teams/{teamId}/role
    Web->>DB: Insert or update CaseRoleAssignment
    DB-->>Web: Assignment stored
    Web-->>Browser: Show role tasks
```

### Suspect Interrogation (SD-06)

An Investigator selects a question from the suspect's question list, and the system returns the case's fixed response.
An interview record is saved for the member and case. Gated questions are enabled only when the required evidence is available.

```mermaid
sequenceDiagram
    actor Investigator
    participant Browser
    participant Web
    participant DB

    Investigator->>Browser: Open interrogation room
    Browser->>Web: GET /api/interrogation/{caseId}
    Web->>DB: Read suspects and questions
    DB-->>Web: Data
    Web-->>Browser: Show question list

    Investigator->>Browser: Select question
    Browser->>Web: POST /api/interrogation/{caseId}/ask
    Web->>DB: Read InterviewResponse
    Web->>DB: Insert InterviewRecord
    DB-->>Web: Stored
    Web-->>Browser: Show fixed response
```

### Scene Investigation (SD-07)

An Analyst clicks on an interactive hotspot in the scene, and the corresponding observation is displayed.
The discovery state of the hotspot is saved for the member and case. On a later visit, discovered hotspots can be recognized.

```mermaid
sequenceDiagram
    actor Analyst
    participant Browser
    participant Web
    participant DB

    Analyst->>Browser: Open crime scene
    Browser->>Web: GET /api/scene/{caseId}
    Web->>DB: Read SceneHotspot and discoveries
    DB-->>Web: Data
    Web-->>Browser: Render scene image

    Analyst->>Browser: Select hotspot
    Browser->>Web: POST /api/scene/{caseId}/discover
    Web->>DB: Insert or update SceneDiscovery
    DB-->>Web: Stored
    Web-->>Browser: Show observation
```

### Personal Journal Entry (SD-08)

A member creates, edits, or deletes their own journal entries. The entry belongs only to that member's account.
Personal journal entries are not automatically shared with the team. Sharing findings with the team is done through team messages.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: Create entry
    Browser->>Web: POST /api/journal
    Web->>DB: Insert JournalEntry
    DB-->>Web: Stored
    Web-->>Browser: Show entry

    Member->>Browser: Edit entry
    Browser->>Web: PATCH /api/journal/{id}
    Web->>DB: Update JournalEntry
    DB-->>Web: Stored
    Web-->>Browser: Show updated entry

    Member->>Browser: Delete entry
    Browser->>Web: DELETE /api/journal/{id}
    Web->>DB: Delete JournalEntry
    DB-->>Web: Deleted
    Web-->>Browser: Confirm deletion
```

### Deduction Board Snapshot (SD-09)

A Strategist saves the board's cards and connections. The system updates only the same member's board for the same case.
Each member's board is independent, and live synchronization between members is not provided in Version 1.0.

```mermaid
sequenceDiagram
    actor Strategist
    participant Browser
    participant Web
    participant DB

    Strategist->>Browser: Open deduction board
    Browser->>Web: GET /api/board/{caseId}
    Web->>DB: Read member's BoardSnapshot
    DB-->>Web: Data
    Web-->>Browser: Render board

    Strategist->>Browser: Move card or create connection
    Browser->>Web: POST /api/board/{caseId}
    Web->>DB: Insert or update BoardSnapshot, BoardCard, BoardConnection
    DB-->>Web: Stored
    Web-->>Browser: Save confirmed
```

### Send Team Message (SD-10)

A member sends a text message, and the system stores the message with the team ID and sender.
Messages are retrievable by all authorized team members. Live delivery and instant notifications are not guaranteed in Version 1.0.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: Compose message
    Browser->>Web: POST /api/teams/{teamId}/messages
    Web->>DB: Insert TeamMessage
    DB-->>Web: Stored
    Web-->>Browser: Show message in list

    Member->>Browser: Reload messages
    Browser->>Web: GET /api/teams/{teamId}/messages
    Web->>DB: Read team messages
    DB-->>Web: Message list
    Web-->>Browser: Show new messages
```

### Submit Final Verdict (SD-11)

The team submits a final verdict that includes the selected suspect, written reasoning, and supporting evidence.
On submission, a pending confirmation record is created for each current team member.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: Complete verdict form
    Browser->>Web: POST /api/teams/{teamId}/submission
    Web->>Web: Validate required fields
    Web->>DB: Insert FinalSubmission (status=submitted)
    Web->>DB: Insert SubmissionEvidence
    Web->>DB: Insert SubmissionConfirmation for each current member
    DB-->>Web: Verdict stored
    Web-->>Browser: Show verdict awaiting confirmation
```

### Confirm Final Verdict (SD-12)

Each current team member confirms or rejects the verdict. The system stores the confirmation state for each member.
The result is not shown to the team while any confirmation is outstanding. If the verdict is edited, previous confirmations are invalidated.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant DB

    Member->>Browser: View final verdict
    Browser->>Web: GET /api/teams/{teamId}/submission
    Web->>DB: Read verdict and confirmations
    DB-->>Web: Data
    Web-->>Browser: Show verdict

    Member->>Browser: Confirm or reject
    Browser->>Web: POST /api/teams/{teamId}/submission/confirm
    Web->>DB: Update SubmissionConfirmation
    DB-->>Web: Stored
    Web->>DB: Check all confirmations
    DB-->>Web: Final state
    Web-->>Browser: Show confirmation state

    Member->>Browser: Edit verdict
    Browser->>Web: PATCH /api/teams/{teamId}/submission
    Web->>DB: Invalidate previous confirmations
    Web->>DB: Insert new pending confirmations
    DB-->>Web: Confirmations reset
    Web-->>Browser: Re-confirmation required
```

### Evaluation and Result Display (SD-13)

After all confirmations complete, the system compares the verdict against the case's canonical solution on the server.
The result and the Inspector's letter are shown only after finalization. The canonical solution is never exposed through public responses or the client bundle.

```mermaid
sequenceDiagram
    actor Member
    participant Browser
    participant Web
    participant Server
    participant DB

    Member->>Browser: Request to view result
    Browser->>Web: GET /api/teams/{teamId}/submission/result
    Web->>DB: Check all confirmations
    DB-->>Web: All confirmed
    Web->>Server: Evaluate verdict against canonical solution
    Server-->>Web: Evaluation result
    Web->>DB: Update FinalSubmission status=finalized
    Web-->>Browser: Show result and Inspector letter
```

---

## Activities

### Authentication (AD-01)

The user enters an email address and the system sends a one-time code. The code must be valid, unexpired, and unconsumed.
If the code is valid, a session is created. Otherwise, the user can request a new code.

```mermaid
flowchart TD
    Start([Start]) --> Email[Enter email]
    Email --> Send[Send one-time code]
    Send --> Enter[Enter code]
    Enter --> Validate{Code valid?}
    Validate -- No --> Error[Show error]
    Error --> Retry{Retry?}
    Retry -- Yes --> Enter
    Retry -- No --> End([End])
    Validate -- Yes --> Session[Create session]
    Session --> End
```

### Team Lifecycle (AD-02)

A leader creates the team and generates an invitation code. A new member joins the team using the code, when capacity is available.
If the code is invalid or the team is full, the join request is rejected. The leader selects the case that the team will investigate.

```mermaid
flowchart TD
    Start([Start]) --> Create[Create private team]
    Create --> SetLeader[Record leader]
    SetLeader --> Generate[Generate invitation code]
    Generate --> Share[Share code with members]
    Share --> Join[Request to join]
    Join --> Check{Code valid and<br/>capacity available?}
    Check -- No --> Reject[Reject request]
    Reject --> End([End])
    Check -- Yes --> Add[Add member]
    Add --> SelectCase[Leader selects case]
    SelectCase --> End
```

### Investigation Lifecycle (AD-03)

After selecting a role, a team member performs the role's field tasks and records findings.
Findings can be shared with the team. After enough findings are collected, the team is ready to submit the final verdict.

```mermaid
flowchart TD
    Start([Start]) --> SelectRole[Select case role]
    SelectRole --> ViewTasks[View role tasks]
    ViewTasks --> DoTask[Perform task]
    DoTask --> Record[Record finding]
    Record --> Share{Share with team?}
    Share -- Yes --> Send[Send to team]
    Share -- No --> More{More work?}
    Send --> More
    More -- Yes --> DoTask
    More -- No --> Ready{Ready for<br/>final verdict?}
    Ready -- No --> DoTask
    Ready -- Yes --> Submit[Submit final verdict]
    Submit --> End([End])
```

### Final Verdict Lifecycle (AD-04)

The team submits a verdict, and every current member must confirm it.
If the verdict is rejected or edited, the confirmation process is repeated. After all confirmations complete, the server evaluates the verdict and shows the result.

```mermaid
flowchart TD
    Start([Start]) --> Draft[Complete verdict form]
    Draft --> Submit[Submit verdict]
    Submit --> CreateConf[Create pending confirmations]
    CreateConf --> Wait[Wait for confirmations]
    Wait --> Check{All confirmed?}
    Check -- No --> Decision{Reject or edit?}
    Decision -- Reject --> Draft
    Decision -- Edit --> Invalidate[Invalidate confirmations]
    Invalidate --> CreateConf
    Decision -- Pending --> Wait
    Check -- Yes --> Evaluate[Server-side evaluation]
    Evaluate --> Finalize[Finalize verdict]
    Finalize --> Show[Show result and Inspector letter]
    Show --> End([End])
```

---

## State Machines

### Final Verdict Lifecycle (SM-01)

The verdict starts as a draft and moves to awaiting confirmations after submission.
If all members confirm, the verdict becomes final. If it is rejected or edited, it returns to draft.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted : submit verdict
    Submitted --> AwaitingConfirmations : create confirmations
    AwaitingConfirmations --> AwaitingConfirmations : partial confirmations
    AwaitingConfirmations --> Confirmed : all confirmed
    AwaitingConfirmations --> Draft : rejected or edited
    Confirmed --> Finalized : server evaluation
    Finalized --> [*]
    Draft --> [*] : abandoned
```

### Invitation Lifecycle (SM-02)

An invitation is active after generation. It becomes used when a member joins.
If it reaches expiry or the leader revokes it, it becomes expired or revoked.

```mermaid
stateDiagram-v2
    [*] --> Active : generate code
    Active --> Used : member joins
    Active --> Expired : expiresAt reached
    Active --> Revoked : revoked by leader
    Used --> [*]
    Expired --> [*]
    Revoked --> [*]
```

### Team Membership Lifecycle (SM-03)

Membership becomes active on join or team creation.
If a leader removes the member, the membership becomes inactive. A role change keeps membership active.

```mermaid
stateDiagram-v2
    [*] --> Active : join or create team
    Active --> Active : role change
    Active --> Inactive : removed from team
    Inactive --> [*]
```

---

## Components

### System Components (CO-01)

Shows the request path from the browser down to the server layers and the database.
The UI interacts with API routes and server actions. The domain layer enforces business rules, and Prisma manages access to PostgreSQL. External Google and Resend services are used for authentication and email delivery.

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI[React UI]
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
        Google[Google OAuth]
        Resend[Resend Email]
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
    Auth --> Resend
    ORM --> DB
```

---

## Packages

### Application Packages (PK-01)

The arrows indicate the direction of package dependencies. For example, the `components` package depends on `lib`.
To find where a business rule is defined, start with the `lib/domain` package. Database access lives in the `lib/db` package.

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

## Deployment

### Runtime Environment (DP-01)

The browser communicates with the Next.js application over HTTPS. The application runs on a cloud hosting platform, and data is stored in managed PostgreSQL.
The application connects to Google for authentication and to Resend for email delivery. The canonical case solution stays on the server only.

```mermaid
flowchart TB
    subgraph UserDevice["User Device"]
        Browser[Web Browser]
    end

    subgraph Hosting["Cloud Hosting (Next.js)"]
        NextJS[Next.js Application]
    end

    subgraph Data["Data Service"]
        PG[(PostgreSQL)]
    end

    subgraph External["External Services"]
        Google[Google OAuth]
        Resend[Resend Email]
    end

    Browser -->|HTTPS| NextJS
    NextJS -->|TLS / Prisma| PG
    NextJS -->|OAuth 2.0| Google
    NextJS -->|API| Resend
```
