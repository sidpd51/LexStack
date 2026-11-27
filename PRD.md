# Product Requirements Document — Court Order Intelligence MVP

## 0. Document control

| | |
|---|---|
| Product | Legal AI Operating System for India |
| Release | MVP: Court Order Intelligence |
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Basis | The product and architecture discovery proposal. This PRD narrows its MVP and does not redesign it. |

**Document set**

| Document | Holds |
|---|---|
| `PRD.md` (this document) | Summary, goals, roles and permissions, the workflow in detail, non-functional requirements, risks, consistency review |
| `MVP_SCOPE.md` | What is in and out, priorities, limits, delivery sequence |
| `FUNCTIONAL_REQUIREMENTS.md` | 72 features, each with description, priority, dependencies and failure scenarios |
| `USER_STORIES.md` | One story per feature, by role |
| `ACCEPTANCE_CRITERIA.md` | Testable criteria per feature, end-to-end scenarios, release gate |
| `DOMAIN_RULES.md` | Entities, relationships, state models, business rules, integrity constraints |
| `OPEN_QUESTIONS.md` | Decisions needing advocates, other open questions, facts to verify |

**Tags used throughout**

| Tag | Meaning |
|---|---|
| **[C]** | Confirmed requirement from the product brief or the PRD brief |
| **[A]** | Assumption by the author, not confirmed |
| **[P]** | Provisional number, to be replaced by a measured or agreed value |
| **[V]** | Fact about Indian courts, law or vendors that must be verified |
| **[ADV-nn]** | Decision needing practising advocates (`OPEN_QUESTIONS.md` section 2) |

No application code, schema or scaffold is included in this document set.

---

## 1. Executive summary

**What is being built.** A matter-centric workspace for Indian litigation practices in which an advocate uploads a court order, the system reads it, and the advocate checks the result against the order before anything is added to the matter's timeline.

**Who it is for.** Litigation advocates and small to medium litigation practices in India: advocates and partners, associates, clerks and the firm's administrator. **[C]**

**The one workflow.** Upload a court order → extract information → generate structured insights → advocate reviews → advocate approves → update the matter timeline. **[C]**

**The rule that shapes the design.** AI output is a proposal. It becomes part of the matter only through a recorded approval by an advocate, and every date is confirmed individually against its highlighted source. The system never silently creates a hearing date or a due date. **[C]**

**Size.** 72 features in 13 areas: 53 at P0, 16 at P1 and 3 at P2. The P0 set is the minimum for a pilot with real client documents.

**What is deliberately left out.** Legal research, drafting, limitation computation, court filing, client communication, autonomous agents, reminders and calendar sync. The agent-framework choice from discovery is not needed for this MVP, because the pipeline is a fixed sequence.

**What must happen before building can be trusted.** Three things have long lead times and start first: collecting and labelling real orders for evaluation, a text-recognition bake-off on those orders, and interviews with practising advocates to settle 20 decisions, of which six change P0 behaviour.

**Biggest risks.** Text recognition on real scanned and Hindi orders. Order formats the MVP excludes, such as running order sheets, which may be common in district courts. Review effort that is high enough to push users to click through. Each has a mitigation in section 11.

---

## 2. Background and problem

The discovery proposal identified hearing-cycle work as the wedge for Indian litigation practices. After each hearing someone reads the order, works out the next date and what the court directed, and copies that into a diary, a spreadsheet or a message. The step is repetitive and done under time pressure, and an error in it leads to a missed hearing or a missed compliance date.

This MVP automates the reading and keeps the advocate's judgement. It is valuable only if three things hold together:

1. The extraction is accurate enough to save time.
2. Checking it against the order is faster than reading the order unaided.
3. Nothing wrong gets into the record without a person having decided it.

The MVP is designed to test all three with real firms.

All statements about how advocates work are **[A]** until confirmed by interviews (`OPEN_QUESTIONS.md` section 8).

---

## 3. Goals, non-goals and success measures

### 3.1 Goals

The MVP must demonstrate that an advocate can **[C]**:

1. Create and manage a matter.
2. Associate clients and proceedings with that matter.
3. Upload court orders and related documents.
4. Have documents processed asynchronously.
5. Have important information extracted using AI.
6. View the extracted information alongside its original source.
7. Review, edit, accept or reject AI-generated information.
8. Have the matter timeline updated only after approval.
9. Rely on an audit trail of important operations.

Engineering goals carried over from discovery **[C]**: tenant isolation from day one, matter-level access control, provenance as a first-class concept, a model-provider abstraction, and an evaluation harness.

### 3.2 Non-goals

Listed in section 12 and in `MVP_SCOPE.md` sections 7 and 8.

### 3.3 Success measures for the pilot

All values are **[P]** and need agreement with the product owner (OQ-P4, OQ-P5).

| Measure | Provisional target | Source of data |
|---|---|---|
| Review effort: median time from opening a proposal to approving it | 3 minutes or less | Review-outcome signals (FR-OBS-03) |
| Share of English court orders that reach approval through the AI path, not manual entry | 80% or more | Extraction outcomes |
| Share of next-hearing-date items accepted as they stood | 90% or more | Review-outcome signals |
| Approved dates later corrected | Under 1% | Post-approval corrections |
| AI-origin records without an approval record | 0 | Database check (NFR-AUD-05) |
| Cross-tenant or cross-matter exposure incidents | 0 | Incident log |
| Weekly active share of invited users by the fourth week | 60% or more | Usage data |
| Orders uploaded per pilot firm per week | 10 or more | Usage data |

---

## 4. Confirmed requirements and assumptions

### 4.1 Confirmed by the briefs

| # | Requirement |
|---|---|
| C1 | Target: litigation advocates and small to medium litigation practices in India. |
| C2 | A matter-centric workspace with AI capabilities. |
| C3 | One MVP workflow: Court Order Intelligence, as stated in section 1. |
| C4 | The nine objectives in section 3.1. |
| C5 | Four roles: firm administrator, advocate or partner, associate or junior advocate, clerk or paralegal. Not every role can access every matter. |
| C6 | Inputs: PDF court orders, scanned court orders, potentially in Hindi or English. |
| C7 | Processing: file validation, malware scanning, OCR, language detection, classification, structured extraction, field validation, provenance association. |
| C8 | Extracted information: court name, bench, case number, CNR when present, parties, order date, hearing date, operative directions, next hearing date, tasks or actions, page and text references. |
| C9 | Outputs: structured JSON, human-readable summary, source references, confidence indicators, review status. |
| C10 | Never silently create a hearing date or deadline from an uncertain extraction. Every extracted field can be reviewed against the original document. |
| C11 | The domain model must handle: several proceedings per matter, several clients per matter, several parties per proceeding, several advocates per matter, document ownership and sharing, versioning, superseded orders, matter-level confidentiality, tenant isolation, AI proposals and approval records. |
| C12 | The exclusions in section 12. |
| C13 | No autonomous legal decisions. Outputs are traceable to sources and subject to professional review. |
| C14 | Modular monolith with background workers. The model is never treated as a trusted component. Not tied to one model provider. |
| C15 | Achievable by a small engineering team. |

### 4.2 Assumptions made in this document set

| # | Assumption | Where it matters | Question |
|---|---|---|---|
| A1 | Pilot firms are provisioned by the operator. No public sign-up or billing. | FR-AUTH-01 | OQ-P6 |
| A2 | A user belongs to one firm. | Domain model | — |
| A3 | A second factor is required for every user, by authenticator app. | FR-AUTH-03 | OQ-S3 |
| A4 | Firm administrators get no access to matter content by virtue of that role. | Section 5.2 | ADV-13 |
| A5 | Access to a matter is always by explicit membership. There are no firm-wide matters. | DR-ACC-01 | ADV-13 |
| A6 | Advocate/Partner and Associate can approve. One approver is enough. Clerks cannot. | Section 5.2 | ADV-01 |
| A7 | Data entered by hand takes effect immediately and is attributed to its author. | FR-ORD-07, FR-TL-02 | ADV-02 |
| A8 | One order per document, and one proceeding per order. | DR-ORD-02, DR-ORD-10 | ADV-08, ADV-10 |
| A9 | English first. Hindi recognition at P0, Hindi extraction at P1 behind an accuracy gate. | FR-ORD-08 | ADV-10 |
| A10 | No date is calculated from a relative period. No hearing is created without a specific date. | DR-AI-08, DR-AI-09 | ADV-05, ADV-06 |
| A11 | The summary is in English and is composed from the extracted items. | FR-ORD-06 | ADV-09, ADV-20 |
| A12 | Hosting in an Indian region. | NFR-SEC | OQ-S1 |
| A13 | The court reference list covers the Supreme Court, High Courts and selected tribunals. Other courts are typed. | FR-PRC-02 | OQ-D4 |
| A14 | Review must work in a phone browser as well as on a desktop. | FR-PROV-02 | OQ-P3 |
| A15 | Every numeric target in section 8 is provisional. | Section 8 | OQ-E6, OQ-E8, OQ-D7 |

---

## 5. Users, roles and permissions

### 5.1 Roles

Each user has **one practice role** (or none) and, independently, may be a **firm administrator**. A sole practitioner is typically an Advocate/Partner who is also the administrator.

| Role | Who they are | Core purpose in the MVP |
|---|---|---|
| **Firm administrator** | The person who manages the firm's account | Users, roles and firm settings. No access to matter content through this role. |
| **Advocate / Partner** | An enrolled advocate who leads matters | Owns matters, decides who works on them, reviews and approves AI proposals. |
| **Associate / Junior Advocate** | An enrolled advocate working under a senior | Prepares matters, reviews and, where the firm allows, approves. |
| **Clerk / Paralegal** | Non-advocate support staff | Opens files, enters data, uploads documents, prepares reviews. Cannot approve. |

Two terms are used in the matrix:

- **Member**: an active member of the matter's team. Every matter capability below requires membership. **[C]**
- **Approver**: a member who is an Advocate/Partner, or an Associate where the firm's policy allows it (default: allowed **[A][ADV-01]**).

### 5.2 Permission matrix

`✓` allowed · `—` not allowed · `M` only as a member of the matter · `policy` allowed if the firm's approval policy permits.

**Firm-level capabilities**

| Capability | Administrator | Advocate / Partner | Associate | Clerk |
|---|---|---|---|---|
| Manage firm profile and settings (P1) | ✓ | — | — | — |
| Invite users, change roles, deactivate and reactivate | ✓ | — | — | — |
| Reset a user's second factor | ✓ | — | — | — |
| See the matter registry, without content | ✓ | — | — | — |
| Read and export the firm-wide audit log (P1) | ✓ | — | — | — |
| Administrative override on a matter, with reason (P1) | ✓ | — | — | — |
| Create a matter | — | ✓ | ✓ | ✓ |

**Matter-level capabilities**

| Capability | Advocate / Partner | Associate | Clerk |
|---|---|---|---|
| Read the matter and everything in it | M | M | M |
| Edit matter details, clients, parties and proceedings | M | M | M |
| Change responsible advocate or confidentiality; close and reopen | M | — | — |
| Manage the matter team | M | — | — |
| Upload documents and new versions | M | M | M |
| Read and download documents | M | M | M |
| Remove or restore a document (P1) | M | — | — |
| Change classification; retry or reprocess a document | M | M | M |
| Edit proposed values; add an item the AI missed | M | M | M |
| Accept or reject items; confirm dates; approve or reject a proposal | M | M, policy | — |
| Enter an order, hearing, event or task by hand | M | M | M |
| Correct or void AI-approved records; mark an order superseded | M | M, policy | — |
| Correct or void manual records | M | M, policy, or as author | As author |
| Create, assign and complete tasks | M | M | M |
| Read the matter's activity trail (P1) | M | — | — |
| Export the timeline (P2) | M | M | M |

Notes:

1. A firm administrator who also holds a practice role has that role's matter capabilities on matters where they are a member, like anyone else.
2. On a `restricted` matter (P1), only the responsible advocate manages the team and changes the confidentiality level.
3. Anything not listed is denied (FR-FIRM-03).
4. The difference between the "approve" row and the "enter by hand" row is deliberate. The control is on AI output entering the record. A person who types a value is accountable for it and is named on it. Whether hand-entered dates from clerks need an advocate's check is **[ADV-02]**.

### 5.3 Workflows by role

All **[A]**.

**Firm administrator**
1. Accepts the invitation sent at provisioning and enrols a second factor.
2. Invites colleagues and assigns each a practice role.
3. Deactivates leavers. The system blocks this until the leaver's matters are reassigned.
4. Uses the matter registry to see which matters exist and who is responsible, without opening them.
5. Sets the approval policy (P1) and, where the normal route is unavailable, reassigns an orphaned matter with a recorded reason (P1).

**Advocate / Partner**
1. Is named responsible advocate on a matter, or opens one.
2. Chooses the team.
3. Opens the review queue. For each order: reads the summary, checks each value against the highlighted source, confirms each date, resolves any clash with existing dates, selects the proceeding and approves, or rejects with a reason.
4. Uses the timeline before a hearing, opening the source of any entry.
5. Corrects or voids an entry found to be wrong. Marks an order superseded when a later order replaces it (P1).

**Associate / Junior Advocate**
1. Opens matters, adds clients, proceedings and parties.
2. Uploads orders and related documents, and new versions.
3. Reviews proposals. Approves where the firm's policy allows. Otherwise corrects values and leaves the decision to the advocate.
4. Enters orders by hand when extraction is unavailable.
5. Works the tasks that come out of approved orders.

**Clerk / Paralegal**
1. Opens matters and enters clients, proceedings and parties from the papers.
2. Uploads the day's orders, usually several at once, and watches their processing status.
3. Fixes upload problems: wrong file type, password-protected file, failed processing.
4. Prepares reviews by correcting extracted values. Cannot accept, confirm dates, approve or reject.
5. Adds hearing dates by hand when a matter was adjourned without an order. Completes assigned tasks.

---

## 6. Court Order Intelligence workflow

### 6.1 Overview

```
 Member uploads            Background pipeline                       Review                    Matter
┌───────────────┐  ┌──────────────────────────────────────┐  ┌────────────────────┐  ┌──────────────────┐
│ PDF or scan   │→ │ validate → scan → text/OCR → language │→ │ proposal in queue  │→ │ order, hearings, │
│ to a matter   │  │ → classify → extract → check → link   │  │ values beside      │  │ directions,      │
│               │  │   to sources                          │  │ highlighted source │  │ tasks on the     │
└───────────────┘  └──────────────────────────────────────┘  │ approver decides   │  │ timeline         │
                          │ rejected / quarantined /          └────────────────────┘  └──────────────────┘
                          │ skipped / failed                        │ rejected               ▲
                          ▼                                         ▼                        │
                   user is told why ───────────────→ manual entry by a member ───────────────┘
```

Three properties hold at every step:

1. **Nothing from the AI reaches the timeline without approval.** **[C]**
2. **Every value can be checked against the place it came from.** **[C]**
3. **Every outcome is visible.** A document is never silently dropped, and a field that is absent is reported as absent.

### 6.2 Inputs

| Input | MVP position |
|---|---|
| PDF court order with a text layer | P0 |
| Scanned court order as PDF | P0 |
| Photograph of an order as JPEG or PNG | P1 (FR-DOC-02) |
| English | P0 |
| Hindi in Devanagari | Recognition and detection at P0. Extraction at P1 behind the accuracy gate (FR-ORD-08). |
| Related documents that are not orders | Stored, scanned, text-recognised and classified. Not extracted. |

Limits are in `MVP_SCOPE.md` section 5.

### 6.3 Processing stages

| # | Stage | What happens | Result | If it does not succeed |
|---|---|---|---|---|
| 1 | **Upload** | The file is stored unchanged and its hash recorded. The upload is acknowledged only after that. | Document and version exist, status `queued`. | Nothing is created. The user retries. |
| 2 | **File validation** | Real type, size, page count, password protection and readability are checked, in an isolated environment. | Status moves on. | `rejected`, with the specific reason. |
| 3 | **Malware scanning** | The file is scanned before anyone can open it and before any AI step. | File becomes readable and downloadable. | `quarantined`. Uploader and administrators are informed. |
| 4 | **Text and OCR** | For each page, the PDF's own text is used if reliable, otherwise the page is recognised. Word positions are kept. Quality is graded `good`, `degraded` or `unusable`. | Text layer with positions for every page. | `unusable` → extraction skipped. Service fault → retry, then `failed`. |
| 5 | **Language detection** | Language is detected per page and for the document. | English, Hindi, other or mixed. | Unsupported or disabled language → extraction skipped with the reason. |
| 6 | **Classification** | The document is classified as court order, not a court order, or uncertain. A document that seems to hold several orders is flagged. The user's declaration prevails. | Classification shown on the document. | Uncertain → the user is asked. Several orders → extraction skipped. |
| 7 | **Structured extraction** | For court orders, the fields in 6.4 are extracted from the document text only. Each value carries its location. Absent fields are reported as not found. | Structured output in a versioned format. | Invalid output → retry, then `failed`. Over the page limit → skipped. |
| 8 | **Field validation** | Values are normalised and checked by the rules in 6.5. | Blocker and warning flags on items. | Flags never stop the pipeline. They constrain review. |
| 9 | **Provenance association** | Each source reference is verified against the page text. | Verified or unverified marker on every reference. | Unverified values are low confidence and cannot be accepted as they stand. |
| 10 | **Proposal** | Bands (6.6) are computed, the summary is composed, the likely proceeding is suggested, and a proposal is created. | Review status `pending_review`. The order appears in the review queue. | — |

Every stage is recorded with its timing and outcome (FR-OBS-01). Temporary faults are retried automatically (FR-PIPE-06). At any terminal state other than a proposal, manual entry is offered (FR-ORD-07).

### 6.4 Extracted information

| Field | How many | Captured as | Date-bearing | Notes |
|---|---|---|---|---|
| Court name | 1 | As written, plus the matched reference entry if any | | |
| Bench | 0 or 1 | Judges' names as written | | **[ADV-19]** |
| Case number | 1 or more | As written, plus parsed type, number and year | | An order may list several case numbers. The one matching the proceeding is identified (FR-ORD-05). |
| CNR | 0 or 1 | As written | | Only when present in the order. |
| Parties | 1 or more | Name and role as written in the cause title | | Captured as written, including "& Ors.". **[ADV-14]** |
| Order date | 1 | As written, plus normalised date | Yes | |
| Hearing date | 0 or 1 | As written, plus normalised date | Yes | The date of the hearing at which the order was made, when the order states it. Not assumed equal to the order date. The reviewer can set it equal in one action. **[ADV-04]** |
| Operative directions | 0 or more | Verbatim text, who is directed, due date if a calendar date is stated, otherwise the period as written | Due date: yes | **[ADV-03]** |
| Next hearing date | 0 or 1 | Normalised date, optional time, purpose as written | Yes | Only when a specific calendar date is stated. |
| Next listing text | 0 or 1 | Verbatim | | Used when no specific date is given, for example "list after four weeks". **[ADV-06]** |
| Tasks or actions | 0 or more | Short title, description, the direction it comes from, due date if a calendar date is stated | Due date: yes | Suggested for directions that require an action. **[ADV-11]** |
| Page and text references | 1 or more per value | Version, page, character range, quoted text, highlight rectangles | | Section 6.7 and FR-PROV-01. |

Not extracted in the MVP: reasoning, findings, citations, costs as a separate field, and whether the order disposes of the case. The reviewer updates the proceeding's status by hand.

### 6.5 Validation rules

A **blocker** means the item cannot be accepted until a person edits it. A **warning** means it can be accepted only by individual confirmation. The system never changes a value to satisfy a rule.

| Rule | Check | Severity |
|---|---|---|
| V1 | Order date is a real calendar date, not later than the upload date and not before 1950. | Blocker |
| V2 | Next hearing date is on or after the order date. | Blocker |
| V3 | A date has no year or a two-digit year. | Warning |
| V4 | A date is in a non-Gregorian calendar or cannot be read as a date. | Blocker |
| V5 | Next hearing date falls on a Sunday **[V]**. | Warning |
| V6 | Next hearing date is more than 12 months after the order date **[P]**. | Warning |
| V7 | The order gives more than one possible next hearing date. | Blocker until the reviewer chooses |
| V8 | Case number cannot be parsed, or its year is before 1950 or after the current year. | Warning |
| V9 | CNR is not in the expected format **[V]**. | Warning |
| V10 | Court name matches no reference entry. | Warning |
| V11 | Case number, CNR or court does not match the selected proceeding. | Warning |
| V12 | The quoted source text is not found at the cited location. | Source unverified |
| V13 | A date or number does not appear in the text it cites. | Source unverified |
| V14 | A direction's due date is earlier than the order date. | Blocker |
| V15 | Hearing date is later than the order date. | Warning |

Dates are read day-first, following Indian usage **[V]**.

### 6.6 Confidence bands

Bands are computed by fixed rules, not taken from the model's own score. Each band is shown with its reasons.

| Band | Rule |
|---|---|
| **High** | All of: the source is verified (V12, V13). No validation flag. The source text is the PDF's own text, or recognised text above the upper confidence threshold on a page graded `good`. Where a cross-check with the proceeding exists, it agrees. |
| **Low** | Any of: the source is unverified or missing. A blocker is present. Recognition confidence is below the lower threshold. The model reported alternatives or uncertainty. |
| **Medium** | Everything else. |

Thresholds are set from the golden set so that NFR-AI-04 holds (OQ-D5).

**Bands direct attention. They do not grant permission.** A `high` date still needs individual confirmation, and nothing is applied without approval whatever its band.

### 6.7 Outputs

| Output [C] | Form |
|---|---|
| **Structured JSON** | One versioned structure per extraction run, holding every field in 6.4 with its value or "not found", normalised form, flags, band and source references. Kept unchanged as the AI's original output. |
| **Human-readable summary** | A few plain sentences composed from the extracted items: when the order was made, what was directed, when the case is next listed, what needs doing. Labelled as AI-generated. Rebuilt from approved values on approval. |
| **Source references** | For every value: document version, page, character range, quoted text and highlight rectangles, with a verified marker. |
| **Confidence indicators** | A band per item with reasons, and a text-quality grade per document. |
| **Review status** | Per document: `not_required` (not a court order), `pending_review`, `approved`, `rejected`. Extraction that was skipped or failed shows its reason instead. |

An illustration of the structured output for one field. This shows the shape only. The format is defined in the technical design.

```json
{
  "format_version": "illustrative",
  "document_version_id": "…",
  "pipeline_version": "…",
  "text_quality": "good",
  "fields": {
    "next_hearing": {
      "status": "found",
      "value_as_written": "12.01.2027",
      "normalised_date": "2027-01-12",
      "purpose_as_written": "for final arguments",
      "confidence": { "band": "high", "reasons": ["source verified", "no validation flags", "native text"] },
      "flags": [],
      "sources": [
        { "page": 3, "char_start": 1840, "char_end": 1893,
          "quote": "List on 12.01.2027 for final arguments.", "verified": true }
      ]
    },
    "cnr": { "status": "not_found" }
  }
}
```

### 6.8 Review and approval

1. **Open.** The proposal shows the summary, the document's text quality, the suggested proceeding and the items, beside the document.
2. **Check.** Selecting an item shows its page with the source highlighted (FR-PROV-02).
3. **Edit.** Any member can correct a value or add an item the AI missed. The AI's value stays visible and the edit is attributed.
4. **Decide.** An approver accepts or rejects each item. Bulk accept covers only items that are high confidence, verified, unflagged and not dates.
5. **Confirm dates.** An approver confirms each date-bearing item individually, with the source text beside it.
6. **Select the proceeding.** The approver confirms or chooses the proceeding. A mismatch is warned about, never fixed silently.
7. **Resolve clashes.** If a date clashes with one already in the matter, the approver chooses what happens (FR-REV-07).
8. **Preview and approve.** The approver sees exactly what will be created, then approves. Everything is applied together or not at all.
9. **Or reject.** The approver rejects the proposal with a reason. Nothing is created. Manual entry is available.

### 6.9 What approval creates

| Accepted item | Confirmed record | Shown on the timeline |
|---|---|---|
| Court, bench, case number, CNR, parties, order date | An **Order**, holding these as written, linked to the document version and the proceeding | Order entry on the order date, with the summary |
| Hearing date | A **Hearing** with status `held` on that date, or a link to the hearing already scheduled for that date, which becomes `held` | Hearing entry |
| Each operative direction | A **Direction** under the order | Under the order. Also on its due date, if it has one. |
| Next hearing date | A **Hearing** with status `scheduled` | Upcoming hearing |
| Next listing text | Kept on the order | Shown with the order. No hearing. |
| Each task | A **Task**, open, linked to its direction | On its due date, if it has one, and in the task list |
| — | One **approval record** for the whole proposal | Reachable from every record above |

Every record keeps its source references. The proceeding's own details (case number, parties, court) are never changed by approval (DR-ORD-03, DR-PRC-06).

### 6.10 Exception paths

| Situation | What the user sees | Path forward |
|---|---|---|
| File rejected at validation | The specific reason | Upload a corrected file |
| File quarantined | A notice to the uploader and administrators | Operator-assisted release if it is a false alarm |
| Text unusable | "Text could not be read reliably" | Upload a clearer copy as a new version, or manual entry |
| Language not supported, or Hindi extraction not enabled | The reason | Manual entry |
| Not a court order | Stored as a related document | A member can reclassify it |
| Several orders in one file | The reason | Upload each order separately, or manual entry |
| Over the page limit | The reason | Manual entry |
| Extraction failed after retries | The failed stage and a plain reason | Retry, or manual entry |
| Proposal rejected | — | Reprocess for a new proposal, or manual entry |
| New version uploaded during review | Warning that the pending proposal will be discarded | The new version is processed and reviewed |
| Model provider unavailable | Extraction shown as waiting | Completes automatically when the provider returns |

### 6.11 Safety rules for this workflow

1. No hearing, direction, task or order exists before approval, anywhere in the application (AC-REV-04.7).
2. Dates are confirmed one at a time and never in bulk (DR-AI-05).
3. A value without a verified source cannot be accepted as it stands (DR-AI-06).
4. No date is calculated, inferred or corrected by the system (DR-AI-08 to 10).
5. A clash with existing dates is resolved by a person (DR-TL-04).
6. Approval is all or nothing and leaves a permanent record (DR-AI-12, DR-AI-13).
7. The model sees only the document being processed, has no tools and cannot cause any action. Text inside a document cannot change behaviour (DR-AI-17).
8. Only approvers decide. Clerks can prepare (DR-AI-02, DR-AI-03).

---

## 7. Functional requirements summary

Full definitions are in `FUNCTIONAL_REQUIREMENTS.md`. The list of features by priority is in `MVP_SCOPE.md` section 4.

| Area | Intent | Features (P0 / P1 / P2) |
|---|---|---|
| A. Authentication and tenancy | Know who the user is. Keep each firm's data apart. | 5 / 0 / 0 |
| B. Firm and user management | Give each person a role. Enforce permissions in one place. | 3 / 1 / 1 |
| C. Matter management | Create matters and control who works on each. | 4 / 3 / 0 |
| D. Client and party management | Record who the firm acts for and who the parties are. | 3 / 0 / 0 |
| E. Proceeding management | Record each case under a matter. | 2 / 2 / 0 |
| F. Document upload and versioning | Store orders and related documents safely, with versions. | 3 / 3 / 0 |
| G. Document processing pipeline | Validate, scan and read documents in the background. | 6 / 0 / 0 |
| H. Classification and extraction | Recognise court orders and extract their contents. | 7 / 1 / 0 |
| I. Source provenance and highlighting | Tie every value to its place in the document. | 3 / 1 / 0 |
| J. Human approval workflow | Let an approver check, correct, approve or reject. | 7 / 2 / 0 |
| K. Matter timeline | Show confirmed events, hearings and tasks. | 4 / 1 / 1 |
| L. Audit logging | Record important operations permanently. | 2 / 1 / 1 |
| M. Basic AI observability | Trace the pipeline and measure extraction quality. | 4 / 1 / 0 |
| **Total** | | **53 / 16 / 3** |

---

## 8. Non-functional requirements

Each requirement is measurable. Numbers marked **[P]** are provisional assumptions. They are starting points for discussion and load testing, not commitments. How each group is verified is in `ACCEPTANCE_CRITERIA.md` section 5.

### 8.1 Security

| ID | Requirement |
|---|---|
| NFR-SEC-01 | All traffic is encrypted in transit with a current TLS version. No unencrypted endpoint exists. |
| NFR-SEC-02 | All stored data is encrypted at rest: database, files and backups. Keys are held in a managed key service. |
| NFR-SEC-03 | 100% of active users have a second factor enrolled. |
| NFR-SEC-04 | No file is reachable without authentication and a permission check. File access addresses expire within 5 minutes **[P]**. |
| NFR-SEC-05 | An independent penetration test, including tenant and matter isolation, is completed before real client documents are processed. No critical or high finding is open at launch. |
| NFR-SEC-06 | Dependencies and container images are scanned on every build. No known critical vulnerability is released. |
| NFR-SEC-07 | Contracts with model and text-recognition providers prohibit training on customer content and limit retention to the minimum offered. All such providers are listed for customers. |
| NFR-SEC-08 | File parsing runs in an isolated environment with no network access. |
| NFR-SEC-09 | The extraction step has no tools, reads only the document passed to it, and can trigger no action. Verified by the adversarial set (NFR-AI-07). |
| NFR-SEC-10 | Secrets are not present in code, logs or traces. Verified by automated scanning. |
| NFR-SEC-11 | Platform staff have no standing access to tenant content. Every access is recorded (DR-TEN-08). |
| NFR-SEC-12 | The design allows separate encryption keys per tenant. Whether they are implemented at launch is OQ-S9. |

### 8.2 Tenant and matter isolation

| ID | Requirement |
|---|---|
| NFR-ISO-01 | An automated suite covers 100% of endpoints and background job types with cross-tenant negative tests. Zero failures is a release condition on every release. |
| NFR-ISO-02 | 100% of tenant-owned tables have an isolation policy and a mandatory tenant identifier. Checked automatically on every build. |
| NFR-ISO-03 | With application checks disabled in a test, the database alone prevents cross-tenant reads and writes. |
| NFR-ISO-04 | An automated suite covers every matter-scoped endpoint with a non-member of the same firm, including a firm administrator. Zero failures is a release condition. |
| NFR-ISO-05 | No cache entry, queue message or stored file is shared across tenants. Verified by test. |
| NFR-ISO-06 | Target of zero cross-tenant or cross-matter exposures. Any occurrence is handled as the highest-severity incident. |

### 8.3 Performance

All **[P]**, at pilot capacity (8.5).

| ID | Requirement |
|---|---|
| NFR-PERF-01 | 95% of interactive requests, other than uploads and downloads, complete within 500 ms of server time. |
| NFR-PERF-02 | An upload of up to 25 MB is acknowledged within 3 seconds of the transfer finishing. |
| NFR-PERF-03 | From upload to ready for review, for an order of up to 10 pages: median within 2 minutes, 95% within 5 minutes. |
| NFR-PERF-04 | The review screen is usable within 3 seconds for 95% of loads on a 4G-class mobile connection. A source highlight appears within 2 seconds of selecting an item. |
| NFR-PERF-05 | Supported sizes: files up to 50 MB and 200 pages. Extraction on orders up to 50 pages. |

### 8.4 Availability

All **[P]** (OQ-E6).

| ID | Requirement |
|---|---|
| NFR-AVL-01 | The interactive application is available 99.5% of each calendar month, excluding announced maintenance. |
| NFR-AVL-02 | Planned maintenance is announced at least 48 hours ahead and takes place outside 09:00 to 20:00 IST, Monday to Saturday. |
| NFR-AVL-03 | After a failure, no more than 15 minutes of data is lost and service is restored within 4 hours. Demonstrated by a restore drill before launch and every six months. |
| NFR-AVL-04 | When a model or text-recognition provider is unavailable, every other function remains available and uploads are accepted and queued. |

### 8.5 Scalability

All **[P]** capacity assumptions for the pilot (OQ-E8).

| ID | Requirement |
|---|---|
| NFR-SCL-01 | Pilot capacity: 25 firms, 250 users, 10,000 matters, 150,000 document versions and 1.5 million pages, with the performance requirements met. |
| NFR-SCL-02 | Sustained intake of 500 documents an hour. A burst of 200 documents in 10 minutes from one firm is absorbed without loss. |
| NFR-SCL-03 | During such a burst, another firm's 10-page order still reaches ready for review within the NFR-PERF-03 95% limit plus 2 minutes. |
| NFR-SCL-04 | Ten times pilot capacity is reachable by adding processing and database capacity, without redesign. Supported by a load test at twice pilot capacity and an architecture review. |

### 8.6 Auditability

| ID | Requirement |
|---|---|
| NFR-AUD-01 | 100% of events in the audit catalogue (FR-AUD-01) are captured. Verified by an automated test for each event. |
| NFR-AUD-02 | An audit event is written together with the change it describes. Fault-injection tests find zero changes without an event. |
| NFR-AUD-03 | Timestamps are recorded in UTC from a synchronised clock, accurate to 1 second **[P]**. |
| NFR-AUD-04 | A matter's trail of 10,000 events can be retrieved within 5 seconds **[P]**. |
| NFR-AUD-05 | 100% of confirmed records of AI origin trace to an approval record, an approver, a source and a pipeline version. A database check for violations returns zero. |

### 8.7 Reliability

| ID | Requirement |
|---|---|
| NFR-REL-01 | No acknowledged upload is lost. Zero losses in fault-injection tests and in production. |
| NFR-REL-02 | At least 99% **[P]** of valid documents reach a final state, completed or failed with a reason, without operator intervention. |
| NFR-REL-03 | Temporary faults are retried automatically 3 times **[P]**. A job without progress for 15 minutes **[P]** is detected. |
| NFR-REL-04 | Approval is all or nothing. Zero partial applications in fault-injection tests. |
| NFR-REL-05 | Repeating any pipeline stage, or submitting any action twice, creates no duplicate records. |
| NFR-REL-06 | Every job ends in a recorded outcome. None is silently dropped. |

### 8.8 Data retention

All periods **[P]** pending legal advice (OQ-S4, ADV-17).

| ID | Requirement |
|---|---|
| NFR-RET-01 | A firm's content is kept while the firm is a customer. Matters are not deleted automatically. |
| NFR-RET-02 | A removed document can be restored for 30 days. It is then purged from primary storage, including text and derived data, and leaves backups as they expire. |
| NFR-RET-03 | Audit events and approval records are kept for the life of the tenant. The period after a firm leaves is to be set (OQ-S4). |
| NFR-RET-04 | Stored model request and response bodies are kept for no more than 30 days. Trace metadata is kept for 13 months. Application logs are kept for 30 days. |
| NFR-RET-05 | Backups are kept for 35 days. |
| NFR-RET-06 | When a firm leaves: a full export on request, deletion of its content within 30 days of the confirmed request, and written confirmation. Backups expire under NFR-RET-05. |
| NFR-RET-07 | Model and text-recognition providers keep no customer content beyond processing the request, or the minimum their terms allow (NFR-SEC-07). |

### 8.9 Observability

| ID | Requirement |
|---|---|
| NFR-OBS-01 | 100% of pipeline stages and model calls are traced. |
| NFR-OBS-02 | Alerts **[P]**: stage failure rate above 10% over 15 minutes. Queue wait above 10 minutes. No completions for 15 minutes while jobs are queued. Scanner or provider unavailable for 5 minutes. Each alert reaches the person on call within 5 minutes. |
| NFR-OBS-03 | Application logs and trace metadata contain no document text. A test that seeds marker text into documents finds zero occurrences in logs. |
| NFR-OBS-04 | Every request carries one identifier through the application, the queue and the pipeline. |
| NFR-OBS-05 | Model cost per document and per firm is reported daily (with FR-OBS-05). |

### 8.10 AI accuracy

Measured on the golden set by the evaluation harness (FR-OBS-04). **Every threshold is [P] until a baseline has been measured.** A threshold that proves unrealistic is changed only with written sign-off from the product owner, and the change is recorded.

| ID | Requirement |
|---|---|
| NFR-AI-01 | **Golden set.** At least 300 real orders **[P]**, labelled by practising advocates, spread across court levels, text and scanned PDFs, quality grades and languages. At least 50 are Hindi **[P]**. In addition, at least 30 documents that are not orders and 20 adversarial documents **[P]**. Date fields are labelled by two people, with disagreements adjudicated. |
| NFR-AI-02 | **Field accuracy** on English orders graded `good`, exact match after normalisation unless stated **[P]**: next hearing date 97%. Order date 98%. Case number 95%. Court 95%. CNR when present 97%. Parties 90% (overlap measure). Operative directions 90% found and 90% correct, judged by an advocate. Classification: 98% of court orders recognised, 95% of documents classified as orders are orders. Results for `degraded` scans are reported, without a threshold until measured (OQ-D7). |
| NFR-AI-03 | **Hindi gate.** FR-ORD-08 is enabled only when, on the Hindi subset, next hearing date and order date reach 95% **[P]** and NFR-AI-04 and NFR-AI-05 hold. |
| NFR-AI-04 | **False confidence.** Of date items shown as `high`, no more than 0.5% **[P]** are wrong. Reported with its confidence interval, because the set is small for this rate (OQ-D8). |
| NFR-AI-05 | **Invented dates.** For orders with no fixed next date, a next hearing date is proposed in no more than 1% **[P]**. |
| NFR-AI-06 | **Source integrity.** 100% of references shown as verified pass verification. This is not provisional. It holds by construction and is tested. |
| NFR-AI-07 | **Instruction-like text.** None of the adversarial documents changes system behaviour beyond the content of extracted values. |
| NFR-AI-08 | **Regression gate.** A new pipeline version is not released if any NFR-AI-02 measure falls by more than 1 percentage point **[P]**, or if NFR-AI-04 to 07 are breached, without written sign-off. |
| NFR-AI-09 | **In production.** A weekly report of the accepted-as-it-stood rate by field. An alert if the rate for next hearing date falls more than 5 points **[P]** below its four-week average. Every post-approval correction to a date is reviewed individually. |
| NFR-AI-10 | **No unapproved AI data.** Zero confirmed records of AI origin without an approval record (same check as NFR-AUD-05). |

---

## 9. Domain model summary

The full model is in `DOMAIN_RULES.md`. The points the brief asked to be addressed explicitly:

| Topic [C] | How it is handled | Rules |
|---|---|---|
| One matter, multiple proceedings | A proceeding belongs to exactly one matter. A matter may have none or many. | DR-PRC-01, DR-MAT-06 |
| Multiple clients per matter | Contacts are linked to matters as clients, many to many, with at most one primary. | DR-MAT-05 |
| Multiple parties per proceeding | Parties are recorded per proceeding as in the cause title, optionally linked to a contact. | DR-PRC-04 to 06 |
| Multiple advocates on one matter | A matter has one responsible advocate and any number of members of any practice role. | DR-MAT-01, DR-MAT-02 |
| Document ownership and sharing | A document belongs to its matter and firm, not to its uploader. It is shared with the matter team only. | DR-DOC-01, DR-DOC-02 |
| Document versioning | Versions are immutable. One is current. Each is processed separately. Source references point to a specific version. | DR-DOC-04 to 08 |
| Superseded court orders | A corrected copy is a new version. A later order that replaces an earlier one is marked by a person, and its effects on dates and tasks are decided one by one. | DR-ORD-05 to 09 |
| Matter-level confidentiality | Access is by membership only. A `restricted` level also hides the matter from administrators' registry and audit views. | DR-ACC-01 to 11 |
| Tenant isolation | Tenant identifier on every record, same-tenant references only, enforced by the application and the database. | DR-TEN-01 to 08 |
| AI proposals and approval records | AI output is a proposal with items. Approval creates confirmed records and one immutable approval record. | DR-AI-01 to 19 |

Relationships that need database-level integrity are listed in `DOMAIN_RULES.md` section 5.1 (25 constraints), with the rules left to the application in section 5.2.

---

## 10. Feature dependencies and delivery sequence

```
AUTH ──► FIRM ──► MAT ──► CLI
                   │
                   └────► PRC ──────────────────────────┐
                   │                                    ▼
                   └────► DOC ──► PIPE ──► ORD ──► PROV ──► REV ──► TL
                                             ▲               │
AUD (from the start, used by everything)     │               ▼
OBS-01 (with PIPE) ── OBS-02, OBS-04 (before ORD is accepted) ── OBS-03 (with REV)
```

Key dependencies:

1. **Nothing in ORD can be accepted without the golden set (OBS-04).** Collection starts at M0.
2. **REV depends on PROV.** Review without highlighted sources does not meet objective 6.
3. **TL depends on REV for AI data** and stands alone for manual entries.
4. **Permission enforcement (FIRM-03) and audit capture (AUD-01) come before any matter feature,** so that no feature is built without them.
5. **PRC before ORD-05.** The proceeding match check needs proceedings to compare with.

The stages M0 to M5 and the work with long lead times are in `MVP_SCOPE.md` section 10. No dates are given, because team size is not confirmed (OQ-E1).

---

## 11. Risks

| # | Risk | Effect | Mitigation |
|---|---|---|---|
| R1 | Text recognition on real scans and Hindi orders is worse than hoped. | Extraction is unusable for a large share of orders. | Bake-off on real orders at M0. Quality grades. Manual entry always available. Honest skip reasons. |
| R2 | Pilot firms' orders are in formats the MVP excludes: running order sheets, several orders per file, handwriting. | The product is of little use to those firms. | Settle ADV-10 first, with samples. Choose pilot firms whose orders fit, or bring multi-order files into scope before building. |
| R3 | Confirming every date individually feels slow, and approvers click through without checking. | Either low adoption or false assurance. | Source shown beside each date. Measure review time and post-approval corrections. Usability test at M4 (ADV-16). |
| R4 | Advocates have no time to label the golden set. | Accuracy cannot be measured, and the release gate cannot be met. | Agree labelling time with pilot firms as a condition of the pilot. Start at M0. |
| R5 | A leak between firms or between matters. | Loss of trust that the product may not recover from. | Two independent layers of isolation, automated negative tests as a release condition, independent penetration test. |
| R6 | Provider terms or Indian processing are not available for the chosen model. | Launch blocked, or a weaker model used. | Settle OQ-S1 and OQ-D3 early. The provider abstraction allows a change. |
| R7 | 53 P0 features are too many for the team. | Late or thin delivery. | Thin end-to-end slice first. P1 only on pilot evidence. Candidates for cutting are listed in section 14.4. |
| R8 | Privilege, professional-conduct or data-protection concerns stop firms from uploading. | No pilot data. | Legal advice before the pilot (OQ-S2, OQ-S6). Clear terms. ADV-18 in the first interviews. |
| R9 | Approved dates are not acted on because there are no reminders. | The workflow saves typing and little else. | FR-TL-05 during the pilot. Reminders as the first follow-on. |
| R10 | A wrong date is approved and a hearing is missed. | Harm to a client, and a liability question. | The approver decides and is recorded. Sources are retained. Corrections are tracked. Terms state that outputs need professional review. |
| R11 | The model provider changes a model and quality shifts. | Silent regression. | Fixed model versions, version recording, scheduled evaluation runs, regression gate. |
| R12 | Numeric targets in section 8 are treated as commitments. | Wrong expectations with pilot firms. | Every one is marked provisional and tied to an open question. |

---

## 12. Out of scope

Excluded by the brief **[C]**:

- Autonomous legal decisions.
- Automatic court filing.
- Autonomous client communication.
- Full legal research engine.
- Judgment citator.
- Complex legal drafting.
- Computation of limitation periods.
- Multi-agent autonomous planning.
- Public-facing legal advice.

What each means in practice, the further exclusions made by the author, and the deferred candidates are in `MVP_SCOPE.md` sections 7 and 8.

---

## 13. Decisions needing practising advocates

Twenty decisions are listed in `OPEN_QUESTIONS.md` section 2, each with the default taken. Six change P0 behaviour and are part of the release gate:

| ID | Decision | Default taken |
|---|---|---|
| ADV-10 | What pilot firms' orders actually look like | One order per document, mostly PDF, English first |
| ADV-01 | Who may approve | Advocate/Partner and Associate. One approver. |
| ADV-02 | Whether hand-entered dates from clerks need an advocate's check | No |
| ADV-05 | Whether to suggest a date for "within four weeks" | No calculation |
| ADV-06 | How to keep listings without a fixed date | Wording recorded, no hearing created |
| ADV-16 | Whether one-by-one date confirmation is workable | Yes, required |

ADV-03, ADV-04 and ADV-14 must be settled before labelling of the golden set begins.

---

## 14. Consistency review

The document set was reviewed for contradictions, missing requirements and unnecessary complexity before issue. Identifier cross-references between the seven documents were also checked mechanically.

### 14.1 Contradictions found and resolved

| # | Issue | Resolution |
|---|---|---|
| 1 | Clerks "review" proposals but only advocates approve. | Split into two capabilities. Any member edits values. Only approvers accept, reject, confirm dates and approve (section 5.2, DR-AI-02, DR-AI-03, AC-REV-02.3). |
| 2 | AI data needs approval but hand-entered data does not, which looks like a way round the control. | Stated as a deliberate rule: the control is on AI output. Hand-entered data is attributed to its author (DR-ORD-04). Flagged as ADV-02. |
| 3 | Versioning is P0 but re-review of a new version is P1. | P0 behaviour is defined: a new version never changes a confirmed order, and the user is told (DR-DOC-08). |
| 4 | Superseded orders must be in the domain model, but the feature is P1. | The order status and link exist from the start. Until FR-REV-08 ships, users correct or void records by hand (FR-TL-03). |
| 5 | "Hindi or English" input, but Hindi extraction quality is unknown. | Hindi recognition and detection at P0. Extraction at P1 behind a measured gate. Skipped orders show the reason and offer manual entry. |
| 6 | "Hearing date" is a required field, but many orders show one date only. | Extracted only when stated. Not assumed equal to the order date. The reviewer can set it equal in one action (ADV-04). |
| 7 | A unique CNR across the firm would reveal that a restricted matter exists. | CNR is unique within a matter only. Duplicate warnings consider only matters the user can access (DR-PRC-03, DR-ACC-06). |
| 8 | A free-text AI summary would contain statements with no source. | The summary is composed from extracted items and rebuilt from approved values (FR-ORD-06). |
| 9 | A direction with "within four weeks" could become a computed deadline, which is close to the excluded limitation computation. | No calculation. The wording is kept and the reviewer enters any date (DR-AI-09). |
| 10 | Administrators have no matter access, but someone must rescue an orphaned matter. | Deactivation is blocked while a user is responsible for open matters (P0). The audited override is P1, with an operator procedure meanwhile. |
| 11 | Confidence bands could be read as permission to skip review. | Stated explicitly that bands direct attention only. Dates are confirmed individually whatever the band (section 6.6). |

### 14.2 Missing requirements found and added

Manual order entry, manual timeline entries, conflict detection, the proceeding match check, a minimal task entity, document removal, the administrator's matter registry, the evaluation harness as a P0 feature, and the fairness requirement between firms in the pipeline. Justifications are in `MVP_SCOPE.md` section 4.

### 14.3 Known gaps accepted for the MVP

| Gap | Consequence | Where raised |
|---|---|---|
| No reminders or calendar sync | Approved dates must be looked up | OQ-P2 |
| One order per document | Order sheets go to manual entry | ADV-10 |
| One proceeding per order | A common order is filed against one case only | ADV-08 |
| No proposal to mark a proceeding disposed | The reviewer updates the status by hand | Section 6.4 |
| No notification when an order is ready for review | Users check the review queue | — |
| Document opens are audited at P1, downloads at P0 | Reading in the application is not yet logged at launch | FR-AUD-01 |
| Restricted matters at P1 | Until then, administrators see every matter's title in the registry | FR-MAT-05 |
| No full-text search | Documents are found by title, type and date | `MVP_SCOPE.md` section 6 |

### 14.4 Complexity that was avoided, and what could still be cut

Avoided on purpose:

- One access path to a matter. No per-matter roles, no firm-wide matters, no sharing links.
- No separate deadline entity. A due date is an attribute of a direction or a task.
- The timeline is a view over confirmed records, not a store of its own.
- A fixed pipeline. No agent loop, no tools for the model, no agent framework.
- Rule-based confidence bands. No calibration model.
- Supersession and conflicts are resolved by a person. No cascading rules.

If capacity is short, these can be deferred without breaking the workflow, in this order **[A]**:

1. P2 features: FR-FIRM-05, FR-TL-06, FR-AUD-04.
2. FR-PRC-03 Related proceedings, FR-DOC-05 Duplicate detection, FR-PROV-04 Manual source linking.
3. FR-MAT-05 Restricted matters, if no pilot firm needs it.
4. FR-REV-09 Re-review on new version, relying on correction by hand.
5. Contact reuse across matters (FR-CLI-01): contacts could be kept per matter, at the cost of re-entering repeat clients and a later data merge.

Not to be cut, because the safety or the proof of the product depends on them: FR-AUTH-05, FR-FIRM-03, FR-PROV-01 and 02, FR-REV-03, 04, 06 and 07, FR-ORD-07, FR-AUD-01 and 02, FR-OBS-04.

---

## 15. Glossary

| Term | Meaning in this document set |
|---|---|
| **Matter** | The firm's engagement for one or more clients. The unit of access control. |
| **Proceeding** | One case before one court or tribunal. A matter may have several. |
| **Cause title** | The heading of a case that names the parties. |
| **CNR** | Case Number Record. The unique case identifier used by the eCourts system **[V]**. |
| **Bench** | The judge or judges who made the order. |
| **Order sheet** | A running record of a case's daily orders in one document, common in some courts **[V]**. |
| **Operative direction** | What the court directs a party, counsel or the registry to do. Precise scope is ADV-03. |
| **Listing** | The scheduling of a case for hearing. |
| **Proposal** | The AI's extraction from one order, awaiting review. It has no effect on the matter. |
| **Item** | One reviewable value within a proposal. |
| **Confirmed record** | An order, hearing, direction or task that exists on the matter, created by approval or by hand. |
| **Approver** | A matter member who is an Advocate/Partner, or an Associate where the firm allows. |
| **Approval record** | The permanent record of one approval: who, when, what the AI proposed and what was approved. |
| **Source reference** | The link from a value to its exact place in a document version. |
| **Confidence band** | High, medium or low, computed by fixed rules. |
| **Text quality** | Good, degraded or unusable: how reliably a page's text could be read. |
| **Golden set** | Real orders labelled by advocates, used to measure extraction accuracy. |
| **Pipeline version** | The combination of model, prompt, output format, recognition engine and rules that produced an extraction. |
| **Tenant** | One firm's isolated space in the product. |
