n# Onboarding User Flows

Persona-level user flow spec for Mintrix AI onboarding. Audience: the designer or PM about to wireframe first-run screens. Flows are grounded in [[Onboarding UX Research]] — trust that document for facts; this document proposes the *steps*, *transitions*, and *edge cases* needed to wireframe. Senior actors (Chain Owner, School Admin, HOD) drive the pipeline; Principal, Teacher, Parent, Student, and Operational Staff are activated downstream.

## Legend

- `[VAULT]` — documented in vault (cite inline)
- `[DESIGN]` — proposed here; not in vault
- `[INFERRED]` — extrapolation from vault

## System-Level Flow Map

```mermaid
flowchart TD
    A([Internal Setup by Mintrix]) --> B{Setup Mode Detection}
    B -->|<150 students| C[Express Mode]
    B -->|1-6 depts| D[Guided Mode]
    B -->|Multi-school| E[Enterprise Mode]
    E --> F[Chain Owner invites Admins]
    F --> D
    C --> G[Phases 1-6]
    D --> G
    G --> H{ERP Needed?}
    H -->|Yes| I[Flow 5 ERP Integration]
    H -->|No| J[Calibration Period 7-14d]
    I --> J
    J --> K([Fully Operational])
```

---

## Chain Owner

Entry: Mintrix internal team hands over credentials out-of-band `[VAULT] § Reference Map / Activation channels`. Enterprise mode only.

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Credentials delivered | — | Out-of-band email/call | `[INFERRED]` |
| 2 | First login | Chain Owner Home | Welcome banner + setup checklist | `[VAULT]` § Chain Owner / Surfaces |
| 3 | Configure Org Profile | Org Profile Wizard (proposed) | Chain name, HQ, logo, brand | `[DESIGN]` |
| 4 | Add school instances | Add Schools (proposed) | Name, city, board per row | `[VAULT]` § Chain Owner / What they do / 2 |
| 5 | Invite School Admins | Invite Admins (proposed) | Email + role per school | `[VAULT]` § Chain Owner / What they do / 3 |
| 6 | Monitor completion | Portfolio View | Completion dashboard per school | `[VAULT]` § Chain Owner / Surfaces |
| 7 | Approve autonomy tuning (post go-live) | Approval Boundaries | Calibration approvals | `[VAULT]` § Chain Owner / What they do / 5 |

### Flow diagram

```mermaid
flowchart TD
    S([Credentials received]) --> L[Login: Chain Owner Home]
    L --> O[Org Profile Wizard]
    O --> AS[Add Schools]
    AS --> IA[Invite School Admins]
    IA --> D{Invites sent?}
    D -->|Yes| PV[Portfolio View - monitor]
    D -->|No| IA
    PV --> E([Handoff complete - await school signals])
```

### Edge cases

- `[DESIGN]` Partial school list — Chain Owner adds 3 of 8 schools; checklist should persist as resumable.
- `[DESIGN]` Invited Admin bounces — Portfolio View must show delivery failure per school row.
- `[INFERRED]` Chain Owner also holds a school-level role (e.g. owner-principal) — Person Node unification needed; not in pipeline spec.
- `[DESIGN]` Re-invite flow for Admins who didn't activate in N days.

### Open decisions

1. Does Org Profile auto-seed each school's Phase 1 fields, or does Phase 1 repeat per school? (Open Q #7.)
2. What Org Profile fields exist? (Open Q #8 — vault names "Org profile" abstractly.)
3. What channel delivers Chain Owner credentials — Mintrix email, manual call, or onboarding portal?
4. What is the Chain Owner's navigation modality — desktop assumed, but undeclared.

---

## School Admin

Entry: activation email from Phase 1 `[VAULT] § Reference Map / Activation channels`. Longest flow (2–4 hours).

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive activation email | — | "Activate your school" | `[VAULT]` § 11.2 Phase 1 |
| 2 | Land on Admin Home | Admin Home | 6-step setup checklist | `[VAULT]` § Screen Inventory |
| 3 | Phase 1 profile | Board Preset Loader UI | Name, board, grades, AY | `[VAULT]` § 11.2 Phase 1 |
| 4 | Phase 2 modules | Module Activation (proposed) | Toggle 9 modules + academics | `[VAULT]` § 11.2 Phase 2 |
| 5 | Phase 3 academics | Academic Structure (proposed) | Sections, subjects, AI toggle | `[VAULT]` § 11.2 Phase 3 |
| 6 | Phase 4 staff | Staff CSV Mapper | Upload + field-map CSV | `[VAULT]` § 11.2 Phase 4 |
| 7 | Phase 5 students | Student CSV Mapper | Upload + field-map CSV | `[VAULT]` § 11.2 Phase 5 |
| 8 | Phase 6 policies | Policy Activation Wizard | Attendance/Academic/Finance/Compliance | `[VAULT]` § 11.2 Phase 6 |

### Flow diagram

```mermaid
flowchart TD
    E([Email received]) --> H[Admin Home - checklist]
    H --> P1[Phase 1: School Profile]
    P1 --> P2[Phase 2: Modules]
    P2 --> P3[Phase 3: Academic Structure]
    P3 --> P4[Phase 4: Staff CSV]
    P4 --> P5[Phase 5: Student CSV]
    P5 --> P6[Policy Activation Wizard]
    P6 --> DOV{Day-One Value reached?}
    DOV -->|Yes| OP([Operational - await calibration])
    DOV -->|No| H
```

### Edge cases

- `[VAULT]` § 11.4 Every phase exposes a "skip for now"; reminders resurface as low-severity signals.
- `[DESIGN]` CSV row-level errors — mapper must allow inline fix without re-upload.
- `[INFERRED]` HOD invite trigger ambiguity (Open Q #4) — Admin flow must declare whether Phase 2 sends HOD invites or defers to Phase 4.
- `[DESIGN]` Session resume — Admin closes browser at Phase 3; returns to exact sub-step.
- `[DESIGN]` Phase 2 `communication` toggle gates Phase 5 parent messaging — warn at Phase 2 toggle-off.

### Open decisions

1. Is Super Admin's personal profile captured separately from Phase 1 school data? (Gap: no admin-profile schema.)
2. Guided mode "progressive unlocking staff thresholds" — numeric values? (Open Q in research.)
3. Activation email copy + "onboarding guide" link target.
4. Does ERP (Flow 5) slot between Phase 5 and Phase 6, or runs parallel? (Open Q #12.)

---

## HOD

Entry: invite triggered by Admin — Path A (Phase 2 department activation) OR Path B (Phase 4 staff CSV). Divergence unresolved (Open Q #4).

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive invite email | — | "You lead [Dept]" | `[INFERRED]` channel |
| 2 | Land on HOD landing | HOD Home (proposed) | Department dashboard | `[DESIGN]` — no HOD Home in vault |
| 3 | Confirm role / minimal profile | Profile Confirm (proposed) | Name, phone | `[INFERRED]` — parallels Stage 4 |
| 4 | Scope department | Hierarchical Delegation UI | Assign teachers, subjects, rooms | `[VAULT]` § Setup and Onboarding / Stage 3 |
| 5 | Invite teachers in dept | Invite Staff (proposed) | Email + role per row | `[VAULT]` § Setup and Onboarding / Stage 3 |
| 6 | Set autonomy defaults | Autonomy Pref Cards | Dept-level L1/L2 defaults | `[VAULT]` § Design Plan Day 7 |
| 7 | Enter operational state | Department Academic Overview | — | `[VAULT]` § HOD persona |

### Flow diagram

```mermaid
flowchart TD
    I([Invite received]) --> L[HOD landing - proposed Home]
    L --> PR[Confirm profile + role]
    PR --> SC[Hierarchical Delegation UI]
    SC --> D{Pre-mapped by Phase 4 CSV?}
    D -->|Yes| R[Review + adjust scope]
    D -->|No| A[Assign teachers/subjects/rooms]
    R --> INV[Invite remaining teachers]
    A --> INV
    INV --> AP[Autonomy Pref Cards]
    AP --> OP([Dept Academic Overview])
```

### Edge cases

- `[DESIGN]` Double-assignment resolution — if Phase 4 CSV pre-mapped teachers, HOD sees a "review" state rather than blank scoping (Open Q #17).
- `[DESIGN]` HOD-only-for-one-subject vs multi-subject HOD — scope picker must handle both.
- `[INFERRED]` HOD also teaching — dual role via Person Node; Home should reveal both contexts.
- `[DESIGN]` Invite trigger coming from Path B means HOD's scoping runs *after* teacher accounts exist — UI must distinguish "reassign" from "assign."

### Open decisions

1. Phase 4 enum mapping — is HOD imported as `coordinator`? How does DEPT_ADMIN system-role get assigned? (Open Q #16.)
2. Is there a real HOD Home or does HOD reuse Admin Home with dept filter?
3. Department scope field list — "teachers, subjects, rooms" is abstract; exact fields?
4. Is the HOD invite pathed from Phase 2 or Phase 4? (Open Q #4.)

---

## Principal

Entry: imported by Admin in Phase 4 staff CSV. Passive subject, not a pipeline actor.

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive activation email | — | "Welcome, Principal" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Minimal profile | Profile Confirm (proposed) | Photo, phone, signature | `[INFERRED]` Stage 4 |
| 3 | Land on Principal Home | Principal Home | Pulse Indicator + strategic feed | `[VAULT]` § Screen Inventory |
| 4 | First-run tour | Tour Overlay (proposed) | Calibration, approvals, pulse | `[DESIGN]` |
| 5 | Confirm approval boundaries | Approval Boundaries | Tune per autonomy level | `[VAULT]` § Design Plan Day 7 |
| 6 | Enter watch state | Progress State Machine UI | Day 1–14 calibration view | `[VAULT]` § Design Plan Day 10 |

### Flow diagram

```mermaid
flowchart TD
    E([Email received]) --> PR[Confirm profile]
    PR --> H[Principal Home]
    H --> T[First-run tour]
    T --> AB[Approval Boundaries review]
    AB --> CAL[Day 1-14 Calibration View]
    CAL --> OP([Watch + approve state])
```

### Edge cases

- `[DESIGN]` CSV had `subjects[]` for Principal (vault doesn't exempt) — flag at import, don't block.
- `[DESIGN]` Principal also logged as Chain Owner for single-school chain — Person Node merge.
- `[INFERRED]` Medium-trust + "evidence before acting" → tour must expose Gap Map / audit trails early.
- `[DESIGN]` No HOD yet scoped — dashboard shows empty dept rows; copy must explain.

### Open decisions

1. Is Principal a pipeline actor (invites HODs) or a passive Phase 4 subject? (Open Q #21.)
2. What approvals hit the Principal on Day 1 — autonomy upgrades only, or also Admin escalations?
3. Does Principal need a separate first-run vs daily-use dichotomy, or does Pulse Indicator carry both?

---

## Teacher

Entry: Phase 4 role-appropriate activation email. Mobile-first.

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive email | — | "Activate Mintrix" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Install / open app | Mobile App Shell | Deep link → login | `[VAULT]` § DESIGN 6 |
| 3 | Minimal profile | Profile Confirm (proposed) | Photo, phone, language | `[VAULT]` § Stage 4 (~5 min) |
| 4 | Confirm assigned role | Role Confirm (proposed) | "You teach X to sections Y, Z" | `[VAULT]` § Stage 4 |
| 5 | Land on Teacher Home | Teacher Home | Morning Briefing card | `[VAULT]` § Screen Inventory |
| 6 | Preview timetable scaffold | Timetable (proposed) | Week grid | `[VAULT]` § 11.2 Phase 4 |
| 7 | Dismiss first-run | Bottom Tab Bar | Home / Library / Inbox / Reports | `[VAULT]` § DESIGN 5.3 |

### Flow diagram

```mermaid
flowchart TD
    E([Email received]) --> DL[Deep link opens mobile app]
    DL --> P[Confirm minimal profile]
    P --> R[Review assigned subjects + sections]
    R --> D{Sections pre-mapped?}
    D -->|Yes| TT[Preview timetable scaffold]
    D -->|No| H
    TT --> H[Teacher Home + Morning Briefing]
    H --> OP([Day-1 Copilot active for English/Math])
```

### Edge cases

- `[VAULT]` § 11.4 Copilot active only if Phase 3 AI features toggled + textbook indexing complete — show explicit "Copilot warming up" state otherwise.
- `[DESIGN]` Wrong section assignment — in-line "not my section" correction path to HOD.
- `[INFERRED]` Skeptical Observer stage — every AI surface must show "why this suggestion" trail.
- `[DESIGN]` Teacher who is also a Parent — Home must offer role switcher.
- `[DESIGN]` Low-bandwidth install — Morning Briefing must degrade to text-only.

### Open decisions

1. Mobile Bottom Tab Bar slots for Teacher variant — Home/Library/Inbox/Reports confirmed or different?
2. "Minimal profile" field list — vault says abstract.
3. First-day autonomy default — L1 Suggestion only, or also L2 Prepared Action for clerical?
4. Activation email copy and deep-link scheme.

---

## Parent

Entry: Phase 5 welcome SMS/email (conditional on `communication` module). Mobile + WhatsApp-native.

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive welcome SMS/email | — | "Your child's account is ready" | `[VAULT]` § 11.2 Phase 5 |
| 2 | Follow deep link | Mobile App Shell or WhatsApp | App install OR WA handshake | `[DESIGN]` — WA path undocumented |
| 3 | Verify via OTP | OTP Verify (proposed) | Phone/email OTP | `[DESIGN]` |
| 4 | Consent capture | Consent (proposed) | Data / photo / comms opt-ins | `[DESIGN]` — Open Q #20 |
| 5 | Link child(ren) | Child Link (proposed) | Confirm students attached to this parent | `[DESIGN]` |
| 6 | Land on Parent Home | Parent Home | Narrative status + event consents | `[VAULT]` § Screen Inventory |

### Flow diagram

```mermaid
flowchart TD
    W([Welcome SMS/email received]) --> C{Channel}
    C -->|SMS/WA| WA[WhatsApp handshake]
    C -->|Email| APP[Mobile app deep link]
    WA --> OTP[OTP verify]
    APP --> OTP
    OTP --> CN[Consent capture]
    CN --> LN[Link children]
    LN --> H([Parent Home])
```

### Edge cases

- `[VAULT]` If `communication` module inactive in Phase 2, Parent gets no welcome at all — fallback path needed.
- `[DESIGN]` Multi-child, multi-school parent (Chain context) — Person Node merge during OTP.
- `[DESIGN]` Limited-literacy parent — WhatsApp-only path must bypass app install entirely.
- `[INFERRED]` Two-parent same-student — second parent activates via secondary contact; avoid duplicate Person Nodes.
- `[DESIGN]` Consent refused on a critical item (data processing) — downgrades to read-only name/grade.

### Open decisions

1. Is WhatsApp a first-class activation path or a post-activation channel? (Open Q #13.)
2. Parent consent fields + regulatory scope (COPPA-equivalent for India)? (Open Q #20.)
3. Welcome message template copy.
4. How does Parent Home render when the student account has no data yet (Phase 3 incomplete)?

---

## Student

Entry: account created in Phase 5. Credential delivery path undocumented (Open Q #14).

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive credentials | — | Via parent relay OR class handout | `[DESIGN]` — Open Q #14 |
| 2 | First login | Mobile App Shell | Login + optional voice | `[VAULT]` § DESIGN 5.2 |
| 3 | Privacy onboarding | Privacy Card (proposed) | "What Mintrix shares with teachers" | `[DESIGN]` — Trust Arc mismatch |
| 4 | Pick avatar / nickname | Avatar (proposed) | Friendly personalization | `[DESIGN]` |
| 5 | Land on Student Home | Student Home | Face of Tutor + stream | `[VAULT]` § Screen Inventory |
| 6 | Check Gap Map | Gap Map | Mastered vs shaky topics | `[VAULT]` § Student persona |

### Flow diagram

```mermaid
flowchart TD
    C([Credentials delivered]) --> L[First login]
    L --> P[Privacy onboarding card]
    P --> A[Avatar + nickname]
    A --> D{Tutor RAG ready?}
    D -->|Yes| SH[Student Home + Tutor active]
    D -->|No| WM[Student Home + 'Tutor warming up']
    SH --> GM([Explore Gap Map])
    WM --> GM
```

### Edge cases

- `[VAULT]` § Student persona Tutor activates only after Phase 3 AI toggle + textbook indexing — first login before this yields degraded experience.
- `[DESIGN]` Minor student consent — captured via parent flow, not student.
- `[INFERRED]` Privacy-gated trust — any signal sent to teacher must be labeled at moment-of-share in UI.
- `[DESIGN]` Student shares device with sibling — multi-account quick-switch needed.

### Open decisions

1. Credential delivery path — parent relay, classroom handout, or separate channel? (Open Q #14.)
2. Student-specific trust model — binary privacy-gated, not the 4-stage staff arc. (Open Q #15.)
3. Age thresholds for consent and independent login (COPPA/India equivalent)?
4. Voice-first default on vs off at first run?

---

## Operational Staff (cluster)

Covers School Clerk, Fee Counter, Transport Manager, Sports Faculty, Librarian, Inventory Manager, Gate Keeper, Peon. All enter via Phase 4 staff CSV with enum mismatches.

### Flow summary

| # | Step | Screen | Label | Source |
|---|---|---|---|---|
| 1 | Receive activation | Email OR alt channel | Role-appropriate | `[VAULT]` § 11.2 Phase 4 |
| 2 | Minimal profile | Profile Confirm (proposed) | Name, phone, ID | `[INFERRED]` Stage 4 |
| 3 | Role-specific setup | Domain Setup (proposed) | Route / section / store / device | `[DESIGN]` |
| 4 | Device pairing (Gate Keeper) | Device Pair (proposed) | QR / OTP / biometric enroll | `[DESIGN]` — Open Q #18 |
| 5 | Land on Operational Home | Ops Home (proposed) | Task queue | `[DESIGN]` — no vault Home |

### Flow diagram

```mermaid
flowchart TD
    E([Activation]) --> CH{Literate-digital?}
    CH -->|Yes| EM[Email link]
    CH -->|No| AL[In-person setup by Admin]
    EM --> P[Minimal profile]
    AL --> P
    P --> DS[Role domain setup]
    DS --> GK{Gate Keeper?}
    GK -->|Yes| DP[Device pairing]
    GK -->|No| H
    DP --> H[Operational Home]
    H --> OP([Task queue active])
```

### Edge cases

- `[VAULT]` 5 of 8 sub-roles lack Phase 4 enum values — Admin flow must offer Custom Role fallback.
- `[DESIGN]` Peon/low-literacy — email mismatched; Admin enrolls in-person and hands pre-printed PIN.
- `[DESIGN]` Gate Keeper device pairing must be repeatable — devices break and rotate.
- `[INFERRED]` Domain-specific data (route, library section, store) not collected at CSV stage; must collect at first login.

### Open decisions

1. Phase 4 enum extension vs Custom Role mapping for missing sub-roles? (Open Q #6.)
2. Is there a single Ops Home or per-sub-role Homes?
3. Navigation modality per sub-role (mobile for field, desktop for office)?
4. Gate Keeper device pairing spec — QR, OTP, biometric?

---

## Cross-Cutting Patterns

### Invite-email anatomy `[DESIGN]`

Every activation email must carry: **subject** (role-specific), **preheader** (who invited + scope), **body** (2 sentences: what Mintrix is, what they can do), **primary CTA** (deep link with token), **secondary support link**. Tokens expire in 7 days; re-invite path from inviter's dashboard. Role-appropriate copy per Phase 4 enum.

**Example (Teacher):**
> Subject: Activate your Mintrix account — Greenfield High
> Preheader: Principal Ananya has set you up to teach Math, Sections 7A/7B.
> Body: Mintrix handles attendance, parent replies, and your morning briefing so you can focus on the class. Your account is ready — activate to see tomorrow's plan.
> CTA: [Activate Mintrix →] (deep-link: `mintrix://activate?t=…`)

### Escape-hatch pattern

Per `[VAULT] § 11.4`, every Admin onboarding phase exposes "skip for now." In UI: secondary-button next to primary, **persists a low-severity signal** that resurfaces on Admin Home as a dismissible checklist row. Skipping never blocks downstream personas *except* where a hard gate applies (Phase 2 before HOD, Phase 4 before staff, Phase 5 before parents/students). Gates must be labeled as blocking at skip-time.

### Trust-calibrated first-run

Teacher and Principal both start at Skeptical Observer `[VAULT] § User Psychology`. Day-1 UX implications:

- **Every AI suggestion carries a "why" affordance** (reasoning trail visible in one tap).
- **Autonomy defaults to L1 Suggestion** across all agents; no L2 prepared actions surface until Week 3+.
- **Audit/history pane is reachable from every AI-surfaced card** — visible effort/work trail.
- **No "it's done" language** — use "I've drafted this, approve to send."
- Principal's Pulse Indicator labels AI-derived vs human-reported signals distinctly.

### Chained-invite handoff

```mermaid
sequenceDiagram
    participant M as Mintrix
    participant CO as Chain Owner
    participant A as School Admin
    participant H as HOD
    participant T as Teacher
    M->>CO: Handover credentials
    CO->>A: Invite (Phase 1 email)
    A->>A: Complete Phases 1-3
    A->>H: Invite (Phase 2 OR 4 - divergence)
    H->>H: Scope department
    H->>T: Invite (Stage 3)
    T->>T: Confirm role + profile
    T-->>A: Ready signal
```

---

## Blockers (must close before wireframing)

> **Canonical tracker:** [[Onboarding Flows Index]] § Open Questions Tracker — consolidated list of all open questions across this document and [[Extended Onboarding Flows]], sorted by urgency. Use that as the single source of truth.

From [[Onboarding UX Research]] Open Questions — the following block wireframing of flows in this document directly:

| OQ | Blocker | Affects |
|:---|:---|:---|
| **#2** | Staff "minimal profile" field list | Teacher, HOD, Principal, all Ops sub-roles |
| **#4** | HOD invite trigger — Phase 2 vs Phase 4 | HOD flow step order |
| **#7** | Enterprise-to-Guided seeding | Admin Phase 1 screen pre-fill state |
| **#13** | Parent WhatsApp activation — first-class path or not | Parent flow step 2 branch |
| **#14** | Student credential delivery channel | Student flow step 1 |
| **#16** | HOD ↔ Phase 4 role mapping | HOD profile screen |
| **#17** | Double-assignment tension | HOD scope UI state (review vs blank) |
| **#18** | Gate Keeper device pairing spec | Ops device-pair screen |
| **#20** | Parent consent fields | Parent consent card |
| **#21** | Principal structural role | Whether Principal has an onboarding sub-flow or first-run tour only |

---
Parent Document: [[MOC]]
Related: [[Onboarding UX Research]], [[Extended Onboarding Flows]], [[Onboarding Flows Index]], [[Setup and Onboarding]], [[Setup Modes]], [[School Onboarding Engine]], [[Screen Inventory]], [[Agentive Experience]], [[User Psychology]]
Source: Persona-wise user flow synthesis derived from [[Onboarding UX Research]]; vault-grounded steps cited inline; designer-proposed steps marked [DESIGN].
