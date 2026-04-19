# Assessment & Exam Engine

The Assessment Engine manages how exams are planned, conducted, and marked, then converted into intelligence.

## Assessment Types
- **Unit Test:** Periodic assessments (10-25% weight).
- **Mid-Term:** Half-yearly exams covering Term 1 (30-40% weight).
- **Final Exam:** Annual/Board exams covering the full year (50-70% weight).
- **Practical/Assignment:** Subject-specific ongoing work (5-15% weight).

## Exam Schema
Exams are scheduled with a defined **scope** (specific chapters/topics).
- **Exam Instance:** Represents a specific test (e.g., 'Unit Test 1 - 9A Chemistry').
- **Exam Marks:** Records marks obtained, auto-computes grades based on configured scales.

## Signal Generation
Mark entry triggers immediate policy evaluations:
- **ACADEMIC_DECLINE:** Score change < -15% from previous exam.
- **BOARD_EXAM_FAIL_RISK:** Mark below pass threshold in board-prep year.
- **CLASS_PERFORMANCE_CONCERN:** Class average < 50%.

## Report Cards
Report cards are **computed**, not entered. They are a synthesized view of all assessment data, attendance, and teacher remarks. Once signed by the principal, they are locked to prevent unauthorized edits.

---
Parent Document: [[Academic Engine]]
Source: `Mintrix_Academic_Engine_v1-3.pdf`
