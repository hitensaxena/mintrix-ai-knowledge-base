# System Edge Cases

This note serves as a library of real-world scenarios that the Mintrix AI system must handle, documenting the architectural behavior and UI requirements for each.

## Edge Case Library

### 1. One parent, 3 children in different classes
- **Scenario**: A single parent account linked to multiple students (siblings) across different grades or sections.
- **System Behavior**: `parent_student_links` has 3 rows. The system aggregates all children under the same parent identity but maintains distinct enrollment contexts.
- **Design Requirements**: Tab strip with child names on the Parent Portal. Shared actions (like school-wide notices) should be shown once, not duplicated.

### 2. Student transfers to another school mid-year
- **Scenario**: A student leaves the current school to join another one during the academic term.
- **System Behavior**: Enrollment status is set to 'transferred'. The new school creates a fresh record. Historical data remains in the original school's database for auditing and reporting.
- **Design Requirements**: Profile must show 'Transferred out [date]'. No attendance or academic activity allowed after that date.

### 3. Teacher applies for leave during exam week
- **Scenario**: A teacher requests time off during a critical period like final exams.
- **System Behavior**: Leave application triggers an `exam_period_leave_request`. The system flags the Coordinator that coverage during this period is critical.
- **Design Requirements**: The leave application form must show the exam schedule for the requested dates as a warning to the teacher and approver.

### 4. Fee split between divorced parents
- **Scenario**: Custody arrangement where parents split the financial responsibility for school fees.
- **System Behavior**: `fee_responsibility_pct` is set per parent link. Invoices are generated with the specified split amounts.
- **Design Requirements**: The student fee profile must show both guardians' shares. Payment reminders must be sent to both parties.

### 5. Bus reassigned mid-session
- **Scenario**: A student's transport route or bus is changed during the academic year.
- **System Behavior**: A new `transport_assignment` record is created with an `effective_from` date. The old record is archived.
- **Design Requirements**: Parents must be notified immediately. The new pickup/drop-off time must be prominently shown from the effective date.

### 6. Same teacher assigned to 2 sections same period
- **Scenario**: A scheduling error where a teacher is double-booked.
- **System Behavior**: Timetable validation logic detects the conflict and blocks the assignment at the database level.
- **Design Requirements**: UI must show an error: 'Mr. Kumar is already assigned to 10B during Period 3.' and suggest an alternative teacher or slot.

### 7. Student with no parent phone (digital access)
- **Scenario**: Families in rural or low-income areas where parents do not have a smartphone or digital access.
- **System Behavior**: Notifications are routed to the Class Teacher as a proxy. The parent record is marked as 'offline'.
- **Design Requirements**: The Teacher dashboard must show a 'Notify parent manually' flag/task for this student for all critical communications.

### 8. Two siblings: wrong parent notified (confusion)
- **Scenario**: A parent receives a notification about a fee or event but isn't sure which child it refers to.
- **System Behavior**: Each student has a `primary_contact` flag per parent link. Communication templates must include the child's name.
- **Design Requirements**: Notifications must explicitly show the child's name: 'Arjun's fee is overdue' — never use generic terms like 'your child'.

### 9. Compliance document renewed but not uploaded
- **Scenario**: A school renews a required certificate (e.g., fire safety) but forgets to update the system.
- **System Behavior**: The expiry signal remains active until a new document is uploaded with a new `validity_until` date.
- **Design Requirements**: Document status must show 'Expired — upload renewed certificate'. The school's compliance score drops until resolved.

### 10. New student joins mid-year
- **Scenario**: A student is admitted after the academic year has already commenced.
- **System Behavior**: Admission occurs after the year start. Pro-rated fees are calculated automatically from the join date.
- **Design Requirements**: Fee profile must display the join date and show only the fee categories applicable from that point forward.

### 11. Student repeating a grade (held back)
- **Scenario**: A student fails to promote and must repeat the same grade level.
- **System Behavior**: A new enrollment record is created in the same grade. The previous year's record is archived.
- **Design Requirements**: Profile must show grade history clearly. UI must ensure no confusion between previous year's marks and current progress.

### 12. Exam postponed after schedule published
- **Scenario**: An unforeseen event requires shifting an already announced exam date.
- **System Behavior**: `Exam.reschedule` activity is submitted. All linked homework, syllabus deadlines, and timetable slots shift automatically.
- **Design Requirements**: Immediate push notifications to students and parents. The timetable and calendar must update automatically across all views.

### 13. Fee payment partially received
- **Scenario**: A parent pays only a portion of the due amount.
- **System Behavior**: `Amount_paid` is updated, but status remains 'partial' as long as `amount_paid < amount_due`.
- **Design Requirements**: UI must show both due and paid amounts. Outstanding balance must be shown prominently. The record must not be marked as 'paid'.

### 14. Teacher marks wrong student absent
- **Scenario**: An error during attendance marking where the wrong student is flagged.
- **System Behavior**: System allows a retroactive edit by the teacher (or Principal if the lock window has closed).
- **Design Requirements**: Corrections must be visible in the attendance history with an 'Edited' badge, showing `edited_by` and the reason.

### 15. Student on school trip (approved absence)
- **Scenario**: Students are away from class for a school-sanctioned activity.
- **System Behavior**: A `trip_attendance` record is created, which exempts the student from the standard absence notification signal.
- **Design Requirements**: The attendance marking screen should show 'On approved trip' for these students and prevent them from being marked 'absent'.

### 16. Driver calls in sick — bus won't run
- **Scenario**: A sudden transport service disruption due to staff unavailability.
- **System Behavior**: A bus cancellation activity is logged. All students assigned to that route are automatically identified.
- **Design Requirements**: Parents receive an urgent alert: 'Route A cancelled today. Alternate arrangements needed.'

### 17. Parent disputes attendance record
- **Scenario**: A parent claims their child was present despite being marked absent.
- **System Behavior**: Parents have no direct edit access. They submit a dispute request through the portal.
- **Design Requirements**: The dispute creates a high-priority task for the Coordinator to investigate and resolve with the teacher.

### 18. Staff member handles multiple departments
- **Scenario**: A teacher who also manages the library or a sports coach who handles administration.
- **System Behavior**: `department_ids` is stored as an array. System permissions are additive based on all assigned departments.
- **Design Requirements**: Dashboard must show all relevant sections. A role/context switcher should be used if the interfaces are significantly different.

### 19. School adds a new grade mid-year
- **Scenario**: An expanding school adds a higher grade or a new vocational stream mid-session.
- **System Behavior**: Grade and section records are created. This has zero impact on existing grade/section structures.
- **Design Requirements**: Timetable builder opens for the new grade. An import wizard is triggered for the new student intake.

### 20. Scholarship student exempt from fee reminders
- **Scenario**: A student on full scholarship who shouldn't receive "payment due" alerts.
- **System Behavior**: `concession_pct` is set to 100, making `amount_due` zero. Overdue signals are never triggered.
- **Design Requirements**: Fee profile shows 'Full Scholarship'. No reminder notifications are ever generated for this student.

### 21. Two school events overlap in calendar
- **Scenario**: An administrator tries to schedule a parent-teacher meeting at the same time as a school trip.
- **System Behavior**: The system flags a conflict during the event creation flow for the Coordinator.
- **Design Requirements**: UI shows a warning: 'Sports Day overlaps with Annual Exam — confirm?' with an option to view both on a timeline.

### 22. Library book damaged, not just overdue
- **Scenario**: A student returns a book that is torn or written in.
- **System Behavior**: The issue record is updated with a 'damaged' flag. A replacement or fine fee is automatically generated.
- **Design Requirements**: The student fee profile shows the 'Library Damage Charge'. Parents are notified of the specific book and damage type.

### 23. Health incident during school hours
- **Scenario**: A student gets injured or falls ill while at school.
- **System Behavior**: The School Nurse logs an incident. Parents are notified immediately. The record is permanently stored in the student health profile.
- **Design Requirements**: Incident details must be visible on the student's health tab. The current class teacher is also notified.

### 24. Student's fee concession expired (renewed scholarship)
- **Scenario**: A temporary scholarship ends, and the student reverts to full fees.
- **System Behavior**: The system detects the concession end date has passed. New fee records use the full base amount.
- **Design Requirements**: Fee profile shows a history of concessions. The next invoice must explicitly show the full amount and the reason for the change.

### 25. WhatsApp delivery fails (parent's number changed)
- **Scenario**: A critical message is sent, but the parent's phone number is no longer valid.
- **System Behavior**: The gateway (e.g., MSG91) returns a delivery failure. System generates a `NOTIFICATION_FAILED` signal.
- **Design Requirements**: Admin is notified to update the parent contact details. The message is queued for retry once the number is updated.
