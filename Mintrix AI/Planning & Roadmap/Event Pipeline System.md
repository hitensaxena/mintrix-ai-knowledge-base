# Event Pipeline System

> Not all events are equal. A PTA notice, a field trip, an Olympiad registration, an annual-day ticket sale, and an inter-school tournament have fundamentally different workflows — consent, payment, attendance, insurance, refund. This document defines the taxonomy, state machines, and orchestration.

---

## §1. Why a dedicated pipeline

Event-management inside Mintrix currently collapses every "something is happening" into one undifferentiated notice. This breaks in production:

- A field trip with no consent capture → liability risk.
- A paid Olympiad with no refund policy → angry parents.
- An exhibition with no attendance tracking → unknown engagement.
- A tournament with no insurance line item → uncovered expense when injury happens.
- An announcement-only notice routed through payment system → parents asked to pay for free events.

The system must understand **event shape** and adapt workflow accordingly.

This module sits on the calendar spine ([[Calendar & Timetable System]] § 3.B, § 3.F) and the financial ledger ([[Financial Operating System]] § 6.6).

---

## §2. Event taxonomy

Ten canonical event types. Every user-created event must pick one; defaults cascade policy.

| Type | Announcement | Consent | Payment | Attendance | Insurance | Example |
|---|---|---|---|---|---|---|
| `announcement` | ✔ | — | — | — | — | "School closed Apr 22 for civic holiday" |
| `notice` | ✔ | — | — | — | — | "Textbook pickup Monday 9am" |
| `consent_only` | ✔ | ✔ | — | ✔ | Conditional | Medical check-up, vaccination drive |
| `paid_optional` | ✔ | ✔ | ✔ | ✔ | Conditional | Weekend workshop, coding club |
| `trip` | ✔ | ✔ (explicit liability consent) | ✔ | ✔ | ✔ (mandatory) | Field trip, outstation visit |
| `olympiad` | ✔ | ✔ | ✔ | ✔ | — | NSO, IMO, cultural contest registration |
| `exhibition` | ✔ | ✔ (participation consent if hosting) | Conditional | ✔ | — | Science fair, art exhibition |
| `tournament` | ✔ | ✔ | Conditional | ✔ | ✔ (for contact sports) | Inter-school football, district chess |
| `fundraiser` | ✔ | — | ✔ | — | — | Annual donation drive, charity run |
| `ceremony` | ✔ | — | Conditional | ✔ | — | Annual day, graduation, founder's day |

Each type carries a **default workflow** defined below. Schools can customize but must stay within type-semantics (e.g. you cannot remove consent from a `trip`).

### 2.1 Machine-readable type manifest

```typescript
type EventTypeManifest = {
  type: EventType;
  steps_default: EventStep[];
  consent_required: boolean;
  consent_mode: 'none' | 'ack' | 'liability_signed' | 'medical_declaration';
  payment_required: boolean;
  payment_mode: 'none' | 'fixed' | 'tiered' | 'donation';
  attendance_tracked: boolean;
  insurance_required: boolean;
  refund_policy: 'none' | 'full_before_T-N' | 'partial_before_T-N' | 'custom';
  approval_chain: ApproverRole[];
  notification_audience: 'students' | 'parents' | 'staff' | 'chain' | 'custom';
  ledger_integration: 'none' | 'revenue_only' | 'revenue_plus_expense';
};
```

---

## §3. Core state machine

Every event moves through this canonical state machine. Some transitions are skipped per type (e.g. `announcement` never enters `open_for_registration`).

```
                          ┌─────────────┐
                          │   draft     │
                          └──────┬──────┘
                                 │ submit_for_approval
                                 ▼
                          ┌─────────────┐
                          │  approved   │
                          └──────┬──────┘
                                 │ publish
                                 ▼
                          ┌─────────────┐
                          │ announced   │◀────────── announcement only ends here
                          └──────┬──────┘
                                 │ open_registration (if consent or payment)
                                 ▼
                     ┌──────────────────────┐
                     │ open_for_registration│
                     └──────────┬───────────┘
                                │ collect consent, payments, participation
                                ▼
                     ┌──────────────────────┐
                     │  registration_closed │
                     └──────────┬───────────┘
                                │ on/before event date
                                ▼
                          ┌─────────────┐
                          │ in_progress │
                          └──────┬──────┘
                                 │ mark_attendance, incident_logs
                                 ▼
                          ┌─────────────┐
                          │  completed  │
                          └──────┬──────┘
                                 │ 7-day settlement window
                                 ▼
                          ┌─────────────┐
                          │  settled    │ (financial entries finalised, no edits)
                          └─────────────┘

 Exit branches (can be entered from any non-final state):
   cancelled  → refund workflow if payments received
   postponed  → notice to audience, optional re-registration
   rescheduled
```

### 3.1 Transition rules

| From | To | Required |
|---|---|---|
| `draft` → `approved` | Per type's approval chain |
| `approved` → `announced` | Notification Engine fan-out complete |
| `announced` → `open_for_registration` | If type has consent or payment |
| `open_for_registration` → `registration_closed` | cutoff_date reached OR capacity reached OR coordinator closes |
| `registration_closed` → `in_progress` | event start time |
| `in_progress` → `completed` | event end + coordinator marks |
| `completed` → `settled` | 7-day settlement window lapses (or coordinator closes early) |
| any → `cancelled` | Principal approval; triggers refund workflow |
| `open_for_registration` / `registration_closed` → `postponed` | Coordinator + Principal |

### 3.2 Per-type state-machine shape

- `announcement` / `notice`: draft → approved → announced → completed.
- `consent_only`: adds consent-collection phase; no payment.
- `paid_*`: adds payment-collection phase; refund handling.
- `trip`: the fullest pipeline — consent + payment + insurance + attendance + incident-log.

---

## §4. Sub-workflows

### 4.1 Consent workflow

```
Event published → Consent request fan-out
  ├─ Parent app notification
  ├─ WhatsApp (if opt-in for that channel)
  └─ SMS fallback (48h later if unacknowledged)

Parent responds
  ├─ Grant consent → registration.consent_status = 'granted'
  ├─ Deny consent  → registration.consent_status = 'denied', child excluded
  └─ Ignore        → auto-escalate at T-3 days; Class Teacher nudged

Consent payload:
  {
    event_id, student_id, parent_id,
    consent_scope: ['participation','liability','photo_release','medical'],
    acknowledged_at, ip_address, signature_method,
    special_notes: '<free text from parent — allergies, medical>'
  }
```

For `trip` / `tournament` types, a **liability-signed** consent mode requires explicit digital-signature event with the full policy text embedded. Audit-grade.

### 4.2 Payment workflow

```
Consent granted (if required) → Invoice issued
  ├─ Amount = event.fee_amount (or tiered per audience)
  ├─ Due date: default T-3 days before event
  ├─ Payment channel: school's configured gateway
  ├─ Partial payments allowed per school policy

Payment received → event_registration.payment_status = 'paid'
  └─ Ledger entries: debit cash, credit event revenue (tagged event_id)

Payment failure / overdue:
  ├─ T-3: Tier-1 reminder
  ├─ T-1: Tier-2 reminder + class teacher flag
  ├─ T-0: exclude from event OR auto-waive per school policy (rare)
```

Refund workflow (event cancelled or participant withdraws):

```
Refund decision
  ├─ Full: policy = 'full_before_T-N' and request made before T-N
  ├─ Partial: policy = 'partial_before_T-N'
  └─ None: policy = 'none' or past deadline

Refund issued → Payment reversed, ledger entries posted
  └─ Parent notified with refund reference
```

### 4.3 Attendance workflow

```
Event in_progress → coordinator has attendance surface
  ├─ Tap-to-mark per registered participant
  ├─ QR / ID-card scan (optional)
  └─ Bulk-mark (default for school-day events)

Unattended paid participants → policy-configurable:
  ├─ No-refund (default)
  ├─ Partial refund
  └─ Credit against next event
```

### 4.4 Insurance + incident workflow (for trips / tournaments)

```
Pre-event:
  ├─ Insurance policy attached (vendor_id + policy_number + coverage_amount)
  ├─ Policy cost accrued against event expense
  └─ Emergency contact pack generated (parents, principal, local hospital)

During event:
  ├─ Incident log (mobile-first for trip coordinator)
  ├─ Severity tiers: minor / moderate / serious / critical
  ├─ Critical → auto-notify Principal + Chain Owner + insurance vendor

Post-event:
  ├─ Claims, if any, flow through vendor payment workflow
  └─ Debrief memo drafted by Event Finance Agent
```

---

## §5. Custom fields — houses and any other slicing

School-specific categorization lives in the `custom_field_def` / `custom_field_value` system (defined in [[Financial Operating System]] § 6.9). Relevant here because events often target custom-field audiences.

### 5.1 Common custom fields

| Field | Applies to | Values | Use |
|---|---|---|---|
| `house` | student, staff | `red`, `blue`, `green`, `yellow` | Inter-house competitions, seating allocation, PTA groupings |
| `cohort` | student | `2026_intake`, `rte_batch_a` | Targeted communication, cohort-specific fee structures |
| `scholarship_tier` | student | `full`, `75pct`, `50pct`, `25pct`, `none` | Fee concession, reporting |
| `meal_preference` | student | `veg`, `jain`, `non-veg`, `halal`, `none` | Trip catering, canteen |
| `transport_zone` | student | `zone_1_kothrud`, `zone_2_aundh`, `zone_3_sec14` | Route assignment, pricing bands |
| `alumni_year` | staff | year | Founder's day, alumni events |
| `special_need` | student | `mobility`, `learning`, `hearing`, `sight` | Event accessibility planning |

Custom fields are school-configurable; adding one does **not** require a schema change.

### 5.2 Audience targeting via custom fields

```typescript
event.audience = {
  grade_ids: ['g9','g10'],
  section_ids?: string[],
  custom_fields?: {
    house: ['red','blue'],
    special_need: '*',   // exclude-for-accessibility-check
  },
  explicit_include?: uuid[],  // opt-in students
  explicit_exclude?: uuid[]
}
```

Audience resolver runs at event publication; re-runs on any roster/field change before registration close.

---

## §6. Role × event-type access matrix

| Role | Create | Approve | Publish | Mark attendance | See P&L | Cancel |
|---|---|---|---|---|---|---|
| Principal | ✔ | ✔ | ✔ | — | ✔ | ✔ |
| Vice Principal | ✔ | ✔ (≤ 1L budget) | ✔ | ✔ | ✔ | Request only |
| Academic Coordinator | ✔ | — | Per-Principal | ✔ | ✔ (academic events) | — |
| HOD | ✔ (dept events) | — | Per-Principal | ✔ | ✔ (dept) | — |
| Teacher | ✔ (class-only announcements) | — | Auto for `announcement` only | ✔ | — | — |
| Transport Manager | ✔ (logistics portion of trips) | — | — | — | ✔ (transport lines) | — |
| Event Coordinator (role) | ✔ | — | Per-Principal | ✔ | ✔ | Request only |
| Finance Admin | — | ✔ (financial gate) | — | — | ✔ | — |
| Front Office | — | — | — | Walk-in registration | — | — |
| Parent | — | — | — | — | (own child's status only) | — |
| Student | — | — | — | Check-in self | — | — |
| Chain Owner | ✔ (chain-level) | ✔ (> 10L budget) | ✔ | — | ✔ (chain) | ✔ |

---

## §7. UX — event wizard + event dashboard

### 7.1 Event creation wizard (5 steps)

```
Step 1: Type
  - 10 type tiles (§ 2). Each shows default workflow shape.
  - Selection locks type-semantics (can narrow but not widen).

Step 2: Basics
  - Name, date/time, venue, description
  - Audience (grade / section / custom fields)
  - Capacity (optional)

Step 3: Workflow
  - Consent required? (if type allows)
    - Scope: participation / liability / photo / medical
  - Payment required?
    - Amount, tiered pricing, fee_category, revenue account
    - Refund policy
  - Attendance tracking?
  - Insurance (if type is trip/tournament — mandatory)

Step 4: Budget
  - Budget lines (Event Finance Agent auto-proposes from similar past events)
  - Approval chain preview based on total

Step 5: Review
  - Preview card as parents / students / staff will see it
  - Audit of type-semantics (no silent violations)
  - Publish on approval
```

### 7.2 Event dashboard (per event, live)

Left: funnel chart — Consented % → Paid % → Attended %
Centre: real-time P&L (budget vs actual, updating live)
Right: signals — overdue payments, pending consent, capacity threshold, budget overrun

For trip/tournament: incident log widget in top-right.

### 7.3 Parent view (simplified)

- Card per child with events in the next 30 days
- Action chips: "Consent needed" (amber), "Payment due ₹X" (warning), "Paid + confirmed" (success)
- Tap → detail view with Mintrix voice explanation ("This is an overnight trip; ₹4,200 covers transport + food + entry fees")

---

## §8. AI — Event Finance Agent behaviours

New agent (see [[Financial Operating System]] § 8.1). Specific behaviours for events:

1. **Budget draft** — based on similar past events + current vendor rates. Confidence + factors shown.
2. **Registration projection** — at T-7 predicts final registered count. Alerts if < 60% of target at T-3.
3. **P&L alerts** — over-budget, revenue shortfall, participation gap.
4. **Post-event memo** — auto-drafted summary including actual vs budget, top cost drivers, recommendations for next year.
5. **Cancellation impact calculator** — instantly computes refund obligation + sunk-cost estimate if Principal is considering cancellation.
6. **Consent nudge drafting** — individualized reminder copy for families who haven't responded.
7. **Policy violation detector** — flags if an event's configuration conflicts with type-semantics ("This is a trip; you haven't attached insurance — blocking publish").

---

## §9. Edge cases

### 9.1 Late-paying participant travelling on a trip

If the participant appears at departure without payment settled:
- Coordinator screen shows red indicator.
- Two options: allow (with credit note + post-event invoice) or deny.
- Audit-logged. Notification to parent + Principal either way.

### 9.2 Consent granted but payment denied after registration close

Registration stays `paid_pending`. At T-1: auto-exclude with notification to parent. Ledger reversal if any partial payment.

### 9.3 Mid-event cancellation (weather for a trip)

Coordinator marks `in_progress` → `cancelled_midway`. Workflow:
- Partial-credit calculation based on what actually occurred.
- Refund issued per pro-rata policy.
- Insurance claim path triggered.
- Incident log mandatory.

### 9.4 Multi-school chain event

Event anchored at one school; participants from multiple schools. Revenue allocated per school based on participant count. Chain Owner approves. Inter-school invoicing via related-party transaction type (see [[Financial Operating System]] § 5, MEDIUM-priority v2 item).

### 9.5 Donation drive underperformance

`fundraiser` type with no fixed fee. Target attached. Forecasting Agent projects final collection. Below-target alert triggers Principal; optional re-campaign drafted.

### 9.6 Custom-field audience miss

Event targeted at `house: red, blue`. A newly-admitted student has no house assigned yet. Resolver flags as unrouted; Class Teacher gets a reconciliation prompt.

### 9.7 Announcement with payment semantics misapplied

Blocked at wizard — can't add payment to `announcement` type. If user wants "announcement + optional donation", they must select `fundraiser` type (correct semantics + audit trail).

---

## §10. Event Pipeline agent roster summary

| Agent | Scope | Autonomy |
|---|---|---|
| Event Finance Agent | Budget, P&L, projections | L1→L2 for routine drafts, never L4 |
| Consent Agent | Consent collection nudges, escalations | L2 default; revocable |
| Registration Agent | Capacity + waitlist + confirmation | L2 default |
| Attendance Agent (existing, extended) | Event attendance + no-show reconciliation | L2 |
| Incident Logger Agent | Trip/tournament incident intake + escalation | L1 only (safety-critical) |
| Post-Mortem Agent | Event memo generation | L3 (drafts delivered to coordinator + Principal) |

---

## §11. Integration surface

This module writes through [[Core Engines Overview]] Activity Engine. Specific Activities:

- `event.draft_created`
- `event.approved`
- `event.announced`
- `event.registration_opened`
- `event.consent_received`
- `event.payment_received`
- `event.registration_closed`
- `event.in_progress`
- `event.attendance_marked`
- `event.incident_logged`
- `event.completed`
- `event.settled`
- `event.cancelled`
- `event.postponed`

Each Activity fans out to:
- Notification Engine — per-audience fan-out
- Calendar Layer 3.B + 3.F — appears on relevant role calendars, goes through communication gate
- Financial ledger — if payment or expense
- Agent subscriptions — Event Finance Agent, Forecasting Agent, etc.

---
Parent Document: [[MOC]]
Related: [[Financial Operating System]], [[Calendar & Timetable System]], [[DESIGN]], [[Non-Negotiable Rules]], [[Core Engines Overview]], [[Parent]], [[Principal]], [[Admin]], [[HOD]], [[Teacher]], [[Operational Staff]]
Source: Event pipeline taxonomy + workflows + financials + agent design. Extends [[Financial Operating System]] § 6.6 and [[Calendar & Timetable System]] § 3.B, § 3.F. Produced 2026-04-19.
