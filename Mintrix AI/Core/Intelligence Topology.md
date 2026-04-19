# Intelligence Topology

The **Intelligence Topology** describes how Mintrix AI "thinks" on top of the [[Structural Core]]. It consists of three cooperating engines that provide proactive, context-aware behavior.

## The Three Engines
1. **[[Knowledge Graph Engine]]**: Understands entities and relationships. Answers "What is true and how is it connected?".
2. **[[Temporal Engine]]**: Understands evolution in time. Answers "When did it happen, and how much time is left?".
3. **[[Behavioral Model]]**: Understands school-specific patterns. Answers "How does this specific school actually behave?".

## Architectural Guarantees
- **Consistency**: Relationships reflect the true, current state of the school.
- **Traceability**: Derived state (like "at-risk" flags) can be traced back to specific nodes and edges.
- **Composability**: Agents can compose queries in terms of graph concepts without knowing low-level database details.

## Integration
Agents (such as the [[Teacher]] or [[Parent]] Agent) combine answers from these three engines to decide on actions or recommendations.

---
Parent Document: [[MOC]]
Related Documents: [[Structural Core]], [[Governance]]
