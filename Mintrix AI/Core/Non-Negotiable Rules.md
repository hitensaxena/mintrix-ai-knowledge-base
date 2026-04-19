# Non-Negotiable Rules

These are the fundamental technical and behavioral constraints that all designers and engineers must follow. These rules are expanded in the [[Engineering Standards & Testing Doctrine]].

## Backend Rules
- **Activity Definitions:** No feature can exist without a corresponding `ActivityDefinition`. If there is no definition, the action does not exist. See [[Activity Definition Engine]].
- **Single Write Point:** No UI input creates data directly in a domain table. All writes must go through `ActivityEngine.submit()` which produces events for the [[Event Bus Engine]].
- **School ID Scope:** Every entity must have a `school_id`. Every query must be scoped via Row-Level Security (RLS). No exceptions.
- **Event Logging:** Pipeline stage transitions must be recorded as events, not just field updates.
- **AI Write Access:** AI agents have **ZERO write access** to any operational schema. This is enforced at the database permission level.

## Engineering Invariants
Detailed invariants are listed in [[Engineering Standards & Testing Doctrine]], including:
- Event Bus writes to PostgreSQL BEFORE Redis broadcast.
- Policy Engine NEVER makes network calls during condition evaluation.
- Notification Engine MUST log every dispatch attempt before retry.

## Design Rules
- **Context Awareness:** Every screen must show the `school_name` in the header.
- **Signal-First:** The signal dashboard is the heart of the product and must load first.
- **3-Tap Rule:** Attendance marking must be completable in under 3 taps from the home screen.
- **No Mystery Data:** Never show "No data" without explaining what is expected and why it isn't there yet.
- **Soft-Delete Only:** No "permanent delete" option in the UI. Everything is archived.
- **AI Labeling:** All [[Agents|AI outputs]] must be labeled "AI Suggestion" with a visible source citation.

---
Parent Document: [[MOC]]
Related: [[Engineering Standards & Testing Doctrine]], [[Core Engines Overview]]
Source: `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
