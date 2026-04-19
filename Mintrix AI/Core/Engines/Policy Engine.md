# **5\. Policy Engine**

The Policy Engine is the institutional intelligence layer that evaluates what an enriched event means in the context of a school's operational rules. It is, by architectural mandate, completely deterministic — no AI, no probabilistic inference, no machine learning. Every decision the Policy Engine makes must be fully traceable, auditable, and explainable to a school administrator.

This determinism is not a limitation — it is a deliberate design choice. Schools are governed institutions. When a parent asks 'why was I notified about my child's attendance?', the system must be able to provide an exact, rule-based explanation, not 'the AI decided this was important.'

## **5.1 Policy Engine Architecture**

┌──────────────────────────────────────────────────────────────────────┐

│                        POLICY ENGINE                                 │

│                                                                      │

│  Input: EnrichedEvent                                                │

│              │                                                       │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  1\. Policy Router                          │                    │

│    │  Finds all policies matching event_type   │                    │

│    │  using dot-pattern matching               │                    │

│    └─────────┬─────────────────────────────────┘                    │

│              │  [matched_policies]                                   │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  2\. Policy Condition Evaluator             │                    │

│    │  Evaluates each policy's conditions        │                    │

│    │  against the enriched event context        │                    │

│    └─────────┬─────────────────────────────────┘                    │

│              │  [triggered_policies]                                 │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  3\. Conflict Resolver                      │                    │

│    │  If multiple policies fire on same subject │                    │

│    │  deduplicates and merges where possible    │                    │

│    └─────────┬─────────────────────────────────┘                    │

│              │  [resolved_policy_outcomes]                           │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  4\. Action Dispatcher                      │                    │

│    │  Executes policy actions:                  │                    │

│    │  → generate_signal                         │                    │

│    │  → trigger_notification                    │                    │

│    │  → create_task                             │                    │

│    │  → update_risk_score                       │                    │

│    └────────────────────────────────────────────┘                   │

│                                                                      │

│  INVARIANT: No network calls to LLM APIs. All evaluation is         │

│  pure function over event data + school config.                      │

└──────────────────────────────────────────────────────────────────────┘

## **5.2 Policy Definition Schema**

```typescript
interface PolicyDefinition {
  policy_id:    string;          // e.g. 'attendance.consecutive_absence'
  version:      string;
  display_name: string;
  description:  string;

  // Which events trigger this policy for evaluation
  triggers: {
    event_patterns: string[];    // e.g. ['academic.attendance.absent']
    // Dot-wildcard supported: 'academic.attendance.*' matches all attendance events
  };

  // Conditions that must ALL be true for policy to fire
  conditions: PolicyCondition[];

  // Severity of the signal to generate
  severity: SignalSeverity;

  // Actions to execute when policy fires
  actions: PolicyAction[];

  // De-duplication: don't re-fire if already open signal of same type for same subject
  dedup: {
    enabled:         boolean;
    window_hours:    number;     // don't re-fire within this window
    resolve_on:      string[];   // event patterns that auto-resolve this signal
  };

  // School configurability
  configurable_params: PolicyParam[];  // params schools can adjust
}

// Condition types supported by the condition evaluator
type PolicyCondition =
  | { type: 'event_count';   subject_scope: string; event_pattern: string; operator: '>='|'>'|'='|'<'|'<='; value: number; window_days: number }
  | { type: 'context_check'; path: string; operator: string; value: unknown }
  | { type: 'calendar_check'; property: string; operator: string; value: unknown }
  | { type: 'composite';     operator: 'AND'|'OR'; conditions: PolicyCondition[] };
```

## **5.3 Built-In Policy Library — Complete Reference**

### **5.3.1 Academic Domain Policies**

| Policy ID | Trigger Condition | Signal Generated |
| :---- | :---- | :---- |
| attendance.consecutive_absence | Student absent >= N consecutive days (school-configurable: default 3) | attendance_risk / medium |
| attendance.cumulative_threshold | Attendance rate < school threshold (default 75%) in rolling 30 days | attendance_risk / high |
| attendance.exam_period_absence | Student absent AND is_exam_week = true | attendance_risk / critical |
| assignment.mass_non_submission | Submission rate for an assignment < 60% by due_date | assignment_gap / medium |
| assignment.student_habitual_late | Student has late submissions >= 3 in last 30 days | academic_engagement_risk / low |
| syllabus.behind_schedule | Syllabus completion < 70% with days_to_term_end < 30 | syllabus_risk / high |
| marks.significant_decline | Student average score drops > 15% vs previous assessment | academic_decline / medium |
| teacher.absent_no_sub | Teacher leave approved AND substitution not assigned within 2 hours | coverage_gap / high |

### **5.3.2 Finance Domain Policies**

| Policy ID | Trigger Condition | Signal Generated |
| :---- | :---- | :---- |
| fee.overdue_first | Fee invoice not paid N days after due date (default: 7 days) | fee_overdue / low |
| fee.overdue_escalated | Fee invoice not paid N days after due date (default: 30 days) | fee_overdue / high |
| fee.partial_payment_gap | Partial payment received but outstanding > 50% of invoice after N days | fee_partial_risk / medium |
| fee.mass_non_payment | Section or grade with > 30% students having overdue fees at term | institutional_fee_risk / high |
| payroll.deduction_anomaly | Payroll deduction for a staff member changes > 20% vs last month | payroll_anomaly / medium |

### **5.3.3 Lifecycle & Compliance Policies**

| Policy ID | Trigger Condition | Signal Generated |
| :---- | :---- | :---- |
| admission.stale_application | Application submitted > 14 days ago with no status change | admission_stale / medium |
| admission.seat_capacity_warning | Enrolled count > 90% of section capacity | capacity_risk / medium |
| compliance.document_expiring | Compliance document validity < 30 days remaining | compliance_risk / high |
| compliance.document_expired | Compliance document validity has passed | compliance_critical / critical |
| compliance.inspection_imminent | Inspection scheduled AND readiness score < 80% | inspection_risk / high |
| transport.unaccounted_student | Student has no boarding record by 30 mins after route departure time | transport_safety / critical |

## **5.4 Policy Condition Evaluation Examples**

### **Example 1: Consecutive Absence Policy**

```typescript
// Policy: attendance.consecutive_absence
// Condition: student absent >= 3 consecutive days

const policy = {
  policy_id: 'attendance.consecutive_absence',
  triggers: { event_patterns: ['academic.attendance.absent'] },
  conditions: [{
    type: 'context_check',
    path: 'context.history.attendance_streak',
    operator: '<=',        // streak is negative for consecutive absences
    value: -3              // school config: abs(streak) >= 3
  }],
  severity: 'medium',
  actions: [
    { type: 'generate_signal', signal_type: 'attendance_risk' },
    { type: 'trigger_notification', target: 'class_teacher', template: 'absence_alert' },
    { type: 'trigger_notification', target: 'parent', template: 'absence_parent_sms' },
  ],
  dedup: { enabled: true, window_hours: 24, resolve_on: ['academic.attendance.present'] }
};

// Evaluator checks:
// event.context.history.attendance_streak = -4 (student absent 4 days in a row)
// -4 <= -3  →  TRUE  →  policy fires
```

### **Example 2: Compound Condition — Exam Period Absence**

```typescript
// Policy: attendance.exam_period_absence
// Condition: absent AND exam week AND risk score high

conditions: [{
  type: 'composite',
  operator: 'AND',
  conditions: [
    { type: 'event_check', path: 'event_type', operator: '=', value: 'academic.attendance.absent' },
    { type: 'calendar_check', property: 'is_exam_week', operator: '=', value: true },
    {
      type: 'composite',
      operator: 'OR',
      conditions: [
        { type: 'context_check', path: 'context.risk.risk_level', operator: '=', value: 'red' },
        { type: 'context_check', path: 'context.history.attendance_rate_30d', operator: '<', value: 75 }
      ]
    }
  ]
}]
```

## **5.5 School-Specific Policy Configuration**

Schools configure policies by adjusting the configurable_params registered on each policy definition. They do not write policy conditions — they adjust thresholds within safe ranges.

```typescript
// School Policy Configuration — stored in school_policy_configs table
// Example: School adjusts absence threshold from 3 to 5 days

INSERT INTO school_policy_configs (school_id, policy_id, param_overrides) VALUES (
  'school-uuid',
  'attendance.consecutive_absence',
  '{
    "consecutive_days_threshold": 5,
    "notify_parent": true,
    "notify_class_teacher": true,
    "notify_coordinator": false
  }'
);
```

```sql
-- School policy configs table
CREATE TABLE school_policy_configs (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id      UUID NOT NULL REFERENCES schools(id),
  policy_id      VARCHAR(100) NOT NULL,
  param_overrides JSONB NOT NULL DEFAULT '{}',
  enabled        BOOLEAN NOT NULL DEFAULT TRUE,
  configured_by  UUID REFERENCES users(id),
  configured_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (school_id, policy_id)
);
```

## **5.6 Policy Engine Onboarding Flow**

During school onboarding, the Policy Engine is configured through a guided policy activation wizard. This wizard runs as part of the onboarding sequence and must be completed before the operational pipeline is live.

1.  Board Detection: System detects school's board (CBSE/ICSE/State) from school profile and loads the recommended policy preset for that board
2.  Policy Activation Review: Admin is presented with a list of recommended policies with default parameters — they toggle on/off and can adjust thresholds
3.  Department-Specific Activation: Only policies for activated departments are shown (e.g., if library is disabled, library policies are hidden)
4.  Threshold Calibration: For each activated policy, admin sets school-specific thresholds within allowed ranges
5.  Dry-Run Mode: System can run policies against any historical ERP-imported data to show what signals would have fired — this builds admin confidence before going live
6.  Policy Store Committed: All activated policies and configurations written to school_policy_configs table — policy engine now live for this school

| ⬡ Policy Engine Independence from AI The Policy Engine MUST be independently testable without any AI services running. Every policy must be expressible as a pure function: PolicyEvaluator.evaluate(enrichedEvent, policyConfig) → PolicyOutcome. AI systems are consumers of signals produced by the Policy Engine — they are never producers of policy decisions. This boundary must be enforced in code through interface segregation. |
| :---- |

---
Parent Document: [[Core Engines Overview]]
Related: [[Context Enrichment Engine]], [[Signal Generation Engine]]
