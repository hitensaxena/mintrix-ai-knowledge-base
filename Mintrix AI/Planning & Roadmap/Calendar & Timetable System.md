# Calendar & Timetable System

> Module inside Mintrix AI. Not a standalone calendar. Not a Google Calendar clone. Not a school ERP. The institutional nervous system that orchestrates academic, operational, and communication rhythm.

## §0. Charter

The Calendar + Timetable module is the **temporal spine** of Mintrix. Every Activity in the system is either (a) authored into time by a role with authority, or (b) derived from time by an agent. Every Signal fires relative to a calendar event. Every approval has a deadline. Every workflow has a rhythm.

**Two surfaces, one engine:**
- **Timetable** — the recurring, constraint-bound weekly schedule of periods, teachers, rooms, sections. High-density, grid-native, low-change.
- **Calendar** — the event-driven overlay of exams, PTMs, fee cycles, admissions, transport, compliance, interventions. Low-density, chronological, high-change.

They share one backend. They share one audit trail. They share one notification pipeline. They never fork.

This document is implementation-grade. It is the product brief, the engineering spec, the UX specification, and the workflow contract in one place.

---

## §1. Product Strategy

### 1.1 Why this module must exist

School scheduling is the single largest recurring source of operational friction in Indian K-12 — and the one area where the pain is universal, daily, and high-stakes.

| Pain | Current reality | Cost |
|---|---|---|
| Weekly timetable creation | 2–4 weeks, manual, spreadsheet-based, iterated in person | 40–80 principal/coordinator hours per academic year |
| Teacher leave handling | Phone calls, WhatsApp, handwritten "substitution register" | 15–25% of teacher absences result in free periods (students unsupervised) |
| Exam scheduling | Excel + printed calendars + physical noticeboards | Conflicts caught late; reroutes done ad-hoc |
| Parent communication timing | Disconnected from academic calendar | Fee reminders arrive during exam week; PTMs clash with tests |
| Substitute allocation | Senior teacher walks the corridors | Teacher workload imbalance invisible |
| Cross-module awareness | None | Transport doesn't know about exam-day early release; finance doesn't know fees-due clashes PTA week |

The calendar is **not** a view over the database. It is the **authoring surface** for institutional time.

### 1.2 Why current systems fail

| Category                     | Examples                                         | Why it fails for Mintrix's ambition                                                                                                                     |
| ---------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| School ERPs                  | Fedena, Teachmint, MyClassCampus, Campus 365     | Timetable is a checkbox feature. Rule-based solvers with opaque failures. No AI. No cross-module orchestration. No awareness of intervention calendars. |
| Consumer calendars           | Google Calendar, Notion Calendar, Apple Calendar | No roles, no constraints, no approvals, no academic domain model. Infinite flexibility = zero fit.                                                      |
| AI personal scheduling       | Motion, Reclaim.ai, Fantastical                  | Individual-oriented. Don't model a teacher-student-parent-principal quadrilateral. No institutional workflows.                                          |
| Booking tools                | Cal.com, Calendly                                | Single-dimensional slot availability. Not constraint solvers.                                                                                           |
| Dedicated timetable software | aSc TimeTables, FET, Untis                       | Deep constraint solvers. Zero UX. Zero workflow integration. Output is a PDF.                                                                           |

The gap: **nobody combines a real constraint engine with a real workflow engine with a real agent layer.** That is Mintrix's lane.

### 1.3 Strategic positioning

We build what Linear built for engineering rhythm, Notion Calendar built for knowledge-worker scheduling, Motion built for individual AI scheduling — applied to a **vertical institutional context** where the constraints (board syllabus, teacher eligibility, room specialisation, exam boards, regulatory calendars) are dense, domain-specific, and legally binding.

**Differentiation:**
1. **Constraint solver is a first-class citizen**, not a batch job. Every edit re-evaluates in < 200ms.
2. **Every time-bound workflow lives here** — not just "events". Approvals, interventions, reminders, fee cycles.
3. **AI is a co-author, not a generator.** It proposes; humans approve. The Progress State Machine gates autonomy per §6.4.
4. **Calendar is the orchestrator**, not a widget. Cross-module events reconcile here before executing.

### 1.4 Acceptance bar (what "good" means)

- A principal can generate a publishable timetable for a 1200-student, 60-teacher school in **< 4 hours** of total human time (from blank to approved).
- A teacher absence reported at 7:30 AM has a substitute assigned, the substitute notified, the class informed, and parents messaged (where policy requires it) **before first period** (typically 8:30 AM) — without the principal touching it.
- Any event in any module (fee due, exam, PTM, inspection, bus breakdown) surfaces in the relevant roles' calendar within 30 seconds of being authored.
- Zero "silent" scheduling conflicts. Every conflict is either blocked, flagged, or explicitly overridden with an audit trail.

---

## §2. User Role Architecture

Fourteen role archetypes. For each: daily / weekly / monthly / seasonal touchpoints, escalation paths, approval dependencies, and AI surface.

Calendar permissions follow the persona matrix established in [[DESIGN.md]] § 5.6 and [[Non-Negotiable Rules]] (RLS scoped by `school_id`; chain owner sees aggregated views but never writes across school boundaries without explicit auth scope).

### 2.1 School Owner / Chain Owner

- **Rhythm:** monthly primary, weekly scan. Desktop-only.
- **Daily:** nothing (by design — if a chain owner is in the calendar daily, Principal escalation is broken).
- **Weekly:** glance at cross-campus anomalies flagged by Anomaly Agent (e.g. one school has 40% more substitutions than peers).
- **Monthly:** approve chain-level calendar artifacts (board exam schedule rollups, chain-wide PTM cadence, inspection readiness). Approve budget-impacting events (sports tournaments, board-level workshops).
- **Seasonal:** academic-year rollover (approve the year's draft calendar); admissions-cycle calibration; board-result publication cadence.
- **Escalations received:** any event requiring >1 school's concurrent participation; any compliance-calendar miss; any multi-school teacher allocation.
- **AI surface:** monthly narrative generation ("April at Greenfield Trust — Riverside had 3× normal substitutions; here's the root cause"), cross-campus anomaly detection, policy-level recommendation ("consider a chain-wide holiday on Apr 22 — 3 of 4 campuses have overlapping events").

### 2.2 Principal

- **Rhythm:** daily morning + per-exception. Desktop primary, mobile for mornings.
- **Daily:** approve overnight AI proposals (substitutions, calendar reshuffles); review calibration queue; approve/reject exception-mode workflows (see [[School Onboarding Engine]] § 11).
- **Weekly:** publish next week's timetable (or approve AI-generated draft); approve exam block insertions; approve fee-cycle calendar variations.
- **Monthly:** approve month's academic calendar; approve PTM schedule; approve board-compliance deadlines.
- **Seasonal:** lock academic-year calendar (pre-year); approve annual exam schedule (mid-year); sign off on board results window (end-year).
- **Escalations received:** any Tier-3 approval (§ 7.4), any policy override, any constraint violation requiring override, any agent autonomy-upgrade proposal (L1→L2, L2→L3).
- **AI surface:** morning briefing (3 items max), autonomy proposals, leading-indicator dashboards (engagement pacing, substitute rate), "what changed overnight" digest.

### 2.3 Vice Principal

- **Rhythm:** daily. Desktop primary.
- **Daily:** execute substitutions the Principal didn't auto-approve; handle teacher day-of leaves; supervise exam conduct; handle emergency rescheduling.
- **Weekly:** audit substitute-load balance across teachers; review parity deviation across sections; publish next-week duty roster.
- **Monthly:** prepare monthly academic review for Principal; own PTM logistics calendar.
- **Seasonal:** own exam-week conduct calendar; own sports day / annual day operational calendar.
- **Escalations:** receives pre-principal screening from Academic Coordinator.
- **AI surface:** substitute recommendations, workload balance alerts, exam-week conflict detector.

### 2.4 Academic Coordinator

- **Rhythm:** weekly primary, daily for board classes. Desktop primary.
- **Daily:** monitor Grade 10 / 12 pacing parity (board class lag is career-level risk); approve same-day curriculum swaps.
- **Weekly:** run AI-assisted timetable generation for next week; approve HOD-proposed curriculum pacing adjustments; publish Monday timetable by Friday EOD.
- **Monthly:** finalise internal assessment calendar; coordinate with external examiners.
- **Seasonal:** own the entire academic calendar — academic year setup, term breaks, exam blocks, result-publication windows.
- **Escalations sent:** to Principal for policy-impacting changes; to VP for operational.
- **AI surface:** timetable draft generation, pacing parity scans, syllabus-coverage projections, exam-readiness heatmaps.

### 2.5 HOD (Head of Department)

- **Rhythm:** weekly + daily pacing check. Desktop primary.
- **Daily:** scan teacher parity within department; review student risk signals tagged to department subjects.
- **Weekly:** approve section-level pacing adjustments; coordinate joint re-teach sessions; balance teacher workload within department.
- **Monthly:** department-level exam setting + moderation.
- **Seasonal:** syllabus planning for next term; textbook-upload coordination (feeds Tutor Agent's curriculum model).
- **Escalations sent:** academic risk to Principal; workload issues to VP.
- **AI surface:** cross-section parity view (§ 4.4 in persona dashboards), teacher-support queue, topic-mastery heatmap.

### 2.6 Teacher

- **Rhythm:** daily heavy. Mobile primary, desktop for planning.
- **Daily:** view today's periods + any substitutions; mark attendance; approve/send Mintrix-drafted parent messages; review tomorrow's lesson plans.
- **Weekly:** review next-week timetable; file planned leaves; review student-attention queue.
- **Monthly:** internal assessment authoring; PTM slot booking.
- **Seasonal:** annual syllabus planning; exam duty roster.
- **Escalations sent:** student concerns to Class Teacher / HOD; leave requests to VP.
- **AI surface:** 3-item morning briefing, parent-message drafts awaiting approval, lesson-plan prompts, substitute offers (optional pickups).

### 2.7 Class Teacher (subrole of Teacher)

- **Rhythm:** daily + event-driven.
- **Daily:** own the attendance signal for that section; receive every section-level alert (attendance anomaly, behaviour flag, fee-default affecting a student).
- **Weekly:** PTM coordination if in that week's rotation.
- **Escalations received:** all section-level red flags from any agent.
- **Escalations sent:** academic concerns to HOD; pastoral to VP.
- **AI surface:** section-level dashboard view, at-risk student queue.

### 2.8 Student

- **Rhythm:** daily. Mobile-only.
- **Daily:** today's timetable (with any substitutions); homework due; quiz reminders; Tutor Agent suggestions.
- **Weekly:** exam-readiness nudges for upcoming assessments.
- **Monthly:** exam schedule.
- **Seasonal:** academic-year view; board-exam countdown (senior classes).
- **Escalations:** none authored by student. Privacy-first — the agent is advocate, not surveillance.
- **AI surface:** private tutor chat, Gap Map (never shown to parent or teacher), private study schedule suggestions.

### 2.9 Parent

- **Rhythm:** event-driven. Mobile-only. WhatsApp-native.
- **Daily:** receive selected notifications (absence if unnotified, early-release, transport delay).
- **Weekly:** week-ahead view of their child's schedule; conversation prompt from Mintrix.
- **Monthly:** PTM booking; fee cycle reminder; exam schedule.
- **Seasonal:** admissions re-confirmation; board-exam schedule; result-publication window.
- **Escalations sent:** leave/absence requests through pre-approved channels.
- **AI surface:** curriculum-specific conversation prompts, week-ahead digest, simplified views only.

### 2.10 Finance Admin

- **Rhythm:** monthly heavy. Desktop.
- **Daily:** reconcile day's collections.
- **Weekly:** review fee-pipeline funnel (§ 3.G); approve reminder batches authored by Fee Agent.
- **Monthly:** term-fee billing cycle; late-fee escalations; scholarship disbursements.
- **Seasonal:** annual fee structure publication; admissions-fee handling.
- **Escalations:** fee-default to Principal at Day 21; legal at Day 35 (policy-configurable).
- **AI surface:** Fee Agent's reminder drafts, defaulter-risk predictions, payment-timing heatmap.

### 2.11 HR Admin

- **Rhythm:** weekly + seasonal. Desktop.
- **Daily:** approve same-day leave; track attendance-cum-payroll.
- **Weekly:** process payroll inputs.
- **Monthly:** payroll run; leave-balance reconciliation; contract renewals.
- **Seasonal:** annual appraisal cycle; recruitment calendar; onboarding schedule for new teachers (links to [[School Onboarding Engine]]).
- **Escalations:** teacher disciplinary to Principal; contract to Chain Owner.
- **AI surface:** leave-balance dashboards, substitute-cost calculators, attrition-risk predictions.

### 2.12 Transport Manager

- **Rhythm:** daily live + weekly compliance. Mobile primary for live ops; desktop for compliance.
- **Daily:** live-track 5–15 buses; handle delays; log incidents; verify driver compliance.
- **Weekly:** review weekly incident digest; compliance cert check.
- **Monthly:** route optimisation; driver review.
- **Seasonal:** route redesign for new academic year; fitness-cert renewals.
- **Escalations:** any safety incident to Principal + parents (auto); fatalities (never — to Chain Owner + legal immediately).
- **AI surface:** live-route ETA predictions, auto-parent-notify on delays, compliance countdown, anomaly detection (route attendance drops).

### 2.13 Front Office

- **Rhythm:** daily heavy. Desktop.
- **Daily:** visitor logging; phone calls; parent walk-ins; document collection.
- **Weekly:** admissions inquiry follow-ups; transfer certificates.
- **Monthly:** records audit.
- **Escalations sent:** visitor-of-concern to Admin; urgent parent calls to Class Teacher.
- **AI surface:** visitor pre-brief (who's coming, what for), call-back queue.

### 2.14 Admissions Team

- **Rhythm:** seasonal (Jan–May heavy). Desktop.
- **Daily (in-season):** follow up on leads; schedule interviews; document verification.
- **Weekly:** funnel review (leads → form → docs → interview → confirmed).
- **Monthly:** cohort confirmation; admission-fee reconciliation.
- **Seasonal:** campaign calendar; entrance-test scheduling; offer-letter waves.
- **Escalations:** capacity-over to Principal; policy to Chain Owner.
- **AI surface:** admissions funnel dashboard, lead-quality scoring, interview-slot optimiser.

### 2.15 Operations Team

- **Rhythm:** daily + event-driven. Mix.
- Encompasses Peon, Gate Keeper, Sports Faculty, Librarian, Lab Assistant, Inventory Manager — see [[Personas/Operational Staff]].
- Each has a micro-calendar scoped to their responsibility (library issue hours, lab maintenance windows, sports-field bookings).
- **AI surface:** task queue sized per role; no broad calendar access.

---

## §3. Core Calendar Layers

Ten layers. Every calendar event belongs to exactly one layer (the authoring layer); it can **project** into any number of role views. Layers have distinct permission rules, default visibility, and automation behaviour.

### 3.A Academic Intelligence Calendar

- **Purpose:** curriculum pacing, exam blocks, assessment rhythm, syllabus coverage.
- **Authors:** Academic Coordinator, HOD, Principal (approvals only).
- **Consumers:** all roles except finance/transport/admissions.
- **Triggers:** term start; exam block; result window.
- **Automation:** Curriculum Agent projects syllabus-coverage pace vs. plan; flags 2-chapter-lag anomalies. Pacing signals route to HOD; escalations to Principal.
- **Escalation:** > 2 weeks pacing slip → HOD daily standup surfaces it; > 4 weeks → Principal signal.
- **UI:** term view, pacing heatmap, syllabus coverage ring per subject, exam-block ribbons.

### 3.B Operational Workflow Calendar

- **Purpose:** everything that's a deadline but not academic. Approvals due, document submissions, audit dates, maintenance windows.
- **Authors:** any role within permission scope.
- **Consumers:** the accountable role + their chain.
- **Triggers:** any workflow with a time-bound step.
- **Automation:** Workflow Engine surfaces T-7 / T-3 / T-1 reminders; Workflow Delay Prediction Agent flags at-risk tasks at T-5.
- **UI:** kanban + timeline hybrid; approvals queue.

### 3.C AI Auto-Scheduling Layer

- **Purpose:** where the Timetable Engine (§ 4) and workflow engine compose candidates. Non-human-editable directly; humans edit the outputs.
- **Authors:** AI agents.
- **Consumers:** human approvers.
- **Triggers:** weekly timetable build, substitute allocation, exam-slot allocation, PTM-slot allocation.
- **Automation:** all of it. This is the inner solver layer.
- **UI:** typically invisible — surfaces only as "Mintrix proposed this" prefixes. The explain-ability layer (§ 6.6) renders *why*.

### 3.D Leadership Decision Calendar

- **Purpose:** bounded-time decision surface for Principal / Chain Owner — their *approvals queue over time*.
- **Authors:** Mintrix (derived from workflow state machines).
- **Consumers:** Principal, Chain Owner only.
- **Triggers:** any decision pending > 24h that has a downstream dependency.
- **Automation:** Approval Bottleneck Detection Agent flags decisions blocking ≥ 2 other workflows.
- **UI:** Priority queue, not a calendar grid. "Decide now / Defer / Delegate" actions per item.

### 3.E Student Intervention Calendar

- **Purpose:** time-bound academic / behavioural / pastoral interventions per student.
- **Authors:** Class Teacher, HOD, VP (in ascending order of severity).
- **Consumers:** intervention owner + Principal (for oversight).
- **Triggers:** a student enters an at-risk state (attendance, academic, behaviour).
- **Automation:** Intervention Scheduler Agent proposes a 4-week plan with check-in dates; progress tracked against baseline.
- **Escalation:** missed intervention check-in → Class Teacher; 2 consecutive → HOD; 3 → Principal.
- **Privacy:** never shown to student or parent without explicit teacher share. Governed by [[Non-Negotiable Rules]] § privacy.
- **UI:** per-student intervention timeline; cohort view for HOD.

### 3.F Parent Communication Calendar

- **Purpose:** time-aware gating of outbound communication. Prevents fee reminders during exam week; prevents non-urgent comms during weekends.
- **Authors:** Mintrix (policy-driven).
- **Consumers:** all comms-authoring agents (Fee Agent, Attendance Agent, Comms Agent).
- **Triggers:** any outbound message proposal.
- **Automation:** each proposed message passes through the communication gate. Message queued, deferred, or sent per calendar context.
- **Rules** (examples):
  - No fee reminders during active exam blocks.
  - No non-emergency comms 10pm–7am.
  - No mass comms on declared holidays without Principal override.
  - PTM invitations prefer Tuesday/Wednesday; avoid Friday.
- **UI:** invisible to parents (it just works). Visible to Principal as a "held messages" queue with override.

### 3.G Fee + Finance Calendar

- **Purpose:** term-fee cycles, installment due dates, late-fee triggers, scholarship disbursement.
- **Authors:** Finance Admin, Fee Agent (drafts only).
- **Consumers:** Parents (simplified view), Finance, Principal.
- **Triggers:** term start, invoice generation date, due date, reminder tier.
- **Automation:** Fee Agent auto-schedules Tier-1 reminders (§ 4 example in persona dashboards); Tier-2 manual-approval; Tier-3 principal-gated.
- **UI:** funnel view + per-family timeline.

### 3.H Admissions Pipeline Calendar

- **Purpose:** admissions cycle from enquiry to confirmed enrollment.
- **Authors:** Admissions Team.
- **Consumers:** Admissions + Principal (escalations).
- **Triggers:** lead-capture, document-submission deadline, interview slot, offer-letter wave, confirmation deadline.
- **Automation:** Admissions Agent drafts follow-up comms, scores leads, suggests interview slots minimising principal-panel clashes.
- **UI:** funnel (§ 3 in persona dashboards for Admin home) + seasonal timeline.

### 3.I Transport + Logistics Calendar

- **Purpose:** route schedules, driver rosters, vehicle fitness renewals, insurance calendar, maintenance windows.
- **Authors:** Transport Manager.
- **Consumers:** Transport, Parents (route-level), Principal (incidents only).
- **Triggers:** route-timing change, driver leave, vehicle downtime, compliance deadline, incident.
- **Automation:** auto-parent-notify on delay ≥ 10 min; principal-alert on delay ≥ 25 min; compliance T-30/T-7/T-1 reminders.
- **UI:** live-ops primary; compliance secondary.

### 3.J Compliance + Documentation Calendar

- **Purpose:** board re-accreditation, inspection visits, fire/safety/health certs, HR compliance, tax filings.
- **Authors:** Admin + HR + Finance per scope.
- **Consumers:** Principal, Chain Owner (aggregated).
- **Triggers:** cert expiry, inspection notice, regulatory deadline.
- **Automation:** T-90 / T-30 / T-7 reminders; auto-packet generation (pulling relevant docs).
- **UI:** compliance watch list; Chain Owner portfolio view surfaces the most urgent across schools.

### Layer interaction contract

- Events **author** into exactly one layer.
- Events **project** into N views based on role permissions and layer visibility rules.
- Cross-layer conflicts (e.g. PTM scheduled during a fee-deadline week) are detected by the Conflict Agent and surfaced to the relevant owner.
- Layer policies are declarative (`policy.json` per layer) and auditable.

---

## §4. Timetable Engine — Deep Architecture

This is the critical section. The Timetable Engine is the constraint-satisfaction + optimisation core. Everything else in the calendar module depends on it.

### 4.1 Configuration inputs (the data model)

```
School Configuration
├── AcademicYear              { start_date, end_date, terms[] }
├── Term                      { start, end, working_days, holidays[] }
├── Shift                     { name, start, end, period_duration, break_structure }
├── Grade[]                   { name, board, stream, sections[] }
│   └── Section               { name, strength, homeroom, class_teacher_id }
├── Subject[]                 { name, grade_ids[], is_core, is_optional,
│                               requires_lab, weekly_periods, consecutive_max,
│                               board_weightage }
├── Teacher[]                 { name, qualifications[], subjects_eligible[],
│                               grades_eligible[], weekly_max_periods,
│                               consecutive_max, preferred_slots[],
│                               blocked_slots[], seniority_level,
│                               workload_weight }
├── Room[]                    { name, type, capacity, grade_suitability[],
│                               subject_compatibility[], fixed_for[] }
├── FixedBlock[]              { name, type, day_spec, time_spec,
│                               grade_applicability, priority,
│                               preemptable: false }
│   // e.g. Assembly Mon–Fri 07:45–08:00, Lunch daily 12:00–12:30
└── Policy                    { workload_balance_weight,
                                 morning_difficulty_weight,
                                 lab_pairing_weight,
                                 parity_weight,
                                 teacher_preference_weight,
                                 board_class_priority }
```

Every input is versioned. Changes trigger a re-solve of the affected range (not the whole year).

### 4.2 Hard constraints (inviolable)

Hard constraints, if violated, mean the timetable is **invalid** — cannot publish.

| ID | Constraint | Enforcement |
|---|---|---|
| H-01 | No teacher in two places at the same time | Solver + real-time validator |
| H-02 | No room double-booked | Solver + real-time validator |
| H-03 | Lab subject must be in a compatible room | Solver |
| H-04 | Teacher workload ≤ `weekly_max_periods` | Solver |
| H-05 | Teacher consecutive periods ≤ `consecutive_max` | Solver |
| H-06 | Fixed blocks (assembly, lunch, sports) inviolable | Hard-coded in solver |
| H-07 | Subject weekly-period minimum met | Solver |
| H-08 | Board-class (10, 12) slots protected from substitution cascading | Solver + substitute engine |
| H-09 | Teacher-blocked-slots honoured | Solver |
| H-10 | Grade-specific subjects only taught by eligible teachers | Input validation + solver |
| H-11 | No section gets a free period unless explicitly a "study hall" | Solver |
| H-12 | Principal-approved-only overrides require audit signature | Approval gate |

### 4.3 Soft constraints (optimisation targets)

Soft constraints are weighted objectives. Violations cost points; the solver minimises total cost.

| ID | Preference | Default weight |
|---|---|---|
| S-01 | Difficult subjects (Math, Physics) in periods 1–4 | 3.0 |
| S-02 | Lab session within same week as corresponding theory | 2.5 |
| S-03 | Max 2 consecutive periods of the same subject (for any section) | 4.0 |
| S-04 | Teacher preferred slots honoured | 2.0 |
| S-05 | Teacher daily load ≤ 75% of max (balance across week) | 3.5 |
| S-06 | Minimise teacher idle gaps (free periods between teaching) | 2.0 |
| S-07 | Cross-section parity (9-A / 9-B / 9-C on same chapter same week) | 3.0 (4.5 for board classes) |
| S-08 | Senior teachers get earlier slots | 1.5 |
| S-09 | New teachers paired with mentor-teacher adjacent slot (first term) | 1.0 |
| S-10 | Sports / Arts evenly distributed, not clustered | 2.0 |

Weights are per-school tunable in `Policy` config.

### 4.4 Generation modes

Four modes. Schools move through them as trust builds (aligns with Progress State Machine's autonomy ladder).

#### 4.4.1 Manual mode

- Principal or Coordinator builds the timetable cell-by-cell in the grid.
- Real-time validator fires on every placement. Hard violations blocked; soft violations surface as badges.
- Copy-from-last-week is a 1-click action (diff-view shows what's new).
- Typical use: Day 1–14 (Calibration Period), high-trust-only-on-humans schools.

#### 4.4.2 Assisted mode

- Coordinator places the "skeleton" (fixed blocks, board classes, teacher preferences).
- AI fills the rest. Each AI-placed cell is marked `ai_proposed`.
- Coordinator reviews, accepts / overrides / regenerates per cell or per section.
- Typical use: post-Calibration, most common steady state.

#### 4.4.3 AI-generated mode

- Coordinator reviews configuration → clicks "Generate timetable for week N".
- Solver runs (typical 15–90 seconds for a 60-teacher school).
- Output: full timetable + solver confidence score + per-constraint violation report.
- Coordinator reviews, edits top, re-runs.
- Publish triggers approval gate (§ 4.6).

#### 4.4.4 Autonomous mode

- Mintrix generates and publishes next-week timetable on Friday 6pm automatically.
- Principal gets a notification with a 12-hour override window.
- No action from Principal = publish confirmed Saturday 6am.
- Gated behind Progress State Machine (requires school to have been at AI-generated mode for ≥ 6 weeks with < 3% override rate).

### 4.5 Substitute engine

Real-time allocation when a teacher is unavailable. Runs in < 5 seconds.

**Cascade:**

1. **Same-subject qualified teacher, free period, same grade block** — zero friction.
2. **Same-subject qualified teacher, free period, different grade** — 1-tap accept.
3. **Adjacent-subject qualified teacher (e.g. Physics ↔ Math)** — offered to teacher for opt-in.
4. **Any qualified teacher with light load today** — VP approves.
5. **Merge sections temporarily** (only for non-teaching periods — library, study hall) — VP decides.
6. **Study-hall fallback** — last resort. Supervised free period. Parent-notified if it exceeds policy threshold.

**Notifications** (auto-fired):
- Substitute teacher: SMS + app push.
- Affected section's class teacher: FYI push.
- Students (if > 1 period): app push.
- Parents (if > half-day absent): WhatsApp (policy-configurable).

**Audit:**
- Every substitution logged with: original teacher, substitute, reason, resolution tier, time-to-allocate, student-impact.
- Weekly substitute-load digest to VP.

### 4.6 Approval gates

| Change | Gate | SLA |
|---|---|---|
| Publish new weekly timetable | Academic Coordinator → Principal | Auto-approve if no constraint violations and no teacher objections filed within 24h |
| Mid-week change affecting ≤ 3 cells | Academic Coordinator | Instant |
| Mid-week change affecting > 3 cells | Academic Coordinator → Principal | 4h |
| Substitute allocation (tiers 1–3) | Auto | Instant |
| Substitute allocation (tiers 4–6) | VP | 15 min during school hours |
| Exam-block insertion | Academic Coordinator → Principal | 24h |
| Fixed-block change (e.g. moving assembly) | Principal | 48h |
| Academic-year calendar publish | Principal → Chain Owner (multi-school) | 5 days |
| Emergency closure | Principal | Instant, audit-logged |

### 4.7 Exception handling

Machine-readable exception matrix. Each exception type has a predefined response path.

| Exception | Detection | Response |
|---|---|---|
| Teacher same-day absence | Teacher self-reports in app, or failed check-in at period 1 | Substitute cascade (§ 4.5) |
| Teacher extended absence (≥ 3 days) | Teacher self-reports with duration | Coordinator switches to "extended substitute" mode — solver re-runs for the range |
| Emergency holiday (weather / civic) | Principal declares | Entire day's periods reschedule to next working day of same week-type, if capacity exists; else shifted to next cycle |
| Exam block insertion | Academic Coordinator authors | Regular timetable compacted, solver re-runs to preserve board-class priority |
| Sports day / cultural event | Coordinator authors with day-block | All periods that day move to a "makeup" pool; coordinator distributes across term |
| Inspection / VIP visit | Principal authors with day-block | Coordinator gets a "sanitised" timetable proposal (no dense labs on inspection day) |
| PTM insertion | Principal / Coordinator | Auto slots 4–6pm on Wed/Thu; last period of day ends 15 min early |
| Festival (declared holiday, makeup required) | Coordinator authors with makeup option | System proposes makeup day (typically Saturday within ± 2 weeks); Principal approves |
| Transport disruption | Transport Manager reports | Period 1 delayed start proposed; Principal approves |
| Power/water failure | Admin reports | Affected rooms' classes proposed for shift to available rooms; if > 30% impact, early dismissal proposal |

### 4.8 Solver approach

Constraint satisfaction + optimisation. Implementation options (in decreasing recommended order):

1. **Google OR-Tools CP-SAT solver** (recommended). Strong at combinatorial problems with mixed hard / soft constraints. Mature, proven, open source.
2. **MiniZinc + Gecode / Chuffed backend** for edge cases the CP-SAT model doesn't express cleanly.
3. **Custom local search** (simulated annealing) for very large schools (> 200 teachers) where CP-SAT slows. Post-process with local search for soft-constraint polish.

**Solver lifecycle:**

```
Trigger  →  Load school config (cached)
         →  Load previous-week timetable (warm start)
         →  Apply diff (what changed)
         →  Select solver strategy based on delta size
         →  Run with time limit (60s / 120s / 300s tiers)
         →  If infeasible: return violated constraints with suggested relaxations
         →  If feasible: score against soft constraints
         →  If score improvement < threshold: return previous solution
         →  Package result with explainability metadata
```

**Explainability:** for every placed cell, the solver emits the set of hard constraints that forced it and the soft constraints the placement optimised. Rendered in the UI as "why this placement?" on cell hover.

**Warm start:** 80–90% of weekly timetables are small-delta from the previous week. Warm-starting from last week reduces solver time from minutes to seconds in most cases.

### 4.9 Data model (reference Postgres schema)

```sql
CREATE TABLE timetable (
  id              uuid PRIMARY KEY,
  school_id       uuid NOT NULL REFERENCES school(id),
  academic_year   text NOT NULL,
  week_start      date NOT NULL,
  version         int NOT NULL,
  status          text NOT NULL, -- 'draft' | 'proposed' | 'approved' | 'published' | 'superseded'
  generated_by    text NOT NULL, -- 'manual' | 'assisted' | 'ai' | 'autonomous'
  solver_score    numeric,
  approved_by     uuid REFERENCES person(id),
  approved_at     timestamptz,
  published_at    timestamptz,
  audit_notes     jsonb,
  UNIQUE (school_id, academic_year, week_start, version)
);

CREATE TABLE period (
  id              uuid PRIMARY KEY,
  timetable_id    uuid NOT NULL REFERENCES timetable(id),
  school_id       uuid NOT NULL, -- for RLS
  day_of_week     int NOT NULL,  -- 1 Mon .. 6 Sat (7 Sun if school)
  period_number   int NOT NULL,
  section_id      uuid NOT NULL REFERENCES section(id),
  subject_id      uuid REFERENCES subject(id),      -- null for fixed blocks
  teacher_id      uuid REFERENCES teacher(id),      -- null for fixed blocks
  room_id         uuid REFERENCES room(id),
  fixed_block_id  uuid REFERENCES fixed_block(id),
  ai_proposed     boolean DEFAULT false,
  constraint_hash text,                              -- for explainability
  UNIQUE (timetable_id, day_of_week, period_number, section_id)
);

CREATE INDEX ON period (school_id, teacher_id, day_of_week, period_number)
  WHERE teacher_id IS NOT NULL;
CREATE INDEX ON period (school_id, room_id, day_of_week, period_number)
  WHERE room_id IS NOT NULL;

CREATE TABLE substitution (
  id                  uuid PRIMARY KEY,
  period_id           uuid NOT NULL REFERENCES period(id),
  school_id           uuid NOT NULL,
  original_teacher_id uuid NOT NULL,
  substitute_teacher_id uuid,
  reason              text,
  resolution_tier     int,                        -- 1–6 per § 4.5
  resolved_at         timestamptz,
  resolved_by         uuid,
  parent_notified     boolean DEFAULT false,
  notes               text
);

CREATE TABLE constraint_violation (
  id              uuid PRIMARY KEY,
  timetable_id    uuid NOT NULL REFERENCES timetable(id),
  constraint_id   text NOT NULL,
  severity        text NOT NULL,                 -- 'hard' | 'soft'
  affected_period uuid REFERENCES period(id),
  explanation     text,
  suppressed_by   uuid REFERENCES person(id)     -- principal override
);
```

All tables scoped by `school_id` via RLS per [[Non-Negotiable Rules]].

---

## §5. UX System + Interaction Design

### 5.1 View library

| View | Role × Time | Purpose |
|---|---|---|
| **Timetable Grid** | Coordinator, Principal | Authoring. Dense 7×N (days × periods) grid per section. |
| **Teacher Week** | Teacher | "My week" — 5 or 6 days, 7–8 periods, their own slots. |
| **Day Agenda** | Teacher (mobile), Student | Today's list. |
| **Month Calendar** | Principal, Coordinator, Chain Owner | Event overlay; timetable is backdrop. |
| **Agenda List** | Parent | Simplified chronological view. |
| **Heatmap** | Principal, Chain Owner | Density view — teacher workload, substitute frequency, conflict density. |
| **Weekly Ops Board** | VP, Coordinator | Kanban-ish: today's substitutions / approvals / exceptions. |
| **Smart Agenda** | every role | AI-prioritised list — "your day in 7 items". |
| **Intervention Timeline** | Class Teacher, HOD, VP | Per-student timeline of academic/pastoral touchpoints. |
| **Compliance Board** | Admin, Principal, Chain Owner | Regulatory countdown per item. |

### 5.2 The Timetable Grid (the atomic surface)

This is where the sharpest UX thinking lives. It is used daily by the highest-stakes operator (Coordinator) and it must feel effortless.

**Anatomy:**
- Column = day (Mon–Sat; Sun if 7-day school).
- Row = period. Fixed blocks (assembly, lunch) rendered as full-width spanning rows with distinct treatment.
- Section selector top-left (tabs, or dropdown if > 8 sections).
- "Teacher view" / "Room view" toggle flips the axis (columns = days, rows = teachers or rooms).
- Color: subjects colour-coded from a 12-step pastel palette derived from `--indent` family. No saturated colours — respects DESIGN.md muted-semantic rule.
- Conflict indicator: 2px left-border `--error` with icon; hovering shows the conflict text.

**Cell states (machine-readable):**

| State | Visual |
|---|---|
| `empty` | Indent bg, "+" on hover |
| `filled-by-human` | Subject colour, subject label, teacher initials |
| `filled-by-ai` | Subject colour + 4px top-edge dashed `--warning` stripe (signals "AI proposed") |
| `conflict-hard` | `--error-bg` fill, 2px `--error` border, icon |
| `conflict-soft` | `--warning-bg` fill on a subtle corner flag |
| `locked` | Fixed block — darker fill, cursor not-allowed |
| `substituted` | Filled, plus 2px dashed `--warning` left-edge + substitute initials badge |
| `pending-approval` | Filled, plus `--warning-bg` halo |
| `dragging` | `opacity: 0.6` on origin, drop-target cells glow `--success-bg` or `--error-bg` |

### 5.3 Gesture / interaction logic

Every interaction is designed with a specific user psychology and failure-prevention model. No gesture without a reason.

#### 5.3.1 Click (single tap)

- **Use for:** cell selection, opening detail popover (when cell is filled), opening quick-edit (empty cell).
- **Psychology:** lowest-commitment gesture. Users expect exploration, not commitment.
- **Failure prevention:** never destructive.
- **Discoverability:** cursor: pointer on hover; subtle hover-bg.
- **A11y:** full keyboard equivalent (arrow keys + Enter).
- **Mobile:** tap = click.

#### 5.3.2 Double-click

- **Use for:** inline-edit (power-user accelerator). Desktop only.
- **NOT used for:** selection, navigation (ambiguous with click).
- **Psychology:** power-user signal. Shouldn't be the *only* way to edit.
- **Discoverability:** keyboard shortcut hint in the single-click popover: "E to edit, ⏎ to open".
- **Mobile:** N/A.

#### 5.3.3 Long-press

- **Use for:** multi-select mode (mobile + desktop). Long-press a cell → enters selection mode; subsequent taps add cells to selection. Bulk-delete / bulk-assign become available.
- **Psychology:** intentional, slower gesture. Prevents accidental bulk destruction.
- **Discoverability:** contextual tooltip on first use.
- **A11y:** desktop keyboard equivalent = Shift+Click, Cmd+Click.

#### 5.3.4 Drag

- **Use for:** moving a cell to another slot (reschedule). Reordering sections. Moving events in month view.
- **Constraints applied live:**
  - Invalid drop targets show `--error-bg` hover.
  - Valid drop targets show `--success-bg` hover.
  - Drop with hard-violation = rejected with shake animation + error toast.
  - Drop with soft-violation = accepted with banner noting the cost.
- **Psychology:** direct manipulation — fastest, most intuitive for spatial rearrangement.
- **Speed:** unbeatable for 1–3 rearrangements.
- **Failure prevention:** live validation means users *never* drop into an invalid state.
- **Discoverability:** grab cursor on cell hover; cell "lifts" on mousedown.
- **A11y:** keyboard equivalent = Space to pick up, arrow keys to move, Enter to drop, Esc to cancel.
- **Mobile:** long-press-then-drag. With explicit drop zones on 2+ rows.

#### 5.3.5 Pinch / spread (mobile)

- **Use for:** zoom in/out of month view → week view → day view.
- **NOT used for:** any authoring action.
- **Psychology:** natural for density navigation.
- **Desktop equivalent:** Ctrl+Scroll, or + / − keys.

#### 5.3.6 Swipe (mobile)

- **Use for:** changing day / week (left-right swipe), revealing row actions (e.g. swipe-left on a period to open substitute).
- **NOT used for:** destructive actions without confirmation.

#### 5.3.7 Keyboard shortcuts (desktop power users)

| Shortcut | Action |
|---|---|
| ⌘/Ctrl + K | Command palette ("assign subject", "find teacher") |
| ⌘/Ctrl + Z | Undo last edit |
| ⌘/Ctrl + ⇧ + Z | Redo |
| ⌘/Ctrl + S | Manual save (auto-save is default) |
| ⌘/Ctrl + G | "Go to week…" |
| E | Edit selected cell |
| D | Duplicate to another slot |
| Del / ⌫ | Clear cell |
| Arrow keys | Navigate cells |
| Shift + arrow | Extend selection |
| Tab | Next cell |
| ⌘/Ctrl + ⏎ | Publish (opens approval gate) |

#### 5.3.8 Contextual actions (right-click / long-press)

- **Use for:** operations that are secondary but not rare — "copy to all sections", "assign substitute", "view conflict detail", "suggest alternative".
- **Desktop:** right-click.
- **Mobile:** long-press.
- **Discoverability:** "..." icon on cell hover.

### 5.4 Interaction state machine (timetable edit session)

```
IDLE
  → (select cell)       → SELECTED
SELECTED
  → (type / shortcut)   → EDITING
  → (drag)              → DRAGGING
  → (esc / click away)  → IDLE
EDITING
  → (enter / commit)    → VALIDATING
  → (esc)               → SELECTED
VALIDATING
  → (hard violation)    → CONFLICT_BLOCKED
  → (soft violation)    → CONFLICT_WARN
  → (no violation)      → COMMITTED
CONFLICT_BLOCKED
  → (revise)            → EDITING
  → (override + reason) → PENDING_APPROVAL
CONFLICT_WARN
  → (accept)            → COMMITTED
  → (revise)            → EDITING
DRAGGING
  → (drop on valid)     → VALIDATING
  → (drop on invalid)   → IDLE (origin unchanged, shake)
  → (esc)               → IDLE
COMMITTED
  → (return to)         → IDLE
PENDING_APPROVAL
  → (approver decides)  → COMMITTED | REJECTED
```

### 5.5 States for every surface

Per [[DESIGN.md]] § 4.9, every component has: default, hover, focus, active, disabled, loading, error, empty.

Calendar-specific additions:

| State | Applies to |
|---|---|
| `pending_approval` | Timetable, Event, Substitution, Exam Block |
| `conflict_hard` | Cell, Event |
| `conflict_soft` | Cell, Event |
| `substituted` | Period |
| `ai_proposed` | Cell, Event |
| `locked` | Fixed Block, approved-and-published Timetable |
| `rescheduling` | Event being moved |
| `expired` | Approval deadline passed |

### 5.6 Mobile adaptations

- Grid is **never** rendered full on mobile. Default mobile view = Day Agenda for Teachers/Students/Parents; Smart Agenda for Principals.
- For Coordinators who must edit on mobile (rare), grid collapses to a single section × day scroll.
- All destructive actions need confirmation on mobile (fat-finger prevention).

### 5.7 Parent simplified view

Mobile-only. Shows only the child's schedule with friendly copy. No teacher names beyond class teacher. No conflict indicators. Substitutions surface only if they affect pick-up timing. Privacy-first.

### 5.8 Loading and partial-data states

- First paint: skeleton grid within 200ms using cached previous-week structure.
- Data hydration: cells fill in staggered (left-to-right, top-to-bottom).
- Offline: show last-synced version with a pill "Offline · last sync 14 min ago". Edits queued locally.

### 5.9 Accessibility

- All grid navigation keyboard-operable (§ 5.3.7).
- Conflict indicators have text labels, not colour alone.
- All colour usage WCAG AA against `#FAF8F5` base (per DESIGN.md § 2.1).
- Live regions announce conflicts ("hard conflict — Mr Kumar assigned to 9-A and 9-B at period 3").
- Screen-reader friendly cell label format: "Section 9-A, Monday, period 3, Math, Mr Kumar, Room 12, no conflicts".

---

## §6. AI + NLP Integration

### 6.1 Agent surface

Eight agents interact with the calendar directly. Each is a service with its own model state.

| Agent | Purpose | Reads from | Writes proposals to |
|---|---|---|---|
| **Timetable Agent** | Weekly / exception re-solves | Config, previous weeks, teacher availability | Draft timetable (awaits approval) |
| **Substitute Agent** | Real-time substitution cascade | Teacher availability, workload, substitute history | Draft substitution (tier 1–3 auto-approved, tier 4+ VP) |
| **Pacing Agent** | Syllabus coverage parity | Lesson logs, subject weekly targets | Pacing signals; re-teach proposals |
| **Conflict Agent** | Cross-module conflict detection | All calendar layers | Conflict signals |
| **Attendance Anomaly Agent** | Daily absence pattern detection | Attendance logs | Signals to Class Teacher, Principal |
| **Fee Agent** | Reminder cadence | Fee cycle calendar, parent response history | Message drafts (approval gated per tier) |
| **Approval Bottleneck Agent** | Decision queue analysis | Workflow state machine | Principal daily digest |
| **Exception Agent** | Exception-path execution | Exception registry | Proposed response + audit |

### 6.2 Prompt architecture

Every agent prompt has four anchored sections (the trust stack):

1. **Persona + role** — "You are Mintrix's Timetable Agent for Greenfield High."
2. **Non-negotiables** — loaded from [[Non-Negotiable Rules]]. Hard constraints, RLS, audit, no write without approval.
3. **Context packet** — school state, current calendar, recent overrides.
4. **Task + expected output schema** — JSON schema the agent must conform to.

No agent has "creative latitude" on structure. Every output is a typed artifact.

### 6.3 Approval-before-execution

Per [[Non-Negotiable Rules]]: **AI agents have zero write access.** Every agent emits a `Proposal` artifact. Proposals route through the Progress State Machine to determine which human approver receives it.

```
Agent proposes → Proposal artifact → Approval routing (§ 4.6) → Approver acts
                                  → (if auto-approved per autonomy level) → Execute
```

### 6.4 Autonomy ladder (Progress State Machine)

Four autonomy levels per agent × per action type. Agents start at L1 everywhere. Upgrades require 6-week clean track + Principal approval.

| Level | Behaviour |
|---|---|
| **L1 — Suggest** | Agent drafts. Human reviews and executes. |
| **L2 — Draft-and-await** | Agent drafts + queues. Human approves with a single tap. |
| **L3 — Auto-approve with audit** | Agent executes. Human gets a digest (not per-item). Revocable. |
| **L4 — Full autonomy** | Agent executes. Human notified only on exceptions. Reserved for truly routine actions (e.g. sending Tier-1 fee reminders at day +3). |

### 6.5 Confidence scoring

Every proposal has a confidence score `[0..1]` and the top 3 contributing factors.

```json
{
  "proposal_id": "sub-20260419-0742",
  "action": "assign_substitute",
  "target": "period_abc123",
  "payload": { "substitute_teacher_id": "t-987" },
  "confidence": 0.91,
  "factors": [
    { "name": "same_subject_qualified", "weight": 0.45 },
    { "name": "teacher_familiar_with_section", "weight": 0.28 },
    { "name": "current_workload_below_mean", "weight": 0.18 }
  ],
  "tier": 2,
  "autonomy_level": "L2"
}
```

UI renders confidence only when < 0.75 (below that, show "suggested — review"). Above, render the action, not the score.

### 6.6 Explainability

Every auto-action carries a `why` payload. UI surfaces on hover / tap. Format:

> "Mr Kumar was substituted by Ms Priya because: (1) she is qualified for Math Grade 9, (2) she has a free period at the time, (3) she has taught 9-A before, and (4) her weekly load is below the mean."

This is non-negotiable. Opacity kills trust. A principal who can't understand an auto-action will never upgrade autonomy.

### 6.7 Conversational assistant

Natural-language interface on every calendar surface.

- "Show me every teacher who's had > 5 substitutions this term."
- "Draft a reshuffle for next week if Mr Kumar is on leave Mon–Thu."
- "Why is Physics parity slipping in 9-B?"

**Mechanism:**
1. User query → NLU layer (intent + entities) — see [[Core/Engines/Core Engines Overview]].
2. Intent routes to the appropriate agent.
3. Agent produces artifact (text, table, grid fragment, chart, form) — see generative-UI patterns already specified in the prototype.
4. If artifact implies a write, route through approval.

### 6.8 Predictive models (summary)

| Model | Input | Output | Latency target |
|---|---|---|---|
| Substitute tier predictor | teacher absence, school state | tier 1–6 | 200ms |
| Teacher-overload risk | weekly load trend, leave history | risk score | hourly batch |
| Pacing projection | coverage, remaining weeks, target | on-track / at-risk / off-track | daily batch |
| Attendance anomaly | section attendance time series | anomaly score | daily batch |
| Fee-default probability | family payment history, term cycle | probability | weekly batch |
| Approval bottleneck | decision queue depth, historical SLA | bottleneck risk | hourly |

---

## §7. Engineering Architecture

### 7.1 High-level shape

```
Client (Web, Mobile, WhatsApp)
     │
     ▼
API Gateway (REST + WebSocket)
     │
     ├── ActivityService   ← single write point ([[Non-Negotiable Rules]])
     ├── TimetableService  (owns solver)
     ├── CalendarService   (owns events, layers)
     ├── WorkflowService   (owns workflow state machines)
     ├── ApprovalService
     ├── NotificationService
     └── AgentGateway      (routes to model services)
                      │
                      ▼
         Postgres (RLS by school_id) + Redis (cache, pub/sub)
                      │
                      ▼
         Event Bus (Kafka / NATS) — fan-out to agents, analytics, audit
```

Single write point per [[Non-Negotiable Rules]]: **all mutations go through `ActivityEngine.submit()`**. No service writes to Postgres without emitting an Activity first. The Activity is durable and immutable; subsequent state changes derive from it.

### 7.2 Timetable Service internals

```
TimetableService
├── ConfigLoader        reads config snapshot for school
├── Solver              wraps OR-Tools CP-SAT
├── Validator           real-time cell-edit validation
├── Differ              computes diff vs. previous week (warm start)
├── Explainer           emits why-metadata per cell
├── Publisher           hands approved timetable to Activity stream
└── Cache               Redis-backed hot read path
```

**Solver isolation:** solver runs in a dedicated worker pool (CPU-heavy). HTTP timeout is 90s; anything over goes to an async job with a callback.

### 7.3 API surface (representative)

```
GET    /api/schools/:sid/timetable?week=2026-W16&section=9-A
POST   /api/schools/:sid/timetable/validate     { candidate_period }
POST   /api/schools/:sid/timetable/solve        { mode, constraints_override }
PATCH  /api/schools/:sid/period/:pid            { subject_id, teacher_id, room_id }
POST   /api/schools/:sid/timetable/:tid/publish
POST   /api/schools/:sid/substitution/solve     { period_id, reason }
POST   /api/schools/:sid/substitution/:id/approve

GET    /api/schools/:sid/calendar?from=...&to=...&layers=academic,fee
POST   /api/schools/:sid/calendar/event
PATCH  /api/schools/:sid/calendar/event/:eid
DELETE /api/schools/:sid/calendar/event/:eid        (soft-delete only)

POST   /api/schools/:sid/approval/:aid/decide       { decision, note }
```

WebSocket channels:
- `ws:/school/:sid/timetable/:tid` — live cell updates during multi-user editing.
- `ws:/school/:sid/substitutions` — live substitute queue (VP screen).
- `ws:/school/:sid/approvals` — live approval queue (Principal screen).

### 7.4 Permissions matrix (excerpt)

| Role | Read | Write (draft) | Approve | Override |
|---|---|---|---|---|
| Chain Owner | All schools in chain | — | Chain-level only | Chain-level only |
| Principal | Own school | Academic, Ops, Compliance layers | All layers | Yes, with audit |
| Vice Principal | Own school | Academic, Ops | Substitutes (tier ≥ 4), minor reshuffles | No |
| Academic Coordinator | Own school | Academic, AI-Scheduling | Mid-week ≤3 cells, draft weekly | No |
| HOD | Own department | Pacing, Intervention (for dept) | Dept-level changes | No |
| Teacher | Own periods + section-read | Leave requests, lesson plans | — | No |
| Student | Own schedule | — | — | — |
| Parent | Child's simplified view | — | — | — |
| Finance | Finance layer | Finance layer | Own cycle | No |
| Transport | Transport layer | Transport layer | Route changes | No |
| Front Office | Read-only summary | Visitor log only | — | No |

Enforced at two layers: RLS at Postgres (hard), policy middleware at API (soft + informative errors).

### 7.5 Event model

Every meaningful state change is an event.

```
timetable.draft.created
timetable.cell.modified
timetable.conflict.detected
timetable.approved
timetable.published
substitution.requested
substitution.resolved
substitution.notified
event.created / updated / cancelled
approval.requested / granted / denied / expired
exception.triggered / resolved
agent.proposal.emitted
agent.autonomy.upgraded / downgraded
```

All events have: `id, school_id, actor_id, ts, type, payload, correlation_id`. Stored 7 years minimum (regulatory).

### 7.6 State machines (formal)

Timetable lifecycle:
```
draft → proposed → approved → published → superseded
                 ↘ rejected (→ back to draft)
```

Substitution lifecycle:
```
requested → resolving → resolved → notified → acknowledged
                     ↘ escalated (tier up)
                     ↘ failed (fallback to study hall, VP alert)
```

Approval lifecycle:
```
pending → granted | denied | expired
        (SLA clock attached)
```

### 7.7 Real-time sync + conflict resolution

- Authoritative source: server.
- Optimistic local updates in the grid UI (< 100ms feedback).
- On server-reject: local state reverts with a toast ("conflict with 9-B same period — reverted").
- On concurrent edits (two coordinators): **last-write-wins within a cell**, but with a visible "someone else edited this 2 seconds ago — reload?" prompt. No silent overwrites.
- WebSocket operational-transform not required for v1 (coordinators rarely edit same section concurrently); will be added in V2 for multi-coordinator schools.

### 7.8 Mobile sync

- Offline-first via IndexedDB (web PWA) / SQLite (native).
- Conflict queue on reconnect: server diffs → client applies → conflicts flagged.
- Read-only operations (viewing schedule) fully offline.
- Write operations queued if offline; visible as "pending sync" badges.

### 7.9 Notifications

Routed through the Notification Engine. Channels: in-app push, SMS (templated), WhatsApp Business API, email.

| Event | Default channel(s) | Policy-overridable |
|---|---|---|
| Substitute assigned (to sub teacher) | Push + SMS | No |
| Substitute assigned (to class teacher, FYI) | Push | Yes |
| Class cancelled (to students) | Push + SMS | Yes |
| Class cancelled > half-day (to parents) | WhatsApp + SMS | Per-school |
| Timetable published | Push | Yes |
| PTM invitation | WhatsApp | Yes |
| Fee-reminder Tier 1–3 | WhatsApp | Yes |
| Transport delay | WhatsApp | No (safety) |
| Compliance deadline ≤ 7 days | Email + Push | No |

### 7.10 Audit

- Every write produces an audit record (actor, before, after, reason, approvalChain).
- Audit is append-only; even soft-deletes preserve records.
- Audit queryable for 7 years.
- Audit viewable by: Principal (own school), Chain Owner (chain), regulatory auth (on request).

---

## §8. Design System Integration

This module **integrates** with [[DESIGN.md]]. It does not define its own design system.

### 8.1 Type (reaffirms DESIGN.md §2.2)

- IBM Plex Sans, variable. The vault canon.
- The "Inter + Satoshi philosophy" (minimalist enterprise, geometric clarity) is achieved via Plex Variable; no font swap.
- Plex Mono only for shortcut hints and monospace metadata.

### 8.2 New calendar-specific components

| Component | Anatomy | Tokens |
|---|---|---|
| **Timetable Grid** | 7×N cell matrix; fixed-block rows full-width | `--hair` gridlines; `--indent` empty-cell fill; subject colours from a 12-step pastel ramp |
| **Period Cell** | Subject label top-left, teacher initials bottom-right, conflict indicator left-edge when present | `--success-bg`/`--warning-bg`/`--error-bg` for state overlays |
| **Event Chip** | Pill, with leading colour dot, label, optional duration | Uses `--chip-*` tokens |
| **Calendar Event Block** (week view) | Spanned block with colour left-rule + content | `--card-*` tokens |
| **Approval Chip** | Small pill with `pending` / `approved` / `rejected` state | Semantic tokens |
| **AI-proposed marker** | 4px top dashed stripe on cell | `--warning` colour |
| **Substitute badge** | 20×20 circle with sub initials over-lapping original | `--warning-bg` fill |
| **Conflict indicator** | 14px icon + 2px left border on cell | `--error` colour |
| **Pulse for exam-mode** | Full top-bar tint during exam block window | `--success-bg` overlay (exam mode = green per [[DESIGN.md]] §5.3.1) |

### 8.3 Glass usage (bounded exception to flat-first)

DESIGN.md §2.5 is flat-first. Calendar adds **one** bounded glass use:

- **Floating popover over the timetable grid during drag operations** — so the underlying grid remains readable.
- `backdrop-filter: blur(16px) saturate(160%)`; `rgba(255,255,255,0.72)` surface.
- Nowhere else. All static cards / modals stay flat.

### 8.4 Motion (reaffirms DESIGN.md §2.8 + additions)

| New motion | Spec |
|---|---|
| Cell drag preview | 150ms ease-out; `transform: scale(1.02)` on pick-up |
| Drop-rejected shake | 6-frame shake, ±4px, 200ms total |
| Conflict-flash | `--error-bg` pulse 200ms, settles into steady border |
| AI-stripe-shimmer | 1.2s slow shimmer, signals "ai proposed"; stops once accepted |
| Approval-chip state change | 150ms cross-fade; no bounce |

### 8.5 Enterprise trust cues

- Every auto-action shows a "by Mintrix Agent, you can revoke" link inline.
- Every auto-action is revocable for 24h; after 24h requires same approval tier to un-do.
- Autonomy level and confidence score visible, not hidden.

---

## §9. Execution Roadmap

Four stages. Each stage is ship-able; nothing is a half-finished prerequisite for the next.

### 9.1 MLP (Minimum Loveable Product) — 10 weeks, 1 school, 1 segment

**Goal:** a real school uses this as their only timetable tool and prefers it over Excel.

**In scope:**
- School / class / section / subject / teacher / room config
- Manual timetable grid (§ 5.2)
- Real-time hard-constraint validator (§ 4.2, H-01 to H-07)
- Previous-week copy-forward
- Principal approval gate (single-step)
- Teacher "my week" view (read-only)
- Student / parent day agenda (read-only)
- Substitute flow (tiers 1–3 only, auto)
- Audit log
- In-app + WhatsApp notifications (substitution only)

**Out of scope (MLP):**
- AI generation modes
- Cross-module calendar layers (fee / admissions / transport)
- Advanced exception handling
- Heatmap / analytics views
- Board-class specialisation

**Team:** 1 product, 1 design, 3 eng (1 backend, 1 frontend, 1 mobile), 1 QA.

**Success metrics:**
- Principal can set up a 50-teacher school in ≤ 4 calendar days.
- Zero hard-constraint violations published.
- ≥ 80% of substitutions auto-resolved at tier 1–3.
- Teacher NPS ≥ 30 after 4 weeks.

### 9.2 V1 — 16 weeks, 8 schools across 2 chains

**Add:**
- Assisted mode (§ 4.4.2) — AI-fill with approval per cell
- Soft constraints (§ 4.3) with policy-tunable weights
- Calendar layers A, B, F (Academic, Operational, Parent-Comms)
- Fee cycle calendar (layer G)
- Full substitute cascade (tiers 1–6, VP approval for 4+)
- Exception matrix (§ 4.7) — top 6 exception types
- Weekly Ops Board (§ 5.1)
- Pacing Agent + Conflict Agent (L1 only)
- Audit viewer for Principal
- Mobile app (teacher + parent + student)

### 9.3 V2 — 24 weeks, 30 schools across 5 chains

**Add:**
- AI-generated mode (§ 4.4.3) — full solver-based generation
- All 10 calendar layers online
- All 8 agents at L1; specific agents upgradable to L2 per school
- Smart Agenda + Heatmap views
- Conversational assistant (§ 6.7) — single-turn
- Chain Owner portfolio view with cross-school anomalies
- Offline mobile writes

### 9.4 V3 (Full Calendar OS) — 40+ weeks, platform-level

**Add:**
- Autonomous mode (§ 4.4.4) — Friday-publish with 12h override
- L3 / L4 autonomy available per agent (gated on track record)
- Predictive modelling complete (§ 6.8)
- Multi-turn conversational assistant with memory
- Cross-chain analytics
- Public API for third-party integrations (read-only, scoped)
- Regulatory reporting export (board-specific formats)

### 9.5 Dependency map (critical paths)

```
Config data model  ────┬──► Manual grid
                       │
                       ├──► Real-time validator
                       │
                       ├──► Solver (AI modes)
                       │      │
                       │      └──► Explainer
                       │
                       └──► Substitute engine

Activity Engine  ──────┬──► All writes
                       │
                       └──► Audit

Notification Engine  ──┬──► All outbound comms

Workflow Engine  ──────┬──► Approvals
                       │
                       └──► Exception matrix
```

Nothing in the AI modes ships without the manual grid + real-time validator. Nothing in the cross-module calendar ships without the event bus.

### 9.6 What NOT to build early

- **No Gantt view.** Novel, non-obvious UX, low usage. Defer.
- **No custom-colour picker for subjects.** Use the 12-step palette. Decision fatigue trap.
- **No integrations with Google Calendar / Outlook** until V2. Low-value in our target market.
- **No voice input in the grid.** Stop. That's a demo feature, not a real workflow.
- **No "analytics everywhere" sidebars.** Data has its rightful place — in the Reports module, not sprinkled across the grid.

---

## §10. Failure Analysis

Ways this module fails if built wrong, and how to avoid each.

### 10.1 The Google Calendar clone trap

**Symptom:** the module is just events on a grid with role filters.

**Why it happens:** designers default to the familiar.

**Avoidance:** the timetable grid *is* the primary surface. The calendar is subordinate. Constraint-solving and workflow orchestration are first-class. If a coordinator can't feel the solver's value within the first 15 minutes of use, the module has failed.

### 10.2 The drag-drop-only timetable trap

**Symptom:** the grid looks nice. Users have to solve all conflicts manually.

**Why it happens:** constraint solvers are genuinely hard engineering. Teams ship without them and call it "flexibility".

**Avoidance:** real-time hard-constraint validation is in MLP. No waivers. A grid that lets you drop a teacher into two places at once is worse than a spreadsheet (spreadsheets don't lie about doing more than they do).

### 10.3 The ERP clone trap

**Symptom:** feature parity with Teachmint / Fedena. Every checkbox. Every report. No elegance.

**Why it happens:** competitive insecurity.

**Avoidance:** we are not selling against ERPs. We are selling *a fundamentally different category*. Competitive feature checklists are a tell. If a feature doesn't serve the *calendar-as-nervous-system* thesis, defer or cut.

### 10.4 The AI gimmick trap

**Symptom:** a "Generate with AI" button that produces something that mostly works but has subtle infeasibilities. Users stop trusting it after 3 bad outputs.

**Why it happens:** LLM-first teams think the solver is "the LLM". It isn't. The solver is CP-SAT. The LLM is the explanation layer + the NLP interface.

**Avoidance:** every AI output is:
- Validated against hard constraints *before* showing.
- Accompanied by confidence + factors.
- Revocable.
- Tied to an autonomy ladder that has to be earned.

### 10.5 The over-configurable setup trap

**Symptom:** school onboarding takes 3 weeks because there are 42 policy toggles and no good defaults.

**Why it happens:** trying to serve every edge case on day one.

**Avoidance:** ship with 6 board profiles (CBSE / ICSE / IB / State / IGCSE / Custom) as pre-seeded defaults. Hide advanced policy knobs behind "Customise" — 90% of schools never touch them.

### 10.6 The weak teacher workflow trap

**Symptom:** principals adopt it. Teachers don't. Principals can't get attendance data. The entire stack degrades to a scheduling widget.

**Why it happens:** designing for the buyer, not the user.

**Avoidance:** the Teacher mobile app is a **day-one dealbreaker**. If a teacher can't see today's schedule, log attendance, and respond to parent messages on mobile in ≤ 30 seconds, we've lost. Treat Teacher mobile with the same rigor as the Coordinator grid.

### 10.7 The poor onboarding trap

**Symptom:** schools buy, try to set up, give up, stop responding.

**Why it happens:** we build feature velocity but no implementation velocity.

**Avoidance:** the 14-day Calibration Period is a first-class product, not an implementation phase. See [[School Onboarding Engine]]. Every pre-seeded default matters. CSV imports must survive messy real-world data (typos, mixed locales, legacy ERP exports).

### 10.8 The disconnected calendar trap

**Symptom:** timetable module works. Fee reminders still go out during exam week. Parents complain. Principal doesn't know why.

**Why it happens:** calendar layers aren't actually integrated; they're siloed features with shared visual shell.

**Avoidance:** every outbound workflow passes through the Communication Calendar gate (§ 3.F). No exceptions. One log of "messages held / released / sent" visible to Principal.

### 10.9 The hard-constraint violation trap

**Symptom:** the solver produces a technically valid schedule that's operationally impossible (e.g. Mr Kumar teaching a subject he hasn't taught in 6 years because the qualifications data is stale).

**Why it happens:** constraint data is only as good as the config.

**Avoidance:**
- Config-validation as a first-class service. Sanity checks: "Mr Kumar is qualified for Physics but hasn't been assigned Physics in 18 months — are you sure?"
- Teachers can flag their own assignments as "not a fit" — a red flag that feeds back into the constraint store.
- Audit of overrides; patterns flagged to Principal.

### 10.10 The trust cliff trap

**Symptom:** autonomy upgrades happen too fast. Agent makes a visible mistake. Trust collapses. Autonomy is revoked, school regresses, never upgrades again.

**Why it happens:** teams confuse "accuracy" with "trust". Accuracy is necessary; trust is earned through explainability + revocability + time.

**Avoidance:**
- Progress State Machine: no autonomy upgrade within 6 weeks.
- Every auto-action revocable 24h with no friction.
- Downgrade is immediate if override rate > 10% in a 2-week window.
- Confidence + explainability always visible.

---

## Closing

This is the complete operational, product, engineering, and UX brief for the Calendar + Timetable module inside Mintrix AI. It is implementation-grade. It does not need investor framing, vision-deck language, or market-sizing paragraphs — those belong elsewhere.

If the Principal, Coordinator, Teacher, and Parent of a real 1,200-student school can run their academic week on this module within Day 30, and the solver, workflow engine, and agents do what §§4–7 specify — the module is done.

---
Parent Document: [[MOC]]
Related: [[DESIGN]], [[Non-Negotiable Rules]], [[Core Engines Overview]], [[School Onboarding Engine]], [[Onboarding Screen Specs]], [[Principal]], [[Teacher]], [[Parent]], [[Student]], [[Chain Owner]], [[Admin]], [[HOD]], [[Operational Staff]], [[Transport Manager]], [[Tutor]]
Source: Product + Engineering + UX architecture for the Calendar + Timetable Intelligence module inside Mintrix AI. Produced 2026-04-19. Supersedes any prior calendar/timetable feature notes. Implementation-grade; usable by product, design, and engineering without further elaboration.
