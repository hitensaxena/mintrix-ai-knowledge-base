# **2\. Event Bus Engine**

The Event Bus is the central nervous system of Mintrix. Every institutional activity — a teacher marking attendance, a fee payment being received, a student being admitted, a bus route changing — enters the Mintrix processing pipeline through the Event Bus. Nothing in the Mintrix backend should communicate state changes through synchronous direct API calls between modules. All state changes are expressed as events.

This architectural decision has profound implications for system reliability, auditability, scalability, and AI integration. The Event Bus is not a simple message queue — it is a structured, typed, schematized institutional event ledger that persists indefinitely and drives the intelligence layer.

## **2.1 Architectural Role**

┌──────────────────────────────────────────────────────────────────────┐

│                        EVENT BUS POSITION                            │

│                                                                      │

│  [Activity Producers]                                                │

│    Teacher App  │  Admin Web  │  ERP Sync  │  System Scheduled      │

│         │              │            │              │                 │

│         └──────────────┴────────────┴──────────────┘                │

│                              │                                       │

│                    ┌─────────▼──────────┐                           │

│                    │    EVENT BUS        │ ← immutable append log   │

│                    │  (PostgreSQL +       │                          │

│                    │   Redis Pub/Sub)     │                          │

│                    └─────────┬──────────┘                           │

│                              │                                       │

│           ┌──────────────────┼──────────────────┐                   │

│           │                  │                  │                   │

│  [Context Enricher]  [ERP Write-back]  [Analytics Sink]             │

│           │                                                          │

│  [Policy Engine]                                                     │

│           │                                                          │

│  [Signal Generator]                                                  │

│           │                                                          │

│  [AI Context Provider]   [Notification Dispatcher]                  │

└──────────────────────────────────────────────────────────────────────┘

## **2.2 Event Schema — The Canonical Event Object**

Every event flowing through the Mintrix Event Bus must conform to the canonical Event schema. This schema is versioned and immutable — once an event is written, it cannot be modified. Only new corrective events can be appended.

```typescript
// Canonical Mintrix Event Schema (TypeScript)
interface MintrixEvent {
  // ── Identity ──────────────────────────────────────────────────────
  id:             string;          // UUID v4 — globally unique
  schema_version: string;          // e.g. '1.0.0' — event schema version

  // ── Tenant & Time ─────────────────────────────────────────────────
  school_id:      string;          // UUID — tenant identifier (RLS key)
  academic_year:  string;          // e.g. '2025-26' — year context
  occurred_at:    string;          // ISO-8601 — WHEN the action happened
  received_at:    string;          // ISO-8601 — WHEN bus received it

  // ── Classification ────────────────────────────────────────────────
  event_type:     string;          // e.g. 'student.attendance.absent'
  domain:         EventDomain;     // enum: academic|finance|lifecycle|...
  category:       string;          // e.g. 'attendance'
  source:         EventSource;     // enum: teacher_app|admin_web|erp_sync|...
  priority:       EventPriority;   // enum: low|normal|high|critical

  // ── Actors & Subjects ─────────────────────────────────────────────
  actor: {
    id:   string;                  // who performed the action
    type: ActorType;               // enum: teacher|admin|system|parent|student
    role: string;                  // specific role
  };
  subject: {
    id:   string;                  // entity the event is about
    type: SubjectType;             // enum: student|teacher|section|fee|...
    ref:  string | null;           // human-readable ref (e.g. roll number)
  };

  // ── Domain Payload ────────────────────────────────────────────────
  payload:        Record<string, unknown>; // typed per event_type

  // ── Lineage ───────────────────────────────────────────────────────
  correlation_id: string | null;   // ties related events together
  causation_id:   string | null;   // UUID of event that caused this one
  idempotency_key:string;          // prevents duplicate processing
}
```

## **2.3 Event Type Taxonomy**

Event types follow a structured three-part dotted naming convention: domain.category.action. This naming is not cosmetic — the Policy Engine uses dot-pattern matching to subscribe policies to event types without full-string matching.

| Domain | Category | Action Examples | Full Event Type Example |
| :---- | :---- | :---- | :---- |
| academic | attendance | marked, absent, late, excused | academic.attendance.absent |
| academic | assignment | published, submitted, graded, overdue | academic.assignment.overdue |
| academic | syllabus | topic_completed, chapter_closed, behind_schedule | academic.syllabus.behind_schedule |
| academic | exam | scheduled, room_assigned, result_uploaded | academic.exam.scheduled |
| finance | fee | invoiced, paid, partial, overdue, waived | finance.fee.overdue |
| finance | payroll | processed, deduction_applied, disbursed | finance.payroll.processed |
| lifecycle | admission | applied, docs_verified, approved, enrolled | lifecycle.admission.applied |
| lifecycle | student | enrolled, transferred_in, withdrawn, graduated | lifecycle.student.withdrawn |
| hr | leave | requested, approved, rejected, cancelled | hr.leave.requested |
| hr | substitution | required, assigned, declined, completed | hr.substitution.required |
| logistics | transport | route_changed, bus_delayed, boarding_missed | logistics.transport.bus_delayed |
| logistics | lab | booked, occupied, incident_reported | logistics.lab.incident_reported |
| compliance | document | uploaded, verified, expiring, expired | compliance.document.expiring |
| compliance | inspection | scheduled, preparation_started, completed | compliance.inspection.scheduled |
| events | trip | created, consent_sent, payment_collected, executed | events.trip.consent_sent |
| communication | notice | published, delivered, acknowledged, unread | communication.notice.unread |

## **2.4 Event Bus Implementation — Dual-Layer Architecture**

The Mintrix Event Bus uses a two-layer architecture: a durable persistence layer (PostgreSQL) and a fast broadcast layer (Redis Pub/Sub). This combination provides both the auditability of a persistent event log and the low-latency delivery needed for real-time features.

### **Layer 1: PostgreSQL Persistence Layer**

```sql
-- Mintrix Events table (partitioned by school_id range + created monthly)
CREATE TABLE events (
  id               UUID        NOT NULL DEFAULT gen_random_uuid(),
  schema_version   VARCHAR(10) NOT NULL DEFAULT '1.0.0',
  school_id        UUID        NOT NULL,
  academic_year    VARCHAR(10) NOT NULL,
  event_type       VARCHAR(120) NOT NULL,
  domain           VARCHAR(30) NOT NULL,
  category         VARCHAR(50) NOT NULL,
  source           VARCHAR(40) NOT NULL,
  priority         VARCHAR(20) NOT NULL DEFAULT 'normal',
  actor_id         UUID,
  actor_type       VARCHAR(30),
  subject_id       UUID,
  subject_type     VARCHAR(40),
  subject_ref      VARCHAR(100),
  payload          JSONB       NOT NULL DEFAULT '{}',
  correlation_id   UUID,
  causation_id     UUID,
  idempotency_key  VARCHAR(200) UNIQUE,
  occurred_at      TIMESTAMPTZ NOT NULL,
  received_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  processed        BOOLEAN     NOT NULL DEFAULT FALSE,
  processing_error TEXT,
  PRIMARY KEY (id, received_at)  -- partition key must be in PK
) PARTITION BY RANGE (received_at);

-- Monthly partitions (auto-created by partition management job)
CREATE TABLE events_2025_01 PARTITION OF events
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

-- Critical indexes for efficient consumer queries
CREATE INDEX idx_events_school_type    ON events (school_id, event_type, received_at DESC);
CREATE INDEX idx_events_subject        ON events (school_id, subject_type, subject_id);
CREATE INDEX idx_events_correlation    ON events (correlation_id) WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_events_unprocessed    ON events (received_at) WHERE processed = FALSE;

-- RLS Policy (tenant isolation — INVARIANT)
ALTER TABLE events ENABLE ROW LEVEL SECURITY;
CREATE POLICY events_school_isolation ON events
  USING (school_id = current_setting('app.current_school_id')::uuid);
```

### **Layer 2: Redis Pub/Sub Broadcast Layer**

After an event is persisted to PostgreSQL, it is published to a Redis channel for immediate consumption by running subscribers. This delivers sub-100ms latency for real-time features without sacrificing the durability of the PostgreSQL record.

```typescript
// Event Bus Publisher — TypeScript
class EventBus {
  async publish(event: MintrixEvent): Promise<void> {
    // 1. Validate against JSON Schema registry
    await this.validator.validate(event);

    // 2. Check idempotency — reject duplicate events
    const exists = await this.db.exists(
      'events', { idempotency_key: event.idempotency_key }
    );
    if (exists) return; // silently skip duplicate

    // 3. Persist to PostgreSQL (durable store) — MUST succeed before Redis
    await this.db.insert('events', event);

    // 4. Broadcast to Redis (fast delivery) — failure here is recoverable
    const channel = `events:${event.school_id}:${event.domain}`;
    await this.redis.publish(channel, JSON.stringify({
      event_id: event.id,
      event_type: event.event_type,
      school_id: event.school_id,
      priority: event.priority
    }));

    // 5. If priority is 'critical', also add to urgent processing queue
    if (event.priority === 'critical') {
      await this.queue.addToFront('event_processing', { event_id: event.id });
    }
  }
}
```

## **2.5 Event Consumers — Subscription Model**

Each engine downstream of the Event Bus subscribes to specific event type patterns. Subscription happens through two mechanisms depending on the consumer type:

| Consumer | Subscription Mechanism | Subscribed Event Patterns |
| :---- | :---- | :---- |
| [[Context Enrichment Engine]] | BullMQ job queue — all events | *.*.* (all domains — enriches everything before policy eval) |
| [[Policy Engine]] | BullMQ job queue — pattern-matched | Subscribes to patterns per loaded policy set (e.g. academic.attendance.*) |
| Analytics Sink | Redis Pub/Sub — async | All events — writes to analytics warehouse asynchronously |
| Real-Time Dashboard | Redis Pub/Sub — per-school channels | school:{id}:* — pushes live updates to connected clients |
| ERP Write-back | BullMQ job queue — specific types | finance.fee.*, lifecycle.student.* — syncs back to ERP as needed |
| AI Context Cache | BullMQ job queue — selective | academic.attendance.*, academic.assignment.*, academic.syllabus.* |
| Notification Dispatcher | Signal events only | signal.generated, signal.escalated — triggers outbound comms |

| ⬡ INVARIANT: Write-Before-Broadcast The PostgreSQL write MUST complete before the Redis broadcast is sent. If Redis broadcast fails, the event is NOT lost — a background poller picks up unprocessed events from PostgreSQL and re-broadcasts them. Under no circumstance should an event be broadcast on Redis without a corresponding PostgreSQL record. |
| :---- |

## **2.6 Event Bus — Failure Recovery**

The Event Bus must handle three distinct failure scenarios gracefully:

### **Scenario 1: Redis Unavailable**

Events continue to be written to PostgreSQL. A background recovery poller (runs every 5 seconds) queries for events where processed = FALSE and received_at < now() - interval '30 seconds', then attempts Redis broadcast. When Redis recovers, all queued events are delivered in received_at order.

### **Scenario 2: Consumer Processing Failure**

BullMQ provides automatic retry with exponential backoff. Failed jobs are moved to a dead-letter queue after 3 retries. Dead-letter events are surfaced as system alerts to the engineering team and can be manually replayed after investigation.

### **Scenario 3: Duplicate Event (Network Retry)**

The idempotency_key field on every event prevents duplicates. The key is composed as: school_id + source_system + source_entity_id + action + timestamp_minute. This allows near-simultaneous duplicate submissions (e.g. two network retries within the same minute) to be deduplicated.

## **2.7 Event Bus — School Onboarding Configuration**

When a new school is onboarded, the Event Bus requires the following school-level configuration to be registered:

```typescript
// School Event Bus Configuration (set during onboarding)
interface SchoolEventConfig {
  school_id:          string;
  enabled_domains:    EventDomain[];   // which operational domains are active
  erp_source_id:      string | null;   // ERP system identifier if connected
  event_retention_days: number;        // default: 1825 (5 years)
  realtime_channels:  string[];        // Redis channel subscriptions for this school
  priority_overrides: {               // school can escalate specific event priorities
    event_type: string;
    override_priority: EventPriority;
  }[];
}
```

---
Parent Document: [[Core Engines Overview]]
