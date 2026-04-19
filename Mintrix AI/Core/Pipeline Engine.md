# Pipeline Engine

The Pipeline Engine provides the operational logic for every department in Mintrix. Without pipelines, departments are just folders. It is built upon the [[Activity Definition Engine]] and the [[Resolution Engine]].

## What is a Pipeline?
A pipeline is a stateful, multi-stage workflow where each stage has:
- **Entry Condition:** Requirements to move into the stage.
- **Allowed Actions:** Defined in the [[Activity Definition Engine]].
- **Auto Actions:** Tasks that trigger automatically on entry.
- **Exit Conditions:** One or more requirements to move to the next stage.
- **SLA:** A time threshold after which the system generates an escalation signal.

## Core Schema
- **Pipeline Definition:** Scoped to a department and entity type (e.g., 'Admission Pipeline').
- **Pipeline Stage:** The individual step in the workflow (e.g., 'Document Verification').
- **Pipeline Instance:** The specific entity moving through the pipeline (e.g., a specific applicant).

## Workflow as a State Machine
Pipeline stages are state machines, not just forms. They enforce institutional order by ensuring required fields are filled, approvals are captured, and transitions only occur when valid. Resolution of signals is managed by the [[Resolution Engine]].

---
Parent Document: [[MOC]]
Source: `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
