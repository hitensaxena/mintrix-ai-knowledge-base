# Knowledge Graph Engine

The **Knowledge Graph Engine** is responsible for answering structural and relational questions over the school graph defined in the [[Structural Core]].

## Responsibilities
- Maintains an up-to-date representation of who is connected to whom.
- Links curriculum entities to classes and assessments.
- Maps fees, events, and communications to people.
- Connects policy nodes (roles, permissions) to the rest of the system.

## Typical Queries
- "Show all students in 9A with at least one assessment result below 40% in any chapter of Algebra."
- "For this student, list all teachers who currently teach them, by subject."
- "Given this trip event, which teaching periods are impacted?"

## Derived Views
The engine is the anchor for derived views like "topic mastery for a student". Even if calculations happen elsewhere, the result is attached here to ensure all agents share the same truth.

---
Parent Document: [[Intelligence Topology]]
Related: [[Structural Core]], [[School as a Graph]]
