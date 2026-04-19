# Timetable Engine Logic

The Timetable Engine is not just a scheduling feature; it is a complex **constraint satisfaction problem** that ensures the operational order of the school.

## Conflict Detection Rules
The engine surfaces conflicts in real-time as the timetable is being built. There are five non-negotiable conflict types:

1. **Teacher Double-booking:** Ensures a `teacher_id` does not appear in two `timetable_slots` at the same day and period.
2. **Room Double-booking:** For non-shared rooms, ensures a `room_id` is not occupied by multiple sections simultaneously.
3. **Subject Frequency Violation:** Validates that each subject meets its `min_periods_per_week` and `max_periods_per_week` constraints (e.g., Grade 10 Maths must have exactly 6 periods).
4. **Student Period Overload:** Prevents any section from exceeding the `configured_max` instructional periods per day (default: 8 periods).
5. **Exam Date Collision:** Detects if a regular subject slot exists on a day already designated as an exam day for that specific subject in the [[Assessment Calendar]].

## Template-Based Smart Generation
To achieve the "Day 1 operational" target, the engine uses a 5-step automated process:
1. **Selection:** The coordinator selects 'Generate from template'.
2. **Data Collection:** The system aggregates subjects from the curriculum, required periods from board standards, and availability of teachers and rooms.
3. **Constraint Solver:** The system assigns subjects to periods respecting all conflict rules and distributing them across the week (e.g., preventing three Maths periods in a row).
4. **Review & Adjustment:** A draft is presented where manual adjustments are validated against conflict rules in real-time.
5. **Publication:** Upon confirmation, `timetable_slots` are created with an `effective_from` date, instantly updating dashboards.

## Versioning Principle
Timetables are never overwritten. Any change results in a new version with an effective date, ensuring that historical attendance data always points to the correct timetable in effect at that time.

---
Parent Document: [[Academic Engine]]
Related: [[TeachingPeriod]], [[Structural Core]]
Source: `Mintrix_Academic_Engine_v1-3.pdf`
