# Academic Engine

The [[Academic Engine]] is the missing backbone of traditional school systems. It provides the schema and intelligence for teaching and learning, distinguishing between static curriculum and operational syllabus.

## Core Schema
- **Grades:** Distinct entities with levels (pre-primary to senior secondary).
- **Sections:** Primary operational units where students are assigned and teachers are mapped.
- **Enrollment:** Links students to sections per academic year, resetting annually.

## Intelligence Components
- **[[Living Curriculum]]**: Fusing static board requirements with the dynamic timetable.
- **[[Timetable Engine]]**: A constraint satisfaction solver for teacher/room availability.
- **[[Curriculum Clock]]**: Measuring coverage velocity and assessment risk.
- **[[Assessment & Exam Engine]]**: Managing planning, marking, and report card computation.

## The Academic State Machine
The system follows a strict 7-stage pipeline to initialize academics, orchestrated by the [[School Onboarding Engine]]:
1. **Curriculum Setup:** Loading board templates and NCERT indexing.
2. **Timetable Creation:** Assigning teachers and validating conflicts.
3. **Syllabus Planning:** Mapping chapters to terms and dates.
4. **Teaching in Progress:** Daily logging and attendance.
5. **Assessment:** Scheduling and conducting exams.
6. **Results & Reporting:** Mark entry and report card generation.
7. **AI Intelligence Layer:** Continuous parallel analysis by [[Student Learning Agent|Tutor]] and [[Orchestrator Agent|Copilot]].

---
Parent Document: [[MOC]]
Source: `Mintrix_Academic_Engine_v1-3.pdf`
