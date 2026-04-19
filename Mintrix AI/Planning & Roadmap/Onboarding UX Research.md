# Onboarding UX Research — Persona Edition

> Refinement of the prior flow-first research. Two audits (system-flow mechanics, persona-lens synthesis) were run before this file was persisted. Every claim cites a file + section; inferences are marked `[INFERRED]`; vault contradictions are flagged inline. Senior personas drive onboarding; other personas are CSV-import subjects.

## Summary

The vault specifies onboarding primarily at the **system level** (six flows: Internal Setup, Setup Mode Detection, Hierarchical Delegation Pipeline, School Onboarding Engine Phases 1–6, ERP Integration, Calibration Period). **Only two personas actively drive onboarding sub-flows** — **School Admin** (Phases 1–6 substrate) and **HOD** (Stage 3 department scoping). Every other persona — **Principal, Teacher, Parent, Student, all Operational Staff** — is either a pipeline-originator (Chain Owner, whose involvement ends at inviting School Admins) or a passive CSV-import subject. Persona docs contain **zero first-run / first-day UX specification** — activation emails and welcome messages are named mechanically, but what lands after the tap is undocumented.

## How this report is organized

1. **Reference map** — condensed system-level mechanics you'll need in every persona section below.
2. **Persona journeys** — one section per persona with entry point, data collected, what they do, surfaces, cross-dependencies, and persona-specific gaps.
3. **Cross-persona observations** — structural gaps that only surface when the flows are stacked up side-by-side.
4. **Open questions** — unresolved items for a designer or product lead to close.

The six system flows themselves (state machine, CSV schemas, Setup Modes, timing budgets) are summarized in the Reference map below and detailed in the **Appendix: System Flow Mechanics** at the end of this document.

---

## Reference Map

### Role & identity foundations

- **Person Node** (`Personas/Person Node.md`) — every human is a single stable identity; roles are fluid tags attached to it. A person can be Staff + Parent simultaneously without account duplication.
- **Role Architecture** (`Core/Role Architecture.md § Key System Roles`):
  - `ORG_ADMIN` — Chain Owner
  - `INSTITUTION_ADMIN` — Principal / School Admin
  - `DEPT_ADMIN` — HOD / Coordinator
  - `STAFF_FULL` — Teachers
  - `PARENT` / `STUDENT` — read-only
  - **Permissions are additive** (a Teacher can also hold HOD).

### Phase 4 staff role enum (Core/Engines/School Onboarding Engine.md § 11.2 Phase 4)

`principal | vice_principal | coordinator | teacher | admin | finance_admin | transport_admin | librarian`

### Navigation modality (Planning & Roadmap/DESIGN.md § 5.2)

| Cluster | Modality |
|---|---|
| Admin / Principal / HOD | Desktop — fixed left sidebar |
| Teacher / Parent / Student | Mobile — bottom tab bar (4–5 slots) |
| Chain Owner / Operational Staff | **Not declared** |

### Persona Homes (Core/Screen Inventory.md § Persona Homes)

Named Homes exist for: **Teacher, Principal, Admin, Parent, Student, Chain Owner**.
**No named Home** for: **HOD, Operational Staff (cluster or sub-roles).**

### Activation channels (Core/Engines/School Onboarding Engine.md § 11.2)

| Phase | Who | Channel | Content |
|---|---|---|---|
| 1 | Primary admin / Super Admin | Email | "activation email with onboarding guide" (generic) |
| 4 | Staff (all roles in enum) | Email | "activation emails with **role-appropriate** onboarding guide" |
| 5 | Parents | SMS / Email (**conditional** on `communication` module active in Phase 2) | "welcome SMS/email to parents" |
| — | Chain Owner | **Not specified** — credentials handed over out-of-band (`Core/Internal Setup Engine.md § Setup vs. Onboarding`) |
| — | Students | **Not specified** — no channel documented in `§ 11.2 Phase 5` |
| — | HOD (under invite-trigger path) | **Not specified** — `Core/Setup and Onboarding.md § The Onboarding Pipeline` names the invite but not the channel |

### Trust Arc starting position (Design/User Psychology.md § The Trust Arc)

All staff personas start at **Skeptical Observer (Week 1–2)** and progress through Selective Delegator (Week 3–4) → Confident Partner (Month 2–3) → Structural Dependency (Month 4+). **Student and Parent trust models do not fit this arc** — see their persona sections for the mismatch.

---

## Chain Owner

### Role summary
"Runs 1–12+ schools and wants control without needing to be physically present" (`Personas/Chain Owner.md § (header)`). Operates on aggregated reports, not ground truth. Supported by the Analytics & Chain Intelligence Agent.

### Persona metadata
- **Decision DNA:** "Constantly thinks about: Are my schools performing? Is staff accountable? Am I growing? What will break next?" (`Personas/Chain Owner.md § Decision DNA`)
- **Trust Threshold:** "Very high. Will delegate entire categories. Trusts numbers over narratives." (same section)
- **Primary Screen:** "Chain Owner Home: Cross-campus command center highlighting network-level anomalies" (`Core/Screen Inventory.md § Persona Homes`). Also Portfolio View — "Weekly health across all campuses with one-click drill-down" (`Personas/Chain Owner.md § How Mintrix Changes the Role`).
- **Navigation modality:** Not declared in `DESIGN.md § 5.2`. `[INFERRED]` Desktop-first, because aggregate multi-school dashboards map to the same pattern as Admin/Principal.

### Entry point
- **Created by:** Mintrix internal team during Flow 1 (Internal Setup). In Enterprise mode, the Chain Owner is the first school-side actor to log in after handover.
- **Phase:** Chain Owner stage of the Hierarchical Delegation Pipeline — "Configures the Org profile and school instances. Invites School Admins" (`Core/Setup and Onboarding.md § The Onboarding Pipeline`, Stage 1, ~30 mins). In Enterprise mode: "Org Profile → Chain Office Setup → Add Schools → Invite School Admins → School-level Setup" (`Core/Setup Modes.md § 3. Enterprise Setup`).
- **Channel:** **Not specified.** `[INFERRED]` Credentials handover occurs out-of-band per `Core/Internal Setup Engine.md § Setup vs. Onboarding`.
- **Role enum mapping:** **Not in Phase 4 enum.** System role is `ORG_ADMIN`. Chain Owner is structurally above Phase 4 — Phase 4 runs per-school; Chain Owner runs pre-school.

### Data collected about them
No Chain Owner profile schema documented. "Org profile" and "school instances" are abstract labels only (`Core/Setup and Onboarding.md § The Onboarding Pipeline`). No CSV applies.

### What they do during their own onboarding
1. Configure the Org profile (fields undocumented).
2. Create school instances ("Add Schools" — `Core/Setup Modes.md § 3`).
3. Invite School Admins — ends their involvement: "Chain Owner's involvement ends after inviting School Admins. Each school runs its own Guided setup independently" (`Core/Setup Modes.md § 3`).
4. `[INFERRED]` Monitor completion across schools via the Upward Visibility rule — "Higher-level actors see completion dashboards but do not participate in lower-level setup" (`Core/Setup and Onboarding.md § The Core Principle`, Rule 3).
5. Post-go-live: approves Calibration Period autonomy tuning — "High-level stakeholders (Principals, Chain Owners) must explicitly approve any tuning or autonomy upgrades via clear governance surfaces" (`Concepts/Calibration Period.md § Human in the Loop`).

### Surfaces / screens
- **Chain Owner Home** — cross-campus command center (`Core/Screen Inventory.md § Persona Homes`).
- **Org Hierarchy UI** — "Day 6: Chain Owner Setup" (`Planning & Roadmap/Design Plan.md § Cluster 2`).
- **Approval Boundaries + Autonomy Pref Cards** — "Day 7: Delegation & Autonomy" (same).
- **Chain Narrative** — monthly briefing: "Generates a monthly briefing in prose summarizing performance and required decisions" (`Personas/Chain Owner.md § How Mintrix Changes the Role`).

### Trust Arc
`[INFERRED]` Starts at Skeptical Observer like all users, but the "Very high" trust threshold suggests faster progression once evidence is demonstrated — provided the persona's "deepest anxiety" (system acting and embarrassing the institution publicly) is mitigated.

### Cross-persona dependencies
- **Upstream:** Mintrix internal team must complete Flow 1 before Chain Owner logs in.
- **Downstream gate:** Chain Owner must invite School Admins before any school can start its Guided/Enterprise substrate (hard gate in Enterprise — `Core/Setup Modes.md § 3`).

### Gaps for this persona
- No Org profile field schema.
- No channel specified for Chain Owner credentials delivery.
- Navigation modality not declared.
- **Enterprise-to-Guided seeding is undefined** — does the Chain Owner's Org Profile step auto-seed each school's Phase 1, or is Phase 1 repeated per school?
- Chain Narrative surface is named in the persona file but not wireframed.

---

## School Admin

### Role summary
"The operational backbone and the person often blamed when institutional coordination fails" (`Personas/Admin.md § (header)`). Runs fees, admissions, forms, and logistics as interruption-driven triage. Supported by Operations Agent and Communication Agent.

### Persona metadata
- **Decision DNA:** "Who hasn't paid fees? Which forms are incomplete? What is the principal asking for now?" (`Personas/Admin.md § Decision DNA`)
- **Trust Threshold:** "High for routine tasks. Low for anything involving money amounts or sensitive parent communications." (same section)
- **Primary Screen:** "Admin Home: Operational nerve center for fee pipelines and event management." (`Core/Screen Inventory.md § Persona Homes`)
- **Navigation modality:** **Desktop** (`Planning & Roadmap/DESIGN.md § 5.2`).

### Entry point
- **Created by:** Chain Owner in Enterprise mode; Mintrix internal team in Guided/Express mode. Phase 1 creates the "Primary admin account → Super Admin user" (`Core/Engines/School Onboarding Engine.md § 11.2 Phase 1`).
- **Phase:** Phase 1 School Profile & Board Configuration. Also the second actor in the Hierarchical Delegation Pipeline (2–4 hours, `Core/Setup and Onboarding.md § The Onboarding Pipeline`, Stage 2).
- **Channel:** **Email** — Phase 1 "activation email with onboarding guide" (generic, not yet role-specific — role variants appear in Phase 4).
- **Role enum mapping:** The *Super Admin* role is the `INSTITUTION_ADMIN` system-role (`Core/Role Architecture.md § Key System Roles`). Additional admins imported via Phase 4 take `role: admin` from the enum.

### Data collected about them
- **As Super Admin (Phase 1):** the Admin inputs *school* data (not admin profile data) — school legal name, display name, board, school type, grades, estimated student count, academic year, timezone (`§ 11.2 Phase 1`).
- **If imported via Phase 4:** `full_name`, `email`, `role=admin` (required); `employee_id`, `phone`, `department` (optional).
- **No dedicated admin-profile schema** beyond these.

### What they do during their own onboarding
The School Admin **drives** the school-facing onboarding substrate (the full Phases 1–6). See Appendix § Flow 4. In persona terms:

1. Phase 1 — School Profile & Board Configuration (5–10 min)
2. Phase 2 — Department & Module Activation (10–15 min); toggles `academics` (mandatory) + 9 others
3. Phase 3 — Academic Structure (15–20 min); sections, subjects, calendar, attendance, AI academic features toggle
4. Phase 4 — Staff Import (10–15 min); CSV upload
5. Phase 5 — Student Import (15–20 min); CSV upload
6. Phase 6 — Policy Engine Activation (5 min); **Policy Activation Wizard**
7. Optional: Flow 5 ERP Integration
8. Triggers HOD invites on completion of Phase 2 (per `Core/Setup and Onboarding.md`; divergence flagged — see Open Questions)

### Surfaces / screens
- **Admin Home** (`Core/Screen Inventory.md § Persona Homes`)
- **Policy Activation Wizard** — named verbatim in `§ 11.2 Phase 6`
- **Staff/Student CSV Mapper** — "Day 9" (`Planning & Roadmap/Design Plan.md § Cluster 2`)
- **Board Preset Loader UI** — "Day 8" (same)
- **Identity Resolution UI** — if ERP configured (`Core/Engines/ERP Integration Engine.md § 8.4`)
- "admin dashboard" — generic reference (`§ 11.4`), undefined

### Trust Arc
`[INFERRED]` Skeptical Observer (Week 1–2). Persona trust is High for routine tasks / Low for money amounts — aligns with faster Stage 2 (Selective Delegator) progression for fee reminders than for fee amounts.

### Cross-persona dependencies
- **Upstream:** Chain Owner (Enterprise) OR Mintrix internal team (Guided/Express).
- **Downstream gate:** Admin must complete Phase 2 before HODs can be invited, Phase 4 before staff can onboard, Phase 5 before parents/students exist.

### Gaps for this persona
- No field-level Super Admin profile schema (Phase 1 collects school data, not admin data).
- "admin dashboard" referenced but undefined.
- No UI copy for Phase 1 activation email or the "onboarding guide" it links to.
- No in-app first-run flow after the activation tap.
- Guided Setup's "progressive unlocking staff thresholds" not numerically defined.

---

## Principal

### Role summary
"The institution's leader and face, accountable both to the owner and the parents" (`Personas/Principal.md § (header)`). Information reaches them filtered and delayed. Supported by Analytics & Chain Intelligence Agent and Academic Performance Agent.

### Persona metadata
- **Decision DNA:** "Are my teachers performing? What will the owner see? Which parent complaint is coming next week?" (`Personas/Principal.md § Decision DNA`)
- **Trust Threshold:** "Medium. Wants evidence before acting. Comfortable delegating routine communications." (same section)
- **Primary Screen:** "Principal Home: Strategic 'command center' for institutional health and escalations." (`Core/Screen Inventory.md § Persona Homes`)
- **Navigation modality:** **Desktop** (`Planning & Roadmap/DESIGN.md § 5.2`).

### Entry point
- **Created by:** School Admin during Phase 4 Staff Import (`Core/Engines/School Onboarding Engine.md § 11.2 Phase 4`).
- **Phase:** Phase 4. **Not separately listed in the Hierarchical Delegation Pipeline** — Stages 1–4 are Chain Owner → School Admin → Dept Head → Staff with no explicit Principal step. The Principal is a staff-import outcome, not a pipeline actor.
- **Channel:** Email — Phase 4 role-appropriate activation email.
- **Role enum mapping:** **`principal`** — directly in enum (alongside `vice_principal`).

### Data collected about them
From Phase 4 CSV: `full_name`, `email`, `role=principal` (required); `employee_id`, `phone`, `subjects[]`, `sections_assigned[]`, `department` (optional). No Principal-specific additional fields documented — and `subjects[]` / `sections_assigned[]` don't obviously apply to a Principal, but the CSV doesn't exempt them.

### What they do during their own onboarding
No Principal-driven onboarding sub-flow specified. Mechanically:
1. Receives Phase 4 role-appropriate activation email.
2. `[INFERRED]` Clicks activation link → lands on Principal Home.
3. Becomes a **Calibration Period approver** post-go-live (`Concepts/Calibration Period.md § Human in the Loop`).

### Surfaces / screens
- **Principal Home** (`Core/Screen Inventory.md § Persona Homes`)
- **Approval governance surfaces** — referenced but unnamed (`Concepts/Calibration Period.md § Human in the Loop`)
- **Progress State Machine UI (Day 1–14 View)** — Calibration surface (`Planning & Roadmap/Design Plan.md § Cluster 2`, Day 10)
- **Pulse Indicator** in global header (`Planning & Roadmap/DESIGN.md § 5.3`)

### Trust Arc
`[INFERRED]` Skeptical Observer (Week 1–2). "Medium" trust with "evidence before acting" aligns with extended Stage 1. Persona's deepest anxiety — "Acting on an AI recommendation that turns out to be wrong in front of a stakeholder" (`Personas/Principal.md § Decision DNA`) — implies the Principal depends heavily on the Trust Arc's "visible effort / work trail" pattern.

### Cross-persona dependencies
- **Upstream:** School Admin must reach Phase 4 and include the Principal in the staff CSV. No earlier actor creates them.
- **Peer/adjacent:** Principal becomes an approver over HOD and Teacher autonomy upgrades — so their own onboarding gates any autonomy escalation.

### Gaps for this persona
- No Principal-specific first-run flow.
- No Principal-specific profile field spec.
- "Approval governance surfaces" (where the Principal exercises their defining power) are abstract and unnamed.
- **Structural ambiguity:** Principal is `INSTITUTION_ADMIN` per Role Architecture but not in the Hierarchical Delegation Pipeline — implying Principal onboarding is passive (CSV import only). Worth a product decision.

---

## HOD (Head of Department)

### Role summary
"The academic leader for a subject, bridging the gap between teachers and the principal" (`Personas/HOD.md § (header)`). Owns department academic overview, cross-section parity, and academic escalations. Supported by Curriculum & Pedagogy Agent and Academic Performance Agent.

### Persona metadata
- **Decision DNA (schema-drifted):** "Role: Department oversight, teacher support, cross-section parity" / "Emotional Need: To know how their department is performing and to be able to support teachers proactively" (`Personas/HOD.md § Decision DNA`). Note: HOD file uses a *lighter schema* than Chain Owner/Admin/Principal/Teacher — no "Constantly thinks about / Trust threshold / Deepest anxiety" block.
- **Trust Threshold:** **Not documented** in `Personas/HOD.md`.
- **Primary Screen:** **Not documented.** `Core/Screen Inventory.md § Persona Homes` lists no HOD Home.
- **Navigation modality:** **Desktop** (`Planning & Roadmap/DESIGN.md § 5.2`).

### Entry point — two paths (documented divergence)
- **Path A (product doc):** Department activation triggers an HOD invite — "School Admin... creates departments. Invites Dept Heads" (`Core/Setup and Onboarding.md § The Onboarding Pipeline`, Stage 2).
- **Path B (engineering doc):** Phase 2 activates departments without asserting an invite trigger (`Core/Engines/School Onboarding Engine.md § 11.2 Phase 2`); the HOD is imported via Phase 4 staff CSV.
- **Phase:** Phase 2 (Path A) or Phase 4 (Path B). Also the third actor in the Hierarchical Delegation Pipeline (~30 min, Stage 3).
- **Channel:** Email `[INFERRED]` — Phase 4 staff emails are explicitly email; Path A channel is not specified.
- **Role enum mapping:** **Not in enum.** The Phase 4 enum has `coordinator` but no `hod` or `dept_head`. `[INFERRED]` HODs import as `coordinator` per Role Architecture's "`DEPT_ADMIN`: Manage one specific department (HOD/Coordinator)" grouping — but this is a system-role, not a functional-role CSV mapping. **Ambiguity flagged.**

### Data collected about them
- If imported via Phase 4: `full_name`, `email`, `role` (mapped to `coordinator` per inference); `department` optional.
- Department "scope" collected by the HOD themselves: teachers, subjects, rooms (`Core/Setup and Onboarding.md § The Onboarding Pipeline`) — but individual field names are **not enumerated**.

### What they do during their own onboarding
From `Core/Setup and Onboarding.md § The Onboarding Pipeline`, Stage 3:
1. Receive invite (triggered by department activation under Path A).
2. **Scope the department** — assign teachers, subjects, rooms.
3. **Invite Staff Members** (teachers belonging to the department).
4. ~30 minute budget.

The HOD is the **only persona besides the School Admin** who drives a real onboarding sub-flow. This distinguishes them from Principal / Teacher / Parent / Student (who are passive CSV-import subjects).

### Surfaces / screens
- **Hierarchical Delegation UI** — "Hierarchical delegation (Institution → Wing → Dept → Section)" (`Planning & Roadmap/DesignFlows.md § Cluster 2 Flow 1.1`)
- **Approval Boundaries + Autonomy Pref Cards** — shared with Chain Owner/Principal (`Planning & Roadmap/Design Plan.md § Cluster 2`, Day 7)
- **Department Academic Overview** — named in persona workflows (`Personas/HOD.md § Key Workflows`)
- **No HOD Home** in `Core/Screen Inventory.md`.

### Trust Arc
`[INFERRED]` Skeptical Observer (Week 1–2). HOD's "Academic Escalations" workflow is a signal-receiving pattern that benefits from Stage 2 (Selective Delegator) maturation — routine escalations approved on autopilot.

### Cross-persona dependencies
- **Upstream:** School Admin completes Phase 2 (Path A) or Phase 4 (Path B).
- **Downstream gate:** HOD must scope the department and invite staff before Teachers can fully onboard with subject/section mappings. **Tension:** Phase 4 CSV already creates teacher-subject-section mappings, bypassing HOD Stage 3 scoping. Product/engineering divergence.

### Gaps for this persona
- **Phase 4 enum gap** — no `hod`/`dept_head` value; functional-role CSV mapping unresolved.
- **No HOD Home** in the Persona Homes inventory.
- **Persona file schema drift** — Trust Threshold and Deepest Anxiety fields missing despite HOD being the most onboarding-active non-Admin persona.
- **Department scope field list** ("teachers, subjects, rooms") not enumerated.
- **Product vs Engineering doc divergence on invite trigger.**
- **Double-assignment:** does Phase 4 CSV's teacher-subject-section mappings pre-empt HOD's Stage 3 scoping?

---

## Teacher

### Role summary
"The most overloaded person in the system, managing 100+ students across 3–5 classes" (`Personas/Teacher.md § (header)`). Fragmented loop of interruptions. Supported by Academic Performance Agent and Curriculum & Pedagogy Agent.

### Persona metadata
- **Decision DNA:** "Which students need me? What do I teach tomorrow? Have I replied to all parent messages?" (`Personas/Teacher.md § Decision DNA`)
- **Trust Threshold:** "Low initially, rising with experience. Protective of professional judgment." (same)
- **Primary Screen:** "Teacher Home: Focussed on daily briefing, class progress, and attendance" (`Core/Screen Inventory.md § Persona Homes`). Also **Morning Briefing** — "3 essential items to attend to, then leave them alone" (`Personas/Teacher.md § How Mintrix Changes the Role`).
- **Navigation modality:** **Mobile** (`Planning & Roadmap/DESIGN.md § 5.2`).

### Entry point
- **Created by:** School Admin (Phase 4 staff CSV) OR by HOD downstream of department scoping (`Core/Setup and Onboarding.md § The Onboarding Pipeline` Stage 3 → 4).
- **Phase:** Phase 4 (`§ 11.2 Phase 4`). Also the fourth actor in the Hierarchical Delegation Pipeline — "Staff Member (~5 mins): Completes a minimal profile, confirms assigned role" (Stage 4).
- **Channel:** Email — role-appropriate activation email.
- **Role enum mapping:** **`teacher`** — directly in enum.

### Data collected about them
From Phase 4 CSV: `full_name`, `email`, `role=teacher` (required); `employee_id`, `phone`, `subjects[]`, `sections_assigned[]`, `department` (optional).

Post-import: "creates teacher-subject-section mappings; teachers with assigned sections get a timetable scaffold" (`§ 11.2 Phase 4`).

### What they do during their own onboarding
1. Receive role-appropriate activation email (`§ 11.2 Phase 4`).
2. Complete a **minimal profile** and confirm assigned role — ~5 minutes (`Core/Setup and Onboarding.md § The Onboarding Pipeline`, Stage 4). Field list not specified.
3. `[INFERRED]` Land on Teacher Home with the Morning Briefing.
4. `[INFERRED]` Inspect the pre-built timetable scaffold if sections were assigned in the CSV.

### Surfaces / screens
- **Teacher Home** with daily briefing, class progress, attendance (`Core/Screen Inventory.md § Persona Homes`)
- **Mobile App Shell** — "Generate Mobile App Shell prototype in Stitch" (`Planning & Roadmap/DESIGN.md § 6. Next Actions`)
- **Timetable scaffold** — referenced, not named as a screen (`§ 11.2 Phase 4`)
- **Teacher AI Copilot** — active for English and Math at Day-One Value Milestone (`§ 11.4`)
- **Bottom Tab Bar** (4–5 slots, Home/Library/Inbox/Reports pattern — `Planning & Roadmap/DESIGN.md § 5.3`)

### Trust Arc
**Skeptical Observer (Week 1–2)** is the load-bearing stage for Teachers. "Low initially, rising with experience" aligns exactly. Teacher's deepest anxiety — "A wrong AI recommendation leading to a parent complaint that escalates" (`Personas/Teacher.md § Decision DNA`) — makes Trust Arc Stage 1's "Reasoning must be explicit and explainable" mandatory, not optional.

### Cross-persona dependencies
- **Upstream:** School Admin completes Phase 4; `[INFERRED]` Phase 3 must have run so subject-section mappings resolve. Under Path A, HOD scoping is also upstream.
- **Downstream:** Phase 5 creates the students the Teacher sees; Day-One Teacher AI Copilot requires textbook indexing from Phase 3.

### Gaps for this persona
- No "minimal profile" field list.
- No Teacher first-run flow — no tour, no initial actions, no first-day script.
- Activation email copy undefined.
- Mobile Tab Bar slots for the Teacher variant not specified (generic slots only in `DESIGN.md § 5.3`).
- "Low initially, rising with experience" asserted in persona but not mapped to specific signals or autonomy levels in Calibration Period.

---

## Parent

### Role summary
"The most diverse persona, ranging from digital-native urban professionals to limited-literacy parents in smaller cities" (`Personas/Parent.md § (header)`). Asymmetric information; avoids confrontational phone calls; needs WhatsApp. Supported by Communication Agent.

### Persona metadata
- **Decision DNA:** "Is my child okay? Are they keeping up? What do I not know?" (`Personas/Parent.md § Decision DNA`)
- **Trust Threshold:** "Low initially. Parents are not digital natives in most Indian contexts. Needs familiar channels (WhatsApp)." (same)
- **Primary Screen:** "Parent Home: Narrative-forward view of child's status and event consents." (`Core/Screen Inventory.md § Persona Homes`)
- **Navigation modality:** **Mobile** (`Planning & Roadmap/DESIGN.md § 5.2`). WhatsApp-native — "High-value actions (consent, payment) are achievable directly through familiar channels" (`Personas/Parent.md § How Mintrix Changes the Role`).

### Entry point
- **Created by:** School Admin during Phase 5 Student Import — "creates parent accounts if contact info provided" (`§ 11.2 Phase 5`).
- **Phase:** Phase 5.
- **Channel:** SMS / Email — "sends welcome SMS/email to parents if communication module active" (`§ 11.2 Phase 5`). **Conditional** on the `communication` module being toggled on in Phase 2. `[INFERRED]` WhatsApp is strongly implied by persona but not listed as a Phase 5 activation channel.
- **Role enum mapping:** **Not in staff enum.** System role is `PARENT` (read-only).

### Data collected about them
From Phase 5 student CSV optional columns: `parent_name`, `parent_phone`, `parent_email`, `address`. No parent-specific CSV. **The Parent is derivative of a student record.**

### What they do during their own onboarding
No parent-driven onboarding sub-flow. Mechanically:
1. `[INFERRED]` Receive welcome SMS/email if communication module active.
2. `[INFERRED]` First interaction may occur via WhatsApp per `Personas/Parent.md § How Mintrix Changes the Role`, but the activation path is not wired in Phase 5.
3. Read-only access thereafter (`Core/Role Architecture.md § Key System Roles`).

A Parent who is also Staff holds additive permissions via the Person Node model.

### Surfaces / screens
- **Parent Home** — narrative-forward (`Core/Screen Inventory.md § Persona Homes`)
- **Mobile App Shell / Bottom Tab Bar** (`Planning & Roadmap/DESIGN.md § 5.2, § 5.3`)
- **WhatsApp channel** — first-class but not a Mintrix screen (`Personas/Parent.md`)
- **Conversation Prompt** — "Provides specific, age-appropriate questions to ask the child" (`Personas/Parent.md § How Mintrix Changes the Role`)

### Trust Arc
Skeptical Observer (Week 1–2) starting. Persona is "Low initially." Deepest anxiety — "Missing something important because an automated notification was ignored" — maps to Stage 1's "Reasoning must be explicit and explainable." Parents need signal clarity before delegating attention.

### Cross-persona dependencies
- **Upstream:** Admin must complete Phase 5 AND have enabled the `communication` module in Phase 2 for the welcome message to send.

### Gaps for this persona
- **No Parent first-run flow.** Welcome message is sent; what lands after the tap is unspecified.
- **WhatsApp activation path undocumented.** The persona's defining channel is not wired into Phase 5.
- **No parent consent / verification step** during onboarding — despite "consent" being named as a high-value action.
- **Conditional-activation edge case:** if `communication` module inactive in Phase 2, parents get **no welcome message at all**. No fallback path.
- **Welcome message template copy undefined.**
- **Multi-child cross-school parent:** no spec for how the Person Node unifies accounts across schools in a Chain.

---

## Student

### Role summary
"The central subject of the school system, yet historically the most underserved in terms of information and agency" (`Personas/Student.md § (header)`). Formative relationship with learning; fear of judgment; needs a safe private layer. Supported by Student Learning Agent (AI Tutor).

### Persona metadata
- **Decision DNA:** "Do I understand this? Will I pass? Can I ask this without looking stupid?" (`Personas/Student.md § Decision DNA`)
- **Trust Threshold:** "Potentially high if the agent feels like a friend, not a surveillance system. Zero if it feels like it reports to teachers." (same)
- **Primary Screen:** "Student Home: Face of the Tutor Agent with a 'What am I learning?' stream." (`Core/Screen Inventory.md § Persona Homes`)
- **Navigation modality:** **Mobile** (`Planning & Roadmap/DESIGN.md § 5.2`).

### Entry point
- **Created by:** School Admin during Phase 5 (`§ 11.2 Phase 5`).
- **Phase:** Phase 5.
- **Channel:** **Not specified.** Phase 5's activation mechanics mention only "welcome SMS/email to parents." `[INFERRED]` Student credentials are delivered via Parent or teacher-in-class, or via a later module not documented.
- **Role enum mapping:** **Not in staff enum.** System role is `STUDENT` (read-only).

### Data collected about them
From Phase 5 CSV: `full_name`, `grade`, `section` (required); `roll_number`, `dob`, `admission_number` (highly recommended); `parent_name`, `parent_phone`, `parent_email`, `address`, `erp_student_id` (optional).

After import: "initializes student risk metrics at default/null; if ERP configured, begins identity mapping" (`§ 11.2 Phase 5`).

### What they do during their own onboarding
No student-driven onboarding sub-flow. Mechanically:
1. Account created in Phase 5.
2. `[INFERRED]` Student logs in (credential delivery path undocumented) and lands on Student Home.
3. `[INFERRED]` Tutor Agent activates only if Phase 3 AI features were enabled AND textbook indexing completed for the student's grade.

### Surfaces / screens
- **Student Home** — Face of the Tutor Agent (`Core/Screen Inventory.md § Persona Homes`)
- **Mobile App Shell** (`Planning & Roadmap/DESIGN.md § 5.2`)
- **Gap Map** — "A living map of mastered vs. shaky topics, updated after every quiz" (`Personas/Student.md § How Mintrix Changes the Role`)
- **Voice-First Interface** — Hindi / English / Hinglish (`Agents/Student Learning Agent.md`)

### Trust Arc
**Student's trust model is non-standard** — the 4-stage Trust Arc (`Design/User Psychology.md § The Trust Arc`) is written from the staff perspective of building trust in AI. The Student persona has its own model: zero-to-high, gated on perceived privacy — "Zero if it feels like it reports to teachers." The Tutor enforces the privacy contract: "Only derived signals... are shared with teachers and parents" (`Personas/Tutor.md § Key Features`). `[INFERRED]` The Student's trust is binary (privacy-gated) rather than a 4-stage progression.

### Cross-persona dependencies
- **Upstream:** Admin must complete Phase 5 AND (for Tutor value) Phase 3 with AI academic features toggled on AND textbook indexing must complete (`ai_features_active` state).

### Gaps for this persona
- **Student credential delivery path is undefined.** Phase 5 only documents parent welcome messages.
- No Student first-run flow.
- **Trust Arc mismatch.** The Student's binary privacy-gated trust doesn't map to the staff 4-stage arc; no student-specific trust model exists.
- **Tutor activation timing:** student account exists after Phase 5, but Tutor RAG context requires Phase 3 AI features + textbook indexing. If Phase 5 precedes textbook indexing completion, the student's first logged-in experience may be a broken Tutor.
- **Student age / consent model** — no spec for minor-account-authorization or COPPA-equivalent implications.

---

## Operational Staff (cluster)

Collects seven sub-personas under `Personas/Operational/`. Cluster-level observations first; per-sub-role mapping below.

### Cluster observations
- **Persona file schema drift:** None use the Decision DNA block of the senior personas. Schemas vary across the seven files.
- **No Operational Home** in `Core/Screen Inventory.md § Persona Homes`.
- **Navigation modality not declared** in `DESIGN.md § 5.2`. `[INFERRED]` Mobile-dominant for field-facing roles (Gate Keeper, Peon, Transport Manager, Fee Counter, Sports Faculty); desktop for office-bound (School Clerk, Librarian, Inventory Manager). Vault does not specify.
- **MOC.md line 53** lists six Operational Staff roles: "School Clerk, Fee Counter Staff, Transport Manager, Sports Faculty, Librarian, Inventory Manager." **Gate Keeper and Peon exist as persona files but are NOT listed in MOC.**
- **Entry point:** `[INFERRED]` all via Phase 4 staff CSV — with enum gaps noted below.
- **Data collected:** Phase 4 CSV only. **No domain-specific fields** (bus route, library section, store location, security device pairing) are collected during onboarding.
- **What they do during onboarding:** Equivalent to Teacher — Stage 4 "minimal profile, confirms assigned role" (~5 min). No sub-flow.
- **Channel:** Email only (Phase 4). Peon and Gate Keeper persona profiles suggest this is mismatched — see below.

### Per-sub-role mapping

| Sub-role | Phase 4 enum mapping | In MOC line 53? | Onboarding steps in persona file? | Specific gap |
|---|---|---|---|---|
| **School Clerk** | No direct value. `[INFERRED]` → `admin` | Yes | No | — |
| **Fee Counter Staff** | No direct value. `[INFERRED]` → `finance_admin` | Yes | No | — |
| **Transport Manager** | `transport_admin` — direct | Yes | No | No route/vehicle assignment step |
| **Sports Faculty** | No direct value. `[INFERRED]` → `teacher` or `coordinator` | Yes | No | — |
| **Librarian** | `librarian` — direct | Yes | No | No library-section assignment step |
| **Inventory Manager** | No direct value. `[INFERRED]` → `admin` | Yes | No | No store location assignment step |
| **Gate Keeper** | No direct value (no `security` enum) | **No** | No | Physical device pairing step (QR/OTP/biometric per persona profile) is undocumented |
| **Peon** | No direct value (no `support_staff` enum) | **No** | No | Persona explicitly avoids "complex text-heavy apps or digital forms" — email activation is mismatched |

### Cluster-level gaps
- **5 of 8 sub-roles have no direct Phase 4 enum value.** Custom Roles are available (`Core/Role Architecture.md § Layer 3: Custom Roles`) but no mapping from Phase 4 CSV to Custom Roles is documented.
- **MOC omission** of Gate Keeper and Peon despite persona files existing.
- **No Operational Home.**
- **Navigation modality undeclared.**
- **Domain-specific onboarding data not collected** during Phase 4 (routes, sections, stores, devices).
- **Activation mismatch for low-literacy roles** — email-only channel vs Peon's digital-form avoidance.
- **Gate Keeper device pairing undocumented** — QR/OTP-based verification is named in the persona profile but no onboarding step exists.

---

## Tutor — disambiguation

`Personas/Tutor.md` describes the **AI Tutor**, not a human persona. Confirmed by:
- Persona file header: "The AI Tutor is a personalized learning companion for the Student"
- `Agents/Student Learning Agent.md` header: "(AI Tutor)"
- `MOC.md § 3. The Agent Ecosystem` lists it as "Student Learning Agent: Personalized AI Tutor"

### Implication for onboarding
The Tutor is an **agent**, not a human onboarding subject. It is activated as an outcome of the School Admin's Phase 3 choices:
- Phase 3 "Enable AI academic features" → triggers textbook indexing (`§ 11.2 Phase 3`)
- State machine progresses through `ai_features_initializing → ai_features_active` (`§ 11.1`)
- Day-One Value Milestone: "Teacher AI Copilot active for English and Math (via pre-indexed NCERT textbooks)" (`§ 11.4`) — Teacher Copilot shares the Tutor's RAG substrate

### Gap
**No textbook indexing progress UI** — the admin-facing surface for monitoring `ai_features_initializing → ai_features_active` is undocumented.

---

## Cross-Persona Observations

1. **Only School Admin and HOD drive real onboarding sub-flows.** Every other persona is either a pipeline-originator (Chain Owner, who ends at invites) or a passive CSV-import subject. This is the single most important structural finding — first-run design work on Teacher/Principal/Parent/Student is greenfield.
2. **Activation channel coverage is uneven.** Documented: Phase 1 Super Admin (email), Phase 4 staff (email, role-appropriate), Phase 5 parents (SMS/email, conditional). Undocumented: Chain Owner, Student, HOD-under-Path-A, Gate Keeper (device pairing), Peon (literacy-mismatched). **No WhatsApp activation path** despite WhatsApp being the persona-defining channel for Parents.
3. **Trust Arc is staff-calibrated only.** The four stages describe staff building trust in AI. **Student's binary privacy-gated trust and Parent's channel-familiarity-gated trust do not map cleanly** — they need distinct models.
4. **Role enum has explicit gaps.** Phase 4 enum covers 8 roles; the vault defines 10+ operational sub-roles plus HOD. **Most prominent gap:** no `hod` / `dept_head` value despite HOD being the second-most-active onboarding persona.
5. **Persona Homes are incomplete.** HOD and all Operational Staff sub-roles have no named Home in `Core/Screen Inventory.md § Persona Homes`.
6. **Persona file schema drift.** Senior personas use Decision DNA (Constantly thinks about / Struggles with / Avoids / Deepest Anxiety / Trust Threshold). HOD, Operational Staff sub-roles, and Tutor use a lighter schema. HOD's Trust Threshold and Deepest Anxiety are missing despite the persona's onboarding-active role.

---

## Open Questions

Inherited and extended from the prior flow-first research:

1. **The three Setup Mode Detection questions** — asserted to exist (`Core/Setup Modes.md § (header)`) but never enumerated.
2. **Staff Member "minimal profile" field list** — not specified beyond "completes a minimal profile and confirms their assigned role."
3. **Persona-level first-run experience** — universal gap. No persona doc contains first-run content.
4. **HOD invite trigger** — product vs engineering doc divergence (Path A vs Path B).
5. **"A few weeks" vs "7–14 day" Calibration Period** — vault divergence.
6. **Operational Staff role gap** — 5/8 sub-roles without Phase 4 enum values; MOC-omission of Gate Keeper/Peon.
7. **Enterprise-to-Guided handoff precision** — Chain Owner Org Profile auto-seeds Phase 1, or Phase 1 repeats per school?
8. **Chain Owner Org profile field spec** — named abstractly only.
9. **Email templates / onboarding guide copy** — three references, zero template content.
10. **AI features "simulation mode" surface** — named in `§ 11.4`, unwireframed.
11. **Textbook indexing progress UI** — admin notification of `ai_features_active` transition is undocumented.
12. **ERP-first vs CSV-first ordering** — interaction when both Phase 5 and Flow 5 ERP Integration run is unspecified.
13. **Parent WhatsApp activation path.** **[New]** The persona-defining channel is not wired into Phase 5's SMS/email enumeration.
14. **Student credential delivery path.** **[New]** Phase 5 activates parents, not students. How the student gets into the app is undefined.
15. **Student trust model.** **[New]** The 4-stage Trust Arc doesn't cover privacy-gated, teacher-wary student trust.
16. **HOD ↔ Phase 4 role mapping.** **[New]** Are HODs imported as `coordinator`? If so, how is the DEPT_ADMIN system-role promoted?
17. **Double-assignment tension.** **[New]** Phase 4 CSV creates teacher-subject-section mappings; HOD Stage 3 scopes the same dimensions. Who wins?
18. **Gate Keeper device pairing.** **[New]** QR/OTP-based verification is named in the persona profile but no onboarding step pairs physical devices.
19. **Peon activation channel mismatch.** **[New]** Email-only activation vs digital-form-avoidant persona profile.
20. **Parent consent / verification step.** **[New]** No onboarding-time consent capture despite "consent" being a high-value action.
21. **Principal structural role.** **[New]** Principal is `INSTITUTION_ADMIN` but absent from the Hierarchical Delegation Pipeline — active administrative owner or passive Phase 4 subject?

---

## Appendix: System Flow Mechanics (reference)

Condensed summary. Full audited detail lived in the prior version of this document; the per-phase citations are preserved here for the persona sections above to reference.

### Flow 1 — Internal Setup
Mintrix internal team provisions the school before login handover. Target: <60 min by one trained operator. Source: `Core/Internal Setup Engine.md § Setup vs. Onboarding, § The Step-by-Step Process, § Performance Target`.

### Flow 2 — Setup Mode Detection
Three upfront questions (not enumerated) route to one of three modes:
- **Express** — <150 students, no departments. Dashboard in <40 min. No delegation.
- **Guided** — 1–6 departments, 20–150 staff. Progressive module unlocking.
- **Enterprise** — multi-school chains. Chain Owner invites; each school runs its own Guided setup.

Source: `Core/Setup Modes.md § 1–3`.

### Flow 3 — Hierarchical Delegation Pipeline
Four actors in strict sequence. Governing rules (`Core/Setup and Onboarding.md § The Core Principle: Authority Follows Hierarchy`): Scope Bound, Trigger-Based Handoff, Upward Visibility.

| Stage | Actor | Budget |
|---|---|---|
| 1 | Chain Owner | ~30 min |
| 2 | School Admin | 2–4 hours |
| 3 | Dept Head (HOD) | ~30 min |
| 4 | Staff Member | ~5 min |

Source: `Core/Setup and Onboarding.md § The Onboarding Pipeline`.

### Flow 4 — School Onboarding Engine (Phases 1–6)
Phases (state machine, `§ 11.1`):
```
account_created → school_profile_complete → departments_configured
  → academic_config_complete → staff_imported → students_imported
  → (erp_integration_configured — optional)
  → policy_engine_activated → ai_features_initializing → ai_features_active
  → fully_operational
```

**Phase 1 (5–10 min):** School Profile & Board Configuration. School legal/display name, board (CBSE/ICSE/State/IB), school type (Day/Boarding/Day+Boarding), grades, student count, academic year, timezone, primary admin. Triggers board preset loader; sends activation email.

**Phase 2 (10–15 min):** Department & Module Activation. `academics` mandatory; optional: `finance`, `hr_staff`, `admissions`, `transport`, `library`, `labs`, `events_activities`, `compliance`, `communication`.

**Phase 3 (15–20 min):** Academic Structure. Section names, capacity, subjects, board curriculum codes, term/holiday/exam dates, attendance model (`daily | per-period`), AI academic features toggle → triggers textbook indexing.

**Phase 4 (10–15 min):** Staff Import.
- CSV required: `full_name`, `email`, `role`
- CSV optional: `employee_id`, `phone`, `subjects[]`, `sections_assigned[]`, `department`
- Role enum: `principal | vice_principal | coordinator | teacher | admin | finance_admin | transport_admin | librarian`
- Sends role-appropriate activation emails; creates teacher-subject-section mappings + timetable scaffolds.

**Phase 5 (15–20 min):** Student Import.
- CSV required: `full_name`, `grade`, `section`
- Highly recommended: `roll_number`, `dob`, `admission_number`
- Optional: `parent_name`, `parent_phone`, `parent_email`, `address`, `erp_student_id`
- Creates parent accounts if contact info provided; welcome SMS/email if `communication` active.

**Phase 6 (5 min):** Policy Engine Activation. **Policy Activation Wizard** with ATTENDANCE / ACADEMIC / FINANCE / COMPLIANCE sections; `[Activate Selected Policies]` button.

**Progress tracking (`§ 11.3`):** `school_onboarding_state` with `completion_score` bands — 100 (all phases + ≥1 textbook), 80 (policy + students), 50 (depts + staff), 25 (profile only).

**Escape hatches (`§ 11.4`):** every phase has a "skip for now"; reminders surface as low-severity signals.

**Day-One Value Milestone (`§ 11.4`):** after Phases 1–3 (~30 min), admin sees live dashboard, Teacher AI Copilot for English/Math, Policy Engine in "simulation mode."

### Flow 5 — ERP Integration Onboarding (optional)
8 steps: Vendor Selection → Connection Config → Connection Test → Initial Data Pull (1–5 min up to 2,000 students) → Identity Mapping → Historical Event Generation (90 days) → Sync Schedule (30 min API / 60 min file defaults) → Monitoring. Default mode: **read-only**. Write-back requires explicit bi-directional sync (`Core/Engines/ERP Integration Engine.md § 8.5 Data Sovereignty Principle`).

### Flow 6 — Calibration Period
7–14 day initial observation (`Planning & Roadmap/DesignFlows.md § Cluster 2 Flow 1.3`) — but also "after a few weeks" for tuning proposals (`Concepts/Calibration Period.md § How it Works`). Vault divergence flagged. System starts at Inform/Recommend autonomy; Behavioral Model observes template edits, approvals, responses; proposes adjustments; Principals / Chain Owners approve. Autonomy is defined as a 4-level Agency Spectrum (`Design/Agentive Experience.md § The Agency Spectrum`): L1 Suggestion, L2 Prepared Action, L3 Delegated Automation, L4 Autonomous Operation.

---
Parent Document: [[MOC]]
Related: [[Setup and Onboarding]], [[Setup Modes]], [[Internal Setup Engine]], [[School Onboarding Engine]], [[ERP Integration Engine]], [[Calibration Period]], [[Agentive Experience]], [[User Psychology]], [[Role Architecture]], [[Person Node]], [[Screen Inventory]], [[Chain Owner]], [[Admin]], [[Principal]], [[HOD]], [[Teacher]], [[Parent]], [[Student]], [[Operational Staff]], [[Tutor]]
Source: Audited persona-lens synthesis across `Personas/*`, `Personas/Operational/*`, `Core/Setup and Onboarding.md`, `Core/Setup Modes.md`, `Core/Internal Setup Engine.md`, `Core/Engines/School Onboarding Engine.md § 11.1–11.4`, `Core/Engines/ERP Integration Engine.md § 8.4, § 8.5`, `Core/Role Architecture.md`, `Core/Screen Inventory.md`, `Concepts/Calibration Period.md`, `Design/User Psychology.md`, `Design/Agentive Experience.md`, `Planning & Roadmap/DESIGN.md`, `Planning & Roadmap/Design Plan.md`, `Planning & Roadmap/DesignFlows.md`, `Agents/Student Learning Agent.md`, and `MOC.md`.
