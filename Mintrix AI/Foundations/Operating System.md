# Operating System

Mintrix AI is a School Operating System, not a management system. An OS connects data to intelligence, intelligence to signals, signals to humans, and humans to action.

## The Core Pipeline
Every feature — whether attendance, fees, or admissions — flows through this single, immutable pipeline:

`Actor → Activity → Event Bus → Context Enrichment → Policy Engine → Signal → Resolution`

### Components
1. **Actor:** The human or system triggering an action.
2. **Activity:** The specific event (e.g., `attendance.mark`, `fee.payment_record`).
3. **Event Bus:** Append-only ledger of every action ever taken in the school.
4. **Context Enrichment:** Aggregates relevant data from across the graph (e.g., student's 30-day history).
5. **Policy Engine:** Evaluates the enriched event against school-specific rules and thresholds.
6. **Signal:** The output requiring human attention (e.g., `ATTENDANCE_RISK`).
7. **AI Layer:** Reads these signals to provide drafting, suggestions, and context, but **never writes** to the operational database.

## System Architecture
Mintrix is built on three core cooperating engines:
- **[[Knowledge Graph Engine]]**: Understands relationships.
- **[[Temporal Engine]]**: Understands time and pace.
- **[[Behavioral Model]]**: Understands habits and rhythms.

---
Parent Document: [[MOC]]
Source: `Mintrix_System_Design_Document_v2-3.pdf`
