# **12\. Background Job Engine**

The Background Job Engine handles all asynchronous, scheduled, and triggered background processing in Mintrix. It is the operational nervous system that keeps data fresh, policies evaluated, notifications sent, and embeddings indexed — all without blocking user-facing requests.

Technology selection: BullMQ (Redis-backed) is the recommended job queue for Phase 1–2. It provides persistent job storage (jobs survive Redis restarts via AOF), priority queues, job scheduling (cron), dead-letter queues, and excellent TypeScript support. At Phase 3+ scale (> 500 schools), consider splitting high-volume queues to dedicated worker instances.

## **12.1 Queue Architecture**

| Queue Name | Concurrency | Job Types |
| :---- | :---- | :---- |
| event_processing | 10 workers | Context enrichment, policy evaluation, signal generation for all new events |
| erp_sync | 3 workers | Scheduled ERP data pulls, delta detection, event generation from ERP changes |
| ai_requests | 5 workers | AI tutoring queries, copilot requests, admin assistant queries |
| embedding_generation | 2 workers | Textbook chunk embedding, incremental re-embedding on textbook updates |
| notifications | 5 workers | SMS, WhatsApp, email, push notification dispatch |
| analytics | 2 workers | Signal aggregation, risk metric refresh, weekly report generation |
| maintenance | 1 worker | Database partition creation, old event archival, session cleanup, index maintenance |
| scheduled_policies | 2 workers | Time-based policy checks (e.g. daily fee overdue scan, nightly risk metric refresh) |

## **12.2 Critical Scheduled Jobs**

| Job | Schedule | What It Does |
| :---- | :---- | :---- |
| daily_attendance_policy_scan | Daily at 4:00 PM school-local-time | Scans all students for attendance threshold policies (consecutive absence, cumulative rate) |
| fee_overdue_scan | Daily at 6:00 AM | Queries all unpaid invoices past due date, generates fee.overdue events for newly overdue invoices |
| compliance_document_expiry_scan | Daily at 7:00 AM | Checks all compliance documents for upcoming expiry, generates compliance.document.expiring events |
| risk_metrics_refresh | Nightly at 2:00 AM | Refreshes MATERIALIZED VIEW student_risk_metrics for all active schools |
| erp_sync_{school_id} | Configurable per school (default: every 30 min) | Polls ERP connector for changes since last sync timestamp |
| monthly_partition_create | 1st of every month at 00:00 UTC | Creates next month's event table partition |
| session_cleanup | Daily at 3:00 AM | Deletes expired AI session turns older than 30 days |
| signal_escalation_check | Every 5 minutes | Checks all open critical signals for escalation window breach, triggers escalation actions |
| embedding_index_maintenance | Weekly on Sunday at 1:00 AM | Runs VACUUM ANALYZE on textbook_chunks table, rebuilds HNSW index if drift detected |
| weekly_school_summary | Monday at 7:00 AM school-local-time | Generates weekly signal summary for Principal role — delivered via notification |

## **12.3 Job Failure Handling**

```typescript
// BullMQ Job Configuration — standard defaults for Mintrix jobs
const defaultJobOptions = {
  attempts: 3,
  backoff: { type: 'exponential', delay: 2000 },  // 2s, 4s, 8s
  removeOnComplete: { count: 100, age: 86400 },   // keep last 100 or 24h
  removeOnFail: { count: 500 },                   // keep failed for investigation
};

// Critical jobs (ERP sync, signal escalation) override backoff:
const criticalJobOptions = {
  ...defaultJobOptions,
  attempts: 5,
  backoff: { type: 'exponential', delay: 1000 },  // faster retry
  priority: 1,                                     // higher priority queue
};
```

// Dead-letter monitoring:
// Jobs that exhaust all retry attempts are moved to failed queue.
// A monitoring job runs every hour and generates 'system_warning' signals
// for any failed jobs older than 1 hour in the critical queues.
// Engineering team is alerted via Slack/PagerDuty for critical queue failures.

---
Parent Document: [[Core Engines Overview]]
Related: [[Event Bus Engine]], [[System Operations]]
