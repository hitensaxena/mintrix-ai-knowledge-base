# **15\. Cross-Engine Data Flow Reference**

This section documents the precise data flows between all engines for the five most operationally significant scenarios. These flows serve as the authoritative integration test specification — every stated data transformation and handoff must be verifiable in automated tests.

## **15.1 Flow: Student Absent on Consecutive Days**

```mermaid
sequenceDiagram
    participant TA as Teacher App
    participant ADE as Activity Definition Engine
    participant EB as Event Bus
    participant RTE as Real-Time Engine
    participant CEE as Context Enrichment Engine
    participant PE as Policy Engine
    participant SGE as Signal Generation Engine
    participant NE as Notification Engine

    TA->>ADE: Mark Student Absent
    ADE->>ADE: Validate Activity Payload
    ADE->>EB: Publish 'academic.attendance.absent'
    EB->>EB: Persist to Postgres
    EB->>RTE: Broadcast to Redis
    RTE->>TA: Update live attendance view
    EB->>CEE: Push to enrichment queue
    CEE->>CEE: Load Profile & History
    CEE->>PE: Enriched Event (Streak=-3)
    PE->>PE: Evaluate 'attendance.consecutive_absence'
    PE->>SGE: Generate Signal
    SGE->>SGE: Create Signal (severity: medium)
    SGE->>RTE: Push signal_new to teacher's socket
    SGE->>NE: Trigger Parent Notification
    NE->>NE: Send WhatsApp to Parent
```

## **15.2 Flow: Teacher Requests Leave**

Teacher submits leave request in app
  │
  ▼  [[Activity Definition Engine]]
  Validates 'leave.request' payload
  If school requires approval: creates pending approval record
  Produces event: 'hr.leave.requested'
  │
  ▼  [[Event Bus]] → [[Context Enrichment Engine]]
  Loads teacher profile, scheduled sections for leave dates
  Impact map: {affected_entities: [section_8A, section_9B, section_10A]}
  │
  ▼  [[Policy Engine]]
  Evaluates: does this leave affect any sections? → YES
  Triggers: 'hr.substitution.required' action
  │
  ▼  [[Signal Generation Engine]]
  Creates Signal: type=coverage_gap, severity=high
  'Mrs. Priya Iyer on leave 12 Jan. 3 sections have no substitute assigned.'
  Resolution options: [Assign substitute, Merge classes, Cancel classes]
  │
  ├──▶  [[Background Job Engine]]
  │     Schedules: escalation check at +2 hours if substitute not assigned
  │
  ├──▶  [[Real-Time Engine]]
  │     Pushes to admin dashboard immediately
  │
  └──▶  [[Notification & Communication Engine]]
        In-app notification to admin with quick-action: [Assign Substitute]

## **15.3 Flow: Student Queries AI Tutor**

Student opens AI Tutor, types: 'Explain photosynthesis with an example'
  │
  ▼  [[AI Orchestration Engine]] — Query Classifier
  Intent classified: concept_explanation
  Mode: student_tutor
  │
  ▼  [[AI Orchestration Engine]] — Context Loader
  Loads: student profile (Class 9B, Science, Chapter 6: Life Processes)
  Loads: syllabus position (Chapter 6 is current — Chapter 7 not yet covered)
  Loads: student risk (attendance_rate_30d: 82%, weak in: Nutrition)
  │
  ▼  [[RAG Knowledge Engine]] — Retrieval
  Query: 'photosynthesis example explanation'
  Filter: school_id + subject=Science + grade=9 + chapter <= 6
  Hybrid search: semantic + BM25
  Returns 8 chunks: definition, light reaction, dark reaction, 2 worked examples
  │
  ▼  [[AI Orchestration Engine]] — Prompt Builder
  Assembles system prompt with:
    - Student context (Riya Sharma, Grade 9, Biology, Chapter 6)
    - 8 retrieved textbook chunks from NCERT Class 9 Science Chapter 6
    - Conversation history (last 3 turns)
  │
  ▼  [[AI Orchestration Engine]] — LLM Client
  Routes to: claude-haiku-4-5 (concept explanation, moderate complexity)
  Response generated, citations extracted (Chapter 6, Section 6.1)
  │
  ▼  [[AI Orchestration Engine]] — Memory Store
  Saves turn to session history
  │
  ▼  Response delivered to student with textbook citation

## **15.4 Flow: School Onboarding — First Operational Day**

Day 0: School admin completes Phases 1-4 (Profile + Departments + Academic + Staff)
  │
  ▼  [[School Onboarding Engine]]
  Records phase: 'staff_imported'
  Background: starts [[Textbook Indexing|NCERT textbook indexing]] for configured grades
  │
Day 1 Morning: Admin imports 800 students via CSV
  │
  ▼  [[School Onboarding Engine]]
  Processes CSV: creates 800 enrollment records
  Sends parent welcome SMS to all parents with parent app link
  Records phase: 'students_imported'
  Unlocks: Policy Activation Wizard
  │
Day 1 Afternoon: Admin activates policies
  │
  ▼  [[Policy Engine]]
  12 policies activated with CBSE defaults
  Policy engine status: LIVE
  Records phase: 'policy_engine_activated'
  Transitions to: 'fully_operational'
  │
Day 1 4:00 PM: [[Background Job Engine]] runs daily_attendance_policy_scan
  │  (No events yet — first day — no signals generated)
  │
Day 2 Morning: Teachers open mobile app, mark attendance
  │
  ▼  [[Activity Definition Engine]] → [[Event Bus]] → [[Policy Engine]]
  First real events generated. Signal pipeline fully operational.
  Admin Signal Dashboard shows first institutional intelligence.

---
Parent Document: [[Core Engines Overview]]
