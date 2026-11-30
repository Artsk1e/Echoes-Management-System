# WEEK 3 GROUP EXERCISE AND ASSESSMENT
**Agile Methodologies: From Client Problem to Agile Development Plan**

---

## Exercise 1 — Understand the Client Problem

* **Project / Application Title:** ECHOES Management System (Web & Mobile Organizational Platform)
* **Client / Organization:** ECHOES — Official University Band at Mindanao State University – Iligan Institute of Technology (MSU-IIT) (~50+ active members)
* **Primary Users:**
  * **Band Members:** Vocalists, Instrumentalists, Technical Team, Lights & Sounds, Freshies / New Members
  * **Section Heads:** Vocal Section Heads, Instrumental Section Heads
  * **Managers:** Stage Manager, Assistant Stage Manager, Organizational Managers
  * **Band Director**
  * **System Administrator:** Student Developer Lead / Tech Head
* **Client Problem / Problem Statement:**
  ECHOES currently struggles with fragmented communication, scheduling conflicts caused by varying university class timetables, lack of accountability between rehearsal RSVPs and physical attendance, and disorganized event setlist distribution across Messenger group chats and standalone spreadsheets. Additionally, as a student-led university organization with no operational budget, ECHOES requires a centralized system that operates at **₱0 recurring infrastructure cost** and remains maintainable after student developers graduate.
* **Current Process:**
  * Rehearsal announcements and schedule changes are sent informally via Messenger chats, where critical updates get buried.
  * Managers manually guess member availability or ask 50+ members individually when they have classes.
  * Academic class conflicts are informally treated as automatic excuses, and there is no reliable distinction between who promised to attend (`WILL_ATTEND`), who requested an excuse, and who actually showed up.
  * Gig setlists and song lineups are manually encoded into Google Sheets (`Event Name`, `Date`, `Location`, `Artist`, `Song`, `Reference Link`, `Vocals`, `Instruments`) and shared via links.
* **Proposed Application:**
  A centralized **Modular Monolith** organizational platform accessible via a **Responsive Web App (with installable iOS PWA support)** and a **Native Android Mobile App (distributed via GitHub Releases APK)** backed by a unified REST API and PostgreSQL database. Key MVP features include single-use token-based invitation onboarding, free OCR-assisted class schedule extraction with availability-first privacy, a Google Calendar-style unified schedule view, targeted rehearsal and gig setlist management, four-option rehearsal responses (`WILL_ATTEND`, `WILL_BE_LATE` with ETA, `CANNOT_ATTEND`, `REQUEST_EXCUSE`), dynamic rotating QR code attendance check-in, and dual push/in-app notifications—all engineered to run on free-tier cloud infrastructure.

---

## Exercise 2 — Map the Application Development Life Cycle

### Visual Agile-Scrum Development Life-Cycle Diagram

```text
                    +-------------------------------------------------------+
                    |              PRODUCT BACKLOG (Prioritized)            |
                    +-------------------------------------------------------+
                                                |
                                                v
+-----------------------+           +-----------------------+           +-----------------------+
| 1. REQUIREMENT        |---------->| 2. ANALYSIS           |---------->| 3. DESIGN             |
|    DISCOVERY          |           |                       |           |                       |
| - Client interviews   |           | - User stories & AC   |           | - DB schema (Prisma)  |
| - Observe band ops    |           | - MoSCoW prioritization|          | - UI/UX wireframes    |
+-----------------------+           +-----------------------+           +-----------------------+
            ^                                                                       |
            |                                                                       v
+-----------------------+           +-----------------------+           +-----------------------+
| 7. REVISION /         |<----------| 6. CLIENT REVIEW /    |<----------| 4. DEVELOPMENT        |
|    ITERATION          |           |    SPRINT DEMO        |           |    (2-Week Sprints)   |
| - Backlog refinement  |           | - Demo working slice  |           | - API, Web/PWA, Mobile|
| - Sprint Retrospective|           | - Director/Officer UX |           | - Feature branches    |
+-----------------------+           +-----------------------+           +-----------------------+
            |                                                                       |
            |                                                                       v
            |                                                           +-----------------------+
            +---------------------------------------------------------->| 5. TESTING            |
             (Next Sprint Cycle)                                        | - Unit & RBAC tests   |
                                                                        | - OCR & QR field test |
                                                                        +-----------------------+
                                                                                    |
                                                                                    v (MVP Ready)
                                                                        +-----------------------+
                                                                        | 8. RELEASE            |
                                                                        | - Web/PWA live deploy |
                                                                        | - Android APK release |
                                                                        +-----------------------+
```

### Life-Cycle Stages Breakdown

| Stage | What Will Your Team Do? | Expected Output |
| :--- | :--- | :--- |
| **1. Requirement Discovery** | Conduct interviews with the ECHOES Director, Stage Manager, Section Heads, and members; inspect current Google Sheets setlists and MSU-IIT class schedule formats. | Project Handoff Document, Problem Statement, and raw feature list. |
| **2. Analysis** | Break organizational workflows into Epics and User Stories, define Acceptance Criteria, separate Band Positions from App Roles, and apply MoSCoW prioritization under the ₱0 constraint. | Prioritized Product Backlog and Role-Permission Matrix. |
| **3. Design** | Design the normalized PostgreSQL/Prisma schema, REST API contracts, availability-first privacy rules, and low-fidelity wireframes for the unified calendar, setlist builder, and QR scanner. | Entity-Relationship Diagram (ERD), OpenAPI spec, and Figma UI prototypes. |
| **4. Development** | Execute 2-week Scrum sprints building vertical slices across the shared monorepo (`apps/api`, `apps/web`, `apps/mobile`) using feature branches and pull requests. | Working, integrated increments deployed to the staging environment. |
| **5. Testing** | Run automated API/RBAC security tests, test OCR accuracy on real MSU-IIT class schedule screenshots, and field-test dynamic 30-second QR code check-in under low-signal venue conditions. | QA Test Reports, bug tickets, and verified staging builds. |
| **6. Client Review / Feedback** | Conduct bi-weekly Sprint Reviews with ECHOES officers and sample members to demonstrate working features (e.g., setlist builder, schedule upload, QR scan) and gather usability feedback. | Sprint Review feedback log and approved increment sign-off. |
| **7. Revision / Iteration** | Hold Sprint Retrospectives to improve team velocity, refine Product Backlog priorities based on officer feedback, and queue UI/workflow adjustments into the next Sprint. | Updated Product Backlog and Sprint Retrospective action items. |
| **8. Release** | Deploy the production backend and React Web/PWA app to free-tier hosting, publish the signed Android `.apk` on GitHub Releases, and onboard the ~50+ ECHOES members via invite links. | Production Web/PWA URL, GitHub Release Android APK, and live member onboarding. |

---

## Exercise 3 — Compare Sequential and Iterative Development

1. **What problems might occur if the client changes a requirement after development has already started?**
   Under a sequential (Waterfall) model, late requirement changes—such as adding the `WILL_BE_LATE` arrival-time option, switching attendance from RFID to dynamic rotating QR codes, or altering how managers view private class details—would force costly rework across frozen database schemas, backend endpoints, and mobile screens. Because testing only occurs at the end in sequential development, mismatches between how officers manage setlists and how the UI was coded would not be discovered until right before deployment, risking missed deadlines and unused software.

2. **Which parts of your application are most likely to change after the client sees the first working version?**
   * **Schedule OCR Parsing & Review UI:** Real MSU-IIT student schedules vary (COR screenshots, portal tables, mobile crops), so the manual correction interface and parser rules will likely need tuning after members test their actual uploads.
   * **Unified Calendar & Setlist Layout:** Once the Director and Stage Manager interact with the Google Calendar-style view and gig setlist table on mobile screens, they will likely request adjustments to color-coding, filtering, and how vocal/instrumental assignments are displayed.
   * **RSVP Deadlines & Excuse/Late Thresholds:** Grace periods for `LATE` QR check-ins and cutoff rules for `REQUEST_EXCUSE` will likely be adjusted after pilot rehearsals.

3. **How can iterative development help your team respond to these changes?**
   Iterative development delivers small, functional vertical slices every two weeks. Instead of building the entire system blindly, the team can put a working schedule uploader or setlist builder into the hands of ECHOES officers early, absorb feedback during Sprint Reviews, and adjust backlog priorities before writing dependent downstream code.

4. **Why is frequent client feedback important for your particular application?**
   ECHOES operates with dynamic student schedules, shifting performance lineups, and voluntary member participation. If the mobile check-in or schedule upload feels tedious to busy university students, members will revert to Messenger and Google Sheets. Frequent feedback ensures the UX matches actual band habits and keeps storage/compute usage strictly within our ₱0 free-tier boundaries.

### Group Conclusion
An iterative Agile-Scrum approach is highly appropriate for the ECHOES Management System because our stakeholders are active university band officers whose exact workflow preferences—such as setlist formatting, excuse deadlines, and availability privacy—become clearer once they interact with real screens. Building in two-week vertical slices allows our five-person student team to validate high-risk technical components early, including free OCR parsing and dynamic QR code check-ins, while staying within free-tier resource limits. Rather than risking a single late delivery at the end of the semester, iterative sprints ensure continuous alignment with ECHOES' real rehearsal and gig calendar.

---

## Exercise 4 — Convert Client Problems into Epics and User Stories

*(Note: `US-01` through `US-24` represent the complete MVP User Story list. `US-25` through `US-28` are included at the end as Post-MVP / Future Reference stories for roadmap planning.)*

### Initial Epics
* **Epic 1 (MVP):** Identity, Token Onboarding & Role-Based Access Control (RBAC)
* **Epic 2 (MVP):** Academic Schedule OCR & Availability Management
* **Epic 3 (MVP):** Unified Calendar & Rehearsal Scheduling
* **Epic 4 (MVP):** Gig & Performance Setlist Management
* **Epic 5 (MVP):** Attendance Responses, Excuse Workflow & Dynamic QR Check-In
* **Epic 6 (MVP):** Dual Notifications & Zero-Cost Cross-Platform Access
* **Epic 7 (Post-MVP / Future Reference):** Semester Lifecycle, Automated Storage Maintenance, Equipment & Handover

### Complete MVP User Stories (`US-01` to `US-24`) & Future Reference (`US-25` to `US-28`)

| ID | Epic | User Story |
| :--- | :--- | :--- |
| **US-01** | Epic 1: Onboarding & RBAC | As an Authorized Manager or System Admin, I want to generate a single-use invitation link tied to a specific existing member record, so that current ECHOES members can claim their accounts securely without duplicating profiles. |
| **US-02** | Epic 1: Onboarding & RBAC | As an Authorized Manager or System Admin, I want to input a list of newly passed auditionees and generate unique single-use invitation links in bulk, so that new members can onboard quickly after auditions. |
| **US-03** | Epic 1: Onboarding & RBAC | As an invited member or auditionee, I want to register through my unique invitation link with my full name and organizational position prefilled and locked, so that I can create my account accurately without identity errors. |
| **US-04** | Epic 1: Onboarding & RBAC | As an Authorized Manager or Director, I want to review `PENDING_APPROVAL` registrations and approve or reject them, so that only verified band members gain access to internal band data. |
| **US-05** | Epic 1: Onboarding & RBAC | As a System Administrator, I want to assign application roles (`Member`, `Section Head`, `Manager`, `Director`, `System Admin`) independently from band positions (e.g., Bassist, Vocalist, Lights & Sounds), so that members can hold multiple band roles while enforcing least-privilege software permissions. |
| **US-06** | Epic 2: Academic Schedule & OCR | As a Member, I want to upload up to 3 screenshots (max 3 MB each) of my MSU-IIT class schedule for the active semester, so that the system can digitize my class commitments. |
| **US-07** | Epic 2: Academic Schedule & OCR | As a Member, I want the system to automatically extract subject codes, subject names, days, start/end times, and classrooms from my uploaded schedule images using free OCR, so that I do not have to type my entire timetable from scratch. |
| **US-08** | Epic 2: Academic Schedule & OCR | As a Member, I want to review, edit, add, or delete OCR-extracted class entries before confirming my schedule, so that any OCR misreads are corrected before managers rely on my availability. |
| **US-09** | Epic 2: Academic Schedule & OCR | As an Authorized Manager or Section Head, I want to view members' free/busy academic availability blocks by default (while restricting exact subject/room details to authorized roles), so that I can schedule rehearsals fairly while respecting student privacy. |
| **US-10** | Epic 3: Unified Calendar & Rehearsals | As a User, I want to view all ECHOES rehearsals, gigs, and my personal class schedule in a unified Google Calendar-style weekly and monthly interface, so that I can manage all my band and academic commitments in one place. |
| **US-11** | Epic 3: Unified Calendar & Rehearsals | As a Manager, I want to create and update rehearsal sessions with title, date, start/end time, venue, notes, response/excuse deadlines, and target scope (Full Band, Vocal Section, Instrumental Section, or selected individuals), so that only required participants are notified and asked to respond. |
| **US-12** | Epic 3: Unified Calendar & Rehearsals | As a Manager, I want the system to highlight academic schedule conflicts for required participants while I am creating a rehearsal, so that I can pick a time slot with maximum member availability. |
| **US-13** | Epic 4: Gig & Setlist Management | As a Manager, I want to create a Gig/Performance event specifying the Event Name, Date, Call Time, Location, and event notes, so that all band members have centralized gig logistics. |
| **US-14** | Epic 4: Gig & Setlist Management | As a Director, and Section Head, I want to build and reorder an event setlist table containing `Artist`, `Song`, `Reference Link`, `Vocals` (e.g., Vox 1, Vox 2), and `Instruments` (e.g., Instru 1, Instru 2) by tagging specific members, so that it replaces scattered Google Sheets and automatically notifies assigned performers. |
| **US-15** | Epic 4: Gig & Setlist Management | As a Member, I want to open an upcoming gig to view the ordered setlist, click external reference links (YouTube/Spotify) to study the songs, and clearly see which songs I am assigned to sing or play, so that I come to rehearsals prepared. |
| **US-16** | Epic 5: Responses, Excuses & QR | As a required Member, I want to submit my rehearsal or gig response (`WILL_ATTEND`, `WILL_BE_LATE` with my exact expected arrival time and optional note, `CANNOT_ATTEND`, or `REQUEST_EXCUSE`) before the deadline—even if I have a class conflict—so that managers have accurate headcounts and arrival ETAs. |
| **US-17** | Epic 5: Responses, Excuses & QR | As a Member who cannot attend due to a valid reason, I want to submit a formal `REQUEST_EXCUSE` with a mandatory explanation and optional supporting proof file, so that my absence can be officially evaluated. |
| **US-18** | Epic 5: Responses, Excuses & QR | As a Manager or Director, I want to review pending excuse requests, inspect attached proof, add remarks, and approve or reject them (including optional late-excuse overrides with audit logs), so that excuse decisions are fair and traceable. |
| **US-19** | Epic 5: Responses, Excuses & QR | As a Manager or Director, I want to view a live response breakdown dashboard per rehearsal/gig (counts and lists of `WILL_ATTEND`, `WILL_BE_LATE` with ETAs, `CANNOT_ATTEND`, pending/approved/rejected excuses, academic conflicts, and non-responders) and trigger reminders, so that I can follow up with unresponsive members. |
| **US-20** | Epic 5: Responses, Excuses & QR | As a Stage Manager or Section Head, I want to display a dynamic rotating QR code (auto-refreshing every 30 seconds) on my device at the rehearsal/gig venue, so that members can check in quickly without expensive RFID hardware or screenshot sharing. |
| **US-21** | Epic 5: Responses, Excuses & QR | As a Member arriving at a rehearsal or gig, I want to scan the Stage Manager's rotating QR code using my app so that my actual physical attendance is automatically logged as `PRESENT` (within the grace period) or `LATE` (after the grace period). |
| **US-22** | Epic 5: Responses, Excuses & QR | As a Stage Manager or Section Head, I want to manually record or override actual attendance statuses (`PRESENT`, `LATE`, `ABSENT`, `EXCUSED`) independently from member responses, so that attendance stays accurate even if a member's phone battery dies or a `WILL_ATTEND` member fails to show up. |
| **US-23** | Epic 6: Notifications & Cross-Platform | As a User, I want to receive both push notifications and an in-app notification feed whenever rehearsals/gigs are published or changed, setlists are updated, deadlines approach, or excuse decisions are made, so that I never miss an alert even if push notifications are disabled. |
| **US-24** | Epic 6: Notifications & Cross-Platform | As an Android or iOS Member, I want to install the ECHOES app at ₱0 cost (via GitHub Releases APK on Android or Safari "Add to Home Screen" PWA on iOS) and view cached schedules and setlists offline, so that every member can access the system regardless of device or campus signal strength. |
| **US-25** | Epic 7: Post-MVP / Future Reference | *(Post-MVP)* As a System Administrator, I want to close an academic semester, generate a verified offline backup archive (`database.dump` + `uploaded_files.zip`), and perform a non-destructive semester reset, so that historical records are preserved while prompting fresh schedules for the new term. |
| **US-26** | Epic 7: Post-MVP / Future Reference | *(Post-MVP)* As a System Administrator, I want automated scheduled maintenance jobs (via free GitHub Actions cron) to clean up expired invitations, temporary OCR files, and old semester images while alerting at 70%/85%/95% storage usage, so that the platform never exceeds free-tier limits. |
| **US-27** | Epic 7: Post-MVP / Future Reference | *(Post-MVP)* As a Technical Team or Lights & Sounds member, I want to log band equipment checkouts, returns, and gear condition issues, so that instruments, mics, and cables are properly tracked. |
| **US-28** | Epic 7: Post-MVP / Future Reference | *(Post-MVP)* As an outgoing Student System Administrator, I want to transfer Super-Admin ownership and export organizational cloud account documentation to my successor, so that ECHOES retains full system control after developers graduate. |

---

## Exercise 5 — Write Acceptance Criteria

* **US-01 (Individual Invite Generation):**
  * **Given** an authenticated Manager/Admin selects an existing unlinked member profile, **when** they generate an invitation, **then** the system creates a cryptographically random token, stores only its hash in PostgreSQL bound to that `member_id` with an expiration timestamp, and returns a shareable URL containing no raw member IDs.
* **US-02 (Bulk Auditionee Invite Generation):**
  * **Given** an authenticated Manager/Admin enters or imports a list of passed auditionees with assigned positions, **when** they trigger bulk generation, **then** the system atomically creates distinct member records and unique single-use hashed invitation links for each auditionee.
* **US-03 (Token Registration):**
  * **Given** a user opens a valid, unexpired, unused invitation URL, **when** they submit their password and contact details, **then** their full name and organizational position remain locked as prefilled, the token is atomically marked consumed (preventing reuse), and their account status becomes `PENDING_APPROVAL`.
* **US-04 (Registration Approval):**
  * **Given** a Manager or Director views the pending registrations queue, **when** they approve an account, **then** the user's status transitions to `ACTIVE`, an audit record is saved, and the user gains access according to their assigned role.
* **US-05 (Separation of Band Positions & App Roles):**
  * **Given** a System Admin edits a member profile, **when** they assign multiple band positions (e.g., `Vocalist` + `Stage Manager`) and a separate software role (e.g., `Manager`), **then** API authorization checks enforce permissions strictly based on the assigned software role and fine-grained permissions.
* **US-06 (Schedule Image Upload):**
  * **Given** an authenticated Member selects up to 3 PNG/JPG/JPEG files each $\le$ 3 MB, **when** they upload their timetable for the active term, **then** the system validates file types/sizes and stores the images in a private cloud storage bucket.
* **US-07 (Free OCR & Timetable Extraction):**
  * **Given** valid schedule images are uploaded, **when** the OCR and parser pipeline runs, **then** it extracts subject code, subject name, day of week, start time, end time, and room (if present) without calling any paid AI API.
* **US-08 (Manual Schedule Review & Confirmation):**
  * **Given** OCR extraction finishes and displays a draft weekly schedule, **when** the member edits any misread fields and clicks "Confirm Schedule," **then** structured entries are saved to PostgreSQL, the term schedule status becomes `VERIFIED`, and temporary OCR artifacts are discarded.
* **US-09 (Availability-First Privacy):**
  * **Given** a Section Head or standard Manager views another member's schedule, **when** they inspect availability, **then** they see `BUSY` / `FREE` time blocks only, whereas users with explicit `view_exact_schedule` permission can view subject codes and classrooms.
* **US-10 (Unified Google Calendar-Style View):**
  * **Given** an authenticated User opens the Calendar tab, **when** they toggle between Weekly and Monthly views, **then** personal classes, rehearsals, and gigs render color-coded on one timeline without overlapping visual clutter.
* **US-11 (Targeted Rehearsal Creation):**
  * **Given** a Manager creates a rehearsal with date, start/end time, venue, deadlines, and target scope (e.g., `Vocal Section` only), **when** they publish it, **then** only targeted members appear on the required roster and receive response prompts.
* **US-12 (Rehearsal Conflict Detection):**
  * **Given** a Manager selects a date, time window, and target participants for a draft rehearsal, **when** they check availability, **then** the system lists every targeted member who has an overlapping class entry.
* **US-13 (Gig/Event Creation):**
  * **Given** a Manager creates a Gig record with Event Name, Date, Call Time, and Location, **when** saved, **then** the gig appears on the unified calendar and opens an editable setlist workspace.
* **US-14 (Setlist Builder & Lineup Assignment):**
  * **Given** a Manager adds rows to a gig setlist (`Artist`, `Song`, `Reference Link`, tagged `Vocals`, tagged `Instruments`), **when** they reorder songs and publish the setlist, **then** the ordered list persists and tagged members are notified of their song assignments.
* **US-15 (Member Setlist & Reference View):**
  * **Given** a Member opens an upcoming gig, **when** they view the setlist, **then** songs where they are tagged in `Vocals` or `Instruments` are visually highlighted, and tapping the reference link opens the external URL (no chord/lyric files hosted).
* **US-16 (Four-Option Attendance Response & Late ETA):**
  * **Given** a required Member opens a rehearsal/gig before the deadline, **when** they select `WILL_BE_LATE`, **then** the UI requires a valid `expected_arrival_time` (plus optional note) before saving, and accepts responses regardless of academic class conflicts while logging response history.
* **US-17 (Formal Excuse Request):**
  * **Given** a required Member selects `REQUEST_EXCUSE`, **when** they enter a non-empty explanation and optional proof image/PDF before the deadline, **then** the excuse status is saved as `PENDING` and managers are notified.
* **US-18 (Excuse Approval Workflow):**
  * **Given** a Manager or Director opens a `PENDING` excuse request, **when** they click Approve or Reject with remarks, **then** the status updates to `APPROVED` or `REJECTED`, an audit entry is recorded, and the member receives a notification.
* **US-19 (Manager Response & Conflict Dashboard):**
  * **Given** a Manager opens a rehearsal's management view, **when** the page loads, **then** accurate counts and filterable lists display for `WILL_ATTEND`, `WILL_BE_LATE` (with ETAs), `CANNOT_ATTEND`, pending/approved/rejected excuses, academic conflicts, and non-responders, with a "Send Reminder" button.
* **US-20 (Dynamic Rotating QR Code Display):**
  * **Given** a Stage Manager or Section Head opens "QR Check-In" for an active session, **when** the screen is open, **then** it renders a QR code bound to `rehearsal_id` and a time-based cryptographic token that rotates automatically every 30 seconds.
* **US-21 (Member QR Scan Check-In):**
  * **Given** a required Member scans the active rotating QR code within the current (or immediate prior 30-second) window, **when** the backend validates the token, **then** attendance is recorded as `PRESENT` if within the grace period or `LATE` if past the grace period, with an exact `checked_in_at` timestamp.
* **US-22 (Manual Attendance Override):**
  * **Given** a Stage Manager or Section Head views the rehearsal attendance roster, **when** they manually mark or update a member to `PRESENT`, `LATE`, `ABSENT`, or `EXCUSED`, **then** the database records the actual attendance separately from the member's prior response and logs who made the entry.
* **US-23 (Dual Push & In-App Notifications):**
  * **Given** a trigger event occurs (new rehearsal, setlist published, deadline reminder, excuse decision), **when** notifications are dispatched, **then** an in-app notification record is always created alongside a web/mobile push notification.
* **US-24 (Zero-Cost Multi-Platform Access & Offline Cache):**
  * **Given** a member accesses the app on Android (via GitHub Releases APK) or iOS (via Safari PWA "Add to Home Screen"), **when** network connectivity drops after initial load, **then** their confirmed schedule, upcoming rehearsals, and gig setlists remain viewable from local cache.
* **US-25 *(Post-MVP)* (Semester Closure & Backup Export):**
  * **Given** a System Admin initiates semester closure, **when** backup export runs, **then** the system generates a `database.dump`, `uploaded_files.zip`, and `manifest.json` with checksums for offline download before archiving the term without deleting user accounts.
* **US-26 *(Post-MVP)* (Automated Storage Cleanup):**
  * **Given** a scheduled GitHub Actions cron triggers the maintenance endpoint, **when** cleanup executes, **then** expired invitations and verified-past-term images (>30 days) are purged and admins are alerted if storage exceeds 70%, 85%, or 95%.
* **US-27 *(Post-MVP)* (Equipment & Inventory Log):**
  * **Given** a Technical Team member logs an equipment checkout, **when** submitted, **then** the item status updates to `CHECKED_OUT` with borrower, date, and condition notes.
* **US-28 *(Post-MVP)* (Admin Handover Wizard):**
  * **Given** an outgoing System Admin runs the handover workflow, **when** completed, **then** Super-Admin privileges transfer to the incoming student lead and a handover checklist is generated.

---

## Exercise 6 — Create the Initial Product Backlog

*(Prioritized using MoSCoW: **Must Have** = Core MVP required for launch; **Should Have** = High-value Post-MVP v1.1; **Could Have** = Nice-to-have Post-MVP v2.0.)*

| Priority | ID | Epic | User Story / Requirement | Basic Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **Must Have** | **US-01** | Epic 1: Onboarding & RBAC | Generate single-use hashed invitation link for an existing member record. | Cryptographic token generated; hash stored bound to `member_id`; URL hides internal IDs. |
| **Must Have** | **US-02** | Epic 1: Onboarding & RBAC | Generate unique single-use invitation links in bulk for passed auditionees. | Atomic creation of member stubs and unique hashed tokens per auditionee. |
| **Must Have** | **US-03** | Epic 1: Onboarding & RBAC | Self-register via invite link with prefilled, locked name and band position. | Name/position read-only; token consumed atomically; status set to `PENDING_APPROVAL`. |
| **Must Have** | **US-04** | Epic 1: Onboarding & RBAC | Approve or reject `PENDING_APPROVAL` registrations. | Authorized Manager/Director approves user; status changes to `ACTIVE`; audit log recorded. |
| **Must Have** | **US-05** | Epic 1: Onboarding & RBAC | Assign App Roles independently from Band Positions (RBAC). | Multiple band positions allowed; backend API enforces least-privilege app permissions. |
| **Must Have** | **US-10** | Epic 3: Unified Calendar & Rehearsals | View classes, rehearsals, and gigs in a unified Google Calendar-style UI. | Weekly/Monthly views render personal classes, rehearsals, and gigs clearly. |
| **Must Have** | **US-11** | Epic 3: Unified Calendar & Rehearsals | Create/edit targeted rehearsals (Full Band, Section, or specific members). | Only targeted participants are assigned to respond and receive rehearsal alerts. |
| **Must Have** | **US-13** | Epic 4: Gig & Setlist Management | Create Gig/Performance events (Name, Date, Call Time, Location). | Gig saved and displayed on unified calendar with linked setlist workspace. |
| **Must Have** | **US-14** | Epic 4: Gig & Setlist Management | Build/reorder gig setlists (`Artist`, `Song`, `Link`, `Vocals`, `Instruments`). | Replaces Google Sheets; tags specific members per song and notifies assignees. |
| **Must Have** | **US-15** | Epic 4: Gig & Setlist Management | View gig setlists, reference links, and personal song assignments. | Assigned songs highlighted for the logged-in member; external links open cleanly. |
| **Must Have** | **US-16** | Epic 5: Responses, Excuses & QR | Submit rehearsal/gig response (`WILL_ATTEND`, `WILL_BE_LATE` + ETA, `CANNOT_ATTEND`, `REQUEST_EXCUSE`). | `WILL_BE_LATE` enforces arrival time input; allowed even with class conflicts; history logged. |
| **Must Have** | **US-17** | Epic 5: Responses, Excuses & QR | Submit formal `REQUEST_EXCUSE` with explanation and optional proof file. | Requires text reason; optional attachment stored privately; status set to `PENDING`. |
| **Must Have** | **US-18** | Epic 5: Responses, Excuses & QR | Approve or reject pending excuse requests with manager remarks. | Updates status to `APPROVED`/`REJECTED`, logs audit trail, and notifies member. |
| **Must Have** | **US-19** | Epic 5: Responses, Excuses & QR | View live response/conflict dashboard and send reminders to non-responders. | Displays counts/lists by response status, late ETAs, conflicts, and triggers reminders. |
| **Must Have** | **US-20** | Epic 5: Responses, Excuses & QR | Display dynamic rotating QR code (30s refresh) for session check-in. | QR token updates every 30 seconds tied to session secret to prevent screenshot sharing. |
| **Must Have** | **US-21** | Epic 5: Responses, Excuses & QR | Scan dynamic QR code to auto-record `PRESENT` or `LATE` attendance. | Valid scan within grace period logs `PRESENT`; after grace period logs `LATE` + timestamp. |
| **Must Have** | **US-22** | Epic 5: Responses, Excuses & QR | Manually record or override actual attendance (`PRESENT`, `LATE`, `ABSENT`, `EXCUSED`). | Stored independently from RSVP response; logs recording manager and timestamp. |
| **Must Have** | **US-06** | Epic 2: Academic Schedule & OCR | Upload up to 3 class schedule images ($\le$ 3 MB each) per semester. | Enforces file size/type limits and uploads to private storage bucket. |
| **Must Have** | **US-07** | Epic 2: Academic Schedule & OCR | Extract subjects, days, times, and rooms via free OCR + parser. | Uses Tesseract/ML Kit with zero paid AI API cost. |
| **Must Have** | **US-08** | Epic 2: Academic Schedule & OCR | Review, edit, and confirm extracted class schedule entries. | Member corrects OCR errors before saving structured entries to PostgreSQL. |
| **Must Have** | **US-09** | Epic 2: Academic Schedule & OCR | View member availability (busy/free default; exact classes restricted). | Enforces availability-first privacy unless role has explicit detail permission. |
| **Must Have** | **US-12** | Epic 3: Unified Calendar & Rehearsals | Detect and highlight academic schedule conflicts during rehearsal creation. | Flags overlapping class entries for required participants before publishing. |
| **Must Have** | **US-23** | Epic 6: Notifications & Cross-Platform | Deliver dual push notifications and persistent in-app notification feed. | In-app feed always populated alongside push delivery for reliability. |
| **Must Have** | **US-24** | Epic 6: Notifications & Cross-Platform | Install via Android APK (GitHub Releases) and iOS PWA with offline cache. | Zero-cost distribution on both OSes; schedules/setlists readable offline. |
| **Should Have** | **US-25** | Epic 7: Post-MVP Maintenance | *(Post-MVP)* Close academic semester, export backups, and run non-destructive reset. | Generates `.dump` + `.zip` + manifest; archives old term without deleting accounts. |
| **Should Have** | **US-26** | Epic 7: Post-MVP Maintenance | *(Post-MVP)* Run automated storage cleanup and usage threshold alerts via cron. | Purges expired invites/old images via GitHub Actions cron; alerts at 70%/85%/95%. |
| **Could Have** | **US-27** | Epic 7: Post-MVP Maintenance | *(Post-MVP)* Track band equipment checkouts and condition reports. | Logs borrower, checkout/return timestamps, and gear condition status. |
| **Could Have** | **US-28** | Epic 7: Post-MVP Maintenance | *(Post-MVP)* Guided Super-Admin ownership transfer upon developer graduation. | Transfers root admin role and exports organizational cloud account checklist. |

---

## Exercise 7 — Select and Justify Your Agile Approach

* **Selected Agile Approach:** **Scrum**

* **Justification:**
  **Scrum** is the optimal Agile framework for developing the ECHOES Management System because our five-person student development team must build a complex, multi-platform application (Web/PWA, Android mobile app, REST API, and OCR pipeline) within a fixed university semester timeline while accommodating evolving feedback from ECHOES officers. Because client requirements—such as setlist table formatting, excuse cutoffs, and QR check-in grace periods—are moderately stable at the core yet prone to practical UI refinements once tested by band members, Scrum's **fixed two-week Sprints** provide a predictable rhythm for delivering working vertical slices and gathering bi-weekly feedback during Sprint Reviews. Unlike pure Kanban, which lacks fixed timeboxes and could allow a student team balancing academic coursework to drift on integration milestones, Scrum's structured ceremonies (Sprint Planning, Daily/Async Standups, Sprint Review, and Sprint Retrospective) enforce cross-functional synchronization across our Backend, Web, Mobile, Full-Stack, and QA roles. Progress will be transparently visualized and monitored using a **GitHub Projects Scrum Board** (`Backlog`, `To Do`, `In Progress`, `Review/Testing`, `Done`) paired with Sprint Burndown tracking, enabling the team to inspect velocity every two weeks and adapt cleanly to feedback without sacrificing our ₱0 infrastructure constraint.

---

## Exercise 8 — Plan the First Sprint / Iteration

* **Sprint / Iteration Duration:** 2 Weeks (14 Days)
* **Sprint Goal:** Establish the project monorepo, normalized PostgreSQL database schema, RBAC permission engine, and end-to-end single-use token invitation and administrative approval workflow (a complete, secure authentication and onboarding vertical slice).

### Selected Sprint 1 Backlog Items

| ID | Selected User Story | Priority | Reason for Inclusion |
| :--- | :--- | :--- | :--- |
| **US-05** | Assign App Roles independently from Band Positions (RBAC). | Must Have | Core architectural foundation; every subsequent API endpoint and UI screen depends on RBAC and database schema setup. |
| **US-01** | Generate single-use hashed invitation link for an existing member record. | Must Have | Required first step to onboard the ~50 existing ECHOES members securely without open public registration. |
| **US-02** | Generate unique single-use invitation links in bulk for passed auditionees. | Must Have | Shares the exact token-generation service as `US-01` and completes the full onboarding generation flow. |
| **US-03** | Self-register via invite link with prefilled, locked name and band position. | Must Have | Delivers the first user-facing registration flow across both Web/PWA and Android clients. |
| **US-04** | Approve or reject `PENDING_APPROVAL` registrations. | Must Have | Completes the end-to-end onboarding loop so officers can verify and activate registered members. |

### Sprint 1 Task Breakdown

| User Story | Development Task | Responsible Member(s) | Expected Output |
| :--- | :--- | :--- | :--- |
| **Foundation / US-05** | Initialize monorepo (`apps/web`, `apps/mobile`, `apps/api`, `packages/shared-types`), configure Supabase PostgreSQL, and write initial Prisma schema (`users`, `member_profiles`, `invitations`, `organizational_positions`, `system_roles`, `permissions`). | **Backend Lead / Architect** | Working repository structure, Prisma migrations, and seeded positions/roles. |
| **US-05** | Implement JWT authentication (`login`, `refresh`) and backend RBAC middleware enforcing fine-grained permissions. | **Backend Lead / Architect** | Protected `/api/v1/auth/*` endpoints and role-guard middleware. |
| **US-01 & US-02** | Build cryptographic token generator (SHA-256 token hashing, expiration, revocation) and endpoints for single + bulk auditionee invite creation. | **Full-Stack Engineer** | `POST /api/v1/invitations` & `POST /api/v1/invitations/bulk` endpoints with atomic transactions. |
| **US-01 & US-02** | Build Web Admin UI for creating individual/bulk invitations and copying generated invite links. | **Web Frontend Engineer** | Functional Invite Management page in React + Vite. |
| **US-03** | Build atomic registration endpoint (`POST /api/v1/auth/register`) that validates/consumes invite tokens and sets status to `PENDING_APPROVAL`. | **Full-Stack Engineer** | Race-condition-safe registration API endpoint. |
| **US-03** | Build responsive Registration & Login screens in Web/PWA and React Native (Expo) mobile app with locked prefilled identity fields. | **Web Frontend Engineer** & **Mobile Engineer** | Working registration and login screens on Web and Android. |
| **US-04** | Build Pending Approvals API (`GET /registrations/pending`, `POST /registrations/:id/approve`) and Web Admin approval queue UI. | **Backend Lead** & **Web Frontend Engineer** | Functional approval/rejection workflow with audit logging. |
| **All Sprint 1 Stories** | Configure GitHub Actions CI pipeline, write integration tests for token reuse/race conditions and RBAC bypass attempts, and deploy staging environment. | **QA / DevOps Engineer** | Passing CI test suite, security verification report, and live staging URL. |

---

## Exercise 9 — Create the Initial Definition of Done

A User Story or Sprint Backlog item is only marked **DONE** when all 7 conditions below are satisfied:

1. **Code Complete & Peer-Reviewed:** Code is pushed to a feature branch, adheres to TypeScript strict typing and shared validation schemas, and has passed at least one Pull Request review from another team member.
2. **Acceptance Criteria Verified:** Every Given-When-Then condition defined for the user story has been manually and/or automatically tested and verified on staging.
3. **Backend Security & RBAC Enforced:** All new API endpoints enforce server-side authentication and least-privilege RBAC checks (never relying solely on hidden frontend buttons), and no secret keys are exposed in client bundles.
4. **Cross-Platform Responsive Verification:** Member-facing features render properly on desktop web, iOS Safari PWA viewport, and Android mobile screen sizes without layout breakage.
5. **Zero-Cost & Storage Compliance:** The feature introduces zero paid third-party API dependencies and respects file size/storage quotas (no uncompressed blobs or duplicate uploads).
6. **Automated Tests Passing:** All unit and integration tests pass in GitHub Actions CI with zero build errors across `apps/api`, `apps/web`, and `apps/mobile`.
7. **Documentation Updated:** API endpoints (OpenAPI/Swagger) and database schema changes are documented in `/docs` so future student maintainers can understand the implementation.

---

## Exercise 10 — Establish Team Workflow and Responsibilities

### Scrum Kanban Board Workflow
All Sprint tasks move across five columns on the team's **GitHub Projects Board**:

$$\text{BACKLOG} \rightarrow \text{TO DO (Sprint)} \rightarrow \text{IN PROGRESS (WIP Limit: max 2 tasks/dev)} \rightarrow \text{REVIEW / TESTING} \rightarrow \text{DONE}$$

### Team Responsibility Matrix

| Responsibility | Member(s) *(5-Person Student Team)* |
| :--- | :--- |
| **Client communication** | **Backend Lead / Architect** *(Product Owner Liaison)* & **Full-Stack Engineer** |
| **Requirements coordination** | **Backend Lead / Architect** & **Full-Stack Engineer** |
| **UI/UX** | **Web Frontend Engineer** & **Mobile Engineer** |
| **Frontend development** | **Web Frontend Engineer** *(React + Vite + PWA)* & **Mobile Engineer** *(React Native + Expo Android)* |
| **Backend development** | **Backend Lead / Architect** & **Full-Stack Engineer** *(Node.js + Express + TypeScript)* |
| **Database** | **Backend Lead / Architect** *(PostgreSQL + Prisma + Supabase)* |
| **Testing / QA** | **QA / DevOps Engineer** *(Automated tests, RBAC security checks, field testing)* |
| **Documentation** | **QA / DevOps Engineer** & **All Developers** *(OpenAPI specs, ERD, Handover docs)* |
| **Repository / version control coordination** | **QA / DevOps Engineer** & **Backend Lead / Architect** *(GitHub branch protection, PR merges, CI/CD)* |

---

## Exercise 11 — Mini-Retrospective and Risk Planning

### Risk Planning Matrix

| Potential Risk | Possible Effect | Team Response |
| :--- | :--- | :--- |
| **1. Free-Tier Cloud Pausing or Storage Exhaustion (Supabase 500 MB DB / 1 GB Storage)** | Backend/DB pauses after inactivity, or schedule image uploads fail mid-semester. | Enforce strict 3 MB/image limits, delete temp OCR files immediately after verification, configure a free GitHub Actions cron keep-alive ping, and trigger admin warnings at 70%/85%/95% capacity. |
| **2. High Layout Variance in MSU-IIT Schedule Screenshots (OCR Misreads)** | Tesseract/ML Kit misparses subject times or days, causing false rehearsal conflict alerts. | Never auto-save OCR output; require a mandatory, easy-to-edit Member Review & Confirmation UI (`US-08`) and test OCR early against at least 15 real member COR/portal screenshots. |
| **3. Scope Creep from Band Officers During Sprint Reviews** | Officers request complex extras (e.g., gear inventory, financial dues, chord editors) mid-semester, delaying MVP launch. | Log all new non-MVP ideas into the `Could Have` / Post-MVP Product Backlog (`US-25`–`US-28`) and protect the current Sprint Goal unless an equal-sized item is swapped out. |
| **4. Weak Cellular/Wi-Fi Signal Inside Rehearsal Venues During QR Check-In** | Members cannot load the app or submit QR scans at the start of rehearsal. | Cache schedules, setlists, and session secrets locally on the device (`US-24`), keep the QR verification payload ultra-lightweight, and provide a Stage Manager manual attendance override (`US-22`). |
| **5. Student Developer Academic Bottlenecks (Midterms/Finals Week)** | Sprint velocity drops sharply during MSU-IIT exam weeks, leaving half-finished features unmerged. | Adjust Sprint capacity downward ahead of major exam weeks during Sprint Planning, enforce a WIP limit of 2 tasks per member, and prioritize small, independently mergeable PRs. |

### Mini-Retrospective (Start / Stop / Continue)

* **START:** Testing every new feature on actual Android phones and iOS Safari PWA viewports—not just desktop browser DevTools—before moving any card to `DONE`.
* **STOP:** Discussing requirement changes only in verbal chats without updating the GitHub Issue Acceptance Criteria and Product Backlog.
* **CONTINUE:** Designing every module strictly around the **₱0 recurring cost** and **least-privilege privacy** constraints established in the Project Handoff Document.

### Concrete, Measurable Team Agreement
> *"Every team member will post a brief async status update (Done / Doing / Blockers) in our group channel every Monday, Wednesday, and Friday by 9:00 PM, and all Pull Requests will be reviewed and merged within **24 hours** of opening so no task sits blocked in `REVIEW / TESTING`."*