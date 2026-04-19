# **3\. Activity Definition Engine**

The Activity Definition Engine is the schema registry and validation layer for all institutional activities in Mintrix. It answers a fundamental question: what are the valid actions that can happen in a school, and what data must be captured with each action?

Without a well-designed Activity Definition Engine, the system degrades into an ERP — a collection of disconnected forms with no shared semantic layer. The Activity Definition Engine is what makes Mintrix an institutional intelligence platform rather than just another data entry system.

## **3.1 What Is an Activity?**

An Activity is a template definition for a class of institutional actions. It specifies: who can perform it, what data it captures, what event type it produces, and what UI it renders. Activities are not instances — they are schemas from which instances are created.

```typescript
interface ActivityDefinition {
  activity_type:   string;          // e.g. 'attendance.marking'
  display_name:    string;
  domain:          EventDomain;
  category:        string;

  // Who can initiate this activity
  allowed_roles:   UserRole[];      // e.g. ['teacher', 'admin']

  // What data schema this activity captures
  payload_schema:  JSONSchema;      // JSON Schema v7

  // What event types this activity can produce
  produces_events: string[];        // e.g. ['academic.attendance.marked', 'academic.attendance.absent']

  // UI rendering hints
  ui: {
    form_type:      'inline' | 'modal' | 'bulk' | 'scan';
    render_context: 'class_view' | 'student_view' | 'admin_view';
    quick_action:   boolean;        // show in quick-actions bar?
  };

  // Operational constraints
  constraints: {
    requires_active_session: boolean;
    time_window_minutes:     number | null;  // null = no time limit
    requires_approval:       boolean;
    approver_roles:          UserRole[];
  };

  // Activation per school (set during onboarding)
  school_configurable: SchoolActivityConfig;
}
```

## **3.2 Built-In Activity Library**

Mintrix ships with a comprehensive library of pre-defined activities covering all 7 institutional operational systems. Schools do not define new activity types — they activate, configure, and parameterize activities from this library.

| Activity Type | Domain | Payload Schema Fields | Produces Events |
| :---- | :---- | :---- | :---- |
| attendance.marking | academic | section_id, date, records[{student_id, status, note}] | academic.attendance.marked, academic.attendance.absent |
| assignment.publish | academic | section_id, title, description, due_date, total_marks, attachments[] | academic.assignment.published |
| assignment.grade | academic | assignment_id, student_id, marks, feedback | academic.assignment.graded |
| exam.schedule | academic | exam_name, sections[], date_range, rooms[], invigilators[] | academic.exam.scheduled |
| leave.request | hr | teacher_id, leave_type, from_date, to_date, reason | hr.leave.requested |
| substitution.assign | hr | original_teacher_id, substitute_id, sections[], date | hr.substitution.assigned |
| fee.invoice_generate | finance | student_ids[], fee_structure_id, due_date, academic_year | finance.fee.invoiced |
| fee.payment_record | finance | invoice_id, amount_paid, payment_mode, transaction_id | finance.fee.paid |
| admission.application | lifecycle | applicant_name, grade_applying, documents[], parent_contact | lifecycle.admission.applied |
| admission.approve | lifecycle | application_id, assigned_section, enrollment_date | lifecycle.admission.approved |
| trip.create | events | destination, dates, sections[], cost_per_student, transport_id | events.trip.created |
| compliance.doc_upload | compliance | doc_type, file_id, validity_date, notes | compliance.document.uploaded |
| transport.boarding | logistics | bus_id, student_id, timestamp, boarding_type | logistics.transport.boarding_recorded |
| notice.publish | communication | title, content, target_roles[], target_sections[], priority | communication.notice.published |

## **3.3 Activity Payload Schema Validation**

Every activity submission is validated against the registered payload schema before an event is generated. Validation failures are returned as structured errors to the UI layer, never silently swallowed.

```typescript
// Activity Definition Engine — Validation Flow
class ActivityEngine {
  async submit(input: ActivitySubmission): Promise<EventSubmissionResult> {
    // Step 1: Load activity definition from registry
    const definition = await this.registry.get(input.activity_type, input.school_id);
    if (!definition) throw new ActivityNotFoundError(input.activity_type);

    // Step 2: Authorization check — does actor have permission?
    const authorized = definition.allowed_roles.includes(input.actor.role);
    if (!authorized) throw new ActivityUnauthorizedError();

    // Step 3: Validate payload against JSON Schema
    const validation = this.validator.validate(input.payload, definition.payload_schema);
    if (!validation.valid) return { success: false, errors: validation.errors };

    // Step 4: Apply school-level constraints
    await this.constraintEngine.check(input, definition);

    // Step 5: Determine which event type to produce
    const event_type = this.resolver.resolveEventType(input.activity_type, input.payload);

    // Step 6: Construct and publish event
    const event = this.eventFactory.build(input, event_type);
    await this.eventBus.publish(event);

    // Step 7: Return correlation ID for tracking
    return { success: true, event_id: event.id, correlation_id: event.correlation_id };
  }
}
```

## **3.4 School-Level Activity Configuration (Onboarding)**

During school onboarding, each activity definition is configured with school-specific parameters. This configuration layer sits between the global activity library and the school's runtime environment.

| Configuration Parameter | Example Values | Effect |
| :---- | :---- | :---- |
| attendance_window_minutes | 30 (default), 60 (extended), null (no limit) | Window after period start in which attendance marking is valid |
| attendance_late_threshold_minutes | 10 (default), 15 | Minutes after period start before a present mark becomes late |
| fee_overdue_threshold_days | 0 (due day), 7, 14, 30 | Days past due date before fee.overdue event is generated |
| absence_notification_trigger | 1 (same day), 3 (consecutive), 5 (cumulative) | Absence count before parent notification event fires |
| admission_stages | ['application','docs','interview','approval'] or subset | Active stages in the admission workflow for this school |
| compliance_doc_types | ['fire_safety', 'DISE', 'RTE_compliance', ...] | Which compliance document types are tracked |
| leave_approval_required | true/false per leave_type | Whether leave requests require explicit admin approval |
| substitution_auto_suggest | true/false | Whether system automatically suggests substitutes from available staff |

---
Parent Document: [[Core Engines Overview]]
Related: [[Event Bus Engine]], [[Resolution Engine]]
