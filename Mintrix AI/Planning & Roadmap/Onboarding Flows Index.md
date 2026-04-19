# Onboarding Flows Index

Master index of every onboarding flow in the Mintrix system. Use this as the single entry point when deciding what to wireframe next, closing open questions, or auditing coverage gaps. Detailed specs live in the two source documents below — this file is navigation only.

**Source documents:**
- `[Base]` → [[Onboarding User Flows]] — 7 persona flows + cross-cutting patterns
- `[Extended]` → [[Extended Onboarding Flows]] — 8 Ops sub-role flows + ERP, Express Mode, Calibration governance

---

## Status Key

| Symbol | Meaning |
|:---|:---|
| ✅ **Ready** | Fully specified. No critical blockers. Can wireframe now. |
| ⚠️ **Partial** | Flow specified. One or more edge cases or steps have open questions. Can begin wireframing; flag blocked steps. |
| 🔴 **Blocked** | One or more steps cannot be designed until an open question resolves. Do not wireframe yet. |
| 📋 **Stub** | Referenced in system flows but not yet written as a full spec. |

---

## At a Glance

| Metric | Count |
|:---|:---|
| Total flows | 20 |
| ✅ Ready | 6 |
| ⚠️ Partial | 12 |
| 🔴 Blocked | 2 |
| 📋 Stub | 1 |
| — | — |
| Flows in Base doc | 10 |
| Flows in Extended doc | 10 |

---

## Master Table

| ID   | Flow Name                               | Persona                 | Modality            | Status     | Source       | Key Blockers                                       |
| :--- | :-------------------------------------- | :---------------------- | :------------------ | :--------- | :----------- | :------------------------------------------------- |
| F-00 | Internal Setup by Mintrix               | Mintrix team            | —                   | 📋 Stub    | Implied      | Not yet documented                                 |
| F-01 | Setup Mode Detection                    | System                  | —                   | ⚠️ Partial | `[Base]`     | Detection criteria / thresholds (OQ #1)            |
| F-02 | Chain Owner Onboarding                  | Chain Owner             | Desktop             | ✅ Ready    | `[Base]`     | —                                                  |
| F-03 | School Admin — Guided Mode (Phases 1–6) | School Admin            | Desktop             | ✅ Ready    | `[Base]`     | —                                                  |
| F-04 | School Admin — Express Mode             | School Admin            | Desktop             | ⚠️ Partial | `[Extended]` | Detection threshold; self-select vs auto-route     |
| F-05 | ERP Integration                         | School Admin            | Desktop             | ⚠️ Partial | `[Extended]` | Phase 5 ordering (OQ #12); ERP vendor list         |
| F-06 | HOD First-Run                           | HOD                     | Desktop             | ⚠️ Partial | `[Base]`     | Invite trigger path (OQ #4); enum mapping (OQ #16) |
| F-07 | Principal First-Run                     | Principal               | Desktop             | ⚠️ Partial | `[Base]`     | Structural role (OQ #21); Day-1 approval scope     |
| F-08 | Teacher First-Run                       | Teacher                 | Mobile              | ✅ Ready    | `[Base]`     | —                                                  |
| F-09 | Transport Manager First-Run             | Transport Manager       | Mobile              | ✅ Ready    | `[Extended]` | —                                                  |
| F-10 | Librarian First-Run                     | Librarian               | Desktop             | ✅ Ready    | `[Extended]` | —                                                  |
| F-11 | Inventory Manager First-Run             | Inventory Manager       | Desktop             | ✅ Ready    | `[Extended]` | Enum inferred as `admin` (OQ #6 scope)             |
| F-12 | Fee Counter Staff First-Run             | Fee Counter Staff       | Desktop             | ⚠️ Partial | `[Extended]` | Enum (OQ #6); counter station model                |
| F-13 | School Clerk First-Run                  | School Clerk            | Desktop             | ⚠️ Partial | `[Extended]` | Enum (OQ #6); cert template ownership              |
| F-14 | Sports Faculty First-Run                | Sports Faculty          | Mobile              | ⚠️ Partial | `[Extended]` | Enum (`teacher` vs `coordinator` vs custom)        |
| F-15 | Gate Keeper First-Run                   | Gate Keeper             | Mobile              | 🔴 Blocked | `[Extended]` | Enum (OQ #6); device pairing spec (OQ #18)         |
| F-16 | Peon Onboarding                         | Peon                    | Mobile (simplified) | 🔴 Blocked | `[Extended]` | Enum (OQ #6); activation channel (OQ #19)          |
| F-17 | Parent First-Run                        | Parent                  | Mobile / WhatsApp   | ⚠️ Partial | `[Base]`     | WhatsApp path (OQ #13); consent fields (OQ #20)    |
| F-18 | Student First-Run                       | Student                 | Mobile              | ⚠️ Partial | `[Base]`     | Credential delivery (OQ #14); age/consent model    |
| F-19 | Calibration Period Governance           | Principal · Chain Owner | Desktop             | ⚠️ Partial | `[Extended]` | Duration 7 vs 14 days; HOD approval hierarchy      |

---

## Category 1 — System Infrastructure

These flows are not user-facing but govern how Mintrix routes every other flow. They must be resolved before any Admin path can be finalised.

### F-00 · Internal Setup by Mintrix 📋 Stub

| Field | Value |
|:---|:---|
| Persona | Mintrix internal team |
| Trigger | Contract signed, school provisioned |
| Output | Chain Owner receives credentials OR School Admin receives activation email (standalone school) |
| Source | `[Base]` — implied by System-Level Flow Map |
| Status | 📋 Stub — no spec written |
| Next step | Define what Mintrix configures before handoff: tenant creation, board preset seeding, activation email trigger |

### F-01 · Setup Mode Detection ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | System (no actor — auto-routed) |
| Trigger | School Admin or Chain Admin first activates a school instance |
| Decision | <150 students → Express Mode (F-04) · 1–6 depts → Guided Mode (F-03) · Multi-school → Enterprise (F-02 → F-03) |
| Source | `[Base]` § System-Level Flow Map |
| Status | ⚠️ Partial |
| Blockers | Detection thresholds not enumerated (student count only? also staff count? dept count?). Self-select vs auto-route decision pending. |

---

## Category 2 — Admin Pipeline

The school setup pipeline. Senior actors — Chain Owner and School Admin — drive every downstream persona's activation.

### F-02 · Chain Owner Onboarding ✅ Ready

| Field | Value |
|:---|:---|
| Persona | Chain Owner |
| Modality | Desktop |
| Entry | Out-of-band credential delivery by Mintrix internal team |
| Steps | Login → Org Profile → Add Schools → Invite School Admins → Portfolio View (monitor) → Calibration approvals |
| Source | `[Base]` § Chain Owner |
| Status | ✅ Ready |
| Open Qs | Org Profile field list (OQ #8); does Org Profile pre-seed Phase 1 fields for each school (OQ #7)? |

### F-03 · School Admin — Guided Mode (Phases 1–6) ✅ Ready

| Field | Value |
|:---|:---|
| Persona | School Admin |
| Modality | Desktop |
| Entry | Activation email — "Activate your school" |
| Steps | Admin Home (checklist) → Phase 1 Profile → Phase 2 Modules → Phase 3 Academic Structure → Phase 4 Staff CSV → Phase 5 Student CSV → Phase 6 Policy Activation |
| Duration | 2–4 hours across multiple sessions |
| Source | `[Base]` § School Admin |
| Status | ✅ Ready |
| Notes | Every phase has "skip for now"; skips resurface as low-severity signals on Admin Home. Phase 2 Communication toggle gates Phase 5 parent messaging — must warn at toggle-off. |
| Open Qs | Admin personal profile vs school data separation; ERP ordering vs Phase 5 (OQ #12 — see F-05). |

### F-04 · School Admin — Express Mode ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | School Admin |
| Modality | Desktop |
| Entry | Setup Mode Detection routes here for <150 students, no departments |
| Steps | Express Welcome → Phase 1 condensed → Quick Module pick (3 tiles) → Sections + subjects → Staff quick-add (rows) → Student quick-add (rows) → Policy defaults (pre-ticked) → Express Admin Home |
| Duration | <40 minutes, single session |
| Source | `[Extended]` § Part C |
| Status | ⚠️ Partial |
| Key diffs from F-03 | No HOD delegation. No CSV required. Phase 6 policies pre-ticked with one-click activate. Time-elapsed header ("18 min in") replaces step counter. |
| Blockers | Detection threshold (student count only or also staff/dept?); self-select vs auto-route; Express Chain Owner path undefined. |
| Upgrade path | If staff >20 or Admin creates a department → non-blocking banner offers Guided Mode switch. Data preserved. |

### F-05 · ERP Integration ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | School Admin |
| Modality | Desktop |
| Trigger | Optional — Admin elects to import from existing ERP (Fedena, etc.) |
| Timing | Slots between Phase 5 and Phase 6 — or parallel to Phase 5 (ordering unresolved, OQ #12) |
| Steps | ERP Decision → Vendor Selection → Connection Config → Connection Test → Initial Data Pull → Identity Resolution UI → Historical Event Generation (90 days) → Sync Config → ERP Monitor |
| Source | `[Extended]` § Part B |
| Status | ⚠️ Partial |
| Blockers | Phase 5 + ERP ordering (OQ #12); full ERP vendor list; conflict precedence (CSV record vs ERP record); bi-directional sync legal copy |
| Notes | Default mode: read-only. Write-back requires explicit opt-in + data sovereignty notice. Identity Resolution UI: 3-column (ERP record / Mintrix record / confidence score). |

---

## Category 3 — Mid-Tier Activation

Activated downstream of the Admin pipeline. HOD and Principal are typically imported via Phase 4 Staff CSV.

### F-06 · HOD First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | HOD |
| Modality | Desktop |
| Entry | Invite email — triggered by Admin at Phase 2 (dept activation) OR Phase 4 (CSV import). Path unresolved (OQ #4). |
| Steps | Invite received → HOD Home → Confirm profile → Hierarchical Delegation UI (scope teachers/subjects/rooms) → Invite remaining teachers → Autonomy Pref Cards → Department Academic Overview |
| Source | `[Base]` § HOD |
| Status | ⚠️ Partial |
| Blockers | OQ #4 (Phase 2 vs Phase 4 invite trigger changes step order). OQ #16 (HOD enum mapping — `coordinator`?). |
| Notes | If Phase 4 CSV pre-mapped teachers, HOD sees "review + adjust" state, not a blank scope picker. HOD who is also a Teacher gets a role switcher on Home. |

### F-07 · Principal First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | Principal |
| Modality | Desktop |
| Entry | Phase 4 activation email — "Welcome, Principal" |
| Steps | Confirm profile (photo/phone/signature) → Principal Home → First-run tour (Calibration / approvals / pulse) → Confirm approval boundaries → Day 1–14 Calibration View |
| Source | `[Base]` § Principal |
| Status | ⚠️ Partial |
| Blockers | OQ #21 (pipeline actor vs passive Phase 4 subject — does Principal invite HODs?). Day-1 approval scope: autonomy upgrades only or also Admin escalations? |
| Notes | Trust stage: Skeptical Observer. Every AI surface must show "why" trail. Pulse Indicator shows Calibration state from Phase 6 completion onward. |

---

## Category 4 — Staff First-Run

### F-08 · Teacher First-Run ✅ Ready

| Field | Value |
|:---|:---|
| Persona | Teacher |
| Modality | Mobile |
| Entry | Phase 4 activation email → deep link → app install |
| Steps | Deep link → Confirm minimal profile (photo/phone/language) → Review assigned subjects + sections → Preview timetable scaffold (if pre-mapped) → Teacher Home (Morning Briefing) |
| Source | `[Base]` § Teacher |
| Status | ✅ Ready |
| Notes | Copilot shows "warming up" state if Phase 3 AI toggle off or textbook indexing incomplete. Teacher who is also a Parent gets a role switcher. "Not my section" correction routes to HOD. |
| Open Qs | Bottom Tab Bar slots (Home/Library/Inbox/Reports — confirm). Minimal profile field list (OQ #2). |

---

## Category 5 — Operational Staff Sub-Roles

All 8 Operational Staff sub-roles share a common entry skeleton (email → install → minimal profile) then diverge at domain setup. The shared skeleton is documented in `[Base]` § Operational Staff. Individual domain steps are in `[Extended]` § Part A.

**Common entry (all sub-roles except Peon):**
Receive Phase 4 email → install app (mobile) or open browser (desktop) → complete minimal profile (field list per OQ #2) → diverge at domain setup.

**Phase 4 enum status:**

| Sub-Role | Enum Value | Readiness |
|:---|:---|:---|
| Transport Manager | `transport_admin` (direct) | ✅ Ready |
| Librarian | `librarian` (direct) | ✅ Ready |
| Inventory Manager | `admin` (inferred) | ✅ Ready |
| Fee Counter Staff | `finance_admin` (inferred) | ⚠️ Partial |
| School Clerk | `admin` (inferred) | ⚠️ Partial |
| Sports Faculty | `teacher` or `coordinator` (inferred) | ⚠️ Partial |
| Gate Keeper | ❌ No enum value | 🔴 Blocked |
| Peon | ❌ No enum value | 🔴 Blocked |

---

### F-09 · Transport Manager First-Run ✅ Ready

| Field | Value |
|:---|:---|
| Modality | Mobile |
| Phase 4 enum | `transport_admin` (direct match) |
| Domain setup | Route Setup (name/vehicle/driver/stops) → Vehicle + driver roster → Transport Home |
| Source | `[Extended]` § A1 |
| Status | ✅ Ready |
| Open Qs | Are stops added at setup or dynamically? Live map view from Day 1 or after GPS module config? |

### F-10 · Librarian First-Run ✅ Ready

| Field | Value |
|:---|:---|
| Modality | Desktop |
| Phase 4 enum | `librarian` (direct match) |
| Domain setup | Library sections → Catalogue CSV import (optional) → Circulation config (borrow days, fines, max books) → Library Home |
| Source | `[Extended]` § A2 |
| Status | ✅ Ready |
| Notes | Catalogue import: optional CSV (title/author/isbn/section/copies). Defaults: 14-day borrow, ₹2/day fine, max 2 books. |
| Open Qs | Fine integration with Finance module (F-12)? Librarian role in Phase 3 textbook indexing? |

### F-11 · Inventory Manager First-Run ✅ Ready

| Field | Value |
|:---|:---|
| Modality | Desktop |
| Phase 4 enum | `admin` (inferred — no direct value) |
| Domain setup | Store location setup → Stock CSV import (optional) → Reorder threshold config → Inventory Home |
| Source | `[Extended]` § A3 |
| Status | ✅ Ready |
| Notes | OQ #6 applies but does not block wireframing — `admin` mapping is workable. Custom Role `inventory_manager` is an option if OQ #6 is resolved to enum extension. |
| Open Qs | Custom Role vs `admin` mapping; reorder alert → Finance integration; annual stock-take scope. |

### F-12 · Fee Counter Staff First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Modality | Desktop |
| Phase 4 enum | `finance_admin` (inferred — no direct `fee_counter` value) |
| Domain setup | Counter station config (name/payment modes/opening float/receipt prefix) → Receipt template → Fee Counter Home |
| Source | `[Extended]` § A4 |
| Status | ⚠️ Partial |
| Blockers | Counter station model undecided (per-session vs per-staff daily reconciliation). Receipt template shared with Admin Finance module or per-counter? |
| Open Qs | OQ #6 enum; opening cash float model; shared-counter conflict in reconciliation. |

### F-13 · School Clerk First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Modality | Desktop |
| Phase 4 enum | `admin` (inferred — no direct value) |
| Domain setup | Certificate template activation (TC/Bonafide/Character) → Official register setup (Admission/Withdrawal) → Clerk Home |
| Source | `[Extended]` § A5 |
| Status | ⚠️ Partial |
| Blockers | Certificate templates: system-provided vs school-custom split undefined. Signatory authority — Principal must be onboarded before Clerk can issue. |
| Open Qs | OQ #6 enum; Clerk write vs read-only on Admission records; board-specific register format seeding from Phase 1. |

### F-14 · Sports Faculty First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Modality | Mobile |
| Phase 4 enum | `teacher` or `coordinator` (inferred — ambiguous; depends on whether Sports Faculty teaches a timetabled period) |
| Domain setup | Minimal profile (+ sport specialisation) → Facility assignment (grounds/courts/stores) → Sport category activation → Sports Home |
| Source | `[Extended]` § A6 |
| Status | ⚠️ Partial |
| Blockers | Enum ambiguity (`teacher` vs `coordinator` vs Custom Role `sports_faculty`) affects what timetable scaffold they receive. |
| Open Qs | Mobile shell — Teacher shell (4-slot) or Sports-specific? Physical fitness records in student holistic profile or Sports domain only? |

### F-15 · Gate Keeper First-Run 🔴 Blocked

| Field | Value |
|:---|:---|
| Modality | Mobile (icon-driven; may require Admin-assisted activation) |
| Phase 4 enum | ❌ No value — `security` / `gate_keeper` do not exist |
| Domain setup | Gate assignment → 🔴 Device pairing (QR/OTP/biometric — vendor spec blocked) → Gate Keeper Home |
| Source | `[Extended]` § A7 |
| Status | 🔴 Blocked |
| Blockers | **OQ #6** — enum extension or Custom Role? Determines activation email and role assignment. **OQ #18** — QR, OTP, or biometric device pairing? Vendor spec required. |
| Notes | Device pairing is load-bearing for the "student release" trust scenario — the core persona anxiety. Cannot soft-launch without a pairing decision. |

### F-16 · Peon Onboarding 🔴 Blocked

| Field | Value |
|:---|:---|
| Modality | Mobile (simplified; icon-first; likely Admin-provisioned device) |
| Phase 4 enum | ❌ No value — `support_staff` / `peon` do not exist |
| Activation channel | 🔴 Email path is a mismatch. Proposed: Admin prints QR/PIN card; Peon scans or enters short code. |
| Domain setup | Admin marks `in_person_setup: true` → prints QR/PIN → Peon scans/enters → Name + photo confirm → Peon Home (tap-to-complete task queue) |
| Source | `[Extended]` § A8 |
| Status | 🔴 Blocked |
| Blockers | **OQ #6** — enum extension or Custom Role? **OQ #19** — exact activation channel (QR card / PIN card / Admin-taps-shared-device)? |
| UX constraints | No password. No AI Ask. No paragraph text. Task card = icon (48×48) + 2–3 word label + "Done" button. Push notification with audio. |

---

## Category 6 — End-User First-Run

Activated downstream of Phase 4 (Parent) and Phase 5 (Parent + Student).

### F-17 · Parent First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | Parent |
| Modality | Mobile app OR WhatsApp-native |
| Entry | Phase 5 welcome SMS/email (conditional on Phase 2 `communication` module being active) |
| Steps | Welcome SMS/email → Channel branch (WhatsApp handshake OR app deep link) → OTP verify → Consent capture → Link children → Parent Home |
| Source | `[Base]` § Parent |
| Status | ⚠️ Partial |
| Blockers | **OQ #13** — WhatsApp first-class activation path or post-activation channel? Determines whether WA path includes OTP + consent or just notification relay. **OQ #20** — Parent consent fields (regulatory scope). |
| Notes | If `communication` module inactive in Phase 2, Parent gets no welcome at all — fallback path needed. Multi-child, multi-school Parent → Person Node merge during OTP. |

### F-18 · Student First-Run ⚠️ Partial

| Field | Value |
|:---|:---|
| Persona | Student |
| Modality | Mobile |
| Entry | Credentials delivered — channel undefined (parent relay / class handout / separate channel) |
| Steps | Credentials received → First login (+ optional voice) → Privacy Card ("What Mintrix shares with teachers") → Avatar + nickname → Student Home (Tutor active or "warming up") → Gap Map |
| Source | `[Base]` § Student |
| Status | ⚠️ Partial |
| Blockers | **OQ #14** — Credential delivery channel. **OQ #15** — Student trust model (binary privacy-gated, not 4-stage arc). Age thresholds for independent login. |
| Notes | Tutor activates only after Phase 3 AI toggle + textbook indexing — first login before this yields "Tutor warming up" state. Minor consent captured in Parent flow, not Student. |

---

## Category 7 — Post-Setup Governance

### F-19 · Calibration Period Governance ⚠️ Partial

| Field | Value |
|:---|:---|
| Personas | Principal (daily actor) · Chain Owner (weekly actor) · School Admin (passive visibility) |
| Modality | Desktop |
| Trigger | Phase 6 Policy Activation completion — Pulse Indicator flips to Calibration state |
| Duration | 7–14 days (vault divergence — using 14 as ceiling pending resolution) |
| Principal rhythm | Daily 5–10 min: review Autonomy Proposals queue → Approve / Adjust / Decline |
| Chain Owner rhythm | Weekly: Portfolio View aggregate — school × calibration day × proposals approved/pending × avg approval time |
| End state | Calibration Summary screen (Day 14) → Pulse flips to Normal (dot hidden) |
| Source | `[Extended]` § Part D |
| Status | ⚠️ Partial |
| Blockers | Calibration duration (7 vs 14 days — vault conflict). HOD approval hierarchy for dept-level proposals. Adjust-with-constraint data model. Auto-close on high velocity: yes/no? |
| Key screen | Proposal card anatomy: Agent + action · Current level · Proposed level · Evidence ("14 of 14 drafts approved without edit") · What changes · Boundary controls. |

---

## Open Questions Tracker

Consolidated from `[Base]` and `[Extended]`. Sorted by urgency.

### Critical — Blocks wireframing

| OQ | Question | Blocks |
|:---|:---|:---|
| **#6** | Phase 4 enum extension vs Custom Role for missing Ops sub-roles | F-15 Gate Keeper, F-16 Peon, F-11/12/13/14 (partial) |
| **#18** | Gate Keeper device pairing spec — QR, OTP, or biometric? Vendor? | F-15 Gate Keeper |
| **#19** | Peon activation channel — QR card, PIN card, or Admin-taps-shared-device? | F-16 Peon |
| **#4** | HOD invite trigger — Phase 2 (dept activation) or Phase 4 (CSV)? | F-06 HOD |
| **#13** | WhatsApp activation path — first-class or post-activation channel? | F-17 Parent |
| **#14** | Student credential delivery channel | F-18 Student |
| **#21** | Principal — pipeline actor (invites HODs) or passive Phase 4 subject? | F-07 Principal |

### High — Blocks key steps

| OQ | Question | Blocks |
|:---|:---|:---|
| **#2** | Minimal profile field list (name, phone — what else?) | F-06 HOD, F-07 Principal, F-08 Teacher, F-09–F-16 all Ops |
| **#16** | HOD ↔ Phase 4 role mapping — `coordinator`? DEPT_ADMIN system-role assignment? | F-06 HOD |
| **#17** | Double-assignment tension — if Phase 4 CSV pre-mapped teachers, HOD sees review vs blank? | F-06 HOD scope UI |
| **#20** | Parent consent fields + regulatory scope (COPPA-equivalent for India) | F-17 Parent |
| **#12** | ERP integration ordering — parallel to Phase 5 or strictly after? | F-05 ERP |
| **#15** | Student trust model — binary privacy-gated vs 4-stage arc | F-18 Student |

### Medium — Affects UX but not blocking

| OQ | Question | Affects |
|:---|:---|:---|
| **#7** | Does Org Profile auto-seed each school's Phase 1 fields? | F-02 Chain Owner, F-03 Admin |
| **#8** | What fields exist in Org Profile? | F-02 Chain Owner |
| **Cal-1** | Calibration duration — 7 vs 14 days? (Vault conflict.) | F-19 Calibration |
| **Cal-2** | HOD approvals for dept-level proposals — HOD or always Principal? | F-19 Calibration |
| **Exp-1** | Express Mode detection — student count only or also staff + dept count? | F-01, F-04 |
| **Exp-2** | Can Admin self-select Express vs Guided, or auto-routed only? | F-01, F-04 |
| **ERP-3** | Conflict precedence — Phase 5 CSV record wins or ERP record wins? | F-05 ERP |

---

## Wireframe Priority Order

Suggested sequencing based on status + downstream dependencies.

| Priority | Flow | Rationale |
|:---|:---|:---|
| 1 | F-03 School Admin Guided (Phases 1–6) | Longest path; activates all other personas |
| 2 | F-08 Teacher First-Run | Highest-volume daily user; ready |
| 3 | F-09 Transport Manager | Ready; unblocked; quick win |
| 4 | F-10 Librarian | Ready; unblocked; quick win |
| 5 | F-11 Inventory Manager | Ready; inferred enum is workable |
| 6 | F-02 Chain Owner | Ready; gates Enterprise mode |
| 7 | F-07 Principal | Partial; start non-blocked steps (profile, Home, tour) |
| 8 | F-04 Express Mode | Partial; start condensed Phases 1/3 screens |
| 9 | F-17 Parent | Partial; start app-path (OTP/consent) before WhatsApp path |
| 10 | F-18 Student | Partial; start Privacy Card + Home screens |
| 11 | F-19 Calibration | Partial; start Principal proposal queue; defer duration decision |
| 12 | F-06 HOD | Partial — defer until OQ #4 closes |
| 13 | F-05 ERP Integration | Partial — defer until OQ #12 closes |
| 14 | F-12 Fee Counter Staff | Partial — defer until counter model decided |
| 15 | F-13 School Clerk | Partial — defer until cert template ownership resolved |
| 16 | F-14 Sports Faculty | Partial — defer until enum decision |
| — | F-15 Gate Keeper | 🔴 Hold until OQ #6 + OQ #18 close |
| — | F-16 Peon | 🔴 Hold until OQ #6 + OQ #19 close |
| — | F-00 Internal Setup | 📋 Spec first, then wireframe |
| — | F-01 Setup Mode Detection | 📋 Resolve detection criteria first |

---

Parent Document: [[MOC]]
Related: [[Onboarding User Flows]], [[Extended Onboarding Flows]], [[Onboarding UX Research]], [[Onboarding Screen Specs]], [[Screen Flow Specs]], [[Setup Modes]], [[School Onboarding Engine]], [[Calibration Period]], [[ERP Integration Engine]]
Source: Synthesized from [[Onboarding User Flows]] and [[Extended Onboarding Flows]]. All flow statuses and blocker references verified against source documents as of 2026-04-18.
