# Domain Rules — Court Order Intelligence MVP

| | |
|---|---|
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Scope | Entities, attributes, relationships, cardinalities, state models, business rules and integrity constraints for the MVP |
| Tags | **[C]** confirmed · **[A]** assumption · **[P]** provisional · **[V]** verify · **[ADV-nn]** needs advocate input (`OPEN_QUESTIONS.md`) |

This document refines the discovery domain model. It describes the logical model. Table design, indexing and naming are decisions for the technical architecture document.

Two rules run through everything below:

1. **Proposed is not confirmed.** AI output is held as a *proposal*. Confirmed records (orders, hearings, directions, tasks) are created only by a recorded human action. **[C]**
2. **Access is by matter membership.** There is one way to reach a matter's content, and it is the same for the interface, background jobs and AI processing. **[C]**

---

## 1. Entity catalogue

Ownership column: **T** = owned by a tenant, **G** = global reference data shared by all tenants and read-only to them.

### 1.1 Tenancy and people

| Entity | Own. | Key attributes | Notes |
|---|---|---|---|
| **Tenant** | — | name, status (`active`, `suspended`, `offboarding`), data region, created at | One firm or chamber. |
| **TenantSettings** | T | associates may approve (default yes **[A]**), time zone (default Asia/Kolkata), default matter team (P2) | One per tenant. |
| **User** | T | email, full name, phone (optional), practice role (`advocate_partner`, `associate`, `clerk`, `none`), firm administrator flag, status (`invited`, `active`, `deactivated`), MFA enrolled, enrolment number (optional) | A user belongs to exactly one tenant in the MVP **[A]**. |

### 1.2 Practice

| Entity | Own. | Key attributes | Notes |
|---|---|---|---|
| **Matter** | T | reference (firm file number), title, description, category, status (`open`, `closed`), confidentiality (`standard`, `restricted`), responsible advocate, opened on, closed on, created by | The firm's engagement. |
| **MatterMembership** | T | matter, user, added by, added at, removed at | The matter team. History is kept. |
| **Contact** | T | kind (`person`, `organisation`), name, phone, email, address, notes, created by | A person or organisation known to the firm. |
| **MatterClient** | T | matter, contact, primary flag, added by | Links a contact to a matter as a client. |
| **Proceeding** | T | matter, court (reference) or court name as text, court location, case type, case number, case year, filing or diary number, CNR, cause title, our side, status (`pending`, `disposed`, `other`), stage, filed on, disposed on | One case before one forum. |
| **Party** | T | proceeding, name as in the cause title, role, rank number, side (`ours`, `opposite`, `other`), linked contact (optional), represented by the firm | A party to one proceeding. |
| **ProceedingRelation** | T | from proceeding, to proceeding, relation (`appeal_from`, `revision_of`, `review_of`, `transfer_of`, `execution_of`, `connected_with`) | P1. |
| **Court** | G | name, level (`supreme_court`, `high_court`, `district`, `tribunal`, `other`), state, bench location, active | Seeded reference list. |

### 1.3 Documents

| Entity | Own. | Key attributes | Notes |
|---|---|---|---|
| **Document** | T | matter, proceeding (optional), title, declared type, classification (`court_order`, `not_court_order`, `uncertain`, `unclassified`), classification source (`system`, `user`), document date (optional), current version, uploaded by, status (`active`, `removed`), removal details | The logical document. |
| **DocumentVersion** | T | document, version number, storage key, SHA-256 hash, size, media type, page count, uploaded by, uploaded at, version note, pipeline status, failed stage, detected languages, text quality (`good`, `degraded`, `unusable`), current flag | Immutable once stored. |
| **Page** | T | document version, page number, text, text source (`native`, `ocr`), OCR confidence, word positions, language | The text layer used for provenance. |

### 1.4 AI proposals and approval

| Entity | Own. | Key attributes | Notes |
|---|---|---|---|
| **ExtractionRun** | T | document version, pipeline version, model identifier, prompt version, schema version, started at, finished at, outcome (`succeeded`, `skipped`, `failed`), skip reason, structured output, trace identifier | One attempt to extract. Immutable. |
| **Proposal** | T | matter, document, document version, extraction run, selected proceeding, status (`pending_review`, `approved`, `rejected`, `discarded`), lock version, decided by, decided at, rejection reason | The unit of review. |
| **ProposalItem** | T | proposal, kind (`order_field`, `direction`, `next_hearing`, `task`), field key, AI value, normalised value, current value, value origin (`ai`, `human_edit`, `human_entered`), edited by, edited at, confidence band (`high`, `medium`, `low`), validation flags, decision (`pending`, `accepted`, `accepted_with_edit`, `rejected`), individually confirmed by and at | One reviewable value. |
| **SourceRef** | T | owner (a proposal item or a confirmed record), document version, page number, character range, quoted text, highlight rectangles, verified flag, linked by (`system`, `user`) | The link from a value to its place in the document. |
| **ApprovalRecord** | T | proposal, approver, approver's role at the time, approved at, snapshot of every item (AI value, final value, decision, confidence, flags, source references), conflict resolutions chosen, pipeline versions, identifiers of records created | Immutable. |

### 1.5 Confirmed records

| Entity | Own. | Key attributes | Notes |
|---|---|---|---|
| **Order** | T | matter, proceeding, document, source document version, court as written, bench, case number as written, CNR as written, parties as written, order date, hearing date, next listing text, summary, origin (`ai_approved`, `manual`), approval record, status (`active`, `superseded`), superseded by, supersession note, created by | Exists only after approval or manual entry. |
| **Direction** | T | order, sequence, text (verbatim), directed to, due date (optional), due text (optional, verbatim), status (`active`, `voided`) | An operative direction of the court. |
| **Hearing** | T | matter, proceeding, hearing date, time (optional), purpose, bench (optional), status (`scheduled`, `held`, `rescheduled`, `voided`), origin (`ai_approved`, `manual`), approval record, source order, rescheduled to, outcome note, created by | A listing of the proceeding. |
| **Task** | T | matter, proceeding (optional), title, description, due date (optional), assignee (optional), status (`open`, `done`, `voided`), origin (`ai_approved`, `manual`), approval record, direction (optional), created by, completed by and at | An action for the firm. |
| **MatterEvent** | T | matter, proceeding (optional), event date, type (`filing`, `note`, `other`), title, description, status (`active`, `voided`), created by | A manual entry that is not a hearing, order or task. |

### 1.6 Cross-cutting

| Entity | Own. | Key attributes | Notes |
|---|---|---|---|
| **AuditEvent** | T | occurred at, actor (user or system), actor's role, action, object type and identifier, matter (optional), outcome (`success`, `denied`, `failure`), reason, before and after values of structured fields, IP address, user agent, request identifier | Append-only. |
| **ModelCallTrace** | T | run, stage, model identifier, prompt version, token counts, latency, estimated cost, outcome, error class | Operational record. Carries identifiers, not document content. |

The **matter timeline** is not an entity. It is an ordered view over Orders, Hearings, Directions that have a due date, Tasks that have a due date, and MatterEvents (DR-TL-01).

---

## 2. Relationships and cardinalities

| Relationship | Cardinality | Mandatory side |
|---|---|---|
| Tenant — User | 1 to many | Every user has exactly one tenant. |
| Tenant — Matter | 1 to many | Every matter has exactly one tenant. |
| Matter — responsible advocate (User) | many to 1 | Every matter has exactly one. |
| Matter — MatterMembership — User | many to many | A matter has at least one active member. |
| Matter — MatterClient — Contact | many to many | A matter may have zero or more clients. At most one is primary. |
| Matter — Proceeding | 1 to many | A proceeding has exactly one matter. A matter may have none. |
| Proceeding — Party | 1 to many | A party has exactly one proceeding. |
| Party — Contact | many to 0..1 | Optional link. |
| Proceeding — Court | many to 0..1 | Optional. Court name as text is used when no reference entry fits. |
| Proceeding — Proceeding (ProceedingRelation) | many to many | Both in the same matter in the MVP **[A]**. |
| Matter — Document | 1 to many | A document has exactly one matter. |
| Proceeding — Document | 0..1 to many | Optional link, same matter. |
| Document — DocumentVersion | 1 to many | At least one version. Exactly one is current. |
| DocumentVersion — Page | 1 to many | After text extraction. |
| DocumentVersion — ExtractionRun | 1 to many | Zero or more runs. |
| ExtractionRun — Proposal | 1 to 0..1 | A successful run yields one proposal. |
| Document — Proposal | 1 to many | At most one is `pending_review` at a time. |
| Proposal — ProposalItem | 1 to many | |
| ProposalItem — SourceRef | 1 to many | Zero references is allowed but restricts what the reviewer can do (DR-AI-06). |
| Proposal — ApprovalRecord | 1 to 0..1 | Exists if and only if the proposal is `approved`. |
| Document — Order | 1 to 0..1 | At most one confirmed order per document. |
| Proceeding — Order | 1 to many | An order has exactly one proceeding in the MVP **[A][ADV-08]**. |
| Order — Direction | 1 to many | |
| Order — Order (superseded by) | many to 0..1 | Same matter. |
| Proceeding — Hearing | 1 to many | A hearing has exactly one proceeding. |
| Order — Hearing (source order) | 0..1 to many | The order that fixed the date. |
| Matter — Task | 1 to many | Optional proceeding and direction. |
| ApprovalRecord — Order, Hearing, Direction, Task | 1 to many | Mandatory for records whose origin is `ai_approved`. |
| Confirmed record — SourceRef | 1 to many | Copied from the approved proposal items. |

---

## 3. State models

### 3.1 Document version: pipeline status

```
queued → validating → scanning → extracting_text → classifying → extracting_fields → completed
            │            │              │               │                │
            ▼            ▼              └───────────────┴────────────────┴──→ failed (stage recorded, retryable or not)
         rejected    quarantined
```

- `rejected` and `quarantined` are terminal. A quarantined file cannot be viewed or downloaded.
- `extracting_fields` runs only for documents classified or declared as court orders.
- `completed` means the pipeline has finished. Whether there is something to review is given by the extraction outcome and the proposal.
- `failed` can return to the failed stage through retry (DR-DOC-09).

### 3.2 Extraction outcome (court orders only)

`succeeded` · `skipped` (reason: unsupported language, page limit, unusable text, multiple orders detected, user declined) · `failed`.

A skipped or failed extraction never blocks manual entry.

### 3.3 Proposal

```
pending_review ──→ approved      (at least one item accepted and applied)
      │──────────→ rejected      (nothing applied, reason recorded)
      └──────────→ discarded     (by the system: newer version uploaded, document removed, or re-extraction)
```

All three end states are terminal. A proposal is never reopened. Corrections after approval are made to the confirmed records (DR-TL-05).

### 3.4 Proposal item decision

`pending` → `accepted` | `accepted_with_edit` | `rejected`. Decisions can be changed while the proposal is `pending_review`.

### 3.5 Confirmed records

| Entity | States | Transitions |
|---|---|---|
| Order | `active`, `superseded` | `active` → `superseded` by a permitted user naming the superseding order. Reversible by the same roles. |
| Hearing | `scheduled`, `held`, `rescheduled`, `voided` | `scheduled` → `held`, `rescheduled` or `voided`. `held` → `voided` only as a correction. |
| Direction | `active`, `voided` | |
| Task | `open`, `done`, `voided` | `open` ↔ `done`. Either → `voided`. |
| MatterEvent | `active`, `voided` | |
| Matter | `open`, `closed` | `open` ↔ `closed`. |
| User | `invited`, `active`, `deactivated` | `invited` → `active`. `active` ↔ `deactivated`. |

Confirmed records are never physically deleted through the application. They are voided, and the history is kept.

---

## 4. Business rules

### 4.1 Tenant isolation

| ID | Rule |
|---|---|
| DR-TEN-01 | Every tenant-owned record carries its tenant identifier. The identifier is set from the authenticated session and never from request content. **[C]** |
| DR-TEN-02 | A record may reference only records of the same tenant. The only exception is global reference data (Court). |
| DR-TEN-03 | Every read and write is scoped to the caller's tenant by the application and, independently, by the database. Either control alone must be sufficient to prevent cross-tenant access. |
| DR-TEN-04 | Stored files, caches, queues, traces and logs are keyed or tagged by tenant. No cache entry is shared across tenants. |
| DR-TEN-05 | Background jobs carry the tenant and matter of the record they process and run under the same isolation as interactive requests. |
| DR-TEN-06 | Uniqueness rules are scoped to the tenant. No error message or behaviour reveals whether a value exists in another tenant. |
| DR-TEN-07 | Global reference data is read-only to tenants and contains no tenant information. |
| DR-TEN-08 | Platform staff have no standing access to tenant content. Any access needed for support follows a recorded, time-limited procedure agreed with the tenant (OQ-S5). |

### 4.2 Access and matter-level confidentiality

| ID | Rule |
|---|---|
| DR-ACC-01 | A user can read or change a matter's content only while they are an active member of that matter. This applies to every role. **[C]** |
| DR-ACC-02 | What a member may do is determined by their practice role, using the permission matrix in `PRD.md` section 5.2. |
| DR-ACC-03 | The firm administrator flag grants user and firm management. It grants no access to matter content. |
| DR-ACC-04 | A firm administrator can see a matter registry with reference, title, responsible advocate, status and team. For a `restricted` matter, the title and team are hidden from the registry. |
| DR-ACC-05 | Everything attached to a matter inherits its access rule: proceedings, parties, documents, pages, proposals, orders, hearings, directions, tasks, events and the matter's audit trail. |
| DR-ACC-06 | The existence of a matter is not revealed to non-members. Requests for a matter the user cannot access are answered as "not found". Duplicate warnings consider only matters the user can access. |
| DR-ACC-07 | A contact is visible to a user if it is linked, as client or party, to at least one matter the user can access, or if the user created it and it is not yet linked. |
| DR-ACC-08 | Team changes on a `standard` matter can be made by the responsible advocate or any Advocate/Partner member. On a `restricted` matter, only by the responsible advocate. |
| DR-ACC-09 | A firm administrator can change the responsible advocate or the team only through the administrative override: a reason is mandatory, the action is audited, and the responsible advocate and members are notified by email. (P1) |
| DR-ACC-10 | Access is checked at the time of each action. Removing a member takes effect immediately, including for sessions that are already open. |
| DR-ACC-11 | Search, lists, counts and notifications never include data from matters the user cannot access. |

### 4.3 Users and roles

| ID | Rule |
|---|---|
| DR-USR-01 | A user has one practice role, or none, and independently may be a firm administrator. A user with no practice role must be a firm administrator. |
| DR-USR-02 | A tenant always has at least one active firm administrator. |
| DR-USR-03 | Users are deactivated, never deleted, so that audit and approval records keep their attribution. |
| DR-USR-04 | A user cannot be deactivated while they are the responsible advocate of an open matter. The matter must be reassigned first. |
| DR-USR-05 | Deactivation ends all sessions at once. Memberships are kept as history and give no access. |
| DR-USR-06 | A role change takes effect on the user's next request. Past approvals stay valid and record the role held at the time. |
| DR-USR-07 | The responsible advocate must hold the Advocate/Partner role. If a role change would break this, the change is blocked until the matters are reassigned. |

### 4.4 Matters, clients and multiple advocates

| ID | Rule |
|---|---|
| DR-MAT-01 | A matter has exactly one responsible advocate at all times, and that person is always a member. |
| DR-MAT-02 | A matter may have any number of members of any practice role. Several advocates can work on one matter. **[C]** |
| DR-MAT-03 | The creator of a matter becomes a member. Any practice role may create a matter and must name the responsible advocate. **[A][ADV-12]** |
| DR-MAT-04 | The matter reference is unique within the tenant. It is generated by the system and can be overridden with the firm's own file number. |
| DR-MAT-05 | A matter may have several clients. At most one is marked primary. A contact can be a client in any number of matters. **[C]** |
| DR-MAT-06 | A matter may exist with no proceeding, for work before a case is filed. |
| DR-MAT-07 | A `closed` matter is read-only. An Advocate/Partner member can reopen it. A matter with a proposal in `pending_review` cannot be closed. |
| DR-MAT-08 | Removing a member does not remove their past contributions or their name from history. |
| DR-MAT-09 | The last Advocate/Partner member cannot be removed from a matter. |

### 4.5 Proceedings and parties

| ID | Rule |
|---|---|
| DR-PRC-01 | A matter may have several proceedings. Each proceeding belongs to exactly one matter. **[C]** |
| DR-PRC-02 | A proceeding needs a court (reference entry or text) and at least one identifier: case number with year, filing or diary number, or CNR. This allows cases that are filed but not yet registered. |
| DR-PRC-03 | A CNR, when present, must match the expected format (16 letters and digits **[V]**) and is unique within the matter. It is not required to be unique across the tenant (DR-ACC-06). |
| DR-PRC-04 | A proceeding has any number of parties. Each party belongs to exactly one proceeding and records the name as written in the cause title. **[C]** |
| DR-PRC-05 | A party may be linked to a contact. A party marked as represented by the firm should be linked to a contact that is a client of the matter. This is advisory and produces a warning, not an error. |
| DR-PRC-06 | Party names extracted from an order are never used to change the proceeding's parties automatically. |
| DR-PRC-07 | A relation between proceedings cannot link a proceeding to itself, and both must be in the same matter in the MVP. **[A]** |
| DR-PRC-08 | A proceeding with orders, hearings or documents cannot be deleted. It can be marked `disposed` or `other`. |

### 4.6 Documents: ownership, sharing and versioning

| ID | Rule |
|---|---|
| DR-DOC-01 | A document belongs to one matter and to the tenant. It does not belong to the person who uploaded it. The uploader is recorded. |
| DR-DOC-02 | A document is shared with the members of its matter and with nobody else. The MVP has no sharing outside the matter, no external links and no cross-matter linking. A document needed in two matters is uploaded to each. |
| DR-DOC-03 | A document may be linked to one proceeding of its matter. The link is optional at upload and mandatory before an order is approved. |
| DR-DOC-04 | The stored file of a version is never changed. Original bytes are preserved exactly, including any digital signature. |
| DR-DOC-05 | A corrected or better copy of the same document is added as a new version. Version numbers increase by one. Exactly one version is current. Earlier versions remain viewable. |
| DR-DOC-06 | Each version is processed independently. Source references always point to a specific version and remain valid after newer versions are added. |
| DR-DOC-07 | Uploading a new version discards any proposal in `pending_review` for that document. The new version then goes through the pipeline. |
| DR-DOC-08 | If the document already has a confirmed order, a new version does not change the order. The user is told a newer version exists and can re-review (P1) or correct the records (DR-TL-05). |
| DR-DOC-09 | A failed version can be retried. Retrying resumes from the failed stage and does not create a new version. |
| DR-DOC-10 | Removing a document (P1) hides it from the matter, needs a reason, and is done by an Advocate/Partner member. A document that has a confirmed order cannot be removed until the order's hearings, directions and tasks are voided. Stored content is purged after the retention window in NFR-RET-02. |
| DR-DOC-11 | The same file uploaded twice to one matter is detected by its hash and the user is warned (P1). Detection never looks outside the matter. |
| DR-DOC-12 | A file that fails validation or malware scanning is never made available for viewing, download or AI processing. |

### 4.7 AI-generated proposals and approval records

| ID | Rule |
|---|---|
| DR-AI-01 | AI output is stored as a proposal. It has no effect on the matter until approved. **[C]** |
| DR-AI-02 | A proposal is approved or rejected, and its items are accepted or rejected, only by a member who holds the Advocate/Partner role, or the Associate role where the firm's policy allows it. A clerk cannot decide items, approve or reject. **[C][ADV-01]** |
| DR-AI-03 | Any member may edit proposal items before approval. Each edit records who made it. The approver sees which values came from the AI and which were edited, and by whom. |
| DR-AI-04 | The AI's original value is kept unchanged next to the reviewed value. |
| DR-AI-05 | Date-bearing items are: order date, hearing date, next hearing date, direction due date and task due date. Each must be confirmed individually by a person who can approve. They are never included in a bulk action. **[C]** |
| DR-AI-06 | An item whose source reference is missing or fails verification cannot be accepted as it stands. The reviewer must reject it, link a source (P1), or replace the value, in which case its origin becomes `human_entered`. |
| DR-AI-07 | An item with a blocking validation flag cannot be accepted until it is edited. An item with a warning flag can be accepted only by individual confirmation. |
| DR-AI-08 | The system proposes a hearing only when the order states a specific calendar date. Wording such as "list after four weeks" is recorded verbatim as next listing text and creates no hearing. **[ADV-06]** |
| DR-AI-09 | The system does not calculate a due date from a relative period. It records the period verbatim. A due date is proposed only when the order states a calendar date. **[C][ADV-05]** |
| DR-AI-10 | "Not found in the document" is a valid result for any field. The system does not fill a field by inference from other fields or from the matter. |
| DR-AI-11 | Approval requires: every item decided, a proceeding selected, every detected conflict resolved by the approver, and a proposal that has not changed since the approver loaded it. |
| DR-AI-12 | Approval is applied as one unit. Either every accepted item becomes a confirmed record and the approval record is written, or nothing changes. |
| DR-AI-13 | Every confirmed record created from a proposal references the approval record. The approval record is immutable and holds the AI values, the final values, the decisions, the source references, the confidence and flags shown, and who approved and when. |
| DR-AI-14 | Rejection needs a reason. A rejected proposal creates no confirmed records. The document remains available for manual entry. |
| DR-AI-15 | At most one proposal per document is in `pending_review`. |
| DR-AI-16 | The model identifier, prompt version, schema version and pipeline version are recorded for every extraction run and carried into the approval record. |
| DR-AI-17 | Document content is treated as data. Nothing written inside a document can change what the pipeline does, who may see the result or which records are created. |
| DR-AI-18 | Confidence is shown as a band. A value cannot be `high` unless its source reference is verified and it has no validation flag. The rule for each band is fixed and documented (`PRD.md` section 6.6). |
| DR-AI-19 | The person who uploaded an order may also approve it if their role allows. No second person is required. **[A][ADV-01]** |

### 4.8 Orders and superseded orders

| ID | Rule |
|---|---|
| DR-ORD-01 | An Order record exists only after a proposal is approved or after manual entry. |
| DR-ORD-02 | An order belongs to one proceeding and one document. A document has at most one confirmed order. |
| DR-ORD-03 | Values of the order as written (court, case number, CNR, parties) are stored on the order. They do not overwrite the proceeding. |
| DR-ORD-04 | Human-entered data takes effect when entered and is attributed to its author. Manual order entry is open to any member. **[A][ADV-02]** |
| DR-ORD-05 | **Corrected copy of the same order.** Handled as a new document version (DR-DOC-05 to 08). |
| DR-ORD-06 | **Later order that recalls, modifies or replaces an earlier one.** A user who can approve marks the earlier order `superseded` and names the later order. A note can describe a partial modification. (P1) **[ADV-07]** |
| DR-ORD-07 | Marking an order superseded changes nothing else automatically. The system lists the scheduled hearings, active directions and open tasks that came from it, and the user decides for each whether to void or keep it. |
| DR-ORD-08 | An order cannot supersede itself, and supersession cannot form a loop. Both orders are in the same matter. They may be in different proceedings, for example when an appellate court sets aside an order. |
| DR-ORD-09 | A superseded order stays on the timeline, marked as superseded, with a link to the order that superseded it. |
| DR-ORD-10 | If a document appears to contain more than one order, extraction is skipped and the user is told why. **[ADV-10]** |

### 4.9 Timeline, hearings and tasks

| ID | Rule |
|---|---|
| DR-TL-01 | The timeline shows confirmed records only. Proposals never appear on it. A matter can show a count of orders awaiting review, without their contents. **[C]** |
| DR-TL-02 | Every timeline entry shows its origin (`ai_approved` or `manual`), who approved or entered it, and when. Entries from an order link to their source location. |
| DR-TL-03 | A hearing belongs to one proceeding. Two hearings of the same proceeding on the same date are not created by approval. The existing one is linked. |
| DR-TL-04 | When an approved next hearing date differs from an existing scheduled hearing of the same proceeding, the approver chooses: mark the existing hearing `rescheduled`, keep both, or reject the new date. The system never chooses. |
| DR-TL-05 | Confirmed records are corrected by editing or voiding, with the previous values kept in the audit trail. Records of origin `ai_approved` can be corrected only by users who can approve. Manual records can be corrected by their author or by users who can approve. |
| DR-TL-06 | Any member may add a manual hearing, event or task. |
| DR-TL-07 | A task may have no due date. A task created from a direction keeps its link to the direction and the order. |
| DR-TL-08 | A hearing date in the past is allowed. A scheduled hearing whose date has passed is shown as needing an outcome. |
| DR-TL-09 | Hearing dates are calendar dates without a time zone. Timestamps are stored in UTC and shown in the tenant's time zone. |

### 4.10 Audit

| ID | Rule |
|---|---|
| DR-AUD-01 | Audit events are written with the change they describe. A change that cannot be audited does not happen. |
| DR-AUD-02 | Audit events and approval records cannot be changed or deleted through the application. |
| DR-AUD-03 | Audit events hold identifiers and structured field values. They do not hold document text. |
| DR-AUD-04 | Denied access attempts are audited. |
| DR-AUD-05 | Audit visibility follows matter access. A firm administrator sees events for the whole firm, with the titles of restricted matters hidden. |

---

## 5. Integrity constraints

The brief asks which relationships need database-level integrity. The principle: a rule is enforced in the database when breaking it would cross a tenant boundary, let unapproved AI output into the confirmed record, or corrupt history. Rules that depend on changeable facts, such as a user's current role, are enforced in the application and tested.

### 5.1 Enforced in the database

| ID | Constraint | Protects |
|---|---|---|
| IC-01 | Tenant identifier is mandatory on every tenant-owned record. | DR-TEN-01 |
| IC-02 | Every reference between tenant-owned records includes the tenant, so a record cannot point to a parent in another tenant. | DR-TEN-02 |
| IC-03 | Row-level access policies restrict every tenant-owned table to the session's tenant. | DR-TEN-03 |
| IC-04 | Matter requires a responsible advocate who is a user of the same tenant. | DR-MAT-01 |
| IC-05 | Matter reference is unique within the tenant. | DR-MAT-04 |
| IC-06 | One active membership per matter and user. | DR-ACC-01 |
| IC-07 | One client link per matter and contact. At most one primary client per matter. | DR-MAT-05 |
| IC-08 | Proceeding requires a matter. CNR is unique within a matter when present. | DR-PRC-01, 03 |
| IC-09 | Party requires a proceeding. An optional contact must be in the same tenant. | DR-PRC-04 |
| IC-10 | A proceeding relation cannot reference the same proceeding on both sides. Both sides are in the same matter. | DR-PRC-07 |
| IC-11 | Document requires a matter. An optional proceeding must belong to the same matter. | DR-DOC-01, 03 |
| IC-12 | Version number is unique within a document. Exactly one current version per document. Hash is mandatory. | DR-DOC-05 |
| IC-13 | Stored versions and pages cannot be updated except for pipeline status fields. | DR-DOC-04 |
| IC-14 | Extraction run requires a document version. A proposal references exactly one run, and a run has at most one proposal. | DR-AI-01 |
| IC-15 | At most one `pending_review` proposal per document. | DR-AI-15 |
| IC-16 | An approval record requires a proposal. At most one approval record per proposal. | DR-AI-13 |
| IC-17 | Approval records and audit events accept inserts only. | DR-AI-13, DR-AUD-02 |
| IC-18 | An Order, Hearing, Direction or Task whose origin is `ai_approved` must reference an approval record. One whose origin is `manual` must record its author. | DR-AI-13, DR-TL-02 |
| IC-19 | At most one Order per document. Order requires a proceeding in the same matter and a source document version of that document. | DR-ORD-02 |
| IC-20 | An order cannot name itself as its superseding order. The superseding order is in the same matter. | DR-ORD-08 |
| IC-21 | Hearing requires a proceeding in the same matter. At most one non-voided hearing per proceeding and date. | DR-TL-03 |
| IC-22 | A source reference requires a document version of the same matter as its owner. | DR-DOC-06 |
| IC-23 | Confirmed records and documents are protected from cascading deletion. Removing a parent is refused while children exist. | Section 3.5 |
| IC-24 | Status fields accept only the values listed in section 3. | Section 3 |
| IC-25 | User email is unique. Practice role `none` requires the administrator flag. | DR-USR-01 |

### 5.2 Enforced in the application, with automated tests

| Rule | Why not in the database |
|---|---|
| The responsible advocate holds the Advocate/Partner role (DR-USR-07). | Depends on a role that can change. |
| At least one active firm administrator (DR-USR-02). | Needs a count across rows at the time of change. |
| The last Advocate/Partner member cannot be removed (DR-MAT-09). | Same. |
| Only permitted roles approve, reject, correct or supersede (DR-AI-02, DR-TL-05). | Depends on role, membership and firm policy at the time of the action. |
| Date-bearing items are individually confirmed before approval (DR-AI-05). | Workflow rule across items. |
| Unverified or flagged items cannot be accepted as they stand (DR-AI-06, 07). | Depends on verification results. |
| Conflicts are resolved before approval (DR-AI-11). | Depends on the state of other records. |
| Supersession does not form a loop (DR-ORD-08). | Needs traversal. |
| A closed matter is read-only (DR-MAT-07). | Cross-entity rule. |
| Source reference page and character range fall inside the document version (DR-DOC-06). | Needs the page content. |

Approval (DR-AI-12) must run as a single database transaction so that the application-level checks and the database constraints succeed or fail together.

---

## 6. Rules that depend on advocate input

These rules are written with a default so that design can proceed. Each may change after interviews.

| Rule | Default taken | Question |
|---|---|---|
| DR-AI-02, DR-AI-19 | Advocate/Partner and Associate may approve. One person is enough. | ADV-01 |
| DR-ORD-04, DR-TL-06 | Any member may enter data manually without a second check. | ADV-02 |
| DR-AI-09 | No calculation from relative periods. | ADV-05 |
| DR-AI-08 | No hearing is created without a specific date. | ADV-06 |
| DR-ORD-06, 07 | Supersession is marked by a person and does not cascade. | ADV-07 |
| Order to proceeding is many to one | One proceeding per order. | ADV-08 |
| DR-ORD-10 | One order per document. | ADV-10 |
| DR-MAT-03 | Any practice role may create a matter. | ADV-12 |
| DR-ACC-01 | Membership is always explicit. No firm-wide matters. | ADV-13 |
