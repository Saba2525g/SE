# نمودارهای UML پروژه THE SECRET SOCIETY

این سند نمودارهای UML سامانه را بر اساس **SRS-TSS-1.0** تهیه می‌کند.
ساختار و شیوهٔ توضیح نمودارها از راهنمای UML پروژهٔ کتابخانهٔ دانشگاه
الگوبرداری شده است؛ اما تمام بازیگران، کلاس‌ها، روابط و فرایندها متعلق به
پروژهٔ THE SECRET SOCIETY هستند.

> **مبنای طراحی:** نسخهٔ 1.0 یک سامانهٔ وب برای تحقیقات کارآگاهی گروهی
> است؛ نه اپلیکیشن بومی موبایل. فناوری‌های تعیین‌شده در SRS شامل Next.js،
> React، TypeScript، Auth.js، PostgreSQL و Prisma ORM هستند. ورود ایمیلی
> با کد یک‌بارمصرف (OTP) انجام می‌شود و پاسخ مظنون‌ها از دیالوگ‌های از پیش
> تعریف‌شدهٔ هر پرونده به دست می‌آید.

## فهرست نمودارها

-   [موارد کاربرد](#موارد-کاربرد)
-   [نمودارهای کلاس](#نمودارهای-کلاس)
-   [نمودارهای توالی](#نمودارهای-توالی)
-   [نمودارهای فعالیت](#نمودارهای-فعالیت)
-   [ماشین حالت](#ماشین-حالت)
-   [مؤلفه‌ها](#مؤلفهها)
-   [بسته‌ها](#بستهها)
-   [استقرار](#استقرار)

------------------------------------------------------------------------

# موارد کاربرد

## نمای کلی سامانه (UC-01)

این نمودار مرز سامانه و تعامل بازیگران اصلی را نشان می‌دهد. مهمان فقط به
محتوای عمومی دسترسی دارد؛ امکانات خصوصی به عضو احراز هویت‌شده محدود است.
سرگروه نوعی عضو ثبت‌نام‌شده است و چهار نقش تحقیقاتی نیز نقش‌هایی هستند که
عضو برای یک پرونده انتخاب می‌کند، نه ویژگی دائمی حساب کاربری.

``` mermaid
flowchart LR
    Guest([مهمان])
    Member([عضو ثبت‌نام‌شده])
    Leader([سرگروه])
    TeamMember([عضو تیم])
    Investigator([بازپرس])
    Analyst([تحلیل‌گر])
    Archivist([بایگان])
    Strategist([طراح نظریه])

    subgraph System["THE SECRET SOCIETY"]
      PublicInfo([مشاهده صفحه عمومی و راهنما])
      PublicCases([مشاهده پرونده‌های منتشرشده])
      Auth([ورود با کد ایمیل یا Google])
      Logout([خروج از حساب])
      Profile([مشاهده و ویرایش پروفایل])
      Dashboard([مشاهده داشبورد])
      Archive([مشاهده آرشیو و فصل‌های پرونده])
      TeamCreate([ایجاد تیم خصوصی])
      Invite([ساخت و اشتراک کد دعوت])
      Join([پیوستن با کد دعوت])
      TeamManage([مشاهده اعضا و انتخاب پرونده])
      Role([انتخاب نقش و مشاهده وظایف])
      Investigate([انجام فعالیت‌های تحقیق])
      Message([ارسال و مشاهده پیام تیمی])
      Verdict([ثبت و بررسی رأی نهایی])
      Journal([مدیریت یادداشت شخصی])
    end

    Guest --> PublicInfo
    Guest --> PublicCases
    Guest --> Auth
    Member --> Auth
    Member --> Logout
    Member --> Profile
    Member --> Dashboard
    Member --> Archive
    Member --> Join
    Member --> Journal
    Leader --> TeamCreate
    Leader --> Invite
    Leader --> TeamManage
    TeamMember --> Role
    TeamMember --> Message
    TeamMember --> Verdict
    Investigator --> Investigate
    Analyst --> Investigate
    Archivist --> Investigate
    Strategist --> Investigate
    Leader -. "نوعی عضو" .-> Member
    TeamMember -. "نوعی عضو" .-> Member
    Investigator -. "نقش موردی" .-> TeamMember
    Analyst -. "نقش موردی" .-> TeamMember
    Archivist -. "نقش موردی" .-> TeamMember
    Strategist -. "نقش موردی" .-> TeamMember
```

## مهمان و عضو ثبت‌نام‌شده (UC-02)

مهمان بدون نشست معتبر می‌تواند صفحهٔ اصلی، راهنمای عمومی و معرفی پرونده‌های
منتشرشده را ببیند. عضو پس از احراز هویت به داشبورد، پروفایل، آرشیو
پرونده‌ها، فصل‌های مجاز و ژورنال شخصی دسترسی دارد. راهکار ورود اصلی ایمیل
و کد یک‌بارمصرف است؛ ورود Google در SRS با اولویت Important تعریف شده
است.

``` mermaid
flowchart TB
    Guest([مهمان])
    Member([عضو ثبت‌نام‌شده])
    subgraph System["دسترسی عمومی و حساب کاربری"]
      Landing([مشاهده صفحه اصلی])
      Guide([مشاهده راهنمای عمومی])
      PublicArchive([مشاهده معرفی عمومی پرونده‌ها])
      SignIn([درخواست کد ورود ایمیلی])
      Verify([تأیید کد یک‌بارمصرف])
      Google([ورود با Google])
      Session([ایجاد نشست معتبر])
      Dashboard([مشاهده داشبورد])
      Profile([مشاهده پروفایل])
      CaseArchive([مشاهده آرشیو پرونده‌های مجاز])
      Chapters([مطالعه فصل‌های پرونده])
      Journal([مدیریت ژورنال شخصی])
      SignOut([خروج و پایان نشست])
    end
    Guest --> Landing
    Guest --> Guide
    Guest --> PublicArchive
    Guest --> SignIn --> Verify --> Session
    Google --> Session
    Member --> Dashboard
    Member --> Profile
    Member --> CaseArchive
    Member --> Chapters
    Member --> Journal
    Member --> SignOut
```

## مدیریت تیم (UC-03)

سرگروه تیم خصوصی را ایجاد می‌کند، کد دعوت می‌گیرد و پرونده‌ای را برای تیم
انتخاب می‌کند. عضو دیگر با کد معتبر و در صورت وجود ظرفیت به تیم می‌پیوندد.
مشاهدهٔ محتوای خصوصی تیم به عضویت فعلی وابسته است.

``` mermaid
flowchart LR
    Leader([سرگروه])
    Member([عضو ثبت‌نام‌شده])
    subgraph TeamSystem["مدیریت تیم"]
      Create([ایجاد تیم خصوصی])
      Generate([تولید کد دعوت])
      Share([اشتراک کد دعوت])
      Join([درخواست پیوستن به تیم])
      Validate([اعتبارسنجی کد و ظرفیت])
      Membership([ثبت عضویت])
      Members([مشاهده فهرست اعضا])
      SelectCase([انتخاب پرونده برای تیم])
      Progress([مشاهده پیشرفت تیم])
    end
    Leader --> Create --> Generate --> Share
    Leader --> Members
    Leader --> SelectCase
    Leader --> Progress
    Member --> Join --> Validate --> Membership --> Members
```

## فعالیت‌های نقش‌های تحقیقاتی (UC-04)

نقش برای هر عضو و هر پرونده جداگانه انتخاب می‌شود. بازپرس با مظنون‌ها
مصاحبه می‌کند؛ تحلیل‌گر صحنه و شواهد را بررسی می‌کند؛ بایگان اسناد و
مطبوعات را می‌خواند؛ و طراح نظریه خط زمانی و تختهٔ استنتاج را سازمان‌دهی
می‌کند.

``` mermaid
flowchart TB
    TeamMember([عضو تیم])
    Investigator([بازپرس])
    Analyst([تحلیل‌گر])
    Archivist([بایگان])
    Strategist([طراح نظریه])
    subgraph Investigation["فضای تحقیق پرونده"]
      SelectRole([انتخاب نقش برای پرونده])
      Tasks([مشاهده وظایف نقش])
      Suspects([مشاهده مظنون‌ها و انگیزه‌ها])
      Questions([انتخاب پرسش از فهرست])
      Responses([دریافت پاسخ تعریف‌شده])
      Scene([مشاهده صحنه و نقاط تعاملی])
      Evidence([بررسی و ثبت شواهد])
      Documents([مطالعه نامه‌ها و روزنامه‌ها])
      Timeline([مشاهده خط زمانی])
      Board([افزودن کارت و اتصال سرنخ‌ها])
      Snapshot([ذخیره و بازیابی تخته])
      Messages([ارسال و بازیابی پیام تیمی])
      Verdict([ثبت رأی و تأیید آن])
    end
    TeamMember --> SelectRole --> Tasks
    Investigator --> Suspects --> Questions --> Responses
    Analyst --> Scene --> Evidence
    Archivist --> Documents
    Strategist --> Timeline
    Strategist --> Board --> Snapshot
    TeamMember --> Messages
    TeamMember --> Verdict
```

------------------------------------------------------------------------

# نمودارهای کلاس

## مدل دامنه (CD-01)

تیم‌ها از طریق عضویت به کاربران متصل می‌شوند و برای هر پرونده نقش
جداگانه‌ای به هر عضو اختصاص می‌یابد. هر تیم می‌تواند در چند پرونده مشارکت
کند و اطلاعات تحقیق به پرونده، عضو یا تیم مربوط متصل می‌شود.

``` mermaid
classDiagram
direction LR
class User {
  +String id
  +String email
  +String displayName
  +DateTime createdAt
}
class Account {
  +String id
  +String provider
  +String providerAccountId
}
class Session {
  +String id
  +DateTime expiresAt
}
class Team {
  +String id
  +String name
  +DateTime createdAt
}
class TeamMembership {
  +String id
  +String status
  +DateTime joinedAt
}
class TeamInvitation {
  +String id
  +String code
  +DateTime expiresAt
  +String status
}
class Case {
  +String id
  +String title
  +String description
  +String publicationStatus
}
class TeamCase {
  +String id
  +String status
}
class CaseRoleAssignment {
  +String id
  +String role
  +DateTime assignedAt
}
User "1" --> "0..*" Account : has
User "1" --> "0..*" Session : owns
User "1" --> "0..*" TeamMembership : joins
Team "1" --> "1..*" TeamMembership : contains
User "1" --> "0..*" Team : leads
Team "1" --> "0..*" TeamInvitation : issues
Team "1" --> "0..*" TeamCase : participates
Case "1" --> "0..*" TeamCase : selected for
User "1" --> "0..*" CaseRoleAssignment : selects
Case "1" --> "0..*" CaseRoleAssignment : defines role in
TeamCase "1" --> "0..*" CaseRoleAssignment : scopes
```

## محتوای پرونده و منابع تحقیق (CD-02)

پرونده شامل فصل‌ها، مظنون‌ها، شواهد، اسناد، نقاط قابل بررسی صحنه و
رویدادهای خط زمانی است. پرسش‌ها و پاسخ‌های مظنون از محتوای از پیش تعریف‌شدهٔ
همان پرونده دریافت می‌شوند؛ پاسخ آزاد مبتنی بر هوش مصنوعی در نسخهٔ 1.0
وجود ندارد.

``` mermaid
classDiagram
direction TB
class Case {
  +String id
  +String title
  +String publicationStatus
}
class CaseChapter {
  +String id
  +Int order
  +String title
  +Text content
}
class Suspect {
  +String id
  +String name
  +Text background
  +Text motive
}
class SuspectQuestion {
  +String id
  +String questionText
  +String prerequisite
}
class SuspectResponse {
  +String id
  +Text responseText
}
class Evidence {
  +String id
  +String title
  +Text description
  +String tags
}
class Document {
  +String id
  +String title
  +String documentType
  +Text content
}
class SceneHotspot {
  +String id
  +String label
  +String observation
}
class TimelineEvent {
  +String id
  +DateTime eventTime
  +String title
  +Text description
}
Case "1" *-- "1..*" CaseChapter : contains
Case "1" *-- "0..*" Suspect : defines
Suspect "1" *-- "0..*" SuspectQuestion : has
SuspectQuestion "1" *-- "1" SuspectResponse : maps to
Case "1" *-- "0..*" Evidence : contains
Case "1" *-- "0..*" Document : contains
Case "1" *-- "0..*" SceneHotspot : defines
Case "1" *-- "0..*" TimelineEvent : defines
Evidence "0..*" -- "0..*" Document : may reference
```

## فعالیت‌ها و سوابق تحقیق (CD-03)

مشاهدهٔ نقطهٔ صحنه، تبادل مصاحبه، یادداشت شخصی، پیام تیمی و snapshot تختهٔ
استنتاج در زمینهٔ عضو و پرونده ذخیره می‌شوند. ژورنال شخصی متعلق به نویسنده
است و به‌صورت خودکار با تیم به اشتراک گذاشته نمی‌شود.

``` mermaid
classDiagram
direction LR
class User { +String id }
class Team { +String id }
class Case { +String id }
class SceneObservation {
  +String id
  +String hotspotId
  +DateTime discoveredAt
  +Text observation
}
class InterviewRecord {
  +String id
  +String suspectId
  +String questionId
  +Text response
  +DateTime askedAt
}
class JournalEntry {
  +String id
  +String title
  +Text content
  +DateTime updatedAt
}
class TeamMessage {
  +String id
  +Text content
  +DateTime sentAt
}
class DeductionBoardSnapshot {
  +String id
  +Json boardState
  +DateTime savedAt
}
User "1" --> "0..*" SceneObservation : discovers
Case "1" --> "0..*" SceneObservation : context
User "1" --> "0..*" InterviewRecord : asks
Case "1" --> "0..*" InterviewRecord : context
User "1" --> "0..*" JournalEntry : owns
User "1" --> "0..*" TeamMessage : sends
Team "1" --> "0..*" TeamMessage : contains
User "1" --> "0..*" DeductionBoardSnapshot : owns
Case "1" --> "0..*" DeductionBoardSnapshot : context
```

## ساختار تختهٔ استنتاج (CD-04)

هر عضو برای هر پرونده snapshot مستقل خود را ذخیره می‌کند. کارت‌ها می‌توانند
به شواهد یا یادداشت‌های شخصی اشاره کنند و اتصال‌ها رابطهٔ ترسیم‌شده میان دو
کارت را نگه می‌دارند. طبق BR-10 و FR-9.2.7، همگام‌سازی زندهٔ یک تختهٔ مشترک
بین اعضا جزو نسخهٔ 1.0 نیست.

``` mermaid
classDiagram
direction TB
class DeductionBoardSnapshot {
  +String id
  +String userId
  +String caseId
  +DateTime savedAt
  +save()
  +restore()
}
class BoardCard {
  +String id
  +String cardType
  +String referenceId
  +String noteText
  +Float positionX
  +Float positionY
}
class BoardConnection {
  +String id
  +String sourceCardId
  +String targetCardId
  +String label
}
DeductionBoardSnapshot "1" *-- "0..*" BoardCard : contains
DeductionBoardSnapshot "1" *-- "0..*" BoardConnection : contains
BoardConnection "0..*" --> "1" BoardCard : source
BoardConnection "0..*" --> "1" BoardCard : target
```

## ثبت رأی نهایی و تأییدها (CD-05)

رأی نهایی به یک تیم و یک پرونده تعلق دارد و شامل نتیجهٔ انتخاب‌شده،
استدلال نوشتاری و شواهد پشتیبان است. برای هر عضو فعلی تیم، یک وضعیت
تأیید یا رد ثبت می‌شود. نتیجهٔ قطعی و نامهٔ بازرس فقط پس از تکمیل تأییدهای
لازم قابل نمایش است.

``` mermaid
classDiagram
direction TB
class Team { +String id }
class Case { +String id }
class User { +String id }
class CaseSubmission {
  +String id
  +String selectedConclusion
  +Text reasoning
  +String status
  +DateTime submittedAt
  +DateTime finalizedAt
}
class SubmissionEvidence { +String id }
class Evidence {
  +String id
  +String title
}
class SubmissionConfirmation {
  +String id
  +String decision
  +DateTime decidedAt
}
class CaseSolution {
  +String id
  +String canonicalConclusion
  +Json evaluationData
  +evaluate()
}
class InspectorLetter {
  +String id
  +Text content
}
Team "1" --> "0..*" CaseSubmission : submits
Case "1" --> "0..*" CaseSubmission : receives
CaseSubmission "1" *-- "0..*" SubmissionEvidence : cites
Evidence "1" --> "0..*" SubmissionEvidence : supports
CaseSubmission "1" *-- "1..*" SubmissionConfirmation : requires
User "1" --> "0..*" SubmissionConfirmation : records
Case "1" --> "1" CaseSolution : server-only solution
Case "1" --> "0..1" InspectorLetter : reveals after finalization
```

## سرویس‌ها و مسئولیت‌ها (CD-06)

سرویس‌های کاربردی قواعد کسب‌وکار را اجرا می‌کنند و از طریق لایهٔ دسترسی داده
با PostgreSQL کار می‌کنند. Auth.js مدیریت نشست را بر عهده دارد؛ سرویس
ایمیل کد تأیید را از طریق Resend ارسال می‌کند. راهکار canonical پرونده
فقط در سمت سرور ارزیابی می‌شود.

``` mermaid
classDiagram
direction LR
class AuthService {
  +requestEmailCode(email)
  +verifyEmailCode(email, code)
  +signInWithGoogle()
  +signOut()
}
class TeamService {
  +createTeam(userId)
  +createInvitation(teamId)
  +joinTeam(userId, code)
  +selectCase(teamId, caseId)
}
class InvestigationService {
  +getRoleTasks(userId, caseId)
  +recordSceneObservation()
  +getEvidence()
  +shareFinding()
}
class InterrogationService {
  +getQuestions(suspectId)
  +getPredefinedResponse(questionId)
  +saveInterviewRecord()
}
class BoardService {
  +getSnapshot(userId, caseId)
  +saveSnapshot(userId, caseId, state)
}
class VerdictService {
  +submitVerdict()
  +recordConfirmation()
  +finalizeWhenAllConfirmed()
  +evaluateCanonicalSolution()
}
class JournalService {
  +createEntry()
  +updateEntry()
  +deleteEntry()
}
class PrismaClient {
  +query()
  +transaction()
}
class AuthJs {
  +createSession()
  +validateSession()
  +destroySession()
}
AuthService ..> AuthJs : manages session
TeamService ..> PrismaClient : persists team data
InvestigationService ..> PrismaClient : persists findings
InterrogationService ..> PrismaClient : persists transcript
BoardService ..> PrismaClient : persists snapshot
VerdictService ..> PrismaClient : transaction and evaluation data
JournalService ..> PrismaClient : persists entries
```

## داده‌های احراز هویت و نشست (CD-07)

کد تأیید ایمیل یک دادهٔ موقت و محافظت‌شده است. کد باید منقضی شود، پس از
تأیید موفق مصرف شود و تعداد تلاش‌های ناموفق آن محدود باشد. نشست معتبر پس
از تأیید موفق از طریق Auth.js برقرار می‌شود.

``` mermaid
classDiagram
direction LR
class User {
  +String id
  +String email
  +String displayName
}
class VerificationCode {
  +String id
  +String email
  +String codeHash
  +DateTime expiresAt
  +DateTime consumedAt
  +Int attemptCount
  +String status
}
class Session {
  +String id
  +String userId
  +DateTime expiresAt
}
class OAuthAccount {
  +String id
  +String provider
  +String providerAccountId
}
User "1" --> "0..*" Session : has
User "1" --> "0..*" OAuthAccount : links
User "0..1" --> "0..*" VerificationCode : verifies email
```

------------------------------------------------------------------------

# نمودارهای توالی

## درخواست و تأیید کد ورود ایمیلی (SD-01)

عضو ایمیل خود را وارد می‌کند. سرویس کد موقت را ایجاد و به‌شکل محافظت‌شده
ذخیره می‌کند و Resend آن را ارسال می‌کند. پس از دریافت کد، سرور اعتبار،
انقضا، مصرف‌نشدن و محدودیت تلاش را بررسی می‌کند. فقط در مسیر موفق نشست
Auth.js ایجاد می‌شود.

``` mermaid
sequenceDiagram
actor Member as عضو
participant UI as رابط وب
participant API as Email API
participant VS as Verification Service
participant DB as PostgreSQL
participant Mail as Resend
participant Auth as Auth.js

Member->>UI: وارد کردن ایمیل
UI->>API: requestCode(email)
API->>VS: validateEmailAndGenerateCode()
VS->>DB: ذخیره hash کد و زمان انقضا
DB-->>VS: ذخیره موفق
VS->>Mail: ارسال کد به ایمیل
alt ارسال موفق
  Mail-->>VS: delivery accepted
  VS-->>API: درخواست ارسال موفق
  API-->>UI: پیام بررسی ایمیل
else خطای سرویس ایمیل
  Mail-->>VS: delivery failure
  VS-->>API: خطای ارسال
  API-->>UI: پیام خطای قابل فهم
end
Member->>UI: وارد کردن کد
UI->>API: verifyCode(email, code)
API->>VS: verify()
VS->>DB: خواندن کد و وضعیت تلاش‌ها
DB-->>VS: رکورد کد
alt کد معتبر و منقضی‌نشده
  VS->>DB: علامت‌گذاری کد به‌عنوان مصرف‌شده
  VS->>Auth: ایجاد نشست کاربر
  Auth-->>VS: نشست معتبر
  VS-->>API: verification success
  API-->>UI: ورود موفق
else کد نامعتبر، منقضی یا مصرف‌شده
  VS->>DB: افزایش تلاش ناموفق در صورت نیاز
  VS-->>API: verification error
  API-->>UI: خطا؛ بدون ایجاد نشست
end
```

## پیوستن عضو به تیم با کد دعوت (SD-02)

سرور کد دعوت و ظرفیت تیم را دوباره بررسی می‌کند. افزودن عضویت فقط در صورت
معتبر بودن کد و وجود ظرفیت انجام می‌شود. در صورت شکست بررسی یا ذخیره،
عضویت جدید ایجاد نمی‌شود.

``` mermaid
sequenceDiagram
actor Member as عضو
participant UI as رابط وب
participant API as Teams API
participant Auth as Session/Auth
participant Service as Team Service
participant DB as Prisma / PostgreSQL

Member->>UI: وارد کردن کد دعوت
UI->>API: POST joinTeam(code)
API->>Auth: validateSession()
Auth-->>API: userId
API->>Service: joinTeam(userId, code)
Service->>DB: جست‌وجوی دعوت و تیم
DB-->>Service: invitation, team, capacity
Service->>Service: بررسی اعتبار کد و ظرفیت
alt کد معتبر و ظرفیت موجود
  Service->>DB: ایجاد TeamMembership در transaction
  DB-->>Service: عضویت ثبت شد
  Service-->>API: join success
  API-->>UI: نمایش عضویت موفق
else کد نامعتبر یا ظرفیت تکمیل
  Service-->>API: validation error
  API-->>UI: خطا؛ بدون تغییر عضویت
end
```

## پرسش از مظنون و ذخیرهٔ رونوشت (SD-03)

بازپرس یکی از پرسش‌های تعریف‌شده برای مظنون را انتخاب می‌کند. سرور دسترسی
کاربر و شرایط بازشدن پرسش را بررسی می‌کند، پاسخ متناظر را از محتوای
پرونده می‌خواند و تبادل را در رونوشت مصاحبه ذخیره می‌کند. پاسخ آزاد هوش
مصنوعی تولید نمی‌شود.

``` mermaid
sequenceDiagram
actor Investigator as بازپرس
participant UI as اتاق بازجویی
participant API as Interrogation API
participant Auth as Authorization
participant Service as Interrogation Service
participant Content as Case Content
participant DB as PostgreSQL

Investigator->>UI: انتخاب مظنون و پرسش
UI->>API: askQuestion(caseId, suspectId, questionId)
API->>Auth: بررسی نشست، عضویت و نقش
Auth-->>API: مجوز یا رد دسترسی
alt دسترسی مجاز
  API->>Service: processQuestion()
  Service->>Content: بررسی پرسش و پیش‌نیازها
  Content-->>Service: پاسخ تعریف‌شده
  Service->>DB: ذخیره InterviewRecord
  DB-->>Service: ذخیره موفق
  Service-->>API: response + transcript
  API-->>UI: نمایش پاسخ مظنون
else دسترسی غیرمجاز یا پرسش قفل
  API-->>UI: خطای مجوز یا پیش‌نیاز
end
```

## ذخیره و بازیابی تختهٔ استنتاج (SD-04)

هر snapshot با شناسهٔ عضو و پرونده ذخیره می‌شود. هنگام بازیابی، سرور
مالکیت snapshot و مجاز بودن دسترسی به پرونده را کنترل می‌کند. snapshot
عضو دیگر جایگزین یا خوانده نمی‌شود.

``` mermaid
sequenceDiagram
actor Member as عضو
participant UI as تخته استنتاج
participant API as Board API
participant Auth as Authorization
participant Service as Board Service
participant DB as PostgreSQL

Member->>UI: باز کردن تخته پرونده
UI->>API: GET snapshot(caseId)
API->>Auth: validate session and case access
Auth-->>API: authorized userId
API->>Service: getSnapshot(userId, caseId)
Service->>DB: جست‌وجوی snapshot با userId و caseId
DB-->>Service: snapshot یا empty
Service-->>API: board state
API-->>UI: نمایش کارت‌ها و اتصال‌ها
Member->>UI: جابه‌جایی کارت یا ایجاد اتصال
UI->>API: PUT snapshot(caseId, boardState)
API->>Auth: validate owner and access
Auth-->>API: authorized
API->>Service: saveSnapshot(userId, caseId, boardState)
Service->>DB: upsert snapshot مستقل
DB-->>Service: saved
Service-->>API: success
API-->>UI: تأیید ذخیره
```

## ثبت رأی نهایی و تکمیل تأییدها (SD-05)

رأی باید شامل نتیجه، استدلال و شواهد پشتیبان باشد. پس از ثبت، هر عضو
فعلی تیم رأی را تأیید یا رد می‌کند. اگر رأی ویرایش شود، تأییدهای قبلی
بی‌اعتبار می‌شوند. راهکار canonical فقط پس از تکمیل همهٔ تأییدهای لازم در
سرور ارزیابی و آشکار می‌شود.

``` mermaid
sequenceDiagram
actor Member as عضو تیم
participant UI as رابط رأی نهایی
participant API as Verdict API
participant Auth as Authorization
participant Service as Verdict Service
participant DB as PostgreSQL
participant Solution as Server-only Solution

Member->>UI: انتخاب نتیجه، نوشتن استدلال و شواهد
UI->>API: submitVerdict(data)
API->>Auth: بررسی نشست و عضویت فعلی تیم
Auth-->>API: مجاز
API->>Service: validateAndSubmit(data)
Service->>Service: اعتبارسنجی فیلدهای الزامی
alt داده کامل و معتبر
  Service->>DB: ذخیره رأی و وضعیت AwaitingConfirmations
  DB-->>Service: submission saved
  Service-->>API: رأی ثبت شد
  API-->>UI: نمایش رأی برای اعضای تیم
  loop برای هر عضو فعلی تیم
    Member->>UI: تأیید یا رد رأی
    UI->>API: recordConfirmation(decision)
    API->>Auth: بررسی عضویت فعلی
    Auth-->>API: مجاز
    API->>DB: ذخیره تصمیم عضو
    DB-->>API: ذخیره موفق
  end
  Service->>DB: شمارش تأییدهای اعضای فعلی
  alt همه اعضا تأیید کرده‌اند
    Service->>Solution: evaluate(submission)
    Solution-->>Service: نتیجه ارزیابی
    Service->>DB: ثبت نهایی رأی و وضعیت پرونده
    Service->>DB: بازیابی نامه بازرس
    Service-->>API: نتیجه و نامه مجاز به نمایش
    API-->>UI: نمایش نتیجه و نامه بازرس
  else تأییدها کامل نیست
    Service-->>API: هنوز در انتظار تأیید
    API-->>UI: نتیجه و راهکار مخفی می‌ماند
  end
else داده ناقص یا نامعتبر
  Service-->>API: validation error
  API-->>UI: خطا؛ رأی ثبت نمی‌شود
end
```

------------------------------------------------------------------------

# نمودارهای فعالیت

## اعتبارسنجی ورود با کد ایمیل (AD-01)

نمودار مسیر موفق و ناموفق ورود را نشان می‌دهد. هیچ نشست معتبری پیش از
تأیید کد ساخته نمی‌شود. شکست ارسال ایمیل یا کد نامعتبر باید به پیام خطا
منجر شود، نه نمایش ورود موفق.

``` mermaid
flowchart TD
    Start([شروع]) --> EnterEmail[وارد کردن ایمیل]
    EnterEmail --> ValidateEmail{ایمیل معتبر است؟}
    ValidateEmail -- خیر --> EmailError[نمایش خطای ایمیل]
    EmailError --> End([پایان])
    ValidateEmail -- بله --> Generate[تولید کد موقت و ذخیره امن]
    Generate --> Send[ارسال کد از طریق Resend]
    Send --> Delivered{ارسال موفق بود؟}
    Delivered -- خیر --> SendError[نمایش خطای ارسال]
    SendError --> End
    Delivered -- بله --> EnterCode[وارد کردن کد]
    EnterCode --> Verify{کد معتبر، فعال و مصرف‌نشده است؟}
    Verify -- خیر --> CodeError[نمایش خطا و اعمال محدودیت تلاش]
    CodeError --> End
    Verify -- بله --> Consume[مصرف کد]
    Consume --> Session[ایجاد نشست Auth.js]
    Session --> Success[ورود به داشبورد]
    Success --> End
```

## ایجاد تیم و پیوستن عضو (AD-02)

ایجاد تیم، ثبت سرگروه را انجام می‌دهد. پیوستن عضو به تیم مستلزم کد معتبر
و ظرفیت خالی است. در شاخهٔ ناموفق، هیچ عضویتی ثبت نمی‌شود.

``` mermaid
flowchart TD
    Start([شروع]) --> Choice{نوع عملیات؟}
    Choice -- ایجاد تیم --> Create[ثبت اطلاعات تیم]
    Create --> SetLeader[ثبت ایجادکننده به‌عنوان سرگروه]
    SetLeader --> Generate[تولید کد دعوت]
    Generate --> Done([پایان موفق])
    Choice -- پیوستن --> Input[دریافت کد دعوت]
    Input --> Find[یافتن دعوت و تیم]
    Find --> Valid{کد معتبر است؟}
    Valid -- خیر --> Error[رد درخواست]
    Valid -- بله --> Capacity{ظرفیت تیم موجود است؟}
    Capacity -- خیر --> Error
    Capacity -- بله --> Membership[ثبت عضویت در تراکنش]
    Membership --> Done
    Error --> End([پایان بدون تغییر])
```

## بررسی صحنه و ثبت سرنخ (AD-03)

تحلیل‌گر صحنهٔ دوبعدی را باز می‌کند، یک hotspot را انتخاب می‌کند و مشاهدهٔ
مرتبط را می‌بیند. وضعیت کشف برای همان عضو و پرونده ذخیره می‌شود و یافته در
صورت مجاز بودن می‌تواند با تیم به اشتراک گذاشته شود.

``` mermaid
flowchart TD
    Start([شروع]) --> OpenScene[باز کردن صحنه پرونده]
    OpenScene --> SelectHotspot[انتخاب نقطه قابل بررسی]
    SelectHotspot --> CheckAccess{دسترسی به پرونده مجاز است؟}
    CheckAccess -- خیر --> Denied[نمایش خطای دسترسی]
    CheckAccess -- بله --> ShowObservation[نمایش مشاهده مرتبط]
    ShowObservation --> Save[ذخیره وضعیت کشف عضو و پرونده]
    Save --> Saved{ذخیره موفق است؟}
    Saved -- خیر --> SaveError[نمایش خطا؛ بدون تأیید موفقیت]
    Saved -- بله --> Share{اشتراک با تیم؟}
    Share -- بله --> Publish[اشتراک یافته با اعضای مجاز]
    Share -- خیر --> Finish([پایان])
    Publish --> Finish
    Denied --> Finish
    SaveError --> Finish
```

## نهایی‌سازی رأی تیم (AD-04)

رأی فقط با تکمیل نتیجه، استدلال و شواهد ثبت می‌شود. سپس همهٔ اعضای فعلی
باید تصمیم خود را ثبت کنند. هر ویرایش رأی، تأییدهای قبلی را باطل می‌کند.
نتیجهٔ نهایی تا زمانی که همه تأیید نکرده‌اند نمایش داده نمی‌شود.

``` mermaid
flowchart TD
    Start([شروع]) --> Fill[تکمیل نتیجه، استدلال و شواهد]
    Fill --> Validate{فیلدهای الزامی کامل‌اند؟}
    Validate -- خیر --> Fix[نمایش خطا و اصلاح فرم]
    Fix --> Fill
    Validate -- بله --> Submit[ثبت رأی تیم]
    Submit --> Await[وضعیت در انتظار تأیید]
    Await --> Confirm[ثبت تأیید یا رد هر عضو فعلی]
    Confirm --> Edited{رأی ویرایش شده است؟}
    Edited -- بله --> Reset[باطل کردن تأییدهای قبلی]
    Reset --> Await
    Edited -- خیر --> All{همه اعضای فعلی تأیید کرده‌اند؟}
    All -- خیر --> Await
    All -- بله --> Evaluate[ارزیابی راهکار در سمت سرور]
    Evaluate --> Finalize[ثبت نتیجه نهایی]
    Finalize --> Reveal[نمایش نتیجه و نامه بازرس]
    Reveal --> End([پایان])
```

------------------------------------------------------------------------

# ماشین حالت

## چرخهٔ کد تأیید ایمیل (SM-01)

کد پس از تولید برای ارسال آماده می‌شود. کد منقضی‌شده یا مصرف‌شده دیگر قابل
استفاده نیست. تأیید موفق کد را مصرف می‌کند و مسیر ایجاد نشست را فعال
می‌سازد.

``` mermaid
stateDiagram-v2
    [*] --> Generated: تولید کد
    Generated --> Delivered: ارسال موفق
    Generated --> DeliveryFailed: خطای ارسال
    DeliveryFailed --> [*]
    Delivered --> Verified: کد معتبر و تأیید موفق
    Delivered --> Expired: پایان مهلت
    Delivered --> AttemptsExceeded: عبور از حد تلاش
    Verified --> Consumed: مصرف کد و ایجاد نشست
    Consumed --> [*]
    Expired --> [*]
    AttemptsExceeded --> [*]
```

## وضعیت دعوت تیم (SM-02)

دعوت تا زمان اعتبار قابل استفاده است. پس از پیوستن موفق، دعوت مصرف‌شده
محسوب می‌شود؛ پس از انقضا نیز نباید برای ایجاد عضویت جدید پذیرفته شود.
SRS وجود وضعیت اعتبار دعوت را مشخص کرده است؛ جزئیات زمان انقضا در
پیکربندی سامانه تعیین می‌شود.

``` mermaid
stateDiagram-v2
    [*] --> Active: ایجاد کد دعوت
    Active --> Accepted: کد معتبر و عضویت موفق
    Active --> Expired: پایان اعتبار
    Accepted --> [*]
    Expired --> [*]
```

## وضعیت رأی نهایی (SM-03)

رأی پس از اعتبارسنجی ثبت می‌شود و تا تأیید همهٔ اعضای فعلی در وضعیت انتظار
باقی می‌ماند. ویرایش رأی، تمام تأییدهای قبلی را باطل می‌کند و فرایند تأیید
از نو انجام می‌شود. فقط وضعیت نهایی اجازهٔ نمایش نتیجه و نامهٔ بازرس را
می‌دهد.

``` mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: اعتبارسنجی و ثبت رأی
    Submitted --> AwaitingConfirmations: نمایش برای اعضای فعلی
    AwaitingConfirmations --> AwaitingConfirmations: ثبت تصمیم؛ هنوز همه تأیید نکرده‌اند
    AwaitingConfirmations --> Draft: ویرایش رأی و باطل شدن تأییدها
    AwaitingConfirmations --> Finalized: تأیید همه اعضای فعلی و ارزیابی سرور
    Finalized --> [*]: نمایش نتیجه و نامه بازرس
```

------------------------------------------------------------------------

# مؤلفه‌ها

## اجزای سامانه (CO-01)

مرورگر رابط Next.js را دریافت می‌کند و درخواست‌های خصوصی را به مسیرهای API
می‌فرستد. مسیرهای API نشست و مجوزها را بررسی می‌کنند و سرویس‌های کاربردی
قواعد دامنه را اجرا می‌کنند. دسترسی پایدار به داده فقط از طریق Prisma
انجام می‌شود. Google OAuth و Resend سرویس‌های بیرونی‌اند و راهکار canonical
پرونده در سمت سرور باقی می‌ماند.

``` mermaid
flowchart TB
    Browser["مرورگر کاربر<br/>React UI"]
    subgraph AppHost["میزبان برنامه وب — Next.js / Node.js"]
      Pages["صفحات و مؤلفه‌های رابط"]
      Routes["API Routes<br/>auth / email / teams / board / interrogation / journal / scene"]
      Auth["Auth.js و کنترل نشست"]
      Services["سرویس‌های کاربردی<br/>Team / Case / Investigation / Verdict"]
      Prisma["Prisma ORM"]
    end
    DB[("PostgreSQL")]
    Resend["Resend Email API"]
    Google["Google OAuth"]
    Browser --> Pages
    Pages --> Routes
    Routes --> Auth
    Routes --> Services
    Services --> Prisma
    Prisma --> DB
    Auth --> DB
    Routes --> Resend
    Auth <--> Google
```

------------------------------------------------------------------------

# بسته‌ها

## ساختار منطقی بسته‌ها (PK-01)

وابستگی‌ها از رابط کاربری به سرویس‌های کاربردی و از سرویس‌ها به دامنه و
زیرساخت هدایت می‌شوند. منطق رابط کاربری نباید مستقیماً به PostgreSQL متصل
شود؛ تمام دسترسی داده از لایهٔ Prisma عبور می‌کند.

``` mermaid
flowchart TB
    subgraph Presentation["presentation"]
      WebUI["Next.js Pages / React Components"]
      API["API Route Handlers"]
    end
    subgraph Application["application"]
      AuthService["Authentication Service"]
      TeamService["Team Service"]
      CaseService["Case and Archive Service"]
      InvestigationService["Investigation Service"]
      InterrogationService["Interrogation Service"]
      VerdictService["Verdict Service"]
      JournalService["Journal Service"]
    end
    subgraph Domain["domain"]
      Entities["User / Team / Case / Evidence"]
      Rules["Membership / Role / Access Rules"]
      VerdictRules["Submission / Confirmation Rules"]
    end
    subgraph Infrastructure["infrastructure"]
      Prisma["Prisma Data Access"]
      AuthJS["Auth.js Adapter and Session"]
      Email["Resend Adapter"]
      OAuth["Google OAuth Adapter"]
      PostgreSQL[("PostgreSQL")]
    end
    WebUI --> API
    API --> Application
    Application --> Domain
    Application --> Infrastructure
    Prisma --> PostgreSQL
    AuthService --> AuthJS
    AuthService --> Email
    AuthService --> OAuth
```

------------------------------------------------------------------------

# استقرار

## محیط اجرای سامانه (DP-01)

کاربر از مرورگر پشتیبانی‌شده و از طریق HTTPS به برنامهٔ وب دسترسی دارد.
رابط کاربری و API در محیط اجرای Next.js/Node.js میزبانی می‌شوند. برنامه
با Prisma به PostgreSQL متصل می‌شود. ارسال کد ایمیل و ورود Google از طریق
سرویس‌های بیرونی انجام می‌شود. هیچ اتصال مستقیمی از مرورگر به پایگاه داده
وجود ندارد.

``` mermaid
flowchart TB
    subgraph Client["دستگاه کاربر"]
      Browser["مرورگر وب<br/>Chrome / Edge / Firefox / Safari"]
    end
    subgraph Hosting["محیط میزبانی برنامه"]
      Node["Node.js Runtime"]
      Next["Next.js Application<br/>React UI + API"]
      Auth["Auth.js"]
      Prisma["Prisma ORM"]
    end
    subgraph Data["محیط داده"]
      PostgreSQL[("PostgreSQL Database")]
    end
    subgraph External["سرویس‌های بیرونی"]
      Email["Resend"]
      Google["Google OAuth"]
    end
    Browser <-->|"HTTPS"| Next
    Next --> Auth
    Next --> Prisma
    Auth --> Prisma
    Prisma <-->|"Database connection"| PostgreSQL
    Next <-->|"HTTPS API"| Email
    Auth <-->|"OAuth flow"| Google
```

------------------------------------------------------------------------

## نکات طراحی و ردیابی نیازمندی‌ها

1.  **احراز هویت:** ورود ایمیلی در SRS با کد یک‌بارمصرف تعریف شده است؛
    بنابراین در نمودارها ورود با رمز عبور مدل نشده است. پشتیبانی Google
    نیز با اولویت Important نشان داده شده است.
2.  **نقش‌ها:** Investigator، Analyst، Archivist و Strategist نقش‌های
    انتخابی برای هر پرونده‌اند. آن‌ها زیرنوع دائمی User نیستند؛ به همین
    دلیل در مدل کلاس با CaseRoleAssignment نمایش داده شده‌اند.
3.  **بازجویی:** پاسخ هر پرسش از محتوای تعریف‌شدهٔ پرونده دریافت می‌شود.
    تولید پاسخ آزاد با هوش مصنوعی خارج از محدودهٔ نسخهٔ 1.0 است.
4.  **تختهٔ استنتاج:** snapshot به‌صورت مستقل برای هر عضو و پرونده ذخیره
    می‌شود؛ همگام‌سازی زندهٔ تختهٔ مشترک در نسخهٔ 1.0 وجود ندارد.
5.  **پیام تیمی:** پیام‌ها در پایگاه داده ذخیره و برای اعضای مجاز بازیابی
    می‌شوند؛ SRS تحویل بلادرنگ را تضمین نمی‌کند.
6.  **رأی نهایی:** تا زمانی که تمام اعضای فعلی تیم رأی را تأیید
    نکرده‌اند، راهکار canonical و نامهٔ بازرس نمایش داده نمی‌شود. ویرایش
    رأی، تأییدهای قبلی را باطل می‌کند.
7.  **امنیت:** راهکار canonical پرونده فقط در سمت سرور نگهداری می‌شود و
    نباید در دادهٔ عمومی پرونده یا bundle سمت کاربر قرار بگیرد.
8.  **پایگاه داده:** PostgreSQL و Prisma مطابق محدودیت‌های C-2 و C-3 و
    الزامات بخش 6.4.3 مدل شده‌اند.

### ردیابی دسته‌ای نمودارها به نیازمندی‌ها

  -----------------------------------------------------------------------
  نمودار                              نیازمندی‌های اصلی
  ----------------------------------- -----------------------------------
  UC-01 تا UC-04                      UR-1.1 تا UR-9.7

  CD-01                               FR-3.x، FR-4.x، FR-5.x و BR-3 تا
                                      BR-6

  CD-02                               FR-3.3.1، FR-6.1.x، FR-7.x، FR-8.x،
                                      FR-9.1.x

  CD-03 و CD-04                       FR-6.2.x، FR-7.1.4، FR-9.2.x،
                                      FR-10.x و BR-10، BR-11

  CD-05                               FR-11.1.x تا FR-11.3.x و BR-12 تا
                                      BR-16

  CD-06 و CD-07                       FR-0.x، FR-2.1.x، FR-2.2.x و بخش
                                      6.4

  SD-01                               FR-2.1.1 تا FR-2.1.4، NFR-SEC4،
                                      NFR-E2، NFR-E3

  SD-02                               FR-4.1.x تا FR-4.3.x، BR-4،
                                      NFR-SEC2

  SD-03                               FR-6.1.x، FR-6.2.x، BR-7

  SD-04                               FR-9.2.5 تا FR-9.2.7، BR-10،
                                      NFR-SEC3

  SD-05، AD-04 و SM-03                FR-11.1.x تا FR-11.3.x، BR-12 تا
                                      BR-16، NFR-REL2

  AD-01 و SM-01                       FR-2.1.x، NFR-SEC4، NFR-E2

  AD-02 و SM-02                       FR-4.2.x، BR-4

  AD-03                               FR-7.1.x و FR-7.2.x

  CO-01، PK-01، DP-01                 C-1 تا C-12، FR-0.x و بخش 6.4
  -----------------------------------------------------------------------
