# System Operations

The **System Operations** layer describes how Mintrix AI behaves over time. It is the runtime layer consisting of jobs, loops, and agents that make the architecture come alive. Detailed specifications can be found in the [[Background Job Engine]] and [[Real-Time Engine]].

## Core Runtime Concepts
- **The Nervous System**: All institutional activity flows through the [[Event Bus Engine]].
- **Overnight Processing**: Batch jobs that run every night to prepare the school for the next day. See [[Background Job Engine]].
- **Event-Driven [[Agents]]**: Continuous, stateful [[Agents]] that respond to new data in real-time.
- **Workflows**: Multi-step, time-anchored processes (trips, fee cycles, exams) driven by state machines.
- **Daily Rhythms**: Adapting behavior to school-level and persona-specific timing profiles.

## Overnight Jobs
Every night, the system performs critical calculations:
- [[Curriculum Clock]] updates (pace, risk, status).
- Student-level intelligence updates (mastery states, gap maps).
- Fee and event lifecycle advancements.
- Escalation and alert generation.
- Preparation of morning briefs for all [[Person Node|personas]].

## Runtime Guarantees
- **No Silent Data Loss**: Every event is recorded.
- **Graceful Degradation**: Tasks are queued rather than dropped under load.
- **Idempotency**: Retrying actions does not cause duplicate notifications.
- **Observability**: Extensive logging and metrics for system monitoring.

---
Parent Document: [[MOC]]
Related: [[Intelligence Topology]], [[Governance]]
