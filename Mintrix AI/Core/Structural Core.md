# Structural Core

The **Structural Core** defines the foundational schema of Mintrix AI. It is the way the school is represented as data before any intelligence or autonomy is layered on top.

## Foundational Entity Model
Mintrix reverses traditional software. Instead of separate modules, the school is a single, connected **[[School Knowledge Graph]]**.

### Root Entities (Academics)
- **Grade:** e.g., 'Class 10', 'Grade 10'. Includes board-specific codes and levels.
- **Section:** e.g., '10A', '10-Lotus'. This is the primary operational unit.
- **Enrollment:** The link between a Student and a Section for a specific academic year.

### Core Entity Families
1. **[[People]]**: Stable identity vs. fluid roles.
2. **Academic Structure**: Boards, grades, sections, subjects, chapters, topics.
3. **Time Structure**: Academic years, terms, and the atomic [[TeachingPeriod]].
4. **Assessment Structure**: Types, instances, items, and results.
5. **Operational/Financial**: Fee heads, policies, events, service requests.
6. **Communication**: Templates, channels, and acknowledgments.
7. **Policy/Governance**: Escalation chains, permissions, and autonomy levels.

## Key Constraints
- A section belongs to exactly one grade in exactly one academic year.
- A student can be enrolled in only one section per academic year.
- `max_capacity` is a soft warning at 90% and a hard block at 100%.

---
Parent Document: [[MOC]]
Source: `Mintrix_Academic_Engine_v1-3.pdf`
