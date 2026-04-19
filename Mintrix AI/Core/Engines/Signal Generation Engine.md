# **6\. Signal Generation Engine**

The Signal Generation Engine transforms raw policy outcomes into structured, typed, actionable institutional signals. A policy outcome says 'this rule was triggered'. A signal says 'here is what it means, here is its severity, here is what can be done about it, and here is when it expires if not addressed.'

Signals are the primary output surface of the operational intelligence layer. Everything the admin dashboard shows, everything the notification system delivers, and everything the Administrative AI Assistant queries against — it all flows from signals. Getting the signal structure right is foundational to the usability of the entire platform.

## **6.1 Signal Anatomy**

```typescript
interface Signal {
  // ── Identity ──────────────────────────────────────────────────────
  id:                UUID;
  school_id:         UUID;
  academic_year:     string;

  // ── Classification ────────────────────────────────────────────────
  signal_type:       SignalType;       // see 6.2 for taxonomy
  severity:          SignalSeverity;   // low | medium | high | critical
  domain:            EventDomain;
  category:          string;

  // ── Content ───────────────────────────────────────────────────────
  title:             string;           // short, actionable headline
  summary:           string;           // 1–2 sentence human-readable description
  detail:            string | null;    // extended context if available

  // ── Subject ───────────────────────────────────────────────────────
  subject_type:      SubjectType;
  subject_id:        UUID;
  subject_display:   string;           // e.g. 'Arjun Mehta (Class 8B)'

  // ── Evidence ──────────────────────────────────────────────────────
  source_events:     UUID[];           // events that triggered this signal
  policy_id:         string;           // policy that generated this signal
  evidence_summary:  string;           // e.g. 'Absent 4 consecutive days'

  // ── Audience ──────────────────────────────────────────────────────
  visible_to_roles:  UserRole[];       // who sees this in their dashboard
  assigned_to:       UUID | null;      // specific user responsibility

  // ── Resolution ────────────────────────────────────────────────────
  resolution_options: ResolutionOption[];
  auto_resolves_on:   string[];         // event patterns that auto-close
  escalation_policy:  EscalationRule | null;

  // ── Lifecycle ─────────────────────────────────────────────────────
  status:            'open' | 'in_progress' | 'resolved' | 'dismissed';
  resolved_by:       UUID | null;
  resolved_at:       TIMESTAMPTZ | null;
  resolution_note:   string | null;
  expires_at:        TIMESTAMPTZ | null;
  created_at:        TIMESTAMPTZ;
}
```

## **6.2 Signal Type Taxonomy**

| Signal Type | Domain | Default Audience | Auto-Resolve Trigger |
| :---- | :---- | :---- | :---- |
| attendance_risk | academic | class_teacher, coordinator | academic.attendance.present (3 consecutive) |
| academic_decline | academic | class_teacher, subject_teacher | academic.marks.improvement_noted |
| syllabus_risk | academic | coordinator, academic_head | academic.syllabus.back_on_track |
| coverage_gap | hr | admin, coordinator | hr.substitution.assigned |
| fee_overdue | finance | finance_admin, principal | finance.fee.paid |
| admission_stale | lifecycle | admissions_coordinator | lifecycle.admission.status_updated |
| compliance_risk | compliance | principal, compliance_officer | compliance.document.uploaded |
| compliance_critical | compliance | principal | compliance.document.uploaded |
| transport_safety | logistics | transport_admin, principal | logistics.transport.boarding_recorded |
| inspection_risk | compliance | principal, admin | compliance.inspection.preparation_complete |
| capacity_risk | lifecycle | admissions_coordinator, principal | Signal expires after 7 days if unchanged |

## **6.3 Signal Lifecycle State Machine**

```mermaid
graph TD
    OPEN -- Auto-resolve event received --> RESOLVED
    OPEN -- Manual resolution by user --> IN_PROGRESS
    IN_PROGRESS -- User starts action --> RESOLVED
    OPEN -- Signal age > expiry AND no action --> EXPIRED
    OPEN -- Admin dismisses as irrelevant --> DISMISSED
    IN_PROGRESS -- Admin dismisses --> DISMISSED
    EXPIRED -- Similar pattern re-detected --> RE-OPENED
    RESOLVED -- Similar pattern re-detected --> RE-OPENED
```

## **6.4 Escalation Rules**

Some signals must escalate automatically if not addressed within a defined time window. Escalation means increasing severity, widening the visible_to_roles, and triggering a higher-priority notification.

```typescript
// Escalation Rule Example: Unaddressed transport safety signal
const escalationRule: EscalationRule = {
  signal_type:     'transport_safety',
  initial_severity: 'critical',
  escalate_after_minutes: 15,
  escalation_actions: [
    { type: 'add_recipient', role: 'principal' },
    { type: 'add_recipient', role: 'emergency_contact' },
    { type: 'send_notification', channel: 'sms', priority: 'immediate' },
    { type: 'log_incident', category: 'student_safety' },
  ]
};

// Escalation Job runs every 5 minutes checking for unresolved signals
// past their escalation window
```

## **6.5 Signal Text Generation**

Signal titles and summaries must be human-readable and actionable. They are generated from templates, not from LLMs, to ensure consistency and determinism. Each signal type has a registered text template with variable substitution.

```typescript
// Signal Text Templates — registered per signal type
const templates = {
  attendance_risk: {
    title:   '{{subject_display}} — Attendance Risk',
    summary: '{{subject_name}} has been absent for {{streak}} consecutive school days.' +
             ' Current attendance rate: {{attendance_rate}}%. {{exam_context}}',
    exam_context_present:  'Note: {{days_to_exam}} days until the next examination.',
    exam_context_absent:   '',
  },
  fee_overdue: {
    title:   'Fee Overdue — {{subject_display}}',
    summary: '₹{{amount_outstanding}} overdue for {{student_name}} ({{days_overdue}} days).' +
             ' Invoice #{{invoice_ref}}. Last payment: {{last_payment_date}}.',
  },
  coverage_gap: {
    title:   'Class Coverage Gap — {{section_name}} ({{date}})',
    summary: '{{teacher_name}} is on leave and {{sections_affected}} class(es) have no substitute' +
             ' assigned. Affects {{student_count}} students today.',
  }
};
```

---
Parent Document: [[Core Engines Overview]]
Related: [[Policy Engine]], [[Resolution Engine]], [[Notification & Communication Engine]]
