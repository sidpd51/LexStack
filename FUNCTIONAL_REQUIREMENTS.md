# Functional Requirements — Court Order Intelligence MVP

| | |
|---|---|
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Tags | **[C]** confirmed · **[A]** assumption · **[P]** provisional · **[V]** verify · **[ADV-nn]** needs advocate input (`OPEN_QUESTIONS.md`) |

## How to read this document

Each feature has an ID, a priority, a description, its dependencies and its failure scenarios. To avoid two copies of the same text drifting apart:

- **User stories** are held in `USER_STORIES.md`. Feature `FR-MAT-01` has story `US-MAT-01`.
- **Acceptance criteria** are held in `ACCEPTANCE_CRITERIA.md`. Feature `FR-MAT-01` has criteria `AC-MAT-01.1`, `AC-MAT-01.2` and so on.
- **Business rules** (`DR-…`) are in `DOMAIN_RULES.md`. The permission matrix is in `PRD.md` section 5.2.
- **Non-functional requirements** (`NFR-…`) are in `PRD.md` section 8.

Priorities: **P0** required for pilot launch, **P1** expected during the pilot, **P2** only if capacity allows. Definitions are in `MVP_SCOPE.md` section 1.

Failure scenarios are written as *condition* → *required behaviour*.

## Feature index

| Area | P0 | P1 | P2 | Total |
|---|---|---|---|---|
| A. Authentication and tenancy (AUTH) | 5 | 0 | 0 | 5 |
| B. Firm and user management (FIRM) | 3 | 1 | 1 | 5 |
| C. Matter management (MAT) | 4 | 3 | 0 | 7 |
| D. Client and party management (CLI) | 3 | 0 | 0 | 3 |
| E. Proceeding management (PRC) | 2 | 2 | 0 | 4 |
| F. Document upload and versioning (DOC) | 3 | 3 | 0 | 6 |
| G. Document processing pipeline (PIPE) | 6 | 0 | 0 | 6 |
| H. Court order classification and extraction (ORD) | 7 | 1 | 0 | 8 |
| I. Source provenance and highlighting (PROV) | 3 | 1 | 0 | 4 |
| J. Human approval workflow (REV) | 7 | 2 | 0 | 9 |
| K. Matter timeline (TL) | 4 | 1 | 1 | 6 |
| L. Audit logging (AUD) | 2 | 1 | 1 | 4 |
| M. Basic AI observability (OBS) | 4 | 1 | 0 | 5 |
| **Total** | **53** | **16** | **3** | **72** |

---

## A. Authentication and tenancy

### FR-AUTH-01 — Tenant provisioning (operator-led)
- **Priority:** P0
- **Description:** The platform operator creates a tenant for a firm, with default settings and a first firm administrator, through an internal procedure. There is no public sign-up in the MVP **[A]**. The first administrator receives an invitation by email.
- **User stories:** US-AUTH-01 · **Acceptance criteria:** AC-AUTH-01.*
- **Dependencies:** Transactional email delivery.
- **Failure scenarios:**
  - The administrator's email is already registered → provisioning is refused and the operator is told.
  - Provisioning fails partway → no partial tenant, user or setting remains.
  - The invitation email is not delivered or expires → the operator can resend it. The old link stops working.

### FR-AUTH-02 — Sign-in and account recovery
- **Priority:** P0
- **Description:** Users sign in with email and password. A forgotten password is reset through a single-use, time-limited link sent by email. Repeated failed attempts are throttled.
- **User stories:** US-AUTH-02 · **Acceptance criteria:** AC-AUTH-02.*
- **Dependencies:** FR-AUTH-01, transactional email delivery.
- **Failure scenarios:**
  - Wrong email or password → one generic message that does not reveal whether the account exists.
  - Repeated failures → temporary lock **[P]**, audited.
  - Reset link expired or already used → refused. A new one can be requested.
  - Deactivated user → sign-in refused with the generic message.
  - Email service unavailable → the request is accepted and retried. The user is told to try again if nothing arrives.

### FR-AUTH-03 — Multi-factor authentication
- **Priority:** P0
- **Description:** A second factor is required for every user **[A]** (OQ-S3). The MVP supports an authenticator app. Users enrol at first sign-in and receive recovery codes. A firm administrator can reset a user's second factor.
- **User stories:** US-AUTH-03 · **Acceptance criteria:** AC-AUTH-03.*
- **Dependencies:** FR-AUTH-02.
- **Failure scenarios:**
  - Device lost → sign-in with a recovery code, or administrator reset followed by re-enrolment.
  - Repeated wrong codes → throttled and audited.
  - The only firm administrator loses their second factor → operator recovery procedure with identity verification, audited.
  - Small clock difference on the user's device → tolerated within a narrow window.

### FR-AUTH-04 — Session management
- **Priority:** P0
- **Description:** Sessions end after an idle limit and an absolute limit **[P]**. Users can sign out, and sign out of all devices. Sessions are revoked on deactivation, password change and second-factor reset.
- **User stories:** US-AUTH-04 · **Acceptance criteria:** AC-AUTH-04.*
- **Dependencies:** FR-AUTH-02, FR-AUTH-03.
- **Failure scenarios:**
  - Session expires during a review → the user signs in again and finds their saved edits intact (FR-REV-02).
  - A session is believed compromised → changing the password ends every session.
  - Revoked session used again → refused on the next request.

### FR-AUTH-05 — Tenant isolation enforcement
- **Priority:** P0
- **Description:** Every request and background job resolves exactly one tenant from the authenticated context. Isolation is enforced by the application and independently by the database. Stored files, caches, queues and traces are keyed by tenant. Rules DR-TEN-01 to 08. **[C]**
- **User stories:** US-AUTH-05 · **Acceptance criteria:** AC-AUTH-05.*
- **Dependencies:** FR-AUTH-01.
- **Failure scenarios:**
  - A request names an object of another tenant → "not found", audited as denied.
  - A database session has no tenant context → it returns no tenant data (fails closed).
  - A background job has no tenant context → it refuses to run and raises an alert.
  - A new table is added without an isolation policy → an automated check fails the build.

---

## B. Firm and user management

### FR-FIRM-01 — Invite users and assign roles
- **Priority:** P0
- **Description:** A firm administrator invites a user by email, choosing a practice role (Advocate/Partner, Associate, Clerk/Paralegal, or none) and whether the user is also a firm administrator. The invitee sets a password and enrols a second factor. Pending invitations can be resent or cancelled.
- **User stories:** US-FIRM-01 · **Acceptance criteria:** AC-FIRM-01.*
- **Dependencies:** FR-AUTH-01, FR-AUTH-02, FR-AUTH-03.
- **Failure scenarios:**
  - The email is already registered → refused with a neutral message that does not say where.
  - Invitation expired → the link is refused and the administrator can resend.
  - Invitation sent to the wrong address → the administrator cancels it and the link stops working.
  - No practice role and not an administrator → refused (DR-USR-01).

### FR-FIRM-02 — Change role, deactivate, reactivate
- **Priority:** P0
- **Description:** A firm administrator changes a user's role, deactivates a user or reactivates one. Users are never deleted. Rules DR-USR-02 to 07.
- **User stories:** US-FIRM-02 · **Acceptance criteria:** AC-FIRM-02.*
- **Dependencies:** FR-FIRM-01, FR-AUTH-04.
- **Failure scenarios:**
  - The user is the responsible advocate of open matters → deactivation or demotion is blocked, with the list of matters to reassign. Restricted matters are listed by reference only.
  - The user is the last active firm administrator → blocked.
  - The user is in the middle of an action when deactivated → their next request is refused.
  - A reactivated user → regains their role, and matter access only where the membership is still active.

### FR-FIRM-03 — Central permission enforcement
- **Priority:** P0
- **Description:** Every permission decision is made in one place, used by the interface, the server, background jobs and the AI pipeline. It applies the permission matrix (`PRD.md` section 5.2) and the access rules DR-ACC-01 to 11. Anything not explicitly allowed is denied.
- **User stories:** US-FIRM-03 · **Acceptance criteria:** AC-FIRM-03.*
- **Dependencies:** FR-AUTH-05, FR-FIRM-01.
- **Failure scenarios:**
  - An action has no rule → denied.
  - The interface offers an action the user may not take → the server still denies it.
  - Membership or role changes during a session → the next action is evaluated with the new state.
  - Any denial → audited (FR-AUD-01).

### FR-FIRM-04 — Firm profile and approval policy
- **Priority:** P1
- **Description:** A firm administrator maintains the firm's name, address and time zone, and sets whether Associates may approve AI proposals (default: yes **[A][ADV-01]**). A policy change applies to approvals made after it.
- **User stories:** US-FIRM-04 · **Acceptance criteria:** AC-FIRM-04.*
- **Dependencies:** FR-FIRM-03.
- **Failure scenarios:**
  - The policy is switched off while an Associate has a review open → their approval is refused with an explanation. Their saved edits remain for an Advocate/Partner.
  - Until this feature ships → the default policy applies to every firm.

### FR-FIRM-05 — Default matter team
- **Priority:** P2
- **Description:** A firm administrator names users who are pre-selected as members whenever a matter is created. The creator can change the selection before saving. The result is ordinary memberships. No new access path is created. **[ADV-13]**
- **User stories:** US-FIRM-05 · **Acceptance criteria:** AC-FIRM-05.*
- **Dependencies:** FR-MAT-01, FR-MAT-03.
- **Failure scenarios:**
  - A default member has been deactivated → skipped.
  - The matter is created as restricted → defaults are not applied.

---

## C. Matter management

### FR-MAT-01 — Create matter
- **Priority:** P0
- **Description:** A user with a practice role creates a matter with a title, a responsible advocate (who must hold the Advocate/Partner role), a reference (generated, or the firm's own file number), and optionally a category, description and opening date. The creator and the responsible advocate become members. **[C]** Rules DR-MAT-01 to 04.
- **User stories:** US-MAT-01 · **Acceptance criteria:** AC-MAT-01.*
- **Dependencies:** FR-FIRM-01, FR-FIRM-03.
- **Failure scenarios:**
  - The reference is already used in the firm → the user is asked for another.
  - The chosen responsible advocate is not an active Advocate/Partner → refused.
  - Saving fails partway → no matter and no membership is created.
  - A firm administrator with no practice role tries to create a matter → denied.

### FR-MAT-02 — Matter overview and editing
- **Priority:** P0
- **Description:** A member sees the matter's details, clients, proceedings, team, next scheduled hearing, number of orders awaiting review and recent documents, and can edit the details. Changing the responsible advocate or the confidentiality level is limited to Advocate/Partner members.
- **User stories:** US-MAT-02 · **Acceptance criteria:** AC-MAT-02.*
- **Dependencies:** FR-MAT-01.
- **Failure scenarios:**
  - Two members edit at the same time → the second is told the matter has changed. Nothing is overwritten silently.
  - A non-member opens a link to the matter → "not found".
  - The new responsible advocate is not yet a member → they are added as a member in the same change.

### FR-MAT-03 — Matter team management
- **Priority:** P0
- **Description:** The responsible advocate or an Advocate/Partner member adds and removes members. Several advocates, associates and clerks can work on one matter. Removal takes effect at once. Membership history is kept. **[C]** Rules DR-ACC-08, DR-ACC-10, DR-MAT-02, DR-MAT-08, DR-MAT-09.
- **User stories:** US-MAT-03 · **Acceptance criteria:** AC-MAT-03.*
- **Dependencies:** FR-MAT-01, FR-FIRM-03.
- **Failure scenarios:**
  - Removing the responsible advocate → blocked until another is assigned.
  - Removing the last Advocate/Partner member → blocked.
  - A member is removed while viewing a document → their next request is refused.
  - A deactivated user → not offered for selection.

### FR-MAT-04 — Matter list and search
- **Priority:** P0
- **Description:** A user sees the matters they are a member of, filters by status, category and responsible advocate, and searches by title, reference, client name, case number or CNR. A firm administrator additionally sees the matter registry described in DR-ACC-04, without content.
- **User stories:** US-MAT-04 · **Acceptance criteria:** AC-MAT-04.*
- **Dependencies:** FR-MAT-01, FR-MAT-03.
- **Failure scenarios:**
  - The search term matches a matter the user cannot access → no result and no hint that one exists.
  - Many matters → the list is paginated.
  - No matters yet → an empty state that explains how to create one.

### FR-MAT-05 — Restricted matters
- **Priority:** P1
- **Description:** An Advocate/Partner member can mark a matter `restricted`. Its title and team are hidden from the administrator's registry and from firm-wide audit views, only the responsible advocate manages its team, and notifications about it carry no title. Rules DR-ACC-04, DR-ACC-08. **[ADV-13]**
- **User stories:** US-MAT-05 · **Acceptance criteria:** AC-MAT-05.*
- **Dependencies:** FR-MAT-03, FR-MAT-04.
- **Failure scenarios:**
  - Anyone other than the responsible advocate tries to lower the level to standard → denied.
  - A firm administrator tries to open the matter → "not found".
  - Until this feature ships → every matter behaves as `standard`.

### FR-MAT-06 — Close and reopen matter
- **Priority:** P1
- **Description:** An Advocate/Partner member closes a matter, which makes it read-only, and can reopen it. Rule DR-MAT-07.
- **User stories:** US-MAT-06 · **Acceptance criteria:** AC-MAT-06.*
- **Dependencies:** FR-MAT-02, FR-REV-01.
- **Failure scenarios:**
  - Orders are awaiting review or documents are still processing → closing is blocked, with the list.
  - An upload or edit is attempted on a closed matter → refused with an explanation.

### FR-MAT-07 — Administrative access override
- **Priority:** P1
- **Description:** A firm administrator can reassign the responsible advocate of a matter, or add an Advocate/Partner to its team, when the normal route is unavailable, for example because the responsible advocate has left. A reason is mandatory. The action is audited and the previous responsible advocate and the members are notified by email. Rule DR-ACC-09.
- **User stories:** US-MAT-07 · **Acceptance criteria:** AC-MAT-07.*
- **Dependencies:** FR-MAT-03, FR-AUD-01, transactional email delivery.
- **Failure scenarios:**
  - No reason given → refused.
  - The person named is not an active Advocate/Partner → refused.
  - Notification cannot be sent → the override stands, the notification is retried and the operator is alerted.
  - Until this feature ships → an orphaned matter is fixed by an operator procedure, which is audited.

---

## D. Client and party management

### FR-CLI-01 — Contacts
- **Priority:** P0
- **Description:** Members create and edit contacts (a person or an organisation) with name and contact details. A user sees a contact only under rule DR-ACC-07. Contacts can be reused across matters, which matters for firms with institutional clients. Government identity numbers are not collected **[A]**.
- **User stories:** US-CLI-01 · **Acceptance criteria:** AC-CLI-01.*
- **Dependencies:** FR-FIRM-03.
- **Failure scenarios:**
  - A similar contact is visible to the user → a duplicate warning. The user may continue.
  - A similar contact exists but is not visible to the user → no hint. A separate contact is created.
  - A contact linked to any matter or party is deleted → refused.
  - A shared contact is edited → the change shows in every matter that uses it, and is audited.

### FR-CLI-02 — Matter clients
- **Priority:** P0
- **Description:** Members link one or more contacts to a matter as clients, mark one as primary and unlink them. **[C]** Rule DR-MAT-05.
- **User stories:** US-CLI-02 · **Acceptance criteria:** AC-CLI-02.*
- **Dependencies:** FR-CLI-01, FR-MAT-01.
- **Failure scenarios:**
  - The contact is already a client of the matter → prevented.
  - A second primary client is chosen → the user confirms, and the earlier one stops being primary.
  - A client that is also linked to a party is unlinked → allowed with a warning. The party stays.

### FR-CLI-03 — Proceeding parties
- **Priority:** P0
- **Description:** Members record the parties of a proceeding: name as in the cause title, role (petitioner, respondent, appellant, plaintiff, defendant, complainant, accused, applicant, opposite party, intervenor, other), rank number, side, whether the firm represents the party, and an optional link to a contact. **[C]** Rules DR-PRC-04 to 06.
- **User stories:** US-CLI-03 · **Acceptance criteria:** AC-CLI-03.*
- **Dependencies:** FR-PRC-01, FR-CLI-01.
- **Failure scenarios:**
  - A party is marked as represented by the firm but is not linked to a client of the matter → warning, not an error.
  - Two parties share a role and rank number → warning.
  - Names found in an order differ from the recorded parties → shown to the reviewer. Nothing is changed automatically.

---

## E. Proceeding management

### FR-PRC-01 — Add and edit proceedings
- **Priority:** P0
- **Description:** Members add proceedings to a matter and edit them: court, case type, case number and year, filing or diary number, CNR, cause title, the firm's side, status and stage. A matter can hold several proceedings. **[C]** Rules DR-PRC-01 to 03, DR-PRC-08. **[ADV-15]**
- **User stories:** US-PRC-01 · **Acceptance criteria:** AC-PRC-01.*
- **Dependencies:** FR-MAT-01, FR-PRC-02.
- **Failure scenarios:**
  - CNR in the wrong format → field error stating the expected format **[V]**.
  - The same CNR already exists in the matter → refused.
  - No identifier is given (no case number, filing number or CNR) → refused.
  - The court is not in the reference list → the user enters it as text.
  - Deleting a proceeding that has documents, orders or hearings → refused, with the option to mark it disposed.

### FR-PRC-02 — Court reference data
- **Priority:** P0
- **Description:** A maintained list of courts is available when recording a proceeding and for matching court names found in orders. The initial list covers the Supreme Court, the High Courts with their benches, and selected tribunals **[A]** (OQ-D4). Other courts are entered as text. The list is global and read-only to firms.
- **User stories:** US-PRC-02 · **Acceptance criteria:** AC-PRC-02.*
- **Dependencies:** None.
- **Failure scenarios:**
  - A court is missing → text entry is used. Existing text entries are not changed when the list grows.
  - A list entry is retired → existing proceedings keep it. It is not offered for new ones.

### FR-PRC-03 — Related proceedings
- **Priority:** P1
- **Description:** Members link two proceedings of a matter with a relation: appeal from, revision of, review of, transfer of, execution of, connected with. The link shows on both. Rule DR-PRC-07.
- **User stories:** US-PRC-03 · **Acceptance criteria:** AC-PRC-03.*
- **Dependencies:** FR-PRC-01.
- **Failure scenarios:**
  - A proceeding is linked to itself, or the same link is added twice → refused.
  - The links form an impossible chain, such as two proceedings each being an appeal from the other → warning.

### FR-PRC-04 — Create proceeding from order details
- **Priority:** P1
- **Description:** When an order under review matches no proceeding of the matter, the reviewer can open the new-proceeding form pre-filled from the extracted court, case number, CNR and parties. Each pre-filled value shows its source. The proceeding is created by the user saving the form, so it is human-entered data.
- **User stories:** US-PRC-04 · **Acceptance criteria:** AC-PRC-04.*
- **Dependencies:** FR-PRC-01, FR-ORD-02, FR-ORD-05, FR-PROV-02.
- **Failure scenarios:**
  - A pre-filled value has low confidence or a validation flag → it is shown with the flag and must be checked before saving.
  - An extracted CNR fails the format check → not pre-filled.
  - The user cancels → nothing is created.

---

## F. Document upload and versioning

### FR-DOC-01 — Upload PDF documents
- **Priority:** P0
- **Description:** A member uploads one or more PDF files to a matter. For each file they may set a title, a declared type (court order or another type), a proceeding and a document date. An upload is acknowledged only once the file is safely stored. It is then queued for processing. **[C]** Rules DR-DOC-01 to 04.
- **User stories:** US-DOC-01 · **Acceptance criteria:** AC-DOC-01.*
- **Dependencies:** FR-MAT-03, FR-FIRM-03, FR-PIPE-01.
- **Failure scenarios:**
  - The connection drops during upload → no document is created and no partial file is kept. The user retries.
  - The file is too large or not a PDF → refused with the reason.
  - Some files in a batch fail → the others succeed, and each file's result is shown.
  - Storage is unavailable → the upload is refused with a message to try again.
  - The matter is closed or the user is not a member → refused.

### FR-DOC-02 — Image uploads
- **Priority:** P1
- **Description:** A member uploads JPEG or PNG images, such as phone photographs of an order, and can combine several images in a chosen order into one document. The original images are preserved. **[ADV-10]**
- **User stories:** US-DOC-02 · **Acceptance criteria:** AC-DOC-02.*
- **Dependencies:** FR-DOC-01, FR-PIPE-04.
- **Failure scenarios:**
  - The image is blurred, skewed or badly lit → the text quality is marked degraded or unusable and the user is directed to manual entry.
  - The pages are in the wrong order → the user reorders before submitting. After submitting, a corrected set is added as a new version.
  - An image exceeds the size limit → refused with the reason.

### FR-DOC-03 — Document list, view and download
- **Priority:** P0
- **Description:** Members see the matter's documents with title, type, classification, proceeding, date, version, processing status and review status. They can filter and sort, edit the descriptive details, read the document in the application and download the original. Access to the file is short-lived and tied to the user. Downloads are audited.
- **User stories:** US-DOC-03 · **Acceptance criteria:** AC-DOC-03.*
- **Dependencies:** FR-DOC-01, FR-PIPE-03.
- **Failure scenarios:**
  - The file is rejected or quarantined → it is listed with its status and cannot be opened or downloaded.
  - The malware scan has not finished → the file cannot yet be opened.
  - A download address is passed to someone else → it does not work for them and expires quickly.
  - A user tries to change the proceeding of a document that has a confirmed order → refused.

### FR-DOC-04 — Document versioning
- **Priority:** P0
- **Description:** A member uploads a new version of an existing document with a note, for example a corrected or clearer copy. The history shows every version, who uploaded it and when. Earlier versions stay readable. Each version is processed on its own. Rules DR-DOC-05 to 08.
- **User stories:** US-DOC-04 · **Acceptance criteria:** AC-DOC-04.*
- **Dependencies:** FR-DOC-01, FR-PIPE-01.
- **Failure scenarios:**
  - The new file is identical to an existing version → refused with a message.
  - The document has an order awaiting review → the user is warned that the pending proposal will be discarded and must confirm.
  - The new version fails validation or scanning → the current version stays current.
  - The document already has a confirmed order → the order is not changed. A notice says a newer version exists (re-review is FR-REV-09).

### FR-DOC-05 — Duplicate detection
- **Priority:** P1
- **Description:** When an uploaded file is byte-identical to a document already in the same matter, the user is warned and shown the existing document. They can cancel or continue. Rule DR-DOC-11.
- **User stories:** US-DOC-05 · **Acceptance criteria:** AC-DOC-05.*
- **Dependencies:** FR-DOC-01.
- **Failure scenarios:**
  - The same order scanned twice produces different files → not detected. This limit is stated to users.
  - The same file exists in another matter → never reported.

### FR-DOC-06 — Remove document
- **Priority:** P1
- **Description:** An Advocate/Partner member removes a document from a matter, giving a reason, for example when it was uploaded to the wrong matter. The document disappears from the matter, can be restored within the retention window, and is purged after it (NFR-RET-02). Rule DR-DOC-10.
- **User stories:** US-DOC-06 · **Acceptance criteria:** AC-DOC-06.*
- **Dependencies:** FR-DOC-03, FR-TL-03, FR-AUD-01.
- **Failure scenarios:**
  - The document has a confirmed order whose hearings, directions or tasks are still active → blocked, with the list of records to void first.
  - The document is still processing → processing is cancelled.
  - The document has an order awaiting review → the proposal is discarded.
  - The purge fails → it is retried and the operator is alerted.

---

## G. Document processing pipeline

### FR-PIPE-01 — Asynchronous processing and status
- **Priority:** P0
- **Description:** Every document version is processed in the background through the stages in `DOMAIN_RULES.md` section 3.1. The user can keep working. The current stage and outcome are visible on the document and update without the user having to start again. Processing capacity is shared fairly between firms. **[C]**
- **User stories:** US-PIPE-01 · **Acceptance criteria:** AC-PIPE-01.*
- **Dependencies:** FR-DOC-01, FR-AUTH-05.
- **Failure scenarios:**
  - A worker stops mid-stage → another worker resumes the job, and repeating the stage has no side effects.
  - There is a backlog → the status shows that the document is queued.
  - One firm uploads a large batch → other firms' documents are not starved.
  - A job makes no progress past a threshold **[P]** → it is marked failed and retryable, and the operator is alerted.

### FR-PIPE-02 — File validation
- **Priority:** P0
- **Description:** Before anything else, the file is checked: its real type matches what it claims to be, it is within size and page limits, it is not password-protected, it can be opened, and its pages can be counted. Parsing runs in an isolated environment with no network access. **[C]**
- **User stories:** US-PIPE-02 · **Acceptance criteria:** AC-PIPE-02.*
- **Dependencies:** FR-PIPE-01.
- **Failure scenarios:**
  - Any check fails → status `rejected`, with the specific reason shown to the uploader.
  - The PDF carries a digital signature → accepted. The stored bytes are not altered.
  - The file contains scripts or attachments → never executed or opened by the pipeline.
  - The parser crashes or times out on the file → the job fails without affecting other jobs. After the retry limit it is not retried again.

### FR-PIPE-03 — Malware scanning and quarantine
- **Priority:** P0
- **Description:** Every file is scanned before any user can open or download it and before any AI processing. A file found to be infected is quarantined. The uploader and the firm administrators are informed in the application. **[C]** Rule DR-DOC-12.
- **User stories:** US-PIPE-03 · **Acceptance criteria:** AC-PIPE-03.*
- **Dependencies:** FR-PIPE-02.
- **Failure scenarios:**
  - The scanner is unavailable → the file waits in `scanning`. Scanning is never skipped.
  - The firm believes the detection is wrong → an operator-assisted release procedure, audited. Users cannot release a file themselves.
  - Scanning times out → retried, then failed and retryable.

### FR-PIPE-04 — Text extraction and OCR
- **Priority:** P0
- **Description:** For each page the pipeline obtains text with the position of every word. It uses the PDF's own text where that text is reliable and optical character recognition otherwise, page by page. English and Hindi (Devanagari) are supported. It grades text quality for each page and for the document as `good`, `degraded` or `unusable`. **[C]**
- **User stories:** US-PIPE-04 · **Acceptance criteria:** AC-PIPE-04.*
- **Dependencies:** FR-PIPE-03.
- **Failure scenarios:**
  - The PDF's own text is garbled, as happens with some legacy Hindi fonts **[V]** → recognition is used instead for those pages.
  - Quality is `unusable` → extraction is skipped. The user is told and directed to manual entry.
  - Quality is `degraded` → extraction proceeds, the reviewer sees a warning, and affected values cannot be shown as high confidence.
  - Pages are rotated or skewed → corrected where possible, otherwise graded down.
  - The recognition service is unavailable → retried, then failed and retryable.

### FR-PIPE-05 — Language detection
- **Priority:** P0
- **Description:** The pipeline detects the language of each page and the document's main language: English, Hindi, other or mixed. The result selects the recognition settings and decides whether extraction is attempted. **[C]**
- **User stories:** US-PIPE-05 · **Acceptance criteria:** AC-PIPE-05.*
- **Dependencies:** FR-PIPE-04.
- **Failure scenarios:**
  - Main language is Hindi and Hindi extraction is not enabled (FR-ORD-08) → extraction is skipped with that reason. The document is readable and manual entry is offered.
  - Main language is neither English nor Hindi → extraction is skipped with that reason.
  - Too little text to decide → treated as unusable text.
  - Detection is wrong → a member corrects the language and reprocesses (FR-PIPE-06).

### FR-PIPE-06 — Failure handling, retry and reprocess
- **Priority:** P0
- **Description:** Temporary failures are retried automatically with increasing delays up to a limit **[P]**. After that the version is marked `failed` with the stage and a plain-language reason. A member can retry, which resumes from the failed stage, or reprocess after correcting the language or the declared type. Every attempt is recorded. Rule DR-DOC-09.
- **User stories:** US-PIPE-06 · **Acceptance criteria:** AC-PIPE-06.*
- **Dependencies:** FR-PIPE-01.
- **Failure scenarios:**
  - Failure persists after retries → the user is told the document could not be processed and is offered manual entry.
  - Retry is requested while the job is already running → ignored. The document is never processed twice at once.
  - The model provider is unavailable → jobs wait and resume. Nothing is lost and uploads continue to be accepted.
  - A stage produced partial results before failing → they are never shown as complete.

---

## H. Court order classification and extraction

### FR-ORD-01 — Document classification
- **Priority:** P0
- **Description:** Each document is classified as `court_order`, `not_court_order` or `uncertain`. The uploader's declared type is taken into account and the user has the last word. Only court orders go to extraction. The classifier also flags a document that appears to contain more than one order (DR-ORD-10). **[C]**
- **User stories:** US-ORD-01 · **Acceptance criteria:** AC-ORD-01.*
- **Dependencies:** FR-PIPE-04, FR-PIPE-05.
- **Failure scenarios:**
  - Declared as a court order but classified otherwise → extraction proceeds on the user's declaration, and the disagreement is shown to the reviewer.
  - Not declared, classified as a court order → extraction runs and a proposal waits for review.
  - Declared as another type but classified as a court order → a suggestion is shown. Extraction runs only if a member starts it.
  - `uncertain` → the user is asked whether it is a court order.
  - Appears to contain several orders → extraction is skipped with that reason. Manual entry is offered. **[ADV-10]**

### FR-ORD-02 — Structured extraction
- **Priority:** P0
- **Description:** For a court order the pipeline produces structured output in a versioned format containing: court name, bench, case number, CNR when present, parties, order date, hearing date, operative directions, next hearing date or next listing text, and suggested tasks. Each value is taken from the document with its location. A field that is absent is reported as not found. The model is given the document text only. It has no tools and no access to other data. English orders at P0. Field definitions are in `PRD.md` section 6.4. **[C]** Rules DR-AI-08 to 10, DR-AI-17.
- **User stories:** US-ORD-02 · **Acceptance criteria:** AC-ORD-02.*
- **Dependencies:** FR-ORD-01, FR-PIPE-04, FR-OBS-02.
- **Failure scenarios:**
  - The output does not match the format → retried, then the extraction is marked failed.
  - A value is returned that cannot be found in the document → it fails source verification, is shown as low confidence and cannot be accepted as it stands.
  - The document contains text that reads as instructions to the system → it is treated as document text. Behaviour does not change.
  - The provider times out or is unavailable → retried, then failed and retryable.
  - The order exceeds the page limit **[P]** → extraction is skipped with that reason.
  - The order states "within four weeks" or "list after six weeks" → the wording is captured verbatim. No date is calculated.

### FR-ORD-03 — Normalisation and validation
- **Priority:** P0
- **Description:** Extracted values are normalised and checked by fixed rules, listed in `PRD.md` section 6.5. Dates are read as day-month-year. Court names are matched to the reference list. Each rule that fails raises a `blocker` or a `warning` on the item. The system never corrects a value by itself. **[C]**
- **User stories:** US-ORD-03 · **Acceptance criteria:** AC-ORD-03.*
- **Dependencies:** FR-ORD-02, FR-PRC-02.
- **Failure scenarios:**
  - A date can be read in more than one way, or has a two-digit year → flagged, with the original text shown.
  - The next hearing date is earlier than the order date → blocker. Neither date is altered.
  - The order gives more than one possible next date → all are shown and none is pre-selected.
  - A date is in a non-Gregorian calendar → not normalised, flagged.
  - The court name matches no reference entry → warning.

### FR-ORD-04 — Confidence indicators
- **Priority:** P0
- **Description:** Every item shows a confidence band (`high`, `medium`, `low`) with the reasons for it. Bands are derived by fixed rules from source verification, validation results, text quality and agreement with the matter's data, as defined in `PRD.md` section 6.6. They are not the model's own score. The document as a whole shows its text quality. **[C]** Rule DR-AI-18.
- **User stories:** US-ORD-04 · **Acceptance criteria:** AC-ORD-04.*
- **Dependencies:** FR-ORD-03, FR-PROV-01, FR-PIPE-04.
- **Failure scenarios:**
  - Recognition confidence is not available for a page → values from that page cannot be `high`.
  - The rules change → the rule version is recorded with each proposal (FR-OBS-02).
  - The band looks wrong to the reviewer → the reviewer's decision stands, and the case is captured as a quality signal (FR-OBS-03).

### FR-ORD-05 — Proceeding match check
- **Priority:** P0
- **Description:** The extracted case number, CNR, court and parties are compared with the proceedings of the matter. The system suggests the proceeding that matches and warns when the order does not match the proceeding it is linked to. The reviewer selects the proceeding. Nothing is selected silently.
- **User stories:** US-ORD-05 · **Acceptance criteria:** AC-ORD-05.*
- **Dependencies:** FR-ORD-02, FR-PRC-01.
- **Failure scenarios:**
  - The order matches two proceedings → none is pre-selected.
  - The order matches no proceeding → a warning that it may belong to another proceeding or matter. The reviewer chooses, creates a proceeding, or rejects.
  - The document was linked to one proceeding at upload but matches another → warning. The reviewer decides.
  - The identifiers were not found in the order → the reviewer selects the proceeding by hand.

### FR-ORD-06 — Order summary
- **Priority:** P0
- **Description:** A short plain-language summary is shown with the proposal, composed from the extracted items: when the order was made, what was directed, when the case is next listed, and what needs to be done. Every statement corresponds to an item that has a source. It is labelled as AI-generated. On approval the summary is rebuilt from the approved values, so it cannot contradict the record. English **[A][ADV-09]**.
- **User stories:** US-ORD-06 · **Acceptance criteria:** AC-ORD-06.*
- **Dependencies:** FR-ORD-02, FR-ORD-03.
- **Failure scenarios:**
  - Items are rejected or edited → the final summary reflects only approved values.
  - No directions were found → the summary says so.
  - The summary cannot be composed → it is omitted and review continues.

### FR-ORD-07 — Manual order entry
- **Priority:** P0
- **Description:** A member records an order's details by hand for a document, using the same fields, when extraction was skipped, failed or rejected, or by choice. The result is an Order and its hearings, directions and tasks, with origin `manual` and attributed to the author. Conflict detection (FR-REV-07) applies. Rule DR-ORD-04. **[ADV-02]**
- **User stories:** US-ORD-07 · **Acceptance criteria:** AC-ORD-07.*
- **Dependencies:** FR-DOC-03, FR-PRC-01, FR-REV-07, FR-TL-01.
- **Failure scenarios:**
  - The document already has a confirmed order → the user is sent to correct it (FR-TL-03).
  - No proceeding is selected → the entry cannot be saved.
  - The document has an order awaiting review → the user must reject the proposal first or use it.
  - The matter is closed → refused.

### FR-ORD-08 — Hindi order extraction
- **Priority:** P1, enabled only after passing the accuracy gate (NFR-AI-03)
- **Description:** Extraction for orders mainly in Hindi (Devanagari). Values are kept in the original script. Dates written with Devanagari numerals are normalised. The summary is in English **[A][ADV-20]**. Until Hindi accuracy on the golden set meets its thresholds, Hindi orders are recognised, readable and routed to manual entry.
- **User stories:** US-ORD-08 · **Acceptance criteria:** AC-ORD-08.*
- **Dependencies:** FR-ORD-02, FR-PIPE-04, FR-PIPE-05, FR-OBS-04.
- **Failure scenarios:**
  - The gate is not met → the feature stays off and users see the skip reason.
  - Party names in Hindi cannot be compared with names recorded in English → the match check reports that it cannot compare. It does not report a mismatch.
  - An order mixes Hindi and English → handled page by page. Values keep the script they were written in.

---

## I. Source provenance and highlighting

### FR-PROV-01 — Source reference capture and verification
- **Priority:** P0
- **Description:** Every extracted value carries at least one source reference: document version, page, character range, quoted text and highlight rectangles. The system checks that the quoted text is present at that place, and that a date or number appears in the text it cites. A reference that fails is marked unverified. **[C]** Rules DR-AI-06, DR-DOC-06.
- **User stories:** US-PROV-01 · **Acceptance criteria:** AC-PROV-01.*
- **Dependencies:** FR-PIPE-04, FR-ORD-02.
- **Failure scenarios:**
  - The quoted text is not at the cited place → unverified, low confidence, cannot be accepted as it stands.
  - A value runs across two pages → it has a reference for each part.
  - The same text appears on several pages → the cited location is the one verified and shown.
  - Recognised text differs from the quote by spacing or line breaks → treated as a match. Differences in digits or letters are not.

### FR-PROV-02 — Side-by-side source viewer
- **Priority:** P0
- **Description:** The review screen shows the extracted items beside the document. Selecting an item brings up the page with the source highlighted. It works for PDFs with text and for scans, supports zoom and page navigation, and is usable on a phone, where the two parts stack. **[C]**
- **User stories:** US-PROV-02 · **Acceptance criteria:** AC-PROV-02.*
- **Dependencies:** FR-PROV-01, FR-DOC-03.
- **Failure scenarios:**
  - Highlight rectangles are not available → the page is shown with the quoted text and a notice.
  - A page fails to load → the user can retry without losing their place or edits.
  - An item has several references → the user steps through them.
  - The document is long → pages load as needed.

### FR-PROV-03 — Provenance from confirmed records
- **Priority:** P0
- **Description:** After approval, each order, hearing, direction and task keeps its source references to the exact document version. Opening one from the timeline shows the highlighted source. A value that was edited or entered by a person is marked as such. **[C]**
- **User stories:** US-PROV-03 · **Acceptance criteria:** AC-PROV-03.*
- **Dependencies:** FR-PROV-01, FR-REV-04, FR-TL-01.
- **Failure scenarios:**
  - A newer version of the document exists → the version that was approved opens, with a notice.
  - The document has been removed → a "source removed" notice.
  - The value was entered by hand without a source → it shows who entered it and that no source is linked.

### FR-PROV-04 — Manual source linking
- **Priority:** P1
- **Description:** A reviewer selects text or an area in the viewer to set or replace the source of an item or of a manual entry. The link records that a person made it.
- **User stories:** US-PROV-04 · **Acceptance criteria:** AC-PROV-04.*
- **Dependencies:** FR-PROV-02.
- **Failure scenarios:**
  - The selection is on a scan where the text is unreadable → the area is stored without quoted text.
  - Nothing is selected → refused.
  - A link is replaced → the earlier link is kept in the history.

---

## J. Human approval workflow

### FR-REV-01 — Review queue
- **Priority:** P0
- **Description:** A user sees the orders awaiting review in the matters they belong to, with matter, document, suggested proceeding, uploader, time waiting and number of flags, oldest first. Each matter shows its own count. Members who cannot approve also see the queue so that they can prepare reviews.
- **User stories:** US-REV-01 · **Acceptance criteria:** AC-REV-01.*
- **Dependencies:** FR-ORD-02, FR-FIRM-03.
- **Failure scenarios:**
  - A proposal is discarded while listed → it leaves the queue, and opening an old link explains why.
  - The user is removed from the matter → its items leave their queue at once.
  - Extraction was skipped or failed → the document appears with that status and the manual entry option. It is not shown as a proposal.

### FR-REV-02 — Field-level review
- **Priority:** P0
- **Description:** Each item can be accepted, edited and accepted, or rejected. The screen shows the AI value, the band and its reasons, any flags and the source. Any member can edit a value or add an item the AI missed, which is marked as entered by a person. Only an approver can accept or reject an item. Edits are saved as they are made and record who made them. A bulk accept is offered only for items that are high confidence, have a verified source, carry no flag and are not date-bearing. **[C]** Rules DR-AI-03, 04, 06, 07.
- **User stories:** US-REV-02 · **Acceptance criteria:** AC-REV-02.*
- **Dependencies:** FR-REV-01, FR-PROV-02, FR-ORD-04.
- **Failure scenarios:**
  - Two people edit the same item → the second is told the value changed. Nothing is overwritten silently.
  - The item has a blocker → accept is unavailable until it is edited.
  - The edit is not a valid value, such as an impossible date → refused at entry.
  - The session expires → edits already saved are kept.

### FR-REV-03 — Explicit confirmation of dates
- **Priority:** P0
- **Description:** Order date, hearing date, next hearing date, direction due date and task due date are each confirmed one at a time, by a user who can approve, with the source text shown beside the value. They are never part of a bulk action. Any later edit clears the confirmation. **[C]** Rule DR-AI-05. **[ADV-16]**
- **User stories:** US-REV-03 · **Acceptance criteria:** AC-REV-03.*
- **Dependencies:** FR-REV-02, FR-PROV-01.
- **Failure scenarios:**
  - A clerk tries to confirm a date → not available to them. They can edit and leave it for the approver.
  - The date has a warning → confirming requires acknowledging the warning.
  - The date has no verified source → it can be confirmed only as a value entered by the reviewer, and the screen says no source is linked.
  - The value is edited after confirmation → the confirmation is cleared.

### FR-REV-04 — Approve and apply
- **Priority:** P0
- **Description:** Before approving, the approver sees exactly what will be created or changed: the order, hearings, directions, tasks and links. Approval applies all accepted items as one unit, writes the approval record and updates the timeline. Nothing reaches the timeline any other way from AI output. **[C]** Rules DR-AI-01, 02, 11, 12.
- **User stories:** US-REV-04 · **Acceptance criteria:** AC-REV-04.*
- **Dependencies:** FR-REV-02, FR-REV-03, FR-REV-06, FR-REV-07, FR-ORD-05, FR-TL-01.
- **Failure scenarios:**
  - Items are undecided, no proceeding is selected or a conflict is unresolved → approval is unavailable, with a list of what is outstanding.
  - The proposal changed after the approver loaded it → approval is refused and the screen reloads.
  - Applying fails partway → nothing changes, the proposal stays pending and the user is told.
  - Approval is submitted twice → applied once.
  - The approver lost the right to approve, or the matter was closed, in the meantime → refused.

### FR-REV-05 — Reject proposal
- **Priority:** P0
- **Description:** An approver rejects a whole proposal with a reason chosen from: not a court order, wrong matter, extraction unusable, duplicate, other, plus an optional note. Nothing is created. The document stays, and manual entry is available. **[C]** Rule DR-AI-14.
- **User stories:** US-REV-05 · **Acceptance criteria:** AC-REV-05.*
- **Dependencies:** FR-REV-01.
- **Failure scenarios:**
  - No reason is given → refused.
  - Rejected by mistake → it cannot be reopened. A member reprocesses the document to get a new proposal, or uses manual entry.
  - The reason is "wrong matter" → the user is reminded that the document can be removed (FR-DOC-06).

### FR-REV-06 — Approval record
- **Priority:** P0
- **Description:** Each approval produces a permanent record of who approved, their role at the time, when, and for every item the AI value, the final value, the decision, the band and flags shown, the source references, the conflict choices and the pipeline versions. Members can open it from the order and from each record it created. **[C]** Rule DR-AI-13.
- **User stories:** US-REV-06 · **Acceptance criteria:** AC-REV-06.*
- **Dependencies:** FR-OBS-02, FR-AUD-02.
- **Failure scenarios:**
  - The record cannot be written → the approval fails as a whole.
  - The approver is later deactivated or changes role → the record still shows their name and the role held at the time.
  - Someone tries to change a record → not possible through the application.

### FR-REV-07 — Conflict detection
- **Priority:** P0
- **Description:** Before approval or manual entry takes effect, the system checks the proceeding's existing records and asks the user to choose when: a scheduled hearing exists on a different date, a hearing already exists on the same date, another order with the same order date exists in the proceeding, or the next hearing date has already passed. The choice is recorded. The system never resolves a conflict itself. Rules DR-TL-03, 04, 08.
- **User stories:** US-REV-07 · **Acceptance criteria:** AC-REV-07.*
- **Dependencies:** FR-TL-01, FR-PRC-01.
- **Failure scenarios:**
  - Someone adds a hearing between preview and approval → approval is refused and the preview refreshes with the new conflict.
  - A conflict is left unresolved → approval is unavailable.
  - The user keeps both hearings → both stay scheduled and both show on the timeline.
  - A hearing exists on the same date → it is linked. No duplicate is created.

### FR-REV-08 — Superseded orders
- **Priority:** P1
- **Description:** A user who can approve marks an order as superseded by a later confirmed order, with an optional note for partial changes. The system then lists the scheduled hearings, active directions and open tasks that came from the superseded order, and the user decides for each whether to void or keep it. The superseded order stays on the timeline, marked. The action can be undone. Rules DR-ORD-06 to 09. **[ADV-07]**
- **User stories:** US-REV-08 · **Acceptance criteria:** AC-REV-08.*
- **Dependencies:** FR-REV-04, FR-TL-03.
- **Failure scenarios:**
  - The choice would make an order supersede itself or form a loop → refused.
  - The later order is not yet confirmed → it cannot be selected.
  - The action is undone → the order is active again. Records that were voided are not restored automatically.
  - Until this feature ships → users void or correct the affected records by hand (FR-TL-03).

### FR-REV-09 — Re-review on new version
- **Priority:** P1
- **Description:** When a new version is uploaded for a document that already has a confirmed order, the new version is extracted and compared with the approved values. The approver sees only the differences, accepts or rejects each, and the accepted changes update the confirmed records under the same rules, with a new approval record. Rule DR-DOC-08.
- **User stories:** US-REV-09 · **Acceptance criteria:** AC-REV-09.*
- **Dependencies:** FR-DOC-04, FR-REV-04, FR-REV-07, FR-TL-03.
- **Failure scenarios:**
  - There are no differences → the user is told and nothing needs approval.
  - The next hearing date differs → conflict detection applies.
  - The new version cannot be read or extracted → the existing records are unchanged.

---

## K. Matter timeline

### FR-TL-01 — Matter timeline view
- **Priority:** P0
- **Description:** A member sees the matter's confirmed records in date order across its proceedings: orders, hearings, directions with a due date, tasks with a due date, and manual events. They can filter by proceeding and type and see past and upcoming entries apart. Each entry shows whether it was AI-approved or manual, who approved or entered it, and a link to its source. Superseded entries are marked. Voided entries are hidden unless the user asks to see them. **[C]** Rules DR-TL-01, 02.
- **User stories:** US-TL-01 · **Acceptance criteria:** AC-TL-01.*
- **Dependencies:** FR-MAT-02, FR-PRC-01.
- **Failure scenarios:**
  - The matter has no entries → an empty state that explains how entries are created.
  - Orders are awaiting review → only their count is shown.
  - The timeline is long → it loads in parts.

### FR-TL-02 — Manual timeline entries
- **Priority:** P0
- **Description:** Any member adds a hearing, an event or a task by hand, for example when a hearing was adjourned and no order was uploaded. The entry is marked manual with its author. Conflict detection applies to hearings. Rules DR-TL-06, DR-ORD-04. **[ADV-02]**
- **User stories:** US-TL-02 · **Acceptance criteria:** AC-TL-02.*
- **Dependencies:** FR-TL-01, FR-REV-07.
- **Failure scenarios:**
  - A hearing already exists for the proceeding on that date → refused, with a link to it.
  - No proceeding is chosen for a hearing → refused.
  - The matter is closed → refused.

### FR-TL-03 — Correct and void entries
- **Priority:** P0
- **Description:** Confirmed records can be corrected or voided, with a reason, and the earlier values stay in the history. AI-approved records can be changed only by users who can approve. Manual records can be changed by their author or by users who can approve. Rule DR-TL-05.
- **User stories:** US-TL-03 · **Acceptance criteria:** AC-TL-03.*
- **Dependencies:** FR-TL-01, FR-AUD-01.
- **Failure scenarios:**
  - A user without the right tries to change a record → denied and audited.
  - An order is voided → the user must decide what happens to its hearings, directions and tasks, which are listed.
  - A corrected date collides with another hearing → conflict detection applies.
  - Two users correct the same record → the second is told it changed.

### FR-TL-04 — Tasks
- **Priority:** P0
- **Description:** A minimal task: title, description, optional due date, optional assignee who must be a member of the matter, and status open or done. Tasks come from approved proposals or are added by hand. Members see the matter's tasks and mark them done. **[C]** Rule DR-TL-07. **[ADV-11]**
- **User stories:** US-TL-04 · **Acceptance criteria:** AC-TL-04.*
- **Dependencies:** FR-TL-01, FR-MAT-03.
- **Failure scenarios:**
  - The assignee is removed from the matter → the task stays and is shown as needing a new assignee.
  - The due date is in the past → allowed and shown as overdue.
  - The task came from an order that is later superseded → it is listed for a decision (FR-REV-08).

### FR-TL-05 — Upcoming hearings and tasks
- **Priority:** P1
- **Description:** A user sees, across all their matters, scheduled hearings by date, open tasks by due date, and past hearings with no recorded outcome. They can filter by matter, proceeding and "assigned to me". Rule DR-ACC-11.
- **User stories:** US-TL-05 · **Acceptance criteria:** AC-TL-05.*
- **Dependencies:** FR-TL-01, FR-TL-04.
- **Failure scenarios:**
  - The user is removed from a matter → its entries leave the view at once.
  - Nothing is upcoming → an empty state.

### FR-TL-06 — Timeline export
- **Priority:** P2
- **Description:** A member exports a matter's timeline as a PDF or a spreadsheet, including for each entry its origin and who approved or entered it. The export is audited.
- **User stories:** US-TL-06 · **Acceptance criteria:** AC-TL-06.*
- **Dependencies:** FR-TL-01, FR-AUD-01.
- **Failure scenarios:**
  - The timeline is long → the export is prepared in the background and the user is told when it is ready.
  - A non-member requests it → "not found".

---

## L. Audit logging

### FR-AUD-01 — Audit event capture
- **Priority:** P0
- **Description:** The system records an audit event for every operation in the catalogue below: who, their role, when, what was done, to which object, in which matter, the outcome, any reason given, and the before and after values of structured fields. Events never contain document text. **[C]** Rules DR-AUD-01, 03, 04.

  | Group | Events |
  |---|---|
  | Authentication | Sign-in success and failure, sign-out, lock, password reset, second-factor enrolment and reset |
  | Firm and users | Tenant provisioned, invitation sent, accepted and cancelled, role changed, user deactivated and reactivated, settings changed |
  | Matters | Created, edited, closed, reopened, confidentiality changed, responsible advocate changed, member added and removed, administrative override |
  | Clients, parties, proceedings | Created, edited, linked, unlinked, deleted |
  | Documents | Uploaded, new version, details edited, downloaded, removed, restored, purged, rejected, quarantined, classification changed, retry and reprocess. Document opened for reading is added at P1. |
  | AI processing | Extraction succeeded, skipped and failed, proposal created and discarded |
  | Review | Item edited, item decided, date confirmed, conflict resolved, proposal approved, proposal rejected |
  | Confirmed records | Manual entry, correction, void, order superseded and undone, task completed |
  | Access | Every denied attempt |
  | Exports | Audit log exported, timeline exported |

- **User stories:** US-AUD-01 · **Acceptance criteria:** AC-AUD-01.*
- **Dependencies:** FR-AUTH-05, FR-FIRM-03.
- **Failure scenarios:**
  - The audit event cannot be written → the operation it describes does not take effect.
  - The audit event for a download cannot be written → the download is refused.
  - Volume is high → events are never sampled or dropped.

### FR-AUD-02 — Append-only audit storage
- **Priority:** P0
- **Description:** Audit events and approval records can be added and never changed or deleted through the application. They are kept apart from application logs and retained as defined in NFR-RET-03. Rule DR-AUD-02.
- **User stories:** US-AUD-02 · **Acceptance criteria:** AC-AUD-02.*
- **Dependencies:** FR-AUD-01.
- **Failure scenarios:**
  - An attempt is made to change or delete an event → refused by the database, and the operator is alerted.
  - The store grows large → older events are archived, not deleted, within the retention period.
  - A firm leaves the platform → its audit data is handled under the retention policy (OQ-S4).

### FR-AUD-03 — Audit viewers and export
- **Priority:** P1
- **Description:** Advocate/Partner members can read a matter's activity trail. Firm administrators can read and filter the firm's audit log by user, action, date and matter reference, and export it. Titles of restricted matters are hidden from the firm-wide view. Rule DR-AUD-05.
- **User stories:** US-AUD-03 · **Acceptance criteria:** AC-AUD-03.*
- **Dependencies:** FR-AUD-01, FR-MAT-05.
- **Failure scenarios:**
  - An Associate or Clerk requests an audit view → denied.
  - An administrator filters by the title of a restricted matter → no match.
  - The export is large → it is prepared in the background, and the export is itself audited.
  - Until this feature ships → audit extracts are produced by an operator on the firm's request.

### FR-AUD-04 — Tamper-evident chaining
- **Priority:** P2
- **Description:** Each audit event is cryptographically linked to the one before it, per tenant, so that removal or alteration can be detected. The chain is verified on a schedule.
- **User stories:** US-AUD-04 · **Acceptance criteria:** AC-AUD-04.*
- **Dependencies:** FR-AUD-02.
- **Failure scenarios:**
  - Verification fails → the operator is alerted and the affected range is identified.

---

## M. Basic AI observability

### FR-OBS-01 — Pipeline and model-call tracing
- **Priority:** P0
- **Description:** Processing of each document version produces one trace, with a step for every stage and every model call: start and end time, outcome, error class, model identifier, prompt version, token counts, and tenant and matter identifiers. The extraction run links to its trace. Application logs contain no document content. Where request and response bodies are kept for diagnosis, they stay inside the tenant boundary with the same protection as documents and a short retention (NFR-RET-04). **[C]**
- **User stories:** US-OBS-01 · **Acceptance criteria:** AC-OBS-01.*
- **Dependencies:** FR-PIPE-01, FR-AUTH-05.
- **Failure scenarios:**
  - The tracing store is unavailable → processing continues, trace data is buffered and retried, and the gap is alerted.
  - Document content is found in an application log → treated as a defect. An automated check looks for it (NFR-OBS-03).

### FR-OBS-02 — Version pinning
- **Priority:** P0
- **Description:** Every extraction run records the model identifier, prompt version, output format version, recognition engine and rule version, together forming the pipeline version. It is shown on proposals and carried into approval records. A change to any part creates a new pipeline version, which must pass the evaluation gate before release. Rule DR-AI-16.
- **User stories:** US-OBS-02 · **Acceptance criteria:** AC-OBS-02.*
- **Dependencies:** FR-OBS-01.
- **Failure scenarios:**
  - A provider changes a model behind a general name → fixed model versions are used where offered, and scheduled evaluation runs detect drift.
  - A run starts without a known pipeline version → it is refused.

### FR-OBS-03 — Review-outcome signals
- **Priority:** P0
- **Description:** For every item the system records whether it was accepted as it stood, edited (with before and after) or rejected, together with proposal rejection reasons, time taken to review, and corrections made after approval. These are aggregated by field, language, text quality, court level and pipeline version, for the product team. **[C]**
- **User stories:** US-OBS-03 · **Acceptance criteria:** AC-OBS-03.*
- **Dependencies:** FR-REV-02, FR-REV-04, FR-REV-05, FR-OBS-02.
- **Failure scenarios:**
  - Volumes are small → counts are shown with every percentage.
  - An edit changes only formatting → it is still recorded. Separating cosmetic from substantive edits is done in analysis.
  - Aggregates are viewed by platform staff → they contain identifiers and counts, never values from documents.

### FR-OBS-04 — Evaluation harness and golden set
- **Priority:** P0
- **Description:** A labelled set of real court orders (NFR-AI-01) can be run through the pipeline on demand and is run before every pipeline version is released. The report gives each metric per field against its threshold and against the previous version. The set includes documents that are not court orders and documents containing text written as instructions. Results are kept. A regression blocks release (NFR-AI-08).
- **User stories:** US-OBS-04 · **Acceptance criteria:** AC-OBS-04.*
- **Dependencies:** FR-ORD-02, FR-OBS-02, labelled orders from advocates (OQ-D1).
- **Failure scenarios:**
  - The set is missing or too small → results are reported with sample sizes, thresholds are treated as unverified, and no accuracy claim is made.
  - The set contains client information → it is handled under the same confidentiality controls as production documents, with the firm's consent.
  - Labels disagree with each other or are wrong → an advocate adjudicates and the correction is recorded.

### FR-OBS-05 — Operational dashboard, alerts and cost
- **Priority:** P1
- **Description:** The operator sees documents processed, failure rate by stage, time from upload to ready for review, queue depth, extraction outcomes, and model cost per document and per tenant. Alerts fire on the thresholds in NFR-OBS-02. The dashboard shows aggregates and identifiers only.
- **User stories:** US-OBS-05 · **Acceptance criteria:** AC-OBS-05.*
- **Dependencies:** FR-OBS-01.
- **Failure scenarios:**
  - One tenant's usage rises sharply → the operator is alerted and per-tenant limits protect other tenants.
  - An alert fires too often to be useful → its threshold is reviewed. Alerts are not silenced without a recorded reason.
