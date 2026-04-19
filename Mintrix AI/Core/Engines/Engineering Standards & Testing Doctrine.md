# **17\. Engineering Standards & Testing Doctrine**

Every engine described in this document must be implemented and tested to the standards defined in this section. These are not aspirational guidelines — they are engineering requirements. A pull request that ships a new engine feature without the required test coverage must not be merged.

## **17.1 Required Test Coverage Per Engine**

| Engine | Minimum Coverage | Mandatory Test Scenarios |
| :---- | :---- | :---- |
| [[Event Bus Engine]] | 95% | Idempotency enforcement, dual-layer write ordering, Redis failure recovery, schema validation rejection, RLS isolation |
| [[Activity Definition Engine]] | 90% | Schema validation success/failure, authorization rejection, constraint enforcement, all 14 built-in activity types |
| [[Context Enrichment Engine]] | 85% | Null context graceful degradation, cache hit/miss, enrichment correctness for each context loader |
| [[Policy Engine]] | 99% | All 20+ built-in policies with correct condition evaluation, compound conditions, deduplication window, false-positive prevention |
| [[Signal Generation Engine]] | 90% | Signal schema correctness, escalation rule triggers, dedup prevention, lifecycle state machine transitions |
| [[ERP Integration Engine]] | 85% | Delta detection accuracy, identity resolution confidence tiers, schema normalization for each connector |
| [[RAG Knowledge Engine]] | 80% | Ingestion pipeline for PDF/EPUB, retrieval precision at grade/chapter filter, hallucination guard triggers |
| [[AI Orchestration Engine]] | 80% | Context assembly correctness, model routing logic, conversation history loading, system prompt construction |
| [[School Onboarding Engine]] | 90% | Phase transition validation, board preset loading, escape hatch correctness, policy activation simulation |
| [[Notification & Communication Engine]] | 85% | Channel routing logic, DND rules, template rendering, delivery logging |

## **17.2 Non-Negotiable Engineering Invariants**

1.  **Event Bus writes to PostgreSQL BEFORE Redis broadcast.** This order must be enforced with a database transaction that wraps both operations.
2.  **Policy Engine NEVER makes network calls during condition evaluation.** All data required for evaluation must be present in the EnrichedEvent.
3.  **All database queries MUST operate with app.current_school_id set before execution.** RLS must be tested in integration tests with cross-tenant query attempts.
4.  **AI Orchestration Engine MUST NOT expose school B's data to school A's users** — session IDs must be scoped to school_id in the memory store.
5.  **Notification Engine MUST log every dispatch attempt (success or failure)** to the notification_log table before any retry logic executes.
6.  **ERP Integration Engine MUST NOT write to the ERP's primary data tables** without explicit write-back configuration being active for the school.
7.  **Background Job Engine MUST drain the 'notifications' queue before 'analytics' queue on startup** — user-facing communication is higher priority than analytics.

---
Parent Document: [[Core Engines Overview]]
Related: [[Governance]]
