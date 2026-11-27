# Open Questions — Court Order Intelligence MVP

| | |
|---|---|
| Status | Draft v0.1 for review |
| Date | 13 November 2026 |
| Tags | **[A]** assumption · **[P]** provisional · **[V]** verify |

## 1. How to use this document

The other documents take a **default** for every open question so that design can proceed. This document lists each question, the default taken, what changes if the answer is different, and the stage by which it must be answered (stages M0 to M5 are defined in `MVP_SCOPE.md` section 10).

- **Section 2** lists decisions that need practising advocates. These are referenced as `[ADV-nn]` throughout the document set.
- **Sections 3 to 6** list other questions, referenced as `OQ-…`.
- **Section 7** lists facts stated in the documents that must be verified.
- **Section 8** proposes how to get the advocate answers.

No owner is named yet. Each question needs one before M0 ends.

---

## 2. Decisions that need practising advocates

Six of these change P0 behaviour and are part of the release gate (G8): ADV-01, ADV-02, ADV-05, ADV-06, ADV-10 and ADV-16.

| ID | Question | Default taken | What changes if the answer differs | Needed by |
|---|---|---|---|---|
| **ADV-01** | Who may approve AI-extracted information: partners only, or associates too? Is one approver enough? Do clerks do a first pass? | Advocate/Partner and Associate approve. One person is enough. Clerks edit values and cannot decide. | Permission matrix, FR-REV-02 to 04, FR-FIRM-04. A two-person rule would add a review state. | M1 |
| **ADV-02** | When a clerk enters a hearing date or an order by hand, should it be marked as awaiting an advocate's check? | No. Human-entered data takes effect at once and shows its author. | A "verified by advocate" state on manual entries (FR-ORD-07, FR-TL-02) and on the timeline. | M3 |
| **ADV-03** | What counts as an operative direction? Should the extraction include recorded statements, undertakings, costs, continuation of interim orders, or liberty granted? At what level of detail? | Directions the court gives to a party, counsel or the registry, each as one item, verbatim. | Extraction instructions, labelling guidelines for the golden set, accuracy metrics. | M0 (labelling cannot start without it) |
| **ADV-04** | Which dates matter in practice: date of hearing, date of order, date of pronouncement, date of upload? When an order shows one date only, should the hearing date be taken as the same? | Order date and hearing date are extracted as written. The system does not assume they are equal. The reviewer can set them equal with one action. | Field definitions in `PRD.md` section 6.4 and timeline entry rules. | M3 |
| **ADV-05** | When an order says "within four weeks", do advocates want the system to suggest a calculated date? From which starting point? | No calculation. The wording is recorded and the reviewer enters any date. | A suggested-date feature with its basis shown, plus rules for the starting point. Currently out of scope. | M3 |
| **ADV-06** | How should listings without a fixed date be kept: "list after six weeks", "list in the week commencing", "list in due course", "date to be given by the registry"? | Wording recorded on the order. No hearing is created. | A "tentative listing" entry type on the timeline. | M3 |
| **ADV-07** | How often are orders recalled, modified or corrected? How should the timeline show an order that is partly modified? How are corrected orders issued? | A person marks an order as superseded and decides what happens to its dates and tasks. Corrected copies are new versions. | FR-REV-08 and FR-REV-09 design, and whether either must move to P0. | M4 |
| **ADV-08** | How often does one order cover several of the firm's own cases, for example cross-appeals or connected matters? | One order is attached to one proceeding. | Order to proceeding becomes many to many, and approval creates hearings in several proceedings. | M3 |
| **ADV-09** | Is a short summary useful, or do advocates go straight to the order? What should it contain? | A short English summary composed from the extracted items. | FR-ORD-06 could be dropped or reshaped. | M3 |
| **ADV-10** | Which courts and forums do pilot firms practise in? What do their orders look like: separate order PDFs, running order sheets, certified copies, phone photographs? How long are they? What share is scanned, handwritten or in Hindi? | High Court style orders, one order per document, mostly PDF, English first. | Scope of extraction, priority of image upload (FR-DOC-02) and Hindi (FR-ORD-08), limits in `MVP_SCOPE.md` section 5. If order sheets dominate, multi-order documents must enter the MVP. | **M0. Highest priority.** |
| **ADV-11** | Should tasks be suggested only for what the firm's client must do, or also for what the other side must do, so that compliance can be watched? | Tasks are suggested for every direction that requires an action, labelled with who is directed. The reviewer keeps what is useful. | Extraction instructions and task fields. | M3 |
| **ADV-12** | Who opens a matter in practice, and what must be recorded at that point? How are files numbered? | Any practice role can create a matter and must name the responsible advocate. The reference is generated and can be overridden. | FR-MAT-01 fields and permissions. | M1 |
| **ADV-13** | In small chambers, does everyone see every matter? Do firms need matters hidden from their own administrators? | Access is always by explicit membership. A default team (P2) eases small chambers. Restricted matters are P1. | Priority of FR-FIRM-05 and FR-MAT-05. A firm-wide access option would add a second access path, which the scope guardrails forbid. | M1 |
| **ADV-14** | How exactly must parties be captured? How should "and others", "through legal representatives" and changes to the cause title be treated? | Parties are captured as written, including "& Ors.". Recorded parties are never changed automatically. | Party field definition, match check behaviour, accuracy metric for parties. | M0 (labelling) |
| **ADV-15** | What identifies a case before it is registered: diary number, filing number, stamp number? What do case numbers look like in the pilot courts? | A proceeding needs a court and one of: case number with year, filing or diary number, CNR. | FR-PRC-01 fields and validation. | M1 |
| **ADV-16** | Is confirming every date one by one acceptable in daily use, or will it push users to click through? | Every date is confirmed individually with its source shown. | Review design. Any relaxation must still satisfy the rule that no uncertain date is applied silently. | M4, by usability test |
| **ADV-17** | How long do firms expect to keep a client's file after the matter ends? | No automatic deletion while the firm is a customer. | Retention requirements in `PRD.md` section 8. | M5 |
| **ADV-18** | Will advocates and their clients accept client documents being processed by a cloud service and a third-party model provider? What assurances or engagement-letter wording do they need? | Yes, with processing in India where available, no training on their data, and minimal retention. | Could require a different provider, a self-hosted model, or client consent features. | M0 |
| **ADV-19** | Is the bench worth recording on each order and hearing? | Bench is extracted as written and stored on the order. | Field could be dropped to shorten review. | M3 |
| **ADV-20** | For Hindi orders, should the summary and interface text be in English, Hindi or both? | Values stay in the original script. The summary is in English. | FR-ORD-06 and FR-ORD-08. | Before FR-ORD-08 |

---

## 3. Product questions

| ID | Question | Default taken | Needed by |
|---|---|---|---|
| OQ-P1 | Which firms are the pilot partners, and how many? | Not known. Capacity planning assumes up to 25 firms **[P]**. | M0 |
| OQ-P2 | Is the workflow useful every week without reminders? When should reminders ship? | Reminders are the first follow-on after the MVP. FR-TL-05 gives a cross-matter list meanwhile. | M4 |
| OQ-P3 | Is review mostly done on a phone or at a desk? | Both must work. The phone layout stacks the values above the document. | M3 |
| OQ-P4 | What results from the pilot would count as success, and what would stop the product? | Provisional measures are in `PRD.md` section 3.3. | M0 |
| OQ-P5 | Who is the product owner who signs off evaluation results and threshold changes? | Not named. | M0 |
| OQ-P6 | What are the commercial terms for the pilot? | Out of scope for the MVP build. No billing features. | M5 |
| OQ-P7 | What support do pilot firms get: hours, channel, response time? | Not defined. | M5 |

---

## 4. Data and AI questions

| ID | Question | Default taken | Needed by |
|---|---|---|---|
| OQ-D1 | Where do the golden-set orders come from, who labels them, and under what consent? | Real orders from pilot firms and public court websites, labelled by practising advocates, two labellers for date fields. | M0 |
| OQ-D2 | Which text-recognition and extraction approach performs best on real orders, including Hindi and poor scans? | Decided by a bake-off on the golden set. It also sets the limits in `MVP_SCOPE.md` section 5 and the thresholds in NFR-AI. | M0 to M2 |
| OQ-D3 | Which model provider, with what data location and retention terms, and at what cost per order? | A commercial provider behind the provider abstraction from the discovery architecture. Terms must meet NFR-SEC-07. | M2 |
| OQ-D4 | What is the source and scope of the court reference list? Are district courts included? | Supreme Court, High Courts with benches, selected tribunals. Others as text. | M1 |
| OQ-D5 | What recognition-confidence thresholds define the bands? | Set from the golden set so that NFR-AI-04 is met. | M3 |
| OQ-D6 | What share of real uploads will be order sheets, multi-order files, handwritten, photographed or in Hindi? | Not known. Tied to ADV-10. | M0 |
| OQ-D7 | Can accuracy thresholds be met on scanned orders, and what should the thresholds be? | Thresholds exist only for good-quality English text. Others are measured first. | M3 |
| OQ-D8 | Is the evaluation set large enough to measure a 0.5% error rate with confidence? | No, not at 300 orders. NFR-AI-04 is reported with its confidence interval and the set grows during the pilot. | M3 |

---

## 5. Security, legal and compliance questions

| ID | Question | Default taken | Needed by |
|---|---|---|---|
| OQ-S1 | Must all processing, including model and text-recognition calls, take place in India? | Hosting in an Indian region **[A]**. Model processing in India where the provider offers it. | M0 |
| OQ-S2 | Under the DPDP Act and its Rules **[V]**, what are the firm's and the platform's roles, and what must the data-processing terms contain? | The firm decides the purposes and the platform processes on its behalf. Legal advice is required. | M5 |
| OQ-S3 | Is an authenticator app workable for every user, including clerks? Is a one-time code by SMS acceptable as an alternative? | Authenticator app for all users. | M0 |
| OQ-S4 | How long must audit records, approval records and removed documents be kept, including after a firm leaves? Do professional rules impose a period **[V]**? | Life of the tenant. Period after termination not set. | M5 |
| OQ-S5 | When, and under what procedure, may platform staff see a firm's content to investigate a fault? | Never by default. A recorded, time-limited procedure agreed with the firm. | M5 |
| OQ-S6 | What is the position on privilege and professional conduct when client documents are processed by third parties? | Legal advice is required before the pilot. Tied to ADV-18. | M0 |
| OQ-S7 | Who performs the penetration test and when? Which certifications will firms ask for? | Independent test before the pilot. Certification is not part of the MVP. | M5 |
| OQ-S8 | Which malware-scanning approach is used, and how is a wrongly quarantined file released? | A standard scanner, with operator-assisted release. | M2 |
| OQ-S9 | Are separate encryption keys per firm needed at launch? | Not at launch. The design must allow them (NFR-SEC-12). | M2 |
| OQ-S10 | What are the incident-response and breach-notification obligations **[V]**? | A written procedure is part of the release gate (G11). | M5 |
| OQ-S11 | May real orders from pilot firms be used in the golden set? | Yes, with the firm's consent and under the same controls as production data. | M0 |

---

## 6. Engineering and operations questions

| ID | Question | Default taken | Needed by |
|---|---|---|---|
| OQ-E1 | How many engineers, with what skills, and by when is the pilot wanted? | Not known. No dates are given anywhere in the document set. | M0 |
| OQ-E2 | Which hosting provider and region? | A managed container platform in an Indian region, as proposed in discovery. | M0 |
| OQ-E3 | Which background-job technology runs the pipeline? | As proposed in discovery: a simple durable queue with pipeline state held in the application's own records. | M0 |
| OQ-E4 | Which text-recognition engine? | Decided by the bake-off (OQ-D2). | M2 |
| OQ-E5 | Which identity provider or library supplies sign-in and the second factor? | A standard provider. Not built by hand. | M0 |
| OQ-E6 | Are the provisional availability and recovery targets acceptable to pilot firms? Who is on call? | The NFR-AVL values **[P]**. | M5 |
| OQ-E7 | Which service sends account emails? | Not chosen. | M0 |
| OQ-E8 | Are the capacity numbers in NFR-SCL realistic for the pilot? | Provisional. Revisit once OQ-P1 is answered. | M2 |
| OQ-E9 | Is an agent framework needed for the MVP? | No. The pipeline is a fixed sequence with model calls at defined steps. The choice between Google ADK and a custom runtime, raised in discovery, is not on the MVP's critical path and stays open. | Not needed for the MVP |

---

## 7. Facts to verify

These are stated in the documents as working facts and marked **[V]**.

| Fact | Where it is used |
|---|---|
| A CNR is 16 letters and digits. | DR-PRC-03, FR-PRC-01, validation rules |
| Orders downloaded from court portals often carry a digital signature. | FR-PIPE-02, DR-DOC-04 |
| Some Hindi PDFs use legacy fonts whose embedded text is unreadable when extracted. | FR-PIPE-04 |
| Indian court orders write dates day-first. | FR-ORD-03 |
| The DPDP Act 2023 and its Rules are in force in phases, and impose obligations on those who process personal data. | OQ-S2, OQ-S10 |
| Professional rules may require client records to be kept for a period. | OQ-S4, ADV-17 |
| The chosen model and recognition providers offer processing in India and no-retention terms. | OQ-D3, OQ-S1, NFR-SEC-07 |
| Court sittings do not take place on Sundays. Other non-sitting days vary by court. | Validation rule V5 |

---

## 8. Getting the advocate answers

A proposal **[A]**, to be sized against availability:

1. **Interviews.** At least three advocates or partners, three associates and three clerks, from at least one High Court practice and one district-court practice. One hour each, structured around section 2.
2. **Order samples.** Ask each firm for 30 to 50 recent orders in the form they actually receive them. This answers ADV-10 and OQ-D6 with evidence and seeds the golden set (OQ-D1).
3. **Observation.** Watch one clerk and one associate deal with the day's orders after court. Note what they write down, where, and what they check.
4. **Labelling workshop.** Label 20 orders together with two advocates to settle ADV-03, ADV-04 and ADV-14 before the labelling guidelines are written.
5. **Usability test.** Put the review screen in front of an advocate, an associate and a clerk at M4, on a phone and a desktop, to answer ADV-16 and OQ-P3.
