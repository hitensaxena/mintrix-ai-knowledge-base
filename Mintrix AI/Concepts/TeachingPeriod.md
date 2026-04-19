# TeachingPeriod

The **TeachingPeriod** is the atomic unit of time and academic delivery in Mintrix AI.

## Definition
A specific subject-section-teacher meeting at a particular time on a particular day.

## Connections in the Graph
A TeachingPeriod node links to:
- **Section** and **Subject** involved.
- **Teacher** responsible.
- **Room** or resource used (e.g., Lab).
- **Curriculum Content** planned for that slot (Chapter/Topic).
- **Attendance Events** recorded for that slot.

By treating the TeachingPeriod as a first-class entity, Mintrix can reason about [[Effective Teaching Time]] rather than just calendar dates.

---
Related: [[Effective Teaching Time]], [[Living Curriculum]], [[Structural Core]]
