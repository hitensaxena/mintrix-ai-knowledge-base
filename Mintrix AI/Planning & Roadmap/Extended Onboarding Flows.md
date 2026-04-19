# Extended Onboarding Flows

Companion to [[Onboarding User Flows]]. Covers the four flow categories absent from that document: individual Operational Staff sub-role flows, ERP Integration onboarding, Express Mode, and Calibration Period governance. Same format and legend throughout.

## Legend

- `[VAULT]` — documented in vault (cite inline)
- `[DESIGN]` — proposed here; not in vault
- `[INFERRED]` — extrapolation from vault
- 🔴 **BLOCKED** — open question must close before wireframing
- 🟡 **PARTIAL** — flow can be written; one or more edge cases blocked
- 🟢 **READY** — no blockers; can wireframe immediately

---

# PART A — Operational Staff Sub-Role Flows

The cluster-level flow in [[Onboarding User Flows]] covers the shared skeleton. Each sub-role below diverges at the "domain setup" step. Steps 1–2 (email receipt → minimal profile) are identical across all sub-roles and are not repeated in full — only the divergence point onward is specced.

**Shared entry skeleton (all sub-roles except Peon):**
1. Receive Phase 4 role-appropriate activation email.
2. Follow deep link → install app (mobile) or open browser (desktop).
3. Complete minimal profile (name, phone — field list per OQ #2).
4. → **diverges at domain setup** (sub-role specific, below).

---

## A1 — Transport Manager 🟢

**Modality:** Mobile (field-facing) · **Phase 4 enum:** `transport_admin` (direct match) · **Ready to wireframe**

### Entry point
Phase 4 activation email. `transport_admin` is a direct enum value — no mapping ambiguity. Domain-specific data (routes, vehicles, drivers, stops) is not collected in the CSV; must be captured at first login.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email | — | "Set up your transport routes" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Install + open app | Mobile shell | Deep link, 3-slot field tab bar | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone, language | `[INFERRED]` Stage 4 |
| 4 | Route setup | Route Setup screen | Add routes: name, vehicle, driver, stops | `[DESIGN]` |
| 5 | Vehicle roster | Vehicle Roster | Add vehicles + assign drivers | `[DESIGN]` |
| 6 | Save & go live | Transport Home | Live route map / bus attendance queue | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Phase 4 email]) --> P[Minimal profile]
    P --> R[Route setup — add routes]
    R --> V[Vehicle + driver roster]
    V --> D{Routes added?}
    D -->|Yes| H([Transport Home — live])
    D -->|Skip| SK[Transport Home — empty state + prompt]
    SK --> H
```

### Domain setup detail — Route Setup

Each route row captures: Route name · Vehicle registration number · Driver name · Number of stops · Estimated first pickup time. Minimum 1 route to unlock Transport Home. "Skip for now" leaves Home in empty state with a "Set up your first route" prompt card.

### Edge cases

- `[DESIGN]` Multiple routes — add-another row inline; no limit specified.
- `[DESIGN]` Driver change mid-year — re-assignable from Settings; not an onboarding concern.
- `[DESIGN]` Transport Manager who is also a Teacher (dual role via Person Node) — role switcher in top bar.
- `[INFERRED]` Vehicle fitness / license expiry captured at first login or deferred to running-state compliance module?

### Open decisions

1. Are stops collected at setup or added dynamically as parents opt into transport?
2. Does Transport Home show a live map view from Day 1 or only after GPS tracking is configured (separate module)?
3. Are vehicle/driver records shared with the Admin's HR module or siloed in Transport?

---

## A2 — Librarian 🟢

**Modality:** Desktop (office-bound) · **Phase 4 enum:** `librarian` (direct match) · **Ready to wireframe**

### Entry point
Phase 4 activation email. `librarian` is a direct enum value. Domain-specific data (library sections, catalogue) is not in the Phase 4 CSV; captured at first login.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email | — | "Set up your library" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Desktop login | Desktop shell | Fixed left sidebar | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone | `[INFERRED]` |
| 4 | Library sections | Section Setup | Add named sections (Fiction, Reference, etc.) | `[DESIGN]` |
| 5 | Initial catalogue | Catalogue Import | CSV upload OR manual add first batch | `[DESIGN]` |
| 6 | Circulation settings | Circulation Config | Max borrow days, fine per day, max books per student | `[DESIGN]` |
| 7 | Go live | Library Home | Issue/return queue, overdue count | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Phase 4 email]) --> P[Minimal profile]
    P --> S[Library section setup]
    S --> C{Catalogue ready?}
    C -->|Upload CSV| CI[Catalogue CSV import]
    C -->|Manual / defer| SK
    CI --> CF[Circulation config — borrow days, fines]
    SK[Skip catalogue — add later] --> CF
    CF --> H([Library Home])
```

### Domain setup detail — Catalogue Import

Optional CSV: columns `title`, `author`, `isbn`, `section`, `copies`, `accession_number`. If skipped, Library Home shows empty-state with "Add your first book" prompt. Circulation defaults: 14-day borrow, ₹2/day fine, max 2 books — all editable.

### Edge cases

- `[DESIGN]` Existing catalogue from a legacy system — CSV import path; duplicate ISBN detection.
- `[INFERRED]` Rare/reference books with no-borrow flag — add `borrow_allowed: boolean` column.
- `[DESIGN]` Library is also the RAG Library for teachers/students — does the Librarian's physical catalogue have any connection to the digital textbook index from Phase 3? (Separate systems — flag at UI.)

### Open decisions

1. Does the Librarian have any role in Phase 3 textbook indexing, or is that purely Admin-driven?
2. Is catalogue import a one-time first-run step or an ongoing admin surface?
3. Fine collection — does Library fine integrate with the Finance module (Fee Counter) or stay siloed?

---

## A3 — Inventory Manager 🟢

**Modality:** Desktop (office-bound) · **Phase 4 enum:** `[INFERRED]` → `admin` (no direct enum value) · **Ready to wireframe**

### Entry point
Phase 4 activation email. No direct enum value — `[INFERRED]` mapped to `admin`. Custom Role path available per `Core/Role Architecture.md § Layer 3` but not documented for this sub-role.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email | — | "Set up your store" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Desktop login | Desktop shell | Fixed left sidebar | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone | `[INFERRED]` |
| 4 | Store locations | Store Setup | Add named stores (General, Lab, Sports, etc.) | `[DESIGN]` |
| 5 | Stock catalogue | Stock Import | CSV upload OR manual first batch | `[DESIGN]` |
| 6 | Reorder thresholds | Threshold Config | Min stock level per item category | `[DESIGN]` |
| 7 | Go live | Inventory Home | Stock levels, low-stock alerts queue | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Phase 4 email]) --> P[Minimal profile]
    P --> SL[Store location setup]
    SL --> SC{Stock catalogue ready?}
    SC -->|Upload CSV| SI[Stock CSV import]
    SC -->|Skip| TH
    SI --> TH[Reorder threshold config]
    TH --> H([Inventory Home])
```

### Domain setup detail — Stock Import

Optional CSV: `item_name`, `category`, `unit`, `quantity_on_hand`, `min_threshold`, `supplier`, `store_location`. Categories: Stationery, Lab Equipment, Sports, Cleaning, Electrical, Other. If skipped, Inventory Home shows empty state.

### Edge cases

- `[DESIGN]` Multiple store locations — each item can be assigned to one or more stores.
- `[DESIGN]` Lab equipment with calibration dates — `calibration_due` optional column; surfaces as a compliance alert.
- `[INFERRED]` Integration with Finance for purchase request generation — does a reorder alert auto-raise a purchase order in Finance, or is it a manual step?

### Open decisions

1. Phase 4 enum gap — is `admin` the right mapping or should a Custom Role `inventory_manager` be created?
2. Does the reorder alert flow into the Admin Finance module automatically or require manual escalation?
3. Annual stock-taking workflow — is this in scope for onboarding or post-setup?

---

## A4 — Fee Counter Staff 🟡

**Modality:** Desktop (office-bound) · **Phase 4 enum:** `[INFERRED]` → `finance_admin` · **Partially ready** (counter station spec needs product decision)

### Entry point
Phase 4 activation email. No direct `fee_counter` enum value — `[INFERRED]` mapped to `finance_admin`. Domain-specific setup (counter station configuration, receipt template, cash float) is entirely undocumented.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email | — | "Set up your fee counter" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Desktop login | Desktop shell | Fixed left sidebar | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone, employee ID | `[INFERRED]` |
| 4 | Counter station | Counter Setup | Station name, receipt prefix, payment modes | `[DESIGN]` |
| 5 | Receipt template | Receipt Config | School name, logo, signatory name | `[DESIGN]` |
| 6 | Go live | Fee Counter Home | Student search + collection queue | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Phase 4 email]) --> P[Minimal profile]
    P --> CS[Counter station setup]
    CS --> RT[Receipt template config]
    RT --> D{Config complete?}
    D -->|Yes| H([Fee Counter Home])
    D -->|Skip| SK[Fee Counter Home — defaults applied]
    SK --> H
```

### Domain setup detail — Counter Station

Counter station: name (e.g. "Counter 1"), accepted payment modes (Cash, Cheque, UPI, DD), opening cash float (optional, for daily reconciliation), receipt number prefix (e.g. "GH/2025-26/"). Defaults applied if skipped — school name from Phase 1, no prefix.

### Edge cases

- `[DESIGN]` Multiple fee counters at one school — each staff member gets their own station config.
- `[DESIGN]` Shared counter (two staff, one counter) — conflict in daily reconciliation. Product decision needed.
- `[INFERRED]` Cash float reconciliation at end of day — is this a Fee Counter responsibility or Admin Finance?

### Open decisions

1. Phase 4 enum — `finance_admin` or new Custom Role `fee_counter`?
2. Is the opening cash float recorded per-session or per-staff? (Daily reconciliation model.)
3. Receipt template — is this shared with Admin's Finance module or per-counter?

---

## A5 — School Clerk 🟡

**Modality:** Desktop (office-bound) · **Phase 4 enum:** `[INFERRED]` → `admin` · **Partially ready**

### Entry point
Phase 4 activation email. No direct enum value — `[INFERRED]` mapped to `admin`. The Clerk's domain-specific setup (certificate templates, register types, correspondence routing) is entirely undocumented in the vault.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email | — | "Set up your office" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Desktop login | Desktop shell | Fixed left sidebar | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone | `[INFERRED]` |
| 4 | Certificate templates | Template Setup | Activate TC, Bonafide, Character cert templates | `[DESIGN]` |
| 5 | Register config | Register Setup | Activate official registers (Admission, Withdrawal) | `[DESIGN]` |
| 6 | Go live | Clerk Home | Certificate request queue + correspondence inbox | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Phase 4 email]) --> P[Minimal profile]
    P --> T[Certificate template activation]
    T --> R[Official register config]
    R --> H([Clerk Home])
```

### Edge cases

- `[DESIGN]` Board-specific register formats — CBSE vs state board registers differ. Phase 1 board selection should pre-seed defaults.
- `[DESIGN]` Physical register migration — digitising historical entries is a post-onboarding data task, not a first-run step.
- `[INFERRED]` Signatory authority — are certificate templates signed by the Principal? If so, Principal must be onboarded before Clerk can issue.

### Open decisions

1. Phase 4 enum — `admin` or Custom Role `school_clerk`?
2. Which certificate templates are system-provided vs school-custom?
3. Does the Clerk have write access to Admission records or read-only (with write via Admin)?

---

## A6 — Sports Faculty 🟡

**Modality:** Mobile (field-facing) · **Phase 4 enum:** `[INFERRED]` → `teacher` or `coordinator` · **Partially ready**

### Entry point
Phase 4 activation email. No direct sports enum value — `[INFERRED]` mapped to `teacher` (if teaching a sports period) or `coordinator` (if non-teaching). This ambiguity affects what timetable scaffold they receive.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email | — | "Set up your sports domain" | `[VAULT]` § 11.2 Phase 4 |
| 2 | Install + open app | Mobile shell | 4-slot tab bar (mirrors Teacher) | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone, sport specialisation | `[DESIGN]` |
| 4 | Facility assignment | Facility Setup | Assign grounds, courts, equipment stores | `[DESIGN]` |
| 5 | Sport categories | Sport Config | Activate sports (Cricket, Football, Athletics, etc.) | `[DESIGN]` |
| 6 | Go live | Sports Home | Period attendance queue + tournament planner | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Phase 4 email]) --> P[Minimal profile + sport spec]
    P --> F[Facility assignment]
    F --> S[Sport category activation]
    S --> D{Periods pre-assigned in CSV?}
    D -->|Yes| TT[Preview timetable scaffold]
    D -->|No| H
    TT --> H([Sports Home])
```

### Edge cases

- `[DESIGN]` Multi-sport faculty — one person coaches Cricket AND Athletics; Facility Setup must support multiple assignments.
- `[INFERRED]` Sports period in timetable — if CSV had `sections_assigned[]`, Sports Faculty gets a timetable scaffold like a Teacher. If not, Sports Home shows only the tournament planner.
- `[DESIGN]` External coach (not a school employee) — out of scope for onboarding; flagged.

### Open decisions

1. Phase 4 enum — `teacher`, `coordinator`, or Custom Role `sports_faculty`?
2. Does Sports Faculty use the Teacher mobile shell (4-slot: Home/Library/Inbox/Reports) or a Sports-specific shell?
3. Does physical fitness record belong to the student's holistic profile (Agent-surfaced) or stays within Sports domain only?

---

## A7 — Gate Keeper 🔴

**Modality:** Mobile (field-facing) · **Phase 4 enum:** no value (🔴 OQ #6) · **BLOCKED on OQ #6, OQ #18**

> **Block:** Cannot wireframe the device-pairing step until OQ #18 (QR/OTP/biometric vendor spec) is resolved. Cannot finalise the activation email until OQ #6 (enum extension vs Custom Role) is resolved. The flow skeleton is written below with blocked steps marked.

### Entry point
Phase 4 activation — but no `security` or `gate_keeper` enum value exists. Options: (a) Admin assigns Custom Role post-import; (b) enum is extended. Channel: email — may be mismatched for some gate keepers. `[INFERRED]` Admin may need to assist activation in-person.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Receive email / in-person | — | Role-appropriate or Admin-assisted | `[INFERRED]` |
| 2 | Install + open app | Mobile shell | 3-slot field tab bar | `[DESIGN]` |
| 3 | Minimal profile | Profile Confirm | Name, phone, gate assignment | `[INFERRED]` |
| 4 | Gate assignment | Gate Setup | Assign to named gate (Main / Side / Bus Bay) | `[DESIGN]` |
| 5 | 🔴 Device pairing | Device Pair screen | QR / OTP / biometric — spec blocked | `[DESIGN]` OQ #18 |
| 6 | Go live | Gate Keeper Home | Check-in queue + visitor log | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    E([Activation — email or in-person]) --> P[Minimal profile]
    P --> G[Gate assignment]
    G --> DP{Device pairing method?}
    DP -->|QR| QR[🔴 QR scan — blocked OQ 18]
    DP -->|OTP| OT[🔴 6-digit OTP from device — blocked OQ 18]
    DP -->|Biometric| BI[🔴 Biometric enrol — blocked OQ 18]
    QR --> H([Gate Keeper Home])
    OT --> H
    BI --> H
    DP -->|Skip| SK[Home — pairing incomplete warning]
    SK --> H
```

### Edge cases

- `[DESIGN]` Campus with multiple gates — each Gate Keeper is assigned a named gate; one person can cover multiple gates.
- `[DESIGN]` Device rotation — device pairing must be re-doable from Settings without IT involvement.
- `[DESIGN]` Gate Keeper who is semi-literate — email activation may be admin-assisted; app must be fully icon-driven post-login.
- `[VAULT]` Persona: "Releasing a student to a non-guardian without a valid OTP or verified principal authorization" is the core anxiety — the pairing step is load-bearing for trust.

### Open decisions

1. 🔴 OQ #6 — `security` enum value or Custom Role `gate_keeper`? Determines activation email path.
2. 🔴 OQ #18 — QR, OTP, or biometric device pairing? Vendor spec required.
3. Can a Gate Keeper operate without device pairing (manual log mode)? Is that a supported degraded state?
4. Visitor management — does the Gate Keeper onboarding include visitor badge template setup or is that Admin-driven?

---

## A8 — Peon 🔴

**Modality:** Mobile (simplified, minimal text) · **Phase 4 enum:** no value (🔴 OQ #6) · **BLOCKED on OQ #6, OQ #19**

> **Block:** The persona explicitly avoids "complex text-heavy apps or digital forms." The email activation path is a mismatch. This sub-role likely requires an **Admin-assisted in-person enrollment** path — the exact mechanism is not documented. OQ #19 must close before this flow can be finalised.

### Entry point
`[DESIGN]` Admin creates the account during Phase 4, but instead of sending an activation email, prints or verbally hands over a PIN or QR code. The Peon activates by scanning or entering a short code on a pre-provisioned device.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | 🔴 Account creation | Admin Phase 4 | Admin flags as `in_person_setup: true` | `[DESIGN]` OQ #19 |
| 2 | 🔴 Credential handover | — | Pre-printed QR / PIN card | `[DESIGN]` OQ #19 |
| 3 | One-tap activation | Activation screen | Scan QR or enter PIN; no password | `[DESIGN]` |
| 4 | Name confirm | Profile Confirm | Admin-pre-filled; Peon confirms photo only | `[DESIGN]` |
| 5 | Go live | Peon Home | Task queue (visual, icon-heavy, minimal text) | `[DESIGN]` |

### Flow diagram

```mermaid
flowchart TD
    A[Admin marks Peon as in-person setup] --> PR[Print QR or PIN card]
    PR --> PE([Peon receives card])
    PE --> SC[Peon scans QR / enters PIN on device]
    SC --> CF[Name + photo confirm]
    CF --> H([Peon Home — tap-to-complete task queue])
```

### Peon Home UX requirements

- **Icon-first navigation.** Task labels are 2–3 words max with a large icon. No paragraph text.
- **Tap-to-complete only.** A task card shows: task icon (large, 48×48), task name, room/location. One primary button: "Done ✓". No sub-menus.
- **No AI Ask bar.** Peon role does not expose AI Ask.
- **Notifications are visual + audio.** New task = push notification with sound + large banner.

### Edge cases

- `[DESIGN]` Shared device — multiple Peons on one device need a fast account-switch (PIN entry, not password).
- `[DESIGN]` Peon also acting as a messenger — "deliver document to Room 12" tasks need a photo-confirmation option.
- `[VAULT]` Persona anxiety: "Being blamed for an uncompleted task that was never clearly communicated." Tap-to-complete with timestamp + photo-confirmation resolves this.

### Open decisions

1. 🔴 OQ #19 — what is the exact activation channel? Pre-printed QR card, PIN card, or Admin-taps-a-button on a shared device?
2. 🔴 OQ #6 — `support_staff` enum value or Custom Role `peon`?
3. Is the Peon account tied to a specific device, or can they log in on any device?
4. Photo-confirmation of task completion — is this in scope for v1?

---

# PART B — ERP Integration Onboarding Flow

**Persona:** School Admin · **Modality:** Desktop · **Trigger:** Optional; can run between Phase 5 and Phase 6, or parallel to Phase 5 · **Source:** `[VAULT]` Core/Engines/ERP Integration Engine.md § 8.4, § 8.5

> ERP Integration (Flow 5) is optional. It slots between Phase 5 (student import) and Phase 6 (policy activation) for schools migrating from Fedena or another ERP. Default mode is **read-only** — write-back requires explicit bi-directional sync config.

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Decide to integrate | ERP Decision screen | "You can import from Fedena, others, or skip" | `[DESIGN]` |
| 2 | Vendor selection | Vendor Selector | Pick ERP (Fedena / Custom API / CSV export) | `[VAULT]` § 8.4 |
| 3 | Connection config | Connection Config | API endpoint, credentials, org ID | `[VAULT]` § 8.4 |
| 4 | Connection test | Connection Test | Live ping; show row count returned | `[VAULT]` § 8.4 |
| 5 | Initial data pull | Data Pull Progress | Pull 1–5 min for up to 2,000 students | `[VAULT]` § 8.4 |
| 6 | Identity mapping | Identity Resolution UI | Map ERP Person IDs → Mintrix Person Nodes | `[VAULT]` § 8.4 |
| 7 | Historical event generation | Historical Events | Backfill 90-day event timeline | `[VAULT]` § 8.4 |
| 8 | Sync schedule | Sync Config | 30 min API / 60 min file default; bi-dir opt-in | `[VAULT]` § 8.4, § 8.5 |
| 9 | Monitoring | ERP Monitor | Connector status, last sync, error log | `[VAULT]` § 8.4 |

### Flow diagram

```mermaid
flowchart TD
    D([Admin triggers ERP setup]) --> VS[Vendor selection]
    VS --> CC[Connection config — credentials]
    CC --> CT{Connection test}
    CT -->|Pass| DP[Initial data pull]
    CT -->|Fail| ERR[Error + troubleshoot guidance]
    ERR --> CC
    DP --> IM[Identity mapping — resolve conflicts]
    IM --> HE[Historical event generation — 90 days]
    HE --> SC[Sync schedule config]
    SC --> BD{Enable bi-directional?}
    BD -->|Yes| BWC[Write-back confirmation + data sovereignty notice]
    BD -->|No| MON
    BWC --> MON[ERP Monitor — connector status]
    MON --> P6([Proceed to Phase 6 Policy Activation])
```

### Step detail

**Step 3 — Connection Config**
Fields: ERP vendor (dropdown), API endpoint URL, API key / credentials (masked input), organisation / tenant ID. "Test connection" secondary button triggers Step 4 inline.

**Step 5 — Initial Data Pull**
Fullscreen progress state: "Pulling {N} students from {Vendor}…" progress bar. Auto-advances on completion. Error state shows row count pulled vs failed with retry.

**Step 6 — Identity Resolution UI** *(vault-named screen)*
3-column layout: ERP record | Mintrix record | Confidence score. Admin resolves conflicts (merge / create new / skip). Bulk-accept for high-confidence matches. Flagged for conflicts only.

**Step 8 — Sync Schedule**
Default: API-based sync every 30 minutes; file-based every 60 minutes. Bi-directional sync requires explicit opt-in with a data sovereignty notice: "Write-back sends Mintrix data to {Vendor}. Confirm you have authorisation."

### Edge cases

- `[VAULT]` § 8.5 Default mode is read-only — any write-back must be a deliberate opt-in, never a default.
- `[DESIGN]` ERP down during initial pull — retry queued; Admin notified via signal on Admin Home.
- `[DESIGN]` Identity conflict resolution — if Admin skips unresolved conflicts, those students exist in both systems independently until resolved.
- `[DESIGN]` ERP Integration running parallel to Phase 5 CSV — de-duplication required; precedence rules (ERP wins or CSV wins) undocumented.

### Open decisions

1. Does ERP run in parallel to Phase 5 (CSV + ERP simultaneously) or strictly after Phase 5 completes? (OQ #12 from [[Onboarding User Flows]].)
2. What ERPs are supported beyond Fedena — vault names "others" abstractly.
3. Precedence in conflict: if the same student exists in Phase 5 CSV and ERP pull, which record wins?
4. Bi-directional sync data sovereignty notice — exact legal copy (regulatory dependency).

---

# PART C — Express Mode Admin Flow

**Persona:** School Admin · **Modality:** Desktop · **Trigger:** Setup Mode Detection routes here for schools with <150 students and no departments · **Source:** `[VAULT]` Core/Setup Modes.md § 1. Express Setup

> Express Mode compresses the 6-phase Guided setup into a single-session (~40 min) flow with no HOD delegation step. No department creation, no hierarchical scoping. Admin is the sole driver from Phase 1 through go-live.

### How Express Mode differs from Guided

| Dimension | Guided Mode | Express Mode |
|:---|:---|:---|
| Target | 1–6 depts, 20–150 staff | <150 students, no departments |
| Duration | 2–4 hours across days | <40 min, single session |
| HOD delegation | Stage 3 — HOD scopes dept | **Skipped entirely** |
| Phase 2 modules | Full module grid (9 optional) | Simplified: Academics + 3 most common |
| Staff import | Phase 4 CSV with full enum | Simplified: name + email + role only |
| Onboarding guide | Full | Condensed — 40 min promise |

### Flow summary

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Setup Mode routed to Express | Express Welcome screen | "Dashboard in under 40 minutes" | `[VAULT]` § 1 |
| 2 | School profile | Phase 1 (condensed) | Same fields, condensed card layout | `[VAULT]` § 11.2 Phase 1 |
| 3 | Quick module pick | Express Module screen | Academics locked + 3 quick-add tiles | `[DESIGN]` |
| 4 | Academic structure | Phase 3 (condensed) | Sections + subjects only; no term calendar | `[DESIGN]` |
| 5 | Staff quick-add | Staff Quick Add | Name + email + role; no CSV needed | `[DESIGN]` |
| 6 | Student quick-add | Student Quick Add | Name + grade + section; no CSV needed | `[DESIGN]` |
| 7 | Policy defaults | Phase 6 (auto-selected) | Default policies pre-ticked; one-click activate | `[DESIGN]` |
| 8 | Go live | Express Admin Home | Dashboard + Day-One Value state | `[VAULT]` § 1 |

### Flow diagram

```mermaid
flowchart TD
    SM([Setup Mode → Express]) --> W[Express welcome — 40 min promise]
    W --> P1[Phase 1 — School profile condensed]
    P1 --> M[Quick module pick]
    M --> P3[Phase 3 — Sections + subjects only]
    P3 --> SA[Staff quick-add — name / email / role rows]
    SA --> STA[Student quick-add — name / grade / section rows]
    STA --> PL[Policy defaults — pre-ticked, one-click activate]
    PL --> H([Express Admin Home — live])
```

### Express Mode UX principles

- **No CSV required.** Inline row-add for both staff and students. If >20 rows are being added, system suggests switching to Guided Mode.
- **No department step.** Phase 2's module grid is replaced by a 3-card simplified picker: Academics (locked), Finance (recommended), Communication (recommended).
- **Pre-ticked policies.** Phase 6 shows all policies pre-selected with a single "Activate all" primary CTA. Advanced editing is available behind a "Customise" secondary link.
- **Single-session framing.** Header progress shows time elapsed, not step number: "You're 18 min in. Almost there."
- **Upgrade prompt.** If staff count exceeds 20 or the Admin starts creating departments, a non-blocking banner offers: "Your school is growing. Want to switch to Guided Mode for better controls?"

### Edge cases

- `[DESIGN]` Express school later grows past 150 students — upgrade path to Guided Mode without data loss.
- `[DESIGN]` Express Admin attempts to create a department — prompt to switch to Guided; does not block outright.
- `[INFERRED]` No HOD in Express → Teacher sub-flows (section confirmations, subject assignments) are Admin-managed, not HOD-delegated. Teacher onboarding flow is unchanged but the HOD "flag my section" path routes to Admin instead of HOD.
- `[DESIGN]` Session resume — Express is designed for single-session, but a browser crash mid-way must restore state at the last completed step.

### Open decisions

1. Are the 3 Setup Mode Detection questions the same for Express and Guided, or does Express have a simplified 1-question path ("How many students?")? (OQ #1 from research — unenumerated.)
2. What is the exact student threshold for triggering Express vs Guided? Vault says <150 but never confirms if it is strictly student count or also staff count or department count.
3. Can an Admin self-select Express vs Guided, or is it auto-routed only?
4. Does Express Mode have a Chain Owner path, or does multi-school always mean Enterprise/Guided?

---

# PART D — Calibration Period Governance Flow

**Personas:** Principal (daily actor), Chain Owner (weekly actor), School Admin (visibility only) · **Modality:** Desktop · **Trigger:** Phase 6 Policy Activation completion · **Source:** `[VAULT]` Concepts/Calibration Period.md, Design/Agentive Experience.md § The Agency Spectrum

> The Calibration Period is the 7–14 day window immediately after go-live. The Policy Engine switches from simulation mode to live mode. The Behavioral Model observes how staff approve or edit AI suggestions, and proposes autonomy upgrades at the end of the period. Principal and Chain Owner are the explicit approvers.

### Context

- **Duration:** 7–14 days. Vault has a divergence: "7–14 day" in Design Plan vs "a few weeks" in Calibration Period.md. Pending resolution — this flow uses 14 days as the ceiling.
- **Autonomy spectrum:** L1 Suggestion → L2 Prepared Action → L3 Delegated Automation → L4 Autonomous Operation. Day 1 starts at L1 for all agents. Upgrades require explicit approval.
- **Pulse Indicator:** Flips to Calibration state on Phase 6 completion. Flips to Normal on day 14 (or when all proposals are resolved, whichever is later).

### Actors and rhythm

| Actor | Frequency | Action |
|:---|:---|:---|
| **Principal** | Daily (5–10 min) | Review proposal queue, approve/decline/adjust |
| **Chain Owner** | Weekly aggregate | Review cross-school calibration health in Portfolio View |
| **School Admin** | Passive visibility | Calibration banner on Admin Home; no approval action |
| **HOD** | `[INFERRED]` Dept-level approvals on department-specific upgrades | |
| **Mintrix system** | Continuous | Observes approval patterns, generates proposals |

### Flow summary — Principal (daily actor)

| # | Step | Screen | Notes | Source |
|:---|:---|:---|:---|:---|
| 1 | Phase 6 activates → Calibration begins | Admin Home banner | Pulse flips to Calibration; Day 1 of 14 counter | `[VAULT]` § 11.2 Phase 6 |
| 2 | Principal receives Day 1 notification | Notification / email | "Mintrix is now live. Your approval queue is ready." | `[DESIGN]` |
| 3 | Principal opens approval queue | Autonomy Approvals screen | Proposals queue — starts empty Day 1 | `[VAULT]` Calibration Period.md |
| 4 | Daily: system surfaces proposals | Proposals queue | Each proposal: agent, action, autonomy level, evidence | `[VAULT]` |
| 5 | Principal reviews proposal detail | Proposal Detail pane | Evidence tab, Reasoning tab, Boundary tab | `[DESIGN]` |
| 6 | Decision: approve / adjust / decline | Action buttons | Approve = upgrades agent; Decline = stays L1; Adjust = approve with constraint | `[VAULT]` |
| 7 | Day 14: calibration summary | Calibration Summary screen | Recap of all decisions + final autonomy map | `[DESIGN]` |
| 8 | Pulse flips to Normal | Global shell | Dot disappears; all pending proposals auto-archived | `[DESIGN]` |

### Flow diagram — full calibration arc

```mermaid
flowchart TD
    P6([Phase 6 complete — policies live]) --> CB[Calibration begins — Day 1 of 14]
    CB --> PL[Pulse flips to Calibration state]
    PL --> SYS[System observes: approval velocity, edit rate, response patterns]
    SYS --> PROP{Proposals generated?}
    PROP -->|Yes| AQ[Autonomy Approvals queue populated]
    PROP -->|Not yet — early days| SYS
    AQ --> PR[Principal reviews proposal]
    PR --> DEC{Decision}
    DEC -->|Approve| UP[Agent autonomy upgraded to L2+]
    DEC -->|Adjust| ADJ[Approve with constraint — e.g. max 50 reminders/day]
    DEC -->|Decline| DN[Agent stays at L1]
    UP --> SYS
    ADJ --> SYS
    DN --> SYS
    SYS --> D14{Day 14 reached?}
    D14 -->|Yes| SUM[Calibration Summary screen]
    D14 -->|No| SYS
    SUM --> PN[Pulse flips to Normal — dot hidden]
    PN --> OP([School fully operational])
```

### Step detail

**Autonomy Proposals — anatomy of a proposal card**

Each proposal in the queue has:
- **Agent + action:** e.g. "Communication Agent — auto-send fee reminders"
- **Current level:** L1 Suggestion
- **Proposed level:** L2 Prepared Action
- **Evidence:** "14 of 14 drafts approved without edit over 10 days. Avg time-to-approve: 2m 10s."
- **What changes:** Plain-language description of what the agent will do autonomously vs what it will still queue for approval.
- **Boundary (if adjusting):** Principal can cap volume (e.g. "max 50 per day"), restrict to time window (e.g. "7–9 AM only"), or restrict scope (e.g. "Grade 9 only").

**Calibration Summary screen**

Renders on Day 14. Two sections:
1. **Autonomy map** — table: Agent × Action × Final level × Approved by.
2. **Observation recap** — 3 key stats: total proposals generated, approved count, declined count, avg time-to-approve.
"Next: Mintrix is now running at your school's rhythm. You can update any autonomy setting in Settings → Agents."

### Chain Owner calibration view

Chain Owner sees a Portfolio-level calibration view — not individual proposals but aggregate health:

| Column | Value |
|:---|:---|
| School | Greenfield High / St. Joseph's / … |
| Calibration day | Day 7 / Day 3 / Complete |
| Proposals approved | 4 / 2 / 11 |
| Proposals pending | 1 / 5 / 0 |
| Avg approval time | 3m 10s / 12m / — |

Drill-down per school routes to that school's Autonomy Approvals queue. Chain Owner can approve cross-school proposals from this view — relevant for chain-wide policy upgrades.

### Edge cases

- `[DESIGN]` Principal is inactive during Calibration (on leave) — proposals queue without expiry. Admin is notified after 5 days of no approvals via a Warning signal.
- `[DESIGN]` Principal declines all proposals — valid outcome; system remains at L1 for all agents. No penalty; re-proposes after 30 days of operation.
- `[INFERRED]` HOD-level proposals — department-specific upgrades (e.g. "Curriculum Agent auto-generates lesson plans for Science dept") may surface to HOD, not Principal. Approval hierarchy undocumented.
- `[DESIGN]` Fast-calibration scenario — if approval velocity is very high in first 7 days, system may close calibration early (before Day 14). Principal is prompted: "Your team is approving quickly. Close calibration now or continue to Day 14?"

### Open decisions

1. Exact calibration duration — 7 vs 14 days. Vault divergence between Design Plan and Calibration Period.md must be resolved.
2. Does HOD approve department-level proposals, or does everything go through Principal?
3. What is the "adjust with constraint" data model — is the constraint a Mintrix-standard set (volume cap / time window / scope filter) or free-form text?
4. Auto-close calibration on high approval velocity — yes or no product decision?
5. What happens to proposals generated after Day 14 (in running state)? Are they the same UI as Calibration proposals or a different surface?

---

## Cross-Flow Gaps (Part A–D)

Issues that span multiple new flows and need product decisions before any of them can be fully wireframed:

| Gap | Affects | Urgency |
|:---|:---|:---|
| OQ #2 — Minimal profile field list | All Ops sub-roles (A1–A8), Teacher, Principal | High |
| OQ #6 — Ops enum extension | Gate Keeper (A7), Peon (A8), School Clerk (A5), Fee Counter (A4) | High |
| OQ #18 — Gate Keeper device pairing vendor | Gate Keeper (A7) | High |
| OQ #19 — Peon activation channel | Peon (A8) | High |
| OQ #12 — ERP + Phase 5 ordering | ERP Integration (B) | Medium |
| Calibration duration 7 vs 14 | Calibration governance (D) | Medium |
| HOD in calibration approvals | Calibration governance (D) | Medium |
| Express Mode detection criteria | Express Mode (C) | Medium |

---

Parent Document: [[MOC]]
Related: [[Onboarding User Flows]], [[Onboarding UX Research]], [[Onboarding Screen Specs]], [[Screen Flow Specs]], [[DESIGN]], [[School Onboarding Engine]], [[Calibration Period]], [[Setup Modes]], [[ERP Integration Engine]], [[Agentive Experience]]
Source: Extended from [[Onboarding User Flows]] to cover Operational Staff sub-roles (A1–A8), ERP Integration (B), Express Mode (C), and Calibration Period governance (D). All [VAULT] citations verified against vault files. [DESIGN] steps derived from persona files and system mechanics.
