# MVP Scope — Court Order Intelligence

| | |
|---|---|
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Document set | `PRD.md` (master), `MVP_SCOPE.md`, `FUNCTIONAL_REQUIREMENTS.md`, `USER_STORIES.md`, `ACCEPTANCE_CRITERIA.md`, `DOMAIN_RULES.md`, `OPEN_QUESTIONS.md` |

## 1. Conventions

| Tag | Meaning |
|---|---|
| **[C]** | Confirmed requirement, stated in the product brief or the PRD brief. |
| **[A]** | Assumption made by the author. Not confirmed. |
| **[P]** | Provisional number or limit. A placeholder to be replaced by a measured value. |
| **[V]** | Factual claim about Indian courts, law or vendors that must be verified. |
| **[ADV-nn]** | Decision that needs input from practising advocates. See `OPEN_QUESTIONS.md`. |

**Priorities**

| Priority | Meaning |
|---|---|
| **P0** | Required for pilot launch with real client documents. The workflow or its safety fails without it. |
| **P1** | Expected during the pilot or before wider rollout. A workaround exists at launch. |
| **P2** | Built only if capacity allows. Nothing in P0 or P1 depends on it. |

## 2. MVP thesis

The MVP proves one workflow end to end, in production conditions:

> Upload a court order → extract information → generate structured insights → advocate reviews against the source → advocate approves → the matter timeline is updated. **[C]**

Everything else in the MVP exists only because this workflow needs it: a tenant to isolate data, users and roles to decide who may approve, a matter and proceeding to attach the order to, a document store to hold the file, and an audit trail to record what happened.

The MVP is **not** a practice-management suite, a research tool or a drafting tool.

## 3. The nine MVP objectives and where they are met

| # | Objective [C] | Feature areas |
|---|---|---|
| 1 | Create and manage a matter | MAT |
| 2 | Associate clients and proceedings with the matter | CLI, PRC |
| 3 | Upload court orders and related documents | DOC |
| 4 | Process documents asynchronously | PIPE |
| 5 | Extract important information using AI | ORD |
| 6 | View extracted information alongside its original source | PROV |
| 7 | Review, edit, accept or reject AI-generated information | REV |
| 8 | Update the matter timeline only after approval | REV, TL |
| 9 | Maintain an audit trail of important operations | AUD |

Supporting areas: AUTH and FIRM (who the user is and what they may do) and OBS (whether the AI is working).

## 4. In scope

72 features: 53 at P0, 16 at P1, 3 at P2. Full definitions are in `FUNCTIONAL_REQUIREMENTS.md`.

| Area | P0 | P1 | P2 |
|---|---|---|---|
| **A. Authentication and tenancy (AUTH)** | AUTH-01 Tenant provisioning (operator-led) · AUTH-02 Sign-in and account recovery · AUTH-03 Multi-factor authentication · AUTH-04 Session management · AUTH-05 Tenant isolation enforcement | | |
| **B. Firm and users (FIRM)** | FIRM-01 Invite users and assign roles · FIRM-02 Change role, deactivate, reactivate · FIRM-03 Central permission enforcement | FIRM-04 Firm profile and approval policy | FIRM-05 Default matter team |
| **C. Matters (MAT)** | MAT-01 Create matter · MAT-02 Matter overview and editing · MAT-03 Matter team management · MAT-04 Matter list and search | MAT-05 Restricted matters · MAT-06 Close and reopen matter · MAT-07 Administrative access override | |
| **D. Clients and parties (CLI)** | CLI-01 Contacts · CLI-02 Matter clients · CLI-03 Proceeding parties | | |
| **E. Proceedings (PRC)** | PRC-01 Add and edit proceedings · PRC-02 Court reference data | PRC-03 Related proceedings · PRC-04 Create proceeding from order details | |
| **F. Documents (DOC)** | DOC-01 Upload PDF documents · DOC-03 Document list, view and download · DOC-04 Document versioning | DOC-02 Image uploads · DOC-05 Duplicate detection · DOC-06 Remove document | |
| **G. Processing pipeline (PIPE)** | PIPE-01 Asynchronous processing and status · PIPE-02 File validation · PIPE-03 Malware scanning and quarantine · PIPE-04 Text extraction and OCR · PIPE-05 Language detection · PIPE-06 Failure handling, retry and reprocess | | |
| **H. Classification and extraction (ORD)** | ORD-01 Document classification · ORD-02 Structured extraction · ORD-03 Normalisation and validation · ORD-04 Confidence indicators · ORD-05 Proceeding match check · ORD-06 Order summary · ORD-07 Manual order entry | ORD-08 Hindi order extraction (gated by evaluation) | |
| **I. Provenance (PROV)** | PROV-01 Source reference capture and verification · PROV-02 Side-by-side source viewer · PROV-03 Provenance from confirmed records | PROV-04 Manual source linking | |
| **J. Review and approval (REV)** | REV-01 Review queue · REV-02 Field-level review · REV-03 Explicit confirmation of dates · REV-04 Approve and apply · REV-05 Reject proposal · REV-06 Approval record · REV-07 Conflict detection | REV-08 Superseded orders · REV-09 Re-review on new version | |
| **K. Timeline (TL)** | TL-01 Matter timeline view · TL-02 Manual timeline entries · TL-03 Correct and void entries · TL-04 Tasks | TL-05 Upcoming hearings and tasks | TL-06 Timeline export |
| **L. Audit (AUD)** | AUD-01 Audit event capture · AUD-02 Append-only audit storage | AUD-03 Audit viewers and export | AUD-04 Tamper-evident chaining |
| **M. AI observability (OBS)** | OBS-01 Pipeline and model-call tracing · OBS-02 Version pinning · OBS-03 Review-outcome signals · OBS-04 Evaluation harness and golden set | OBS-05 Operational dashboard, alerts and cost | |

### Features that were not in the brief, and why they are included

The brief asks that added features be justified. These were added because the workflow is not production-usable without them.

| Feature | Justification |
|---|---|
| ORD-07 Manual order entry (P0) | When extraction fails, is skipped or is rejected, the advocate still needs to record the order. Without a manual path the product is unusable for those documents. |
| TL-02 Manual timeline entries (P0) | Hearings are often adjourned without an order being uploaded. A timeline that only AI can write to would be incomplete and misleading. |
| TL-04 Tasks, minimal (P0) | "Tasks or actions" is a required extraction output **[C]**. Approved tasks need somewhere to live. Kept to open/done, assignee and due date. |
| REV-07 Conflict detection (P0) | Applying a new next-hearing date over an existing one without asking would silently change the diary, which the brief forbids. |
| ORD-05 Proceeding match check (P0) | A matter has several proceedings **[C]**. An order attached to the wrong one puts a hearing date in the wrong case. |
| DOC-06 Remove document (P1) | Uploading a file to the wrong matter is a confidentiality incident that the firm must be able to correct. |
| MAT-07 Administrative access override (P1) | When the responsible advocate leaves the firm, someone must be able to reassign the matter. |
| TL-05 Upcoming hearings and tasks (P1) | Approved dates have little daily value if they can only be seen one matter at a time. |
| OBS-04 Evaluation harness (P0) | Extraction quality cannot be claimed, improved or protected from regression without a labelled test set. |

## 5. Supported inputs and limits

All limits are **[P]** and will be reset after the OCR and extraction bake-off (see `OPEN_QUESTIONS.md` OQ-D2).

| Aspect | MVP position |
|---|---|
| File types processed | PDF with a text layer, scanned PDF (P0). JPEG and PNG images (P1). |
| File types stored without processing | None at P0. Other formats are rejected with a clear message. **[A]** |
| File size | Up to 50 MB per file **[P]**. |
| Page count | Up to 200 pages stored and OCR'd **[P]**. Extraction is attempted only on orders of up to 50 pages **[P]**. Longer orders are stored, readable and routed to manual entry. |
| Languages | English (P0). Hindi in Devanagari: OCR and detection at P0, extraction at P1 and only if it passes the accuracy gate. Other languages are stored and viewable, with manual entry. |
| One order per document | The MVP assumes one order per document. Documents that appear to hold several orders, such as running order sheets, are flagged and routed to manual entry. **[ADV-10]** |
| Handwritten orders | Not targeted. They are treated as low-quality text and routed to manual entry. |
| Password-protected PDFs | Rejected with a message asking for an unprotected copy. |

## 6. Changes from the discovery proposal

The discovery proposal described a broader MVP. The PRD brief narrows it to one workflow **[C]**. The table records what moved, so that nothing is dropped silently.

| Discovery MVP item | MVP position now | Reason |
|---|---|---|
| Hearing diary, calendar, reminders, ICS export | Reduced to the matter timeline (P0) and a cross-matter upcoming list (P1). Reminders and calendar sync are deferred. | Notifications and calendar sync are separate infrastructure. They are the recommended first follow-on, because an approved date nobody is reminded of delivers only part of its value. |
| Chronology generation from all matter documents | Deferred. | Different extraction problem with a different evaluation set. The provenance and review machinery built here is its foundation. |
| Matter-scoped question answering and summaries | Deferred. | Needs retrieval infrastructure that the order workflow does not need. |
| Full-text search across documents | Deferred. | The text layer is produced by this MVP, so it is cheap to add later. Hindi search quality needs separate evaluation. |
| Deadlines (manual and court-ordered) | Court-directed due dates are kept, as attributes of directions and tasks, when the order states an explicit calendar date. | No separate deadline engine. Computed dates are out of scope. |
| Tenancy, roles, matter-level access, audit, provenance, evaluation harness | Unchanged. | Foundations. |

## 7. Out of scope

Excluded by the brief **[C]**:

| Excluded | What this means in practice |
|---|---|
| Autonomous legal decisions | The system proposes and a person decides. No extracted value takes effect without a recorded human action. |
| Automatic court filing | No e-filing integration and no filing preparation. |
| Autonomous client communication | The system sends nothing to clients or third parties. The only messages it sends are account emails to the firm's own users. |
| Full legal research engine | No judgment or statute corpus and no search over public law. |
| Judgment citator | No treatment status and no "good law" indication. |
| Complex legal drafting | No pleadings, applications or notices are generated. |
| Computation of limitation periods | No limitation calculation. The system also does not compute a due date from a relative period such as "within four weeks". It records the period verbatim and leaves the date for the reviewer. **[ADV-05]** |
| Multi-agent autonomous planning | Extraction is a fixed pipeline with model calls at defined steps. No agent loop and no tools are given to the model. |
| Public-facing legal advice | Only authenticated users of a firm can use the product. |

Also excluded from this MVP, by the author **[A]**:

- Self-service sign-up, subscription billing and payments.
- Reminders by email, SMS or WhatsApp, and calendar synchronisation.
- eCourts or cause-list synchronisation and any scraping of court websites.
- Time tracking, invoicing and client portal.
- Conflict-of-interest checks and ethical-wall rules beyond matter membership.
- Single sign-on, SCIM and customer-managed encryption keys.
- Native mobile apps. The web application must be usable on a phone browser.
- Sharing documents outside the matter team, external links, and moving documents between matters.
- Editing documents, annotation, redaction and e-signature.
- Bulk import from spreadsheets or other systems.
- A public API and third-party integrations.
- Users who belong to more than one firm.
- Translation of orders.
- Analytics about judges, benches or outcomes.
- Self-hosted model deployment. The model-provider abstraction must not prevent it later.

## 8. Deferred candidates

Ordered by the author's recommendation **[A]**. Each needs its own scoping.

| Candidate | Prerequisite | Note |
|---|---|---|
| Reminders for approved hearing dates and task due dates | Notification channel choice (email first, WhatsApp later) | Strongly recommended first follow-on. |
| Hindi extraction to full quality, then further languages | Labelled Hindi set, OCR bake-off | Starts as ORD-08. |
| Order sheets and multi-order documents | Advocate input on formats **[ADV-10]** | May be essential for district-court practices. |
| Assisted calculation of court-directed periods | Advocate input **[ADV-05]**, rule definitions | Always shown as a suggestion with its basis. |
| Chronology generation across matter documents | Retrieval, new evaluation set | Reuses provenance and review. |
| Full-text search within a matter | Search quality evaluation for Hindi | |
| eCourts status synchronisation by CNR | Legal and terms-of-use clarity **[V]** | |
| Matter-scoped question answering | Retrieval, guardrails, evaluation | |
| Legal research, citation checking, drafting | Corpus rights, evaluation | Phase 2 of the discovery proposal. |

## 9. Scope guardrails

A proposed addition enters the MVP only if all of these hold:

1. It is needed for the court-order workflow to work or to be safe in production. Usefulness alone is not enough.
2. It does not let AI-originated information reach the timeline without a recorded approval.
3. It does not add a second way to gain access to a matter. Access is by matter membership only.
4. It does not add a new external integration or a new channel through which client data leaves the system.
5. Its acceptance criteria and failure scenarios are written before work starts.

## 10. Delivery sequence and dependencies

No durations are given, because team size and capacity are not confirmed (OQ-E1). The order follows the dependency graph.

| Stage | Contents | Depends on |
|---|---|---|
| **M0 Foundations** | AUTH-01 to 05, FIRM-01 to 03, AUD-01, AUD-02, OBS-01 | Nothing |
| **M1 Matter workspace** | MAT-01 to 04, CLI-01 to 03, PRC-01, PRC-02 | M0 |
| **M2 Documents and pipeline** | DOC-01, DOC-03, DOC-04, PIPE-01 to 06 | M1 |
| **M3 Extraction and provenance** | ORD-01 to 07, PROV-01 to 03, OBS-02 to 04 | M2, golden set |
| **M4 Review and timeline** | REV-01 to 07, TL-01 to 04 | M3 |
| **M5 Pilot hardening** | P1 features chosen from pilot feedback, penetration test, isolation test suite, evaluation gate, restore drill | M4 |

Work that must start at M0 because of long lead times:

- **Golden dataset collection and labelling** (OBS-04). It needs real orders and advocate time. Nothing in M3 can be accepted without it.
- **OCR and extraction bake-off** on real orders, including Hindi and poor scans. It decides the limits in section 5 and the priority of ORD-08.
- **Security design review** of tenancy and the sandboxed parsing path.
- **Advocate interviews** for the `[ADV]` decisions.

Recommended approach **[A]**: build a thin end-to-end slice first (one native English PDF, through extraction, review and timeline) and then broaden each stage. This exposes integration problems before the stages are polished individually.

## 11. Exit criteria

The MVP is ready for pilot when the release gate in `ACCEPTANCE_CRITERIA.md` section 4 is met.
