# Escalation Chains

**Escalation Chains** are structured paths in Mintrix AI for resolving issues that cross specific time or severity thresholds (e.g., fee defaults, repeated absences, academic risk).

## Structure
An Escalation Chain node defines:
- **Trigger Conditions**: What starts the escalation (e.g., N days unpaid).
- **Stages**: The sequence of responsible roles (Teacher → HOD → Principal → Chain Owner).
- **Time Thresholds**: How long the system waits at each stage before moving to the next.
- **Default Actions**: Recommendations or autonomous acts at each stage.

## Runtime Behavior
1. The [[Intelligence Topology]] detects triggers and stage transitions.
2. The Orchestrator Agent coordinates actions and handoffs between roles.
3. [[Autonomy]] policies decide if the system acts automatically or recommends a human decision.
4. Screen surfaces present the current escalation state to the relevant personas.

Escalation chains ensure serious issues are handled predictably without relying on individual memory.

---
Parent Document: [[Policy and Governance]]
Related: [[System Operations]]
