# Curriculum Clock

The **Curriculum Clock** is a multi-dimensional meter that measures syllabus progress against **[[Effective Teaching Time]]**.

## Status Categories
Computed automatically based on remaining periods and assessment deadlines:
- **On Track:** Planned completion is before the deadline.
- **Comfortably Ahead:** Completion rate exceeds plan.
- **Soft Behind:** Slightly behind, but catch-up is feasible.
- **Hard Behind:** No feasible way to complete syllabus without violating time constraints.

## Deviation Types
1. **Pace Deviation:** Class covers topics slower or faster than planned.
2. **Content Deviation:** Reordering or skipping topics (affects prerequisites).
3. **Cancellation Deviation:** Periods lost to holidays or events (detected via the Calendar Backbone).
4. **Assessment Risk Deviation:** The projected completion date falls *after* the scheduled assessment.

## Design Implication
The clock should never show raw percentages. It should translate metrics into guidance: *"You need to cover 3 more topics before the unit test. Suggest combining Lesson 5 and 6."*

---
Parent Document: [[Academic Engine]]
Source: `Mintrix_Academic_Engine_v1-3.pdf`
