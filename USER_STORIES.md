# User Stories — Court Order Intelligence MVP

| | |
|---|---|
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Tags | **[C]** confirmed · **[A]** assumption · **[ADV-nn]** needs advocate input (`OPEN_QUESTIONS.md`) |

## How to read this document

- Each story maps to one feature in `FUNCTIONAL_REQUIREMENTS.md`. Story `US-MAT-01` belongs to feature `FR-MAT-01`. A few features have a second story, marked `b`, where a second role has a distinct need.
- Acceptance criteria are in `ACCEPTANCE_CRITERIA.md` under the same number.
- The role named in a story is the one who feels the need most. It is not the only role allowed to use the feature. Permissions are in `PRD.md` section 5.2.
- All stories about how advocates work are **[A]** until confirmed by interviews.

**Roles**

| Role | Short name used below |
|---|---|
| Firm administrator | Administrator |
| Advocate / Partner | Advocate |
| Associate / Junior Advocate | Associate |
| Clerk / Paralegal | Clerk |
| Any member of a matter's team | Member |
| Platform operator, engineer or product manager (internal) | Operator |

---

## A. Authentication and tenancy

| ID | Role | Story | Priority |
|---|---|---|---|
| US-AUTH-01 | Operator | As the platform operator, I want to set up a firm and its first administrator, so that a pilot firm can start work without a public sign-up. | P0 |
| US-AUTH-02 | Any user | As a user, I want to sign in with my email and password and to recover access if I forget the password, so that only I can use my account. | P0 |
| US-AUTH-03 | Administrator | As a firm administrator, I want every user to sign in with a second factor, so that a stolen password is not enough to reach client files. | P0 |
| US-AUTH-04 | Any user | As a user, I want my session to end when I am idle and to be able to sign out of every device, so that a lost phone or shared computer does not expose client files. | P0 |
| US-AUTH-05 | Advocate | As an advocate, I want my firm's data to be unreachable by any other firm using the product, so that I can meet my duty of confidentiality to clients. | P0 |

## B. Firm and user management

| ID | Role | Story | Priority |
|---|---|---|---|
| US-FIRM-01 | Administrator | As a firm administrator, I want to invite colleagues and give each one a role, so that advocates, associates and clerks each get the access their work needs. | P0 |
| US-FIRM-02 | Administrator | As a firm administrator, I want to change a person's role and to deactivate someone who leaves, so that access always reflects who works here now. | P0 |
| US-FIRM-03 | Advocate | As an advocate, I want the same access rules applied everywhere in the product, so that nobody can see or do more than their role and matter membership allow. | P0 |
| US-FIRM-04 | Administrator | As a firm administrator, I want to decide whether associates may approve AI-generated information, so that approval follows how my firm supervises work. | P1 |
| US-FIRM-05 | Administrator | As the administrator of a small chamber, I want a default team suggested for each new matter, so that we do not add the same people by hand every time. | P2 |

## C. Matter management

| ID | Role | Story | Priority |
|---|---|---|---|
| US-MAT-01 | Associate | As an associate, I want to open a matter and name the advocate responsible for it, so that the file exists before documents start arriving. | P0 |
| US-MAT-02 | Member | As a member of a matter, I want to see its clients, cases, team, next hearing and pending reviews in one place and keep the details up to date, so that I know where the matter stands. | P0 |
| US-MAT-03 | Advocate | As the responsible advocate, I want to decide who works on my matter, so that only the people I choose can see the client's file. | P0 |
| US-MAT-04 | Member | As a member, I want to find my matters by title, client, case number or CNR, so that I can reach a file quickly, for example outside the courtroom. | P0 |
| US-MAT-04b | Administrator | As a firm administrator, I want a list of the firm's matters with their responsible advocates, without their contents, so that I can administer users without reading client files. | P0 |
| US-MAT-05 | Advocate | As an advocate handling a sensitive matter, I want to mark it restricted, so that even the firm's administrators cannot see who the client is. | P1 |
| US-MAT-06 | Advocate | As an advocate, I want to close a finished matter and reopen it if an appeal follows, so that finished files are protected from accidental change. | P1 |
| US-MAT-07 | Administrator | As a firm administrator, I want to reassign a matter when its responsible advocate has left, with the action on record, so that no client file is left without an owner. | P1 |

## D. Client and party management

| ID | Role | Story | Priority |
|---|---|---|---|
| US-CLI-01 | Clerk | As a clerk, I want to record a client once and reuse the record in later matters, so that I do not retype the same institutional client for every case. | P0 |
| US-CLI-02 | Associate | As an associate, I want to link several clients to a matter and mark the main one, so that the file shows everyone we act for. | P0 |
| US-CLI-03 | Clerk | As a clerk, I want to record the parties of each case as they appear in the cause title, with their role and number, so that orders can be checked against the right case. | P0 |

## E. Proceeding management

| ID | Role | Story | Priority |
|---|---|---|---|
| US-PRC-01 | Associate | As an associate, I want to add every case that belongs to a matter, such as the suit, the appeal and the execution, so that orders and dates are kept against the right case. | P0 |
| US-PRC-02 | Clerk | As a clerk, I want to pick the court from a list, or type it when it is not listed, so that court names are recorded consistently. | P0 |
| US-PRC-03 | Associate | As an associate, I want to record that one case is an appeal from another, so that the history of the dispute is clear. | P1 |
| US-PRC-04 | Associate | As an associate, I want to create a case from the details found in an uploaded order, so that I do not retype the court, case number and parties. | P1 |

## F. Document upload and versioning

| ID | Role | Story | Priority |
|---|---|---|---|
| US-DOC-01 | Clerk | As a clerk, I want to upload court orders and related documents to a matter, several at a time, so that the day's papers are filed in one go. | P0 |
| US-DOC-02 | Clerk | As a clerk, I want to upload photographs of an order taken on my phone, so that I can file an order when no PDF is available. | P1 |
| US-DOC-03 | Member | As a member, I want to find, read and download the matter's documents, so that I always have the papers to hand. | P0 |
| US-DOC-04 | Associate | As an associate, I want to add a corrected or clearer copy as a new version of the same document, so that the file keeps one document with its history. | P0 |
| US-DOC-05 | Clerk | As a clerk, I want to be warned when I upload a file that is already in the matter, so that the file does not fill with duplicates. | P1 |
| US-DOC-06 | Advocate | As an advocate, I want to remove a document that was uploaded to the wrong matter, so that a filing mistake does not become a breach of confidence. | P1 |

## G. Document processing pipeline

| ID | Role | Story | Priority |
|---|---|---|---|
| US-PIPE-01 | Clerk | As a clerk, I want to carry on working while documents are processed and to see where each one stands, so that uploading does not hold me up. | P0 |
| US-PIPE-02 | Clerk | As a clerk, I want to be told at once and specifically why a file cannot be accepted, so that I can fix the problem and upload again. | P0 |
| US-PIPE-03 | Administrator | As a firm administrator, I want infected files to be isolated before anyone can open them, so that one bad file cannot harm the firm. | P0 |
| US-PIPE-04 | Associate | As an associate, I want scanned orders turned into readable text with each word located on the page, so that information can be found and checked against the scan. | P0 |
| US-PIPE-05 | Associate | As an associate, I want the system to recognise whether an order is in English or Hindi, so that it is handled correctly or I am told that it cannot be. | P0 |
| US-PIPE-06 | Clerk | As a clerk, I want to retry a document that failed without uploading it again, so that a temporary fault does not cost me work. | P0 |

## H. Court order classification and extraction

| ID | Role | Story | Priority |
|---|---|---|---|
| US-ORD-01 | Clerk | As a clerk, I want the system to recognise which uploads are court orders, so that I do not have to label every file. | P0 |
| US-ORD-02 | Advocate | As an advocate, I want the court, bench, case number, parties, dates, directions, next date and required actions drawn out of an order, so that I do not copy them by hand from every order. | P0 |
| US-ORD-03 | Advocate | As an advocate, I want doubtful values, such as a next date earlier than the order date, flagged and never quietly corrected, so that I catch errors in the order or in the reading of it. | P0 |
| US-ORD-04 | Advocate | As an advocate, I want to see how far each extracted value can be relied on, and why, so that I spend my attention where it is needed. | P0 |
| US-ORD-05 | Associate | As an associate, I want to be warned when an order does not match the case it is filed under, so that a hearing date is not entered against the wrong case. | P0 |
| US-ORD-06 | Advocate | As a senior advocate, I want a short summary of what the order did, so that I can grasp it before I read the order itself. | P0 |
| US-ORD-07 | Clerk | As a clerk, I want to enter an order's details by hand when the system cannot read it, so that the matter is still kept up to date. | P0 |
| US-ORD-08 | Advocate | As an advocate whose courts issue orders in Hindi, I want Hindi orders read as reliably as English ones, so that the product is useful for my practice. | P1 |

## I. Source provenance and highlighting

| ID | Role | Story | Priority |
|---|---|---|---|
| US-PROV-01 | Advocate | As an advocate, I want every extracted value tied to the exact place in the order it came from, so that I never rely on something the order does not say. | P0 |
| US-PROV-02 | Advocate | As an advocate, I want to see each extracted value beside the order with its source highlighted, so that I can check it in seconds. | P0 |
| US-PROV-03 | Associate | As an associate, I want to open the source of any timeline entry later, so that I can show a senior or a client where a date came from. | P0 |
| US-PROV-04 | Associate | As an associate, I want to point to the place in the order that supports a value I corrected or entered, so that the record shows its basis. | P1 |

## J. Human approval workflow

| ID | Role | Story | Priority |
|---|---|---|---|
| US-REV-01 | Advocate | As an advocate, I want one list of the orders waiting for my review across my matters, so that nothing sits unreviewed. | P0 |
| US-REV-02 | Advocate | As an advocate, I want to accept, correct or reject each extracted value, so that the record contains only what I have checked. | P0 |
| US-REV-02b | Clerk | As a clerk, I want to correct extracted values and leave the decision to the advocate, so that the advocate's review is quick. | P0 |
| US-REV-03 | Advocate | As an advocate, I want to confirm every date one by one against the order, so that no hearing date or due date enters the diary on the strength of a bulk click. | P0 |
| US-REV-04 | Advocate | As an advocate, I want to see exactly what my approval will add to the matter and then apply it in one step, so that the timeline changes only by my decision. | P0 |
| US-REV-05 | Advocate | As an advocate, I want to reject an extraction that is wrong or does not belong to the matter, saying why, so that bad information never reaches the file. | P0 |
| US-REV-06 | Advocate | As an advocate, I want a permanent record of what I approved, what the system proposed and what I changed, so that I can account for the entry later. | P0 |
| US-REV-07 | Advocate | As an advocate, I want to be asked when a new date clashes with one already in the matter, so that the diary is never changed without my choosing. | P0 |
| US-REV-08 | Advocate | As an advocate, I want to mark an order as superseded by a later one and decide what happens to the dates and tasks it created, so that the timeline reflects the order now in force. | P1 |
| US-REV-09 | Associate | As an associate, I want to see only what changed when a corrected copy of an order is uploaded, so that we re-check the differences and not the whole order. | P1 |

## K. Matter timeline

| ID | Role | Story | Priority |
|---|---|---|---|
| US-TL-01 | Member | As a member, I want one dated view of a matter's orders, hearings, directions and tasks across its cases, so that I can see what has happened and what comes next. | P0 |
| US-TL-01b | Advocate | As a senior advocate preparing for a hearing, I want to see who approved or entered each entry and open its source, so that I can rely on the timeline in court. | P0 |
| US-TL-02 | Clerk | As a clerk, I want to add a hearing date or an event by hand, so that the timeline stays complete when a hearing is adjourned without an order. | P0 |
| US-TL-03 | Advocate | As an advocate, I want to correct or void an entry that turns out to be wrong, keeping the earlier value on record, so that mistakes are fixed without hiding them. | P0 |
| US-TL-04 | Associate | As an associate, I want the actions required by an order kept as tasks with a due date and an assignee, so that compliance is not forgotten. | P0 |
| US-TL-05 | Member | As a member, I want to see upcoming hearings and open tasks across all my matters, so that I can plan my week. | P1 |
| US-TL-06 | Associate | As an associate, I want to export a matter's timeline, so that I can share it with a senior or attach it to a brief. | P2 |

## L. Audit logging

| ID | Role | Story | Priority |
|---|---|---|---|
| US-AUD-01 | Advocate | As an advocate, I want every important action on a matter recorded with who did it and when, so that I can answer questions about the file. | P0 |
| US-AUD-02 | Administrator | As a firm administrator, I want audit records that nobody can alter or delete, so that the record can be trusted in a dispute. | P0 |
| US-AUD-03 | Advocate | As the responsible advocate, I want to read the activity trail of my matter, and as a firm administrator I want to search the firm's log, so that we can investigate a concern ourselves. | P1 |
| US-AUD-04 | Administrator | As a firm administrator, I want tampering with the audit record to be detectable, so that its integrity can be demonstrated. | P2 |

## M. Basic AI observability

| ID | Role | Story | Priority |
|---|---|---|---|
| US-OBS-01 | Operator | As a platform engineer, I want to follow one document through every stage and model call, so that I can find out why it failed or was slow without reading its contents. | P0 |
| US-OBS-02 | Advocate | As an advocate, I want the record to show which version of the system produced a proposal I approved, so that a later question about it can be investigated. | P0 |
| US-OBS-03 | Operator | As the product manager, I want to see which fields reviewers correct or reject most, so that we improve the extraction where it matters. | P0 |
| US-OBS-04 | Operator | As the product manager, I want every change to the extraction tested against orders labelled by advocates, so that quality is measured and never silently gets worse. | P0 |
| US-OBS-05 | Operator | As the platform operator, I want a dashboard and alerts for failures, delays and cost, so that I learn of a problem before a firm reports it. | P1 |

---

## Stories by role

| Role | Stories |
|---|---|
| Firm administrator | US-AUTH-03, US-FIRM-01, US-FIRM-02, US-FIRM-04, US-FIRM-05, US-MAT-04b, US-MAT-07, US-PIPE-03, US-AUD-02, US-AUD-04 |
| Advocate / Partner | US-AUTH-05, US-FIRM-03, US-MAT-03, US-MAT-05, US-MAT-06, US-DOC-06, US-ORD-02, US-ORD-03, US-ORD-04, US-ORD-06, US-ORD-08, US-PROV-01, US-PROV-02, US-REV-01, US-REV-02, US-REV-03, US-REV-04, US-REV-05, US-REV-06, US-REV-07, US-REV-08, US-TL-01b, US-TL-03, US-AUD-01, US-AUD-03, US-OBS-02 |
| Associate / Junior Advocate | US-MAT-01, US-CLI-02, US-PRC-01, US-PRC-03, US-PRC-04, US-DOC-04, US-PIPE-04, US-PIPE-05, US-ORD-05, US-PROV-03, US-PROV-04, US-REV-09, US-TL-04, US-TL-06 |
| Clerk / Paralegal | US-CLI-01, US-CLI-03, US-PRC-02, US-DOC-01, US-DOC-02, US-DOC-05, US-PIPE-01, US-PIPE-02, US-PIPE-06, US-ORD-01, US-ORD-07, US-REV-02b, US-TL-02 |
| Any member or any user | US-AUTH-02, US-AUTH-04, US-MAT-02, US-MAT-04, US-DOC-03, US-TL-01, US-TL-05 |
| Operator (internal) | US-AUTH-01, US-OBS-01, US-OBS-03, US-OBS-04, US-OBS-05 |
