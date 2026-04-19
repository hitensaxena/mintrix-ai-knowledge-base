# **16\. Engine Interdependency Map & Interface Contracts**

## **16.1 Full System Dependency Graph**

```mermaid
graph TD
    ADE[Activity Definition Engine] -- produces: MintrixEvent --> EB[Event Bus]
    ERP[ERP Integration Engine] -- feeds events --> EB
    EB -- RT push --> RTE[Real-Time Engine]
    EB -- event stream --> CEE[Context Enrichment Engine]
    EB -- event stream --> AS[Analytics Sink]
    CEE -- produces: EnrichedEvent --> PE[Policy Engine]
    PE -- produces: PolicyOutcome[] --> SGE[Signal Generation Engine]
    SGE --> RE[Resolution Engine]
    SGE --> NE[Notification Engine]
    SGE -- lightweight events --> RTE
    SGE --> ACP[AI Context Provider]
    ACP --> AOE[AI Orchestration Engine]
    AOE <--> RKE[RAG Knowledge Engine]
    SOE[School Onboarding Engine] -- configures --> ADE
    SOE -- configures --> PE
    SOE -- configures --> CEE
    BJE[Background Job Engine] -- drives --> ERP
    BJE -- drives --> EB
    BJE -- drives --> PE
```

## **16.2 Interface Contracts Summary**

| From Engine | To Engine | Data Contract |
| :---- | :---- | :---- |
| [[Activity Definition Engine]] | [[Event Bus Engine]] | MintrixEvent (fully formed, schema-validated, idempotency_key set) |
| [[ERP Integration Engine]] | [[Event Bus Engine]] | MintrixEvent with source='erp_sync', erp_record_id in payload |
| [[Event Bus Engine]] | [[Context Enrichment Engine]] | MintrixEvent (from persistence layer — guaranteed durable) |
| [[Context Enrichment Engine]] | [[Policy Engine]] | EnrichedEvent (raw event + context bundle — may have partial context) |
| [[Policy Engine]] | [[Signal Generation Engine]] | PolicyOutcome[] (triggered_policy_id, severity, actions[]) |
| [[Signal Generation Engine]] | [[Resolution Engine]] | Signal (fully formed with resolution_options and audit trail initialized) |
| [[Signal Generation Engine]] | [[Notification & Communication Engine]] | NotificationTrigger (template_id, target_spec, data, priority) |
| [[Signal Generation Engine]] | [[Real-Time Engine]] | SignalEvent (lightweight: signal_id, type, severity, school_id) |
| [[RAG Knowledge Engine]] | [[AI Orchestration Engine]] | KnowledgeChunk[] (content, metadata, similarity_score) |
| [[School Onboarding Engine]] | All Engines | SchoolConfig (activates and parameterizes each engine for new school) |

---
Parent Document: [[Core Engines Overview]]
