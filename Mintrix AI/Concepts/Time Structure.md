# Time Structure

Mintrix AI models time explicitly to support academic and operational cycles.

## Core Entities
- **AcademicYear**: The largest unit, with start/end dates and board/chain context.
- **Term / Semester**: Segments of the year used for academic and fee cycles.
- **SchoolDay**: Working days with holiday tags and special-day tags (exam, sports, trip).
- **[[TeachingPeriod]]**: The atomic unit of time; a specific subject-section-teacher meeting.

## Dynamic Nature
Time in Mintrix is not just a calendar; it is the skeleton for [[Effective Teaching Time]]. The [[Temporal Engine]] uses this structure to calculate pacing, deadlines, and event conflicts.

---
Parent Document: [[Structural Core]]
Related: [[Effective Teaching Time]], [[TeachingPeriod]], [[Temporal Engine]]
