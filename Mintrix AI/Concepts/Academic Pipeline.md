# Academic Pipeline

The Academic Pipeline is a 7-stage state machine that transitions a school from initialization to full intelligence-driven operations.

## The 7 Stages
1. **Curriculum Setup:** Board templates loaded, NCERT indexing started, and grading systems configured.
2. **Timetable Creation:** Period-level mapping of subjects, teachers, and rooms. Validates all conflicts.
3. **Syllabus Planning:** Mapping chapters to terms and specific dates per section.
4. **Teaching in Progress:** Daily ritual of marking attendance and confirming covered topics.
5. **Assessment:** Conducting exams and entering marks within defined deadlines.
6. **Results & Reporting:** Auto-computing grades, adding principal signatures, and generating report card PDFs.
7. **AI Intelligence Layer:** tutor and Copilot agents continuously revise gap maps and lesson plans in parallel.

## Event Integration
Each stage produces events (e.g., `academic.marks.entered`) that trigger downstream policies (e.g., `ACADEMIC_DECLINE` signals).

---
Parent Document: [[Academic Engine]]
Source: `Mintrix_Academic_Engine_v1-3.pdf`
