# **7\. Resolution Engine**

The Resolution Engine manages the complete lifecycle of signals from creation through resolution, including escalation, assignment, audit trail, and institutional accountability. It ensures that no signal disappears without a recorded outcome, making the system a reliable governance tool for school administrators.

## **7.1 Resolution Options**

Every signal type has pre-defined resolution options. These options are presented as actionable buttons in the UI — not free-text input. This ensures resolution data is structured and queryable, not buried in free-form notes.

| Signal Type | Resolution Options | Resolution Data Captured |
| :---- | :---- | :---- |
| attendance_risk | Called parent, Initiated counseling, Student returned, Marked medical leave, Dismissed as data error | contact_timestamp, counselor_id, return_date, leave_type |
| fee_overdue | Payment received, Instalment plan agreed, Fee waived (admin), Family contacted, Sent to escalation | payment_id, plan_details, waiver_reason, contact_timestamp |
| coverage_gap | Substitute assigned, Classes merged, Students sent to library, Classes cancelled | substitute_id, merged_section_id, cancellation_note |
| compliance_risk | Document uploaded, Renewal initiated, Exemption applied, Dismissed | document_id, renewal_date, exemption_reason |
| transport_safety | Student located at school, Parent collected, Boarding error corrected, Incident reported | location_confirmed_by, incident_id, correction_note |

## **7.2 Audit Trail Schema**

```sql
-- Every action on a signal is immutably logged
CREATE TABLE signal_audit_trail (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  signal_id        UUID NOT NULL REFERENCES signals(id),
  school_id        UUID NOT NULL,
  action_type      VARCHAR(50) NOT NULL,  -- 'created'|'viewed'|'assigned'|'escalated'|'resolved'|'dismissed'
  actor_id         UUID REFERENCES users(id),
  actor_role       VARCHAR(30),
  action_data      JSONB,                 -- resolution option chosen + params
  resolution_note  TEXT,
  occurred_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit trail is append-only. No updates or deletes permitted.
-- Enforced via PostgreSQL policy:
CREATE POLICY signal_audit_no_update ON signal_audit_trail
  FOR UPDATE USING (FALSE);

CREATE POLICY signal_audit_no_delete ON signal_audit_trail
  FOR DELETE USING (FALSE);
```

## **7.3 Resolution Engine — Onboarding**

The Resolution Engine requires minimal onboarding configuration. The primary school-configurable element is assigning default resolution ownership to roles:

```sql
-- Default resolution ownership — configured during onboarding
-- 'Who is responsible for resolving signals of this type in this school?'

INSERT INTO school_signal_ownership (school_id, signal_type, primary_owner_role, secondary_owner_role) VALUES
  ('school-uuid', 'attendance_risk',    'class_teacher',           'coordinator'),
  ('school-uuid', 'fee_overdue',        'finance_admin',           'principal'),
  ('school-uuid', 'coverage_gap',       'admin',                   'coordinator'),
  ('school-uuid', 'compliance_risk',    'principal',               null),
  ('school-uuid', 'transport_safety',   'transport_admin',         'principal');
```

---
Parent Document: [[Core Engines Overview]]
Related: [[Signal Generation Engine]], [[Policy Engine]]
