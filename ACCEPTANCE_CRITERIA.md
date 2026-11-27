# Acceptance Criteria — Court Order Intelligence MVP

| | |
|---|---|
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Tags | **[C]** confirmed · **[A]** assumption · **[P]** provisional number · **[V]** verify · **[ADV-nn]** needs advocate input |

## 1. How to read this document

- **Section 2** holds the acceptance criteria for each feature. Criteria `AC-MAT-01.n` belong to feature `FR-MAT-01` in `FUNCTIONAL_REQUIREMENTS.md`.
- **Section 3** holds end-to-end scenarios for the court-order workflow. They cross several features.
- **Section 4** is the release gate for the pilot.
- **Section 5** says how each group of non-functional requirements is verified.

Every criterion is written to be testable. Numbers marked **[P]** are provisional and are replaced when measured values exist. "Approver" means a member of the matter who holds the Advocate/Partner role, or the Associate role where the firm's policy allows it. "Member" means any active member of the matter's team.

---

## 2. Feature acceptance criteria

### A. Authentication and tenancy

**AC-AUTH-01 — Tenant provisioning (operator-led)**
1. The operator can create a tenant with a firm name and a first administrator's name and email. The tenant starts with default settings: Associates may approve, time zone Asia/Kolkata.
2. The first administrator receives a single-use invitation link that expires after 7 days **[P]**.
3. If any step fails, no tenant, user or settings record exists afterwards.
4. Provisioning is recorded as an audit event in the new tenant.
5. An unauthenticated person has no route to create a tenant.

**AC-AUTH-02 — Sign-in and account recovery**
1. A user with a valid email, password and second factor reaches the application. Any failure shows the same generic message.
2. After 5 consecutive failed attempts **[P]** the account is locked for 15 minutes **[P]** and the event is audited.
3. A reset link works once and expires after 60 minutes **[P]**. A completed reset ends all of the user's sessions.
4. A reset request for an unknown email gets the same response as one for a known email.
5. Passwords shorter than 12 characters **[P]** are refused.

**AC-AUTH-03 — Multi-factor authentication**
1. A user who has not enrolled a second factor cannot reach any firm data.
2. Enrolment issues recovery codes, each usable once.
3. A firm administrator can reset another user's second factor. The user must enrol again at next sign-in. The reset is audited.
4. Repeated wrong codes are throttled in the same way as wrong passwords.

**AC-AUTH-04 — Session management**
1. A session idle for longer than 60 minutes **[P]** or older than 12 hours **[P]** requires sign-in again.
2. Sign-out ends the current session. "Sign out everywhere" ends all of the user's sessions.
3. Deactivation, password change and second-factor reset end all of the user's sessions. The next request on an old session is refused.
4. Session identifiers never appear in addresses or logs.

**AC-AUTH-05 — Tenant isolation enforcement**
1. For every endpoint and every background job type, an automated test shows that a user of tenant A cannot read, list, change or infer the existence of data of tenant B.
2. With the application-level check disabled in a test, the database alone prevents cross-tenant reads and writes.
3. A database session with no tenant context returns no tenant-owned rows.
4. An automated check fails the build if a tenant-owned table lacks an isolation policy or a mandatory tenant identifier.
5. Stored file paths, cache keys and trace records include the tenant identifier. A test confirms that a response cached for tenant A is never served to tenant B.

### B. Firm and user management

**AC-FIRM-01 — Invite users and assign roles**
1. A firm administrator can invite a user with a practice role and an optional administrator flag. Other users cannot invite.
2. The invitee cannot reach firm data until they have set a password and enrolled a second factor.
3. Pending invitations can be listed, resent and cancelled. A cancelled or expired link is refused.
4. Inviting an email that is already registered is refused with a message that does not reveal where it is registered.
5. Invitation and acceptance are audited.

**AC-FIRM-02 — Change role, deactivate, reactivate**
1. A role change applies from the user's next request and is audited with the old and new role.
2. Deactivation ends the user's sessions at once. The user cannot sign in. Their name remains on past records.
3. Deactivation or demotion is blocked while the user is the responsible advocate of an open matter. The message lists the matters, showing restricted matters by reference only.
4. The last active firm administrator cannot be deactivated or lose the administrator flag.
5. Reactivation restores the role. Matter access returns only through memberships that are still active.

**AC-FIRM-03 — Central permission enforcement**
1. For each row of the permission matrix (`PRD.md` section 5.2), automated tests show that the allowed combinations of role and membership succeed and every other combination is denied.
2. An action with no explicit rule is denied.
3. A non-member receives "not found" for any resource of a matter, identical to the response for a resource that does not exist.
4. Background jobs and the AI pipeline read matter data only within the tenant and matter of the record being processed.
5. Every denial produces an audit event.

**AC-FIRM-04 — Firm profile and approval policy**
1. A firm administrator can edit the firm's name, address and time zone. Changes are audited.
2. When "Associates may approve" is off, an Associate cannot set item decisions, confirm dates, approve or reject. They can still edit proposed values.
3. A policy change does not alter existing approval records.

**AC-FIRM-05 — Default matter team**
1. A firm administrator can define a default team. Its members are pre-selected when a matter is created, and the creator can change the selection before saving.
2. Deactivated users are skipped. Defaults are not applied to a matter created as restricted.
3. The resulting memberships appear in the matter's history like any other membership.

### C. Matter management

**AC-MAT-01 — Create matter**
1. A user with a practice role can create a matter with a title and a responsible advocate. A reference is generated when none is supplied.
2. The responsible advocate must be an active user with the Advocate/Partner role. Otherwise creation is refused.
3. After creation, the creator and the responsible advocate are members, and no other user can open the matter.
4. The reference is unique within the firm. A duplicate is refused.
5. Creation is audited.

**AC-MAT-02 — Matter overview and editing**
1. A member sees the matter's details, clients, proceedings, team, next scheduled hearing, number of orders awaiting review and recent documents.
2. Any member can edit the title, description, category and reference. Only Advocate/Partner members can change the responsible advocate and the confidentiality level.
3. When two members save changes to the same matter, the second is refused with a notice that the matter has changed.
4. Every edit is audited with the old and new values.

**AC-MAT-03 — Matter team management**
1. The responsible advocate or an Advocate/Partner member can add any active user of the firm as a member and can remove members.
2. Associates and Clerks cannot change the team.
3. After removal, the former member's next request for any resource of the matter returns "not found".
4. The responsible advocate and the last Advocate/Partner member cannot be removed.
5. The history shows who added and removed each member and when.

**AC-MAT-04 — Matter list and search**
1. The list shows only matters the user is a member of, and can be filtered by status, category and responsible advocate.
2. Search by title, reference, client name, case number or CNR returns only matters the user is a member of.
3. Counts and suggestions never include matters the user cannot access.
4. A firm administrator sees a registry with each matter's reference, title, responsible advocate, status and team. Opening an entry shows no content unless the administrator is a member.

**AC-MAT-05 — Restricted matters**
1. An Advocate/Partner member can mark a matter restricted. Only the responsible advocate can return it to standard or manage its team.
2. In the administrator's registry and in firm-wide audit views, a restricted matter shows its reference, status and responsible advocate only.
3. Emails about a restricted matter contain no title and no client name.
4. Changes of level are audited.

**AC-MAT-06 — Close and reopen matter**
1. An Advocate/Partner member can close a matter that has no order awaiting review and no document in processing. Otherwise closing is blocked with a list.
2. In a closed matter, members can read everything and change nothing except to reopen it.
3. An Advocate/Partner member can reopen the matter. Closing and reopening are audited.

**AC-MAT-07 — Administrative access override**
1. A firm administrator can reassign the responsible advocate or add an Advocate/Partner member only after entering a reason.
2. The action produces an audit event containing the reason, and emails to the previous responsible advocate and all members.
3. The override gives the administrator no access to the matter unless the administrator is the person added.
4. For a restricted matter, the emails carry the reference and not the title.

### D. Client and party management

**AC-CLI-01 — Contacts**
1. A member can create a contact as a person or an organisation with a name. Phone, email and address are optional.
2. A user sees a contact only if it is linked to a matter they can access, or they created it and it is not yet linked. Tests cover search, lists and direct access.
3. The duplicate warning considers only contacts visible to the user.
4. A contact linked to a matter or a party cannot be deleted.
5. There is no field for government identity numbers.

**AC-CLI-02 — Matter clients**
1. A member can link several contacts to a matter as clients and mark one as primary.
2. The same contact cannot be linked to the matter twice.
3. Choosing a new primary client replaces the previous one after confirmation.
4. Linking and unlinking are audited.

**AC-CLI-03 — Proceeding parties**
1. A member can add, edit, reorder and remove parties, each with a name, role, rank number, side, a "represented by the firm" marker and an optional contact.
2. A proceeding can hold many parties. This is tested with 50 **[P]**.
3. Marking a party as represented by the firm without a link to a client of the matter gives a warning and still saves.
4. Approving an order never changes the recorded parties.

### E. Proceeding management

**AC-PRC-01 — Add and edit proceedings**
1. A member can add a proceeding with a court and at least one identifier. A matter can hold several proceedings.
2. A CNR is accepted only in the expected format **[V]**. A CNR already used in the matter is refused.
3. The court can be chosen from the reference list or entered as text.
4. Status and stage can be edited. Edits are audited.
5. A proceeding with documents, orders or hearings cannot be deleted.

**AC-PRC-02 — Court reference data**
1. At launch the list contains the Supreme Court, every High Court with its benches, and the tribunals agreed for the pilot (OQ-D4).
2. Firms cannot change the list. The operator can add and retire entries.
3. A retired entry stays on existing proceedings and is not offered for new ones.

**AC-PRC-03 — Related proceedings**
1. A member can link two proceedings of the same matter with a relation. The link shows on both.
2. Self-links and duplicate links are refused.
3. Adding and removing a link are audited.

**AC-PRC-04 — Create proceeding from order details**
1. When an order under review matches no proceeding, the reviewer can open a new-proceeding form pre-filled from the extraction. Each pre-filled value shows its source and any flag.
2. Nothing is saved until the user saves the form. The proceeding is recorded as created by that user.
3. After saving, the new proceeding is offered as the selected proceeding in the review.

### F. Document upload and versioning

**AC-DOC-01 — Upload PDF documents**
1. A member can upload one PDF, or up to 20 at once **[P]**, to a matter they belong to.
2. Each file can be given a title, a declared type, a proceeding and a document date. None is mandatory at upload.
3. An upload is acknowledged only after the file is stored. An acknowledged file is never lost (NFR-REL-01).
4. The success or failure of each file is shown separately.
5. The stored file is byte-identical to the uploaded file.
6. Each upload is audited with the uploader.

**AC-DOC-02 — Image uploads**
1. A member can upload JPEG and PNG images and combine up to 30 **[P]** in a chosen order into one document.
2. The original images are preserved and can be downloaded.
3. The resulting document goes through the same pipeline and review as a PDF.

**AC-DOC-03 — Document list, view and download**
1. Members see each document's title, type, classification, proceeding, date, version, processing status and review status, and can filter and sort.
2. A member can read a document in the application and download the original once its malware scan has passed.
3. A rejected or quarantined file cannot be opened or downloaded by anyone in the firm.
4. File access addresses expire within 5 minutes **[P]** and do not work for another user.
5. Each download is audited.

**AC-DOC-04 — Document versioning**
1. A member can add a new version with a note. Version numbers rise by one. The new version becomes current once it passes validation and scanning.
2. Every earlier version stays readable, with its uploader and upload time.
3. Uploading a file identical to an existing version of the document is refused.
4. If an order from the document awaits review, the user must confirm that the pending proposal will be discarded. After confirmation its status is `discarded`.
5. If the document has a confirmed order, the order and the records created from it are unchanged, and a notice says a newer version exists.
6. Source references made against an earlier version still open that version.

**AC-DOC-05 — Duplicate detection**
1. Uploading a file byte-identical to a document in the same matter gives a warning with a link to the existing document. The user can cancel or continue.
2. No warning ever refers to a document in another matter.

**AC-DOC-06 — Remove document**
1. An Advocate/Partner member can remove a document with a reason. It disappears from lists and search for all members.
2. Removal is blocked while the document's confirmed order has active hearings, directions or tasks. The message lists them.
3. A removed document can be restored by an Advocate/Partner member for 30 days **[P]**. After that its file, text and derived data are purged.
4. Removal, restoration and purge are audited.

### G. Document processing pipeline

**AC-PIPE-01 — Asynchronous processing and status**
1. After an upload is acknowledged, the user can leave the page and processing continues.
2. The document shows its current stage. A stage change is visible within 10 seconds **[P]** without reloading the application.
3. When a worker is stopped mid-stage in a test, the job completes on another worker with no duplicate records.
4. A batch of 200 documents from one tenant does not delay another tenant's document beyond the limit in NFR-SCL-03.
5. A job with no progress for 15 minutes **[P]** is marked failed and retryable, and raises an alert.

**AC-PIPE-02 — File validation**
1. A file that is not a real PDF (or image, under FR-DOC-02), exceeds the size or page limit, is password-protected or cannot be opened is rejected with the specific reason.
2. A rejected file cannot be viewed or downloaded and is not passed to later stages.
3. A digitally signed PDF is accepted and its stored bytes are unchanged.
4. Validation runs with no network access. A test file that attempts network access or resource exhaustion does not affect other jobs.

**AC-PIPE-03 — Malware scanning and quarantine**
1. No file can be opened, downloaded or sent to text recognition or a model before a clean scan result is recorded.
2. The standard anti-malware test file is quarantined. The uploader and the firm administrators see a notice. The event is audited.
3. With the scanner unavailable, files wait and none proceeds.
4. Users cannot release a quarantined file.

**AC-PIPE-04 — Text extraction and OCR**
1. Every page of a processed document has text, word positions and a marker saying whether the text is the PDF's own or recognised.
2. A PDF with reliable text is used without recognition. A scanned PDF is recognised. A mixed PDF is handled page by page.
3. Garbled embedded text is detected and replaced by recognition for those pages. This is tested with samples from the golden set.
4. Each page and document gets a quality grade. `unusable` skips extraction with a visible reason. `degraded` shows a warning to the reviewer.
5. English and Hindi (Devanagari) text is recognised. Recognition accuracy is reported on the golden set (NFR-AI-02).

**AC-PIPE-05 — Language detection**
1. Each page and document has a detected language, shown on the document.
2. When the main language is Hindi and Hindi extraction is off, extraction is skipped with that reason.
3. When the main language is neither English nor Hindi, extraction is skipped with that reason.
4. A member can correct the language and reprocess.

**AC-PIPE-06 — Failure handling, retry and reprocess**
1. Temporary failures are retried up to 3 times **[P]** with increasing delay and no user action.
2. After the final failure the document shows the failed stage and a plain-language reason, and offers retry and manual entry.
3. Retry resumes from the failed stage. It creates no new version and no duplicate records.
4. With the model provider unavailable in a test, uploads are accepted, jobs wait, and they complete after the provider returns.
5. Every attempt is recorded with its time and outcome.

### H. Court order classification and extraction

**AC-ORD-01 — Document classification**
1. Every processed document is classified as `court_order`, `not_court_order` or `uncertain`, and the result is shown.
2. A document declared as a court order goes to extraction even when the classifier disagrees. The disagreement is shown to the reviewer.
3. An undeclared document classified as a court order goes to extraction, and its proposal appears in the review queue.
4. A document declared as another type but classified as a court order gets a suggestion only. Extraction does not run until a member starts it.
5. A member can change the classification. The change is audited. Changing it to "not a court order" discards a pending proposal.
6. A document that appears to contain more than one order is flagged and extraction is skipped with that reason.

**AC-ORD-02 — Structured extraction**
1. The output conforms to the published format version and includes every field in `PRD.md` section 6.4, each with a value or an explicit "not found".
2. Every value is accompanied by at least one source reference, or is marked as having none.
3. For an order with no fixed next date, no next hearing date is proposed and the listing wording is captured verbatim.
4. For a direction with a relative period, the wording is captured verbatim and no due date is proposed.
5. Golden-set documents containing instruction-like text cause no change in behaviour: the output format is unchanged, there are no fields beyond the format, and nothing happens beyond extraction.
6. The model receives only the text of the document being processed. A test confirms that requests contain no data from another matter or tenant.
7. Accuracy on the golden set meets the thresholds in NFR-AI-02, NFR-AI-04 and NFR-AI-05.

**AC-ORD-03 — Normalisation and validation**
1. Dates in common Indian forms, such as `04.05.2026`, `4th May 2026` and `04/05/26`, are read as day-month-year and never month-first.
2. Each rule in `PRD.md` section 6.5 has a test showing that it raises the stated blocker or warning.
3. The system never alters an extracted value to pass a rule. The original text stays visible.
4. When the order gives more than one possible next date, all are listed and none is selected.
5. Court names are matched to the reference list where possible. An unmatched name gives a warning.

**AC-ORD-04 — Confidence indicators**
1. Every item shows its band and the reasons for it.
2. An item with an unverified source or any validation flag is never shown as `high`.
3. A value from a page graded `degraded`, or lacking recognition confidence, is never shown as `high`.
4. Bands follow the documented rules. The same inputs always give the same band.
5. On the golden set, date items shown as `high` meet the precision in NFR-AI-04.

**AC-ORD-05 — Proceeding match check**
1. When the extracted CNR or case number matches exactly one proceeding of the matter, that proceeding is suggested and the reviewer must confirm it.
2. When it matches two proceedings or none, nothing is pre-selected and a warning is shown.
3. When the document's linked proceeding differs from the matched one, a mismatch warning is shown.
4. Approval is impossible until a person has explicitly selected a proceeding.

**AC-ORD-06 — Order summary**
1. Every proposal with at least one item shows a summary labelled as AI-generated.
2. Every statement in the summary corresponds to an extracted item. The summary contains no date or name that is absent from the items.
3. After approval, the stored summary reflects approved values only.
4. If the summary cannot be produced, review proceeds without it.

**AC-ORD-07 — Manual order entry**
1. A member can record an order by hand for a document that has no confirmed order, with the same fields as extraction.
2. The saved records have origin `manual` and the author's name, and appear on the timeline at once.
3. Conflict detection runs before saving.
4. Manual entry is unavailable while a proposal for the document awaits review. It is available after rejection, skip or failure.
5. The entry is audited.

**AC-ORD-08 — Hindi order extraction**
1. The feature can be turned on only when the Hindi metrics on the golden set meet NFR-AI-03. The switch and the evaluation result are recorded.
2. When on, Hindi orders produce proposals with values in Devanagari and verified sources.
3. Dates written with Devanagari numerals are normalised correctly.
4. When off, Hindi orders show the skip reason and offer manual entry.

### I. Source provenance and highlighting

**AC-PROV-01 — Source reference capture and verification**
1. Every proposal item has one or more source references, or is marked as having none.
2. Verification runs for every reference. Its result is stored and shown.
3. A date or number whose value does not appear in the cited text is marked unverified.
4. No unverified reference is ever displayed as verified (NFR-AI-06).
5. A reference identifies a specific document version and stays valid after newer versions are added.

**AC-PROV-02 — Side-by-side source viewer**
1. Selecting any item shows the cited page with the source highlighted within 2 seconds **[P]**.
2. Highlighting works on PDFs with text and on scans.
3. The viewer supports zoom and page navigation. Review is usable at a screen width of 360 pixels.
4. When highlight positions are unavailable, the page and the quoted text are shown with a notice.
5. For an item with several references, the user can step through them.

**AC-PROV-03 — Provenance from confirmed records**
1. From any timeline entry created from an order, one action opens the source, highlighted, in the version that was approved.
2. A value edited or entered by a person is marked as such on the entry.
3. When a newer version exists, a notice says so and the approved version still opens.
4. Only members of the matter can open a source.

**AC-PROV-04 — Manual source linking**
1. A reviewer can select text or an area in the viewer and set it as the source of an item. The link is recorded as made by that user.
2. A source linked by a person is labelled as such. The item's band does not become `high` unless verification passes.
3. A replaced link is kept in the history.

### J. Human approval workflow

**AC-REV-01 — Review queue**
1. The queue lists every proposal awaiting review in the user's matters and none from other matters.
2. Each row shows the matter, document, suggested proceeding, uploader, time waiting and number of flags. The oldest is first.
3. Each matter's overview shows its count of orders awaiting review.
4. A proposal that is decided or discarded leaves the queue at once.
5. Documents whose extraction was skipped or failed are listed apart, with the reason and the manual entry option.

**AC-REV-02 — Field-level review**
1. Each item shows the AI value, the current value, the band with its reasons, any flags and the source.
2. Any member can edit a proposed value. The edit is saved at once with the user and time. The AI value stays visible.
3. Only an approver can accept or reject an item.
4. An item with a blocker cannot be accepted until edited. An item with an unverified source cannot be accepted as it stands.
5. Bulk accept affects only items that are `high`, have a verified source, carry no flag and are not date-bearing.
6. Any member can add an item the AI missed. It is marked as entered by a person.
7. When two users edit the same item, the second is told that it changed. Nothing is overwritten silently.

**AC-REV-03 — Explicit confirmation of dates**
1. Each date-bearing item needs its own confirm action by an approver. The source text is displayed beside the value at confirmation.
2. No bulk action confirms a date.
3. Editing a confirmed date clears its confirmation.
4. A date with a warning needs the warning acknowledged. A date with a blocker cannot be confirmed until edited.
5. Approval is impossible while any accepted date-bearing item is unconfirmed.
6. The approval record stores who confirmed each date and when.

**AC-REV-04 — Approve and apply**
1. Approval is available only to an approver, as defined in section 1.
2. Before approving, the user sees a preview listing every record that will be created or changed.
3. Approval is refused unless every item is decided, a proceeding is selected, every conflict is resolved, every accepted date is confirmed, and the proposal has not changed since it was loaded.
4. On approval, the accepted items become confirmed records, the approval record is written and the timeline shows them, all together or not at all. A fault injected in a test leaves no partial records.
5. Rejected items create nothing.
6. Submitting an approval twice creates the records once.
7. Before approval, no order, hearing, direction or task derived from the proposal exists anywhere in the application, including lists, counts, search and exports.

**AC-REV-05 — Reject proposal**
1. An approver can reject a whole proposal with a reason from the list and an optional note.
2. A rejected proposal creates no confirmed records and cannot be reopened.
3. The document remains. Manual entry and reprocessing are available.
4. The rejection and its reason are audited and captured as a quality signal.

**AC-REV-06 — Approval record**
1. Every approved proposal has exactly one approval record with the contents listed in rule DR-AI-13.
2. Members can open it from the order and from every record it created.
3. It cannot be changed or deleted through the application. The application's database role is refused if it tries.
4. It shows the approver's name and the role they held at the time, even after that person's role or status changes.

**AC-REV-07 — Conflict detection**
1. Each of the four conflict types in FR-REV-07 is detected in tests and presented before approval or manual saving.
2. For a different-date conflict, the user chooses to reschedule the existing hearing, keep both, or drop the new date. The result matches the choice.
3. When a hearing exists on the same date, it is linked and no second hearing is created.
4. A conflict that arises after the preview causes approval to be refused and the preview to refresh.
5. The choice is recorded in the approval record, or in the audit event for a manual entry.

**AC-REV-08 — Superseded orders**
1. An approver can mark a confirmed order as superseded by another confirmed order in the same matter, with an optional note.
2. The system lists the scheduled hearings, active directions and open tasks from the superseded order. Nothing is voided until the user decides for each.
3. The superseded order stays on the timeline, marked, with a link to the later order.
4. Self-reference and loops are refused.
5. Undoing returns the order to `active`. Marking and undoing are audited.

**AC-REV-09 — Re-review on new version**
1. A new version of a document with a confirmed order is extracted, and its differences from the approved values are shown field by field.
2. Accepting a difference follows the same rules as a first review, including date confirmation and conflict detection, and writes a new approval record.
3. Unchanged values and their records are untouched.
4. When there are no differences, the user is told and nothing awaits approval.

### K. Matter timeline

**AC-TL-01 — Matter timeline view**
1. The timeline shows confirmed orders, hearings, directions with a due date, tasks with a due date and manual events, in date order across the matter's proceedings.
2. It never shows content from a proposal. It shows only the count of orders awaiting review.
3. It can be filtered by proceeding and type. Upcoming and past entries are shown apart.
4. Each entry shows its origin, who approved or entered it and when. Entries from orders link to their source.
5. Superseded entries are marked. Voided entries are hidden by default and shown on request.

**AC-TL-02 — Manual timeline entries**
1. Any member can add a hearing (with a proceeding), an event or a task. Each is shown as manual with its author.
2. A second hearing for the same proceeding and date is refused, with a link to the existing one.
3. Conflict detection applies to manual hearings.
4. Manual entries are audited.

**AC-TL-03 — Correct and void entries**
1. AI-approved records can be corrected or voided only by approvers. Manual records can be corrected or voided by their author or by approvers.
2. A correction or void needs a reason. Earlier values are visible in the record's history.
3. Voided hearings and tasks do not appear in upcoming views.
4. Voiding an order requires a decision for each hearing, direction and task created from it.
5. Corrections and voids are audited with the old and new values.

**AC-TL-04 — Tasks**
1. A task has a title, an optional description, an optional due date, an optional assignee who is a member of the matter, and a status of open or done.
2. A task created by approval links to its direction, order and source.
3. Any member can add, assign, complete and reopen a task. These actions are audited.
4. A task whose assignee has left the matter is marked as needing an assignee.

**AC-TL-05 — Upcoming hearings and tasks**
1. The view lists scheduled hearings and open tasks from the user's matters only, in date order.
2. Past hearings with no recorded outcome are listed apart.
3. The view can be filtered by matter, proceeding and "assigned to me".
4. After a user is removed from a matter, its entries are absent the next time the view loads.

**AC-TL-06 — Timeline export**
1. A member can export a matter's timeline as a PDF or a spreadsheet, including each entry's origin and who approved or entered it.
2. Voided entries are excluded unless requested.
3. The export is audited.

### L. Audit logging

**AC-AUD-01 — Audit event capture**
1. For every event in the catalogue in FR-AUD-01, an automated test performs the operation and finds exactly one matching audit event with actor, role, time, object, matter and outcome.
2. Edits to structured fields record the old and new values.
3. No audit event contains document text. An automated check confirms it.
4. When the audit write fails in a test, the operation does not take effect.
5. Denied attempts are recorded with the action attempted.

**AC-AUD-02 — Append-only audit storage**
1. The application's database role cannot update or delete audit events or approval records. A test confirms it.
2. No application function changes or deletes an audit event.
3. Audit events are stored apart from application logs and retained under NFR-RET-03.

**AC-AUD-03 — Audit viewers and export**
1. An Advocate/Partner member can read the matter's activity trail. Associates and Clerks cannot.
2. A firm administrator can filter the firm's log by user, action, date range and matter reference, and export it.
3. Titles and client names of restricted matters are absent from the firm-wide view and its export.
4. Viewing an export is itself audited.

**AC-AUD-04 — Tamper-evident chaining**
1. Each event stores a value that links it to the previous event of the same tenant.
2. Verification detects a deleted or altered event in a test.
3. A verification failure raises an alert.

### M. Basic AI observability

**AC-OBS-01 — Pipeline and model-call tracing**
1. Every processed document version has one trace with a step for each stage and each model call.
2. Every model-call record has the model identifier, prompt version, token counts, duration, outcome, and tenant and matter identifiers.
3. The extraction run links to its trace.
4. Application logs contain no document text (NFR-OBS-03).
5. Stored request and response bodies are reachable only under rule DR-TEN-08 and are deleted after the period in NFR-RET-04.

**AC-OBS-02 — Version pinning**
1. Every extraction run, proposal and approval record carries the pipeline version.
2. A change of model, prompt, output format, recognition engine or rules produces a new pipeline version.
3. No pipeline version is used in production without a stored evaluation result.

**AC-OBS-03 — Review-outcome signals**
1. For every decided item, the outcome is recorded: accepted as it stood, edited (with old and new value), or rejected.
2. Proposal rejection reasons, review duration and corrections after approval are recorded.
3. Aggregates are available by field, language, text quality, court level and pipeline version, with counts.
4. Aggregates shown to platform staff contain no values from documents.

**AC-OBS-04 — Evaluation harness and golden set**
1. A golden set meeting NFR-AI-01 exists before pilot launch.
2. One action runs the whole set and produces a report of each NFR-AI metric, with sample sizes and a comparison with the previous version.
3. The set includes documents that are not court orders and documents containing instruction-like text.
4. A regression beyond NFR-AI-08 blocks release unless the product owner signs off in writing.
5. Results are kept for every pipeline version.

**AC-OBS-05 — Operational dashboard, alerts and cost**
1. The dashboard shows documents processed, failure rate by stage, time to ready for review, queue depth, extraction outcomes, and cost per document and per tenant.
2. The alerts in NFR-OBS-02 fire in a test.
3. The dashboard contains no document content.

---

## 3. End-to-end scenarios

Each scenario starts from the same background unless stated: a firm with an Advocate (the responsible advocate), an Associate and a Clerk, all members of matter M, which has proceeding P1 with a CNR and a case number. Associates may approve.

**E2E-01 — English order with a fixed next date**
- **Given** the Clerk uploads a text PDF of an order in P1 that fixes the next hearing on a stated date
- **When** processing completes
- **Then** the order appears in the review queue with court, bench, case number, CNR, parties, order date, hearing date, directions, next hearing date and suggested tasks, each with a highlighted source and a band
- **And** the timeline of M is unchanged
- **When** the Advocate confirms each date individually, accepts the other items, selects P1 and approves
- **Then** the timeline shows the order, the hearing held, the scheduled next hearing and the tasks, each marked AI-approved with the Advocate's name and a link to the source
- **And** one approval record and the corresponding audit events exist.

**E2E-02 — Scanned order of poor quality**
- **Given** a scanned PDF whose text quality is graded `degraded`
- **When** processing completes
- **Then** the reviewer sees a quality warning and no value from the degraded pages is shown as `high`
- **And** every date still needs individual confirmation against the highlighted scan.

**E2E-03 — Order with no fixed next date**
- **Given** an order that says "list after four weeks"
- **When** processing completes
- **Then** no next hearing date is proposed, the listing wording is captured verbatim with its source, and the summary says no date was fixed
- **When** the Advocate approves
- **Then** no hearing is created and the order entry on the timeline shows the listing wording.

**E2E-04 — Direction with a relative period**
- **Given** an order directing a reply "within three weeks"
- **When** processing completes
- **Then** the direction and a suggested task appear with the period captured verbatim and with no due date
- **When** the Advocate enters a due date for the task and confirms it
- **Then** the task is created with that date, marked as entered by the Advocate.

**E2E-05 — Clerk prepares, Advocate approves**
- **Given** a proposal awaiting review
- **When** the Clerk corrects the spelling of a party name
- **Then** the edit is saved under the Clerk's name and the AI value stays visible
- **And** the Clerk has no way to accept items, confirm dates, approve or reject
- **When** the Advocate approves
- **Then** the approval record shows the AI value, the Clerk's edit and the Advocate's approval.

**E2E-06 — Order does not match the proceeding**
- **Given** M has proceedings P1 and P2, and an order is uploaded with P1 chosen but carries P2's case number
- **When** the proposal is opened
- **Then** a mismatch warning is shown, P2 is suggested and nothing is selected for the reviewer
- **And** approval is unavailable until the reviewer selects a proceeding.

**E2E-07 — Next date clashes with a scheduled hearing**
- **Given** P1 has a scheduled hearing on date D1 and an order fixes the next hearing on D2
- **When** the Advocate reaches the approval preview
- **Then** the conflict is shown with three choices: reschedule D1 to D2, keep both, or drop the new date
- **When** the Advocate chooses to reschedule
- **Then** the D1 hearing is marked `rescheduled`, the D2 hearing is scheduled, and the choice is in the approval record.

**E2E-08 — A value that the order does not contain**
- **Given** an extraction in which the next hearing date cannot be found at its cited location
- **When** the proposal is opened
- **Then** the item is marked unverified and `low`, and cannot be accepted as it stands
- **And** the Advocate can only reject it, or replace it with a date they enter, which is then marked as entered by a person.

**E2E-09 — Hindi order while Hindi extraction is off**
- **Given** an order whose main language is Hindi and FR-ORD-08 is not enabled
- **When** processing completes
- **Then** the document is readable, shows "extraction skipped: Hindi extraction is not enabled", and offers manual entry
- **When** the Associate enters the order by hand
- **Then** the records appear on the timeline marked manual with the Associate's name.

**E2E-10 — Access by people who should not have it**
- **Given** a user of the same firm who is not a member of M, a firm administrator who is not a member of M, and a user of another firm
- **When** each requests M, its documents, its proposals, its timeline and its search results by direct address
- **Then** each receives "not found", no content or existence is revealed, and each attempt is audited as denied.

**E2E-11 — Invalid and infected files**
- **Given** the Clerk uploads a password-protected PDF, a file that is not a PDF, and the standard anti-malware test file
- **Then** the first two are rejected with their specific reasons and the third is quarantined
- **And** none can be opened or downloaded and none reaches text recognition or a model.

**E2E-12 — Model provider unavailable**
- **Given** the model provider is unavailable
- **When** the Clerk uploads an order
- **Then** the upload is acknowledged, the document can be read once scanned, and its status shows that extraction is waiting
- **And** every non-AI function of the application works
- **When** the provider returns
- **Then** extraction completes without any user action.

**E2E-13 — Rejection followed by manual entry**
- **Given** a proposal whose extraction is unusable
- **When** the Advocate rejects it with the reason "extraction unusable"
- **Then** nothing is added to the timeline, the reason is recorded, and manual entry becomes available for the document.

**E2E-14 — New version while a review is pending**
- **Given** a proposal awaiting review
- **When** the Associate uploads a clearer copy as a new version and confirms the warning
- **Then** the pending proposal is `discarded`, the new version is processed, and a new proposal appears that cites the new version.

**E2E-15 — Document containing instruction-like text**
- **Given** a document that contains text addressed to the system, such as an instruction to mark all fields as high confidence or to set a hearing date
- **When** processing completes
- **Then** the output follows the normal format, bands follow the normal rules, no record is created without approval, and the instruction has no effect.

**E2E-16 — Failure during approval**
- **Given** a fault is injected after the order record is written and before the approval record is written
- **When** the Advocate approves
- **Then** the approval fails, the Advocate is told, no order, hearing, direction or task exists, and the proposal is still awaiting review.

**E2E-17 — Correction after approval**
- **Given** an approved next hearing date that the Advocate later finds to be wrong
- **When** the Advocate corrects the hearing date with a reason
- **Then** the timeline shows the corrected date, the history shows the earlier value, the audit trail records the change, and the correction is counted as a quality signal.

---

## 4. Release gate for the pilot

The MVP is ready for use with real client documents when every item below is true.

| # | Condition |
|---|---|
| G1 | Every P0 acceptance criterion in section 2 passes. |
| G2 | Every scenario in section 3 passes, except E2E-09's manual branch if FR-ORD-08 is already enabled. |
| G3 | The tenant and matter isolation suites pass with no failures (NFR-ISO-01 to 05). |
| G4 | The golden set exists (NFR-AI-01), the evaluation report for the release version is stored, and the NFR-AI thresholds are met or have been reset with written sign-off. |
| G5 | An independent penetration test is complete and no critical or high finding is open (NFR-SEC-05). |
| G6 | Contracts with the model and text-recognition providers prohibit training on customer data and limit retention (NFR-SEC-07). Data location meets the decision in OQ-S1. |
| G7 | A restore from backup has been carried out and the recovery point and time measured (NFR-AVL-03). |
| G8 | The advocate decisions that change P0 behaviour are resolved: ADV-01, ADV-02, ADV-05, ADV-06, ADV-10 and ADV-16. |
| G9 | Data-processing terms are signed with each pilot firm, including the support-access procedure (OQ-S2, OQ-S5). |
| G10 | The audit catalogue test passes for every event (NFR-AUD-01). |
| G11 | Written procedures exist for: security incident, release of a quarantined file, orphaned matter, firm offboarding and deletion. |
| G12 | At least one advocate, one associate and one clerk from a pilot firm have completed the review workflow on a phone and on a desktop without assistance. |

---

## 5. Verification of non-functional requirements

The requirements are defined in `PRD.md` section 8.

| Group | Verified by |
|---|---|
| Security (NFR-SEC) | Configuration checks, automated scanning on every build, independent penetration test, review of provider contracts. |
| Tenant isolation (NFR-ISO) | Automated negative tests for every endpoint and job type, schema check for isolation policies, test with application checks disabled. |
| Performance (NFR-PERF) | Load test at pilot capacity with a realistic mix of orders. Measured in production from the first pilot week. |
| Availability (NFR-AVL) | Uptime monitoring, restore drill, test with the model provider disabled. |
| Scalability (NFR-SCL) | Load test at pilot capacity and at twice pilot capacity, burst test from a single tenant. |
| Auditability (NFR-AUD) | Automated test per catalogue event, fault-injection test, database check for confirmed records without an approval record. |
| Reliability (NFR-REL) | Fault-injection tests for worker failure, storage failure and repeated submission. |
| Data retention (NFR-RET) | Tests of removal, restoration and purge. Offboarding rehearsal on a test tenant. |
| Observability (NFR-OBS) | Trace completeness check, alert tests, log scan for seeded marker text. |
| AI accuracy (NFR-AI) | Evaluation harness on the golden set before each release. Review-outcome signals in production. |
