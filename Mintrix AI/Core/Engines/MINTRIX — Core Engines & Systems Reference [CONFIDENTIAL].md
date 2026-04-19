**MINTRIX**

**Core Engines, Systems & Subsystems**

*Detailed Internal Architecture Reference — Event Bus · Policy Engine · Context Engine*

*School Onboarding · Configuration · Integration · Runtime Behaviour*

| CONFIDENTIAL — INTERNAL ENGINEERING REFERENCE For: Technical Co-Founders · Backend Architects · AI Engineers · Product Engineers Version 1.0   |   Mintrix AI Internal Engineering |
| :---: |

# **Table of Contents**

# **1\. Document Purpose & Engineering Reading Guide**

This document is the internal engineering reference for the core computational engines and institutional subsystems that power Mintrix. It is distinct from the broader architecture document — where that document covers the what and why of Mintrix, this document covers the precise how of each internal engine, from database schema to runtime execution sequence.

Every engineer joining the Mintrix founding team must treat this document as their primary orientation resource. The system cannot be built correctly unless its engines are understood correctly, because the boundaries, contracts, and data flows between engines are the product's most critical design decisions.

## **1.1 Engines Covered in This Document**

| Engine / System | Primary Role | First Defined In Section |
| :---- | :---- | :---- |
| Event Bus | Asynchronous event transport and routing between all system components | Section 2 |
| Activity Definition Engine | Schema registry and validation layer for all institutional activities | Section 3 |
| Context Enrichment Engine | Loads institutional context onto raw events before policy evaluation | Section 4 |
| Policy Engine | Evaluates enriched events against institutional rule library | Section 5 |
| Signal Generation Engine | Produces typed, actionable signals from policy outcomes | Section 6 |
| Resolution Engine | Manages signal lifecycle, resolution paths, and audit trail | Section 7 |
| ERP Integration Engine | Bi-directional sync between external ERPs and Mintrix event bus | Section 8 |
| RAG Knowledge Engine | Textbook ingestion, embedding, retrieval for AI academic features | Section 9 |
| AI Orchestration Engine | Context assembly, prompt construction, LLM routing for all AI features | Section 10 |
| School Onboarding Engine | Configuration capture, board template application, initial data seeding | Section 11 |
| Background Job Engine | Scheduled and triggered background task execution infrastructure | Section 12 |
| Real-Time Engine | WebSocket and SSE infrastructure for live dashboards and notifications | Section 13 |
| Notification & Communication Engine | Multi-channel outbound communication (push, SMS, WhatsApp, email) | Section 14 |

## **1.2 How to Use This Document**

* Engineers building a specific engine should read its section completely before writing code, then read the sections for all engines it interfaces with

* The data flow diagrams in each section show input contracts and output contracts — these are non-negotiable interfaces between engines

* Wherever the phrase 'INVARIANT' appears, the stated property must never be violated regardless of performance or convenience pressures

* Code examples are pseudo-TypeScript — not production code, but precise enough to guide implementation without ambiguity

| EVENT BUS ENGINE *The Nervous System of Mintrix — All Institutional Activity Flows Through Here* |
| :---: |

# **2\. Event Bus Engine**

The Event Bus is the central nervous system of Mintrix. Every institutional activity — a teacher marking attendance, a fee payment being received, a student being admitted, a bus route changing — enters the Mintrix processing pipeline through the Event Bus. Nothing in the Mintrix backend should communicate state changes through synchronous direct API calls between modules. All state changes are expressed as events.

This architectural decision has profound implications for system reliability, auditability, scalability, and AI integration. The Event Bus is not a simple message queue — it is a structured, typed, schematized institutional event ledger that persists indefinitely and drives the intelligence layer.

## **2.1 Architectural Role**

┌──────────────────────────────────────────────────────────────────────┐

│                        EVENT BUS POSITION                            │

│                                                                      │

│  \[Activity Producers\]                                                │

│    Teacher App  │  Admin Web  │  ERP Sync  │  System Scheduled      │

│         │              │            │              │                 │

│         └──────────────┴────────────┴──────────────┘                │

│                              │                                       │

│                    ┌─────────▼──────────┐                           │

│                    │    EVENT BUS        │ ← immutable append log   │

│                    │  (PostgreSQL \+       │                          │

│                    │   Redis Pub/Sub)     │                          │

│                    └─────────┬──────────┘                           │

│                              │                                       │

│           ┌──────────────────┼──────────────────┐                   │

│           │                  │                  │                   │

│  \[Context Enricher\]  \[ERP Write-back\]  \[Analytics Sink\]             │

│           │                                                          │

│  \[Policy Engine\]                                                     │

│           │                                                          │

│  \[Signal Generator\]                                                  │

│           │                                                          │

│  \[AI Context Provider\]   \[Notification Dispatcher\]                  │

└──────────────────────────────────────────────────────────────────────┘

## **2.2 Event Schema — The Canonical Event Object**

Every event flowing through the Mintrix Event Bus must conform to the canonical Event schema. This schema is versioned and immutable — once an event is written, it cannot be modified. Only new corrective events can be appended.

// Canonical Mintrix Event Schema (TypeScript)

interface MintrixEvent {

  // ── Identity ──────────────────────────────────────────────────────

  id:             string;          // UUID v4 — globally unique

  schema\_version: string;          // e.g. '1.0.0' — event schema version

  // ── Tenant & Time ─────────────────────────────────────────────────

  school\_id:      string;          // UUID — tenant identifier (RLS key)

  academic\_year:  string;          // e.g. '2025-26' — year context

  occurred\_at:    string;          // ISO-8601 — WHEN the action happened

  received\_at:    string;          // ISO-8601 — WHEN bus received it

  // ── Classification ────────────────────────────────────────────────

  event\_type:     string;          // e.g. 'student.attendance.absent'

  domain:         EventDomain;     // enum: academic|finance|lifecycle|...

  category:       string;          // e.g. 'attendance'

  source:         EventSource;     // enum: teacher\_app|admin\_web|erp\_sync|...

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

  payload:        Record\<string, unknown\>; // typed per event\_type

  // ── Lineage ───────────────────────────────────────────────────────

  correlation\_id: string | null;   // ties related events together

  causation\_id:   string | null;   // UUID of event that caused this one

  idempotency\_key:string;          // prevents duplicate processing

}

## **2.3 Event Type Taxonomy**

Event types follow a structured three-part dotted naming convention: domain.category.action. This naming is not cosmetic — the Policy Engine uses dot-pattern matching to subscribe policies to event types without full-string matching.

| Domain | Category | Action Examples | Full Event Type Example |
| :---- | :---- | :---- | :---- |
| academic | attendance | marked, absent, late, excused | academic.attendance.absent |
| academic | assignment | published, submitted, graded, overdue | academic.assignment.overdue |
| academic | syllabus | topic\_completed, chapter\_closed, behind\_schedule | academic.syllabus.behind\_schedule |
| academic | exam | scheduled, room\_assigned, result\_uploaded | academic.exam.scheduled |
| finance | fee | invoiced, paid, partial, overdue, waived | finance.fee.overdue |
| finance | payroll | processed, deduction\_applied, disbursed | finance.payroll.processed |
| lifecycle | admission | applied, docs\_verified, approved, enrolled | lifecycle.admission.applied |
| lifecycle | student | enrolled, transferred\_in, withdrawn, graduated | lifecycle.student.withdrawn |
| hr | leave | requested, approved, rejected, cancelled | hr.leave.requested |
| hr | substitution | required, assigned, declined, completed | hr.substitution.required |
| logistics | transport | route\_changed, bus\_delayed, boarding\_missed | logistics.transport.bus\_delayed |
| logistics | lab | booked, occupied, incident\_reported | logistics.lab.incident\_reported |
| compliance | document | uploaded, verified, expiring, expired | compliance.document.expiring |
| compliance | inspection | scheduled, preparation\_started, completed | compliance.inspection.scheduled |
| events | trip | created, consent\_sent, payment\_collected, executed | events.trip.consent\_sent |
| communication | notice | published, delivered, acknowledged, unread | communication.notice.unread |

## **2.4 Event Bus Implementation — Dual-Layer Architecture**

The Mintrix Event Bus uses a two-layer architecture: a durable persistence layer (PostgreSQL) and a fast broadcast layer (Redis Pub/Sub). This combination provides both the auditability of a persistent event log and the low-latency delivery needed for real-time features.

### **Layer 1: PostgreSQL Persistence Layer**

\-- Mintrix Events table (partitioned by school\_id range \+ created monthly)

CREATE TABLE events (

  id               UUID        NOT NULL DEFAULT gen\_random\_uuid(),

  schema\_version   VARCHAR(10) NOT NULL DEFAULT '1.0.0',

  school\_id        UUID        NOT NULL,

  academic\_year    VARCHAR(10) NOT NULL,

  event\_type       VARCHAR(120) NOT NULL,

  domain           VARCHAR(30) NOT NULL,

  category         VARCHAR(50) NOT NULL,

  source           VARCHAR(40) NOT NULL,

  priority         VARCHAR(20) NOT NULL DEFAULT 'normal',

  actor\_id         UUID,

  actor\_type       VARCHAR(30),

  subject\_id       UUID,

  subject\_type     VARCHAR(40),

  subject\_ref      VARCHAR(100),

  payload          JSONB       NOT NULL DEFAULT '{}',

  correlation\_id   UUID,

  causation\_id     UUID,

  idempotency\_key  VARCHAR(200) UNIQUE,

  occurred\_at      TIMESTAMPTZ NOT NULL,

  received\_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

  processed        BOOLEAN     NOT NULL DEFAULT FALSE,

  processing\_error TEXT,

  PRIMARY KEY (id, received\_at)  \-- partition key must be in PK

) PARTITION BY RANGE (received\_at);

\-- Monthly partitions (auto-created by partition management job)

CREATE TABLE events\_2025\_01 PARTITION OF events

  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

\-- Critical indexes for efficient consumer queries

CREATE INDEX idx\_events\_school\_type    ON events (school\_id, event\_type, received\_at DESC);

CREATE INDEX idx\_events\_subject        ON events (school\_id, subject\_type, subject\_id);

CREATE INDEX idx\_events\_correlation    ON events (correlation\_id) WHERE correlation\_id IS NOT NULL;

CREATE INDEX idx\_events\_unprocessed    ON events (received\_at) WHERE processed \= FALSE;

\-- RLS Policy (tenant isolation — INVARIANT)

ALTER TABLE events ENABLE ROW LEVEL SECURITY;

CREATE POLICY events\_school\_isolation ON events

  USING (school\_id \= current\_setting('app.current\_school\_id')::uuid);

### **Layer 2: Redis Pub/Sub Broadcast Layer**

After an event is persisted to PostgreSQL, it is published to a Redis channel for immediate consumption by running subscribers. This delivers sub-100ms latency for real-time features without sacrificing the durability of the PostgreSQL record.

// Event Bus Publisher — TypeScript

class EventBus {

  async publish(event: MintrixEvent): Promise\<void\> {

    // 1\. Validate against JSON Schema registry

    await this.validator.validate(event);

    // 2\. Check idempotency — reject duplicate events

    const exists \= await this.db.exists(

      'events', { idempotency\_key: event.idempotency\_key }

    );

    if (exists) return; // silently skip duplicate

    // 3\. Persist to PostgreSQL (durable store) — MUST succeed before Redis

    await this.db.insert('events', event);

    // 4\. Broadcast to Redis (fast delivery) — failure here is recoverable

    const channel \= \`events:${event.school\_id}:${event.domain}\`;

    await this.redis.publish(channel, JSON.stringify({

      event\_id: event.id,

      event\_type: event.event\_type,

      school\_id: event.school\_id,

      priority: event.priority

    }));

    // 5\. If priority is 'critical', also add to urgent processing queue

    if (event.priority \=== 'critical') {

      await this.queue.addToFront('event\_processing', { event\_id: event.id });

    }

  }

}

## **2.5 Event Consumers — Subscription Model**

Each engine downstream of the Event Bus subscribes to specific event type patterns. Subscription happens through two mechanisms depending on the consumer type:

| Consumer | Subscription Mechanism | Subscribed Event Patterns |
| :---- | :---- | :---- |
| Context Enrichment Engine | BullMQ job queue — all events | \*.\*.\* (all domains — enriches everything before policy eval) |
| Policy Engine | BullMQ job queue — pattern-matched | Subscribes to patterns per loaded policy set (e.g. academic.attendance.\*) |
| Analytics Sink | Redis Pub/Sub — async | All events — writes to analytics warehouse asynchronously |
| Real-Time Dashboard | Redis Pub/Sub — per-school channels | school:{id}:\* — pushes live updates to connected clients |
| ERP Write-back | BullMQ job queue — specific types | finance.fee.\*, lifecycle.student.\* — syncs back to ERP as needed |
| AI Context Cache | BullMQ job queue — selective | academic.attendance.\*, academic.assignment.\*, academic.syllabus.\* |
| Notification Dispatcher | Signal events only | signal.generated, signal.escalated — triggers outbound comms |

| ⬡ INVARIANT: Write-Before-Broadcast The PostgreSQL write MUST complete before the Redis broadcast is sent. If Redis broadcast fails, the event is NOT lost — a background poller picks up unprocessed events from PostgreSQL and re-broadcasts them. Under no circumstance should an event be broadcast on Redis without a corresponding PostgreSQL record. |
| :---- |

## **2.6 Event Bus — Failure Recovery**

The Event Bus must handle three distinct failure scenarios gracefully:

### **Scenario 1: Redis Unavailable**

Events continue to be written to PostgreSQL. A background recovery poller (runs every 5 seconds) queries for events where processed \= FALSE and received\_at \< now() \- interval '30 seconds', then attempts Redis broadcast. When Redis recovers, all queued events are delivered in received\_at order.

### **Scenario 2: Consumer Processing Failure**

BullMQ provides automatic retry with exponential backoff. Failed jobs are moved to a dead-letter queue after 3 retries. Dead-letter events are surfaced as system alerts to the engineering team and can be manually replayed after investigation.

### **Scenario 3: Duplicate Event (Network Retry)**

The idempotency\_key field on every event prevents duplicates. The key is composed as: school\_id \+ source\_system \+ source\_entity\_id \+ action \+ timestamp\_minute. This allows near-simultaneous duplicate submissions (e.g. two network retries within the same minute) to be deduplicated.

## **2.7 Event Bus — School Onboarding Configuration**

When a new school is onboarded, the Event Bus requires the following school-level configuration to be registered:

// School Event Bus Configuration (set during onboarding)

interface SchoolEventConfig {

  school\_id:          string;

  enabled\_domains:    EventDomain\[\];   // which operational domains are active

  erp\_source\_id:      string | null;   // ERP system identifier if connected

  event\_retention\_days: number;        // default: 1825 (5 years)

  realtime\_channels:  string\[\];        // Redis channel subscriptions for this school

  priority\_overrides: {               // school can escalate specific event priorities

    event\_type: string;

    override\_priority: EventPriority;

  }\[\];

}

| ACTIVITY DEFINITION ENGINE *The Schema Registry for All Institutional Actions* |
| :---: |

# **3\. Activity Definition Engine**

The Activity Definition Engine is the schema registry and validation layer for all institutional activities in Mintrix. It answers a fundamental question: what are the valid actions that can happen in a school, and what data must be captured with each action?

Without a well-designed Activity Definition Engine, the system degrades into an ERP — a collection of disconnected forms with no shared semantic layer. The Activity Definition Engine is what makes Mintrix an institutional intelligence platform rather than just another data entry system.

## **3.1 What Is an Activity?**

An Activity is a template definition for a class of institutional actions. It specifies: who can perform it, what data it captures, what event type it produces, and what UI it renders. Activities are not instances — they are schemas from which instances are created.

interface ActivityDefinition {

  activity\_type:   string;          // e.g. 'attendance.marking'

  display\_name:    string;

  domain:          EventDomain;

  category:        string;

  // Who can initiate this activity

  allowed\_roles:   UserRole\[\];      // e.g. \['teacher', 'admin'\]

  // What data schema this activity captures

  payload\_schema:  JSONSchema;      // JSON Schema v7

  // What event types this activity can produce

  produces\_events: string\[\];        // e.g. \['academic.attendance.marked', 'academic.attendance.absent'\]

  // UI rendering hints

  ui: {

    form\_type:      'inline' | 'modal' | 'bulk' | 'scan';

    render\_context: 'class\_view' | 'student\_view' | 'admin\_view';

    quick\_action:   boolean;        // show in quick-actions bar?

  };

  // Operational constraints

  constraints: {

    requires\_active\_session: boolean;

    time\_window\_minutes:     number | null;  // null \= no time limit

    requires\_approval:       boolean;

    approver\_roles:          UserRole\[\];

  };

  // Activation per school (set during onboarding)

  school\_configurable: SchoolActivityConfig;

}

## **3.2 Built-In Activity Library**

Mintrix ships with a comprehensive library of pre-defined activities covering all 7 institutional operational systems. Schools do not define new activity types — they activate, configure, and parameterize activities from this library.

| Activity Type | Domain | Payload Schema Fields | Produces Events |
| :---- | :---- | :---- | :---- |
| attendance.marking | academic | section\_id, date, records\[{student\_id, status, note}\] | academic.attendance.marked, academic.attendance.absent |
| assignment.publish | academic | section\_id, title, description, due\_date, total\_marks, attachments\[\] | academic.assignment.published |
| assignment.grade | academic | assignment\_id, student\_id, marks, feedback | academic.assignment.graded |
| exam.schedule | academic | exam\_name, sections\[\], date\_range, rooms\[\], invigilators\[\] | academic.exam.scheduled |
| leave.request | hr | teacher\_id, leave\_type, from\_date, to\_date, reason | hr.leave.requested |
| substitution.assign | hr | original\_teacher\_id, substitute\_id, sections\[\], date | hr.substitution.assigned |
| fee.invoice\_generate | finance | student\_ids\[\], fee\_structure\_id, due\_date, academic\_year | finance.fee.invoiced |
| fee.payment\_record | finance | invoice\_id, amount\_paid, payment\_mode, transaction\_id | finance.fee.paid |
| admission.application | lifecycle | applicant\_name, grade\_applying, documents\[\], parent\_contact | lifecycle.admission.applied |
| admission.approve | lifecycle | application\_id, assigned\_section, enrollment\_date | lifecycle.admission.approved |
| trip.create | events | destination, dates, sections\[\], cost\_per\_student, transport\_id | events.trip.created |
| compliance.doc\_upload | compliance | doc\_type, file\_id, validity\_date, notes | compliance.document.uploaded |
| transport.boarding | logistics | bus\_id, student\_id, timestamp, boarding\_type | logistics.transport.boarding\_recorded |
| notice.publish | communication | title, content, target\_roles\[\], target\_sections\[\], priority | communication.notice.published |

## **3.3 Activity Payload Schema Validation**

Every activity submission is validated against the registered payload schema before an event is generated. Validation failures are returned as structured errors to the UI layer, never silently swallowed.

// Activity Definition Engine — Validation Flow

class ActivityEngine {

  async submit(input: ActivitySubmission): Promise\<EventSubmissionResult\> {

    // Step 1: Load activity definition from registry

    const definition \= await this.registry.get(input.activity\_type, input.school\_id);

    if (\!definition) throw new ActivityNotFoundError(input.activity\_type);

    // Step 2: Authorization check — does actor have permission?

    const authorized \= definition.allowed\_roles.includes(input.actor.role);

    if (\!authorized) throw new ActivityUnauthorizedError();

    // Step 3: Validate payload against JSON Schema

    const validation \= this.validator.validate(input.payload, definition.payload\_schema);

    if (\!validation.valid) return { success: false, errors: validation.errors };

    // Step 4: Apply school-level constraints

    await this.constraintEngine.check(input, definition);

    // Step 5: Determine which event type to produce

    const event\_type \= this.resolver.resolveEventType(input.activity\_type, input.payload);

    // Step 6: Construct and publish event

    const event \= this.eventFactory.build(input, event\_type);

    await this.eventBus.publish(event);

    // Step 7: Return correlation ID for tracking

    return { success: true, event\_id: event.id, correlation\_id: event.correlation\_id };

  }

}

## **3.4 School-Level Activity Configuration (Onboarding)**

During school onboarding, each activity definition is configured with school-specific parameters. This configuration layer sits between the global activity library and the school's runtime environment.

| Configuration Parameter | Example Values | Effect |
| :---- | :---- | :---- |
| attendance\_window\_minutes | 30 (default), 60 (extended), null (no limit) | Window after period start in which attendance marking is valid |
| attendance\_late\_threshold\_minutes | 10 (default), 15 | Minutes after period start before a present mark becomes late |
| fee\_overdue\_threshold\_days | 0 (due day), 7, 14, 30 | Days past due date before fee.overdue event is generated |
| absence\_notification\_trigger | 1 (same day), 3 (consecutive), 5 (cumulative) | Absence count before parent notification event fires |
| admission\_stages | \['application','docs','interview','approval'\] or subset | Active stages in the admission workflow for this school |
| compliance\_doc\_types | \['fire\_safety', 'DISE', 'RTE\_compliance', ...\] | Which compliance document types are tracked |
| leave\_approval\_required | true/false per leave\_type | Whether leave requests require explicit admin approval |
| substitution\_auto\_suggest | true/false | Whether system automatically suggests substitutes from available staff |

| CONTEXT ENRICHMENT ENGINE *Turning Raw Events Into Institutionally Aware Signals* |
| :---: |

# **4\. Context Enrichment Engine**

The Context Enrichment Engine is arguably the most intellectually important component in Mintrix. It is what separates institutional intelligence from alert spam. A raw event — 'Student X is absent today' — is not actionable on its own. The same event enriched with context becomes: 'Student X is absent today for the 4th consecutive day, has a chemistry exam on Friday, and their parent's last response to a school notice was 12 days ago.' That is actionable intelligence.

The Context Enrichment Engine runs after every event enters the Event Bus and before the Policy Engine evaluates it. Its job is to attach institutional knowledge to each event so that policy evaluation produces intelligent, calibrated signals rather than noise.

## **4.1 Enrichment Pipeline Overview**

┌─────────────────────────────────────────────────────────────────────┐

│                  CONTEXT ENRICHMENT PIPELINE                        │

│                                                                     │

│  Input: Raw MintrixEvent                                            │

│                │                                                    │

│       ┌────────▼──────────────────────────┐                        │

│       │  1\. Subject Profile Loader         │                        │

│       │  Loads full institutional profile  │                        │

│       │  of the event subject (student,    │                        │

│       │  teacher, section, etc.)           │                        │

│       └────────┬──────────────────────────┘                        │

│       ┌────────▼──────────────────────────┐                        │

│       │  2\. Historical Pattern Analyzer    │                        │

│       │  Computes rolling stats:           │                        │

│       │  attendance rate, payment history, │                        │

│       │  performance trends, risk flags    │                        │

│       └────────┬──────────────────────────┘                        │

│       ┌────────▼──────────────────────────┐                        │

│       │  3\. Calendar Context Injector      │                        │

│       │  Is it exam week? Holiday upcoming │

│       │  Board inspection scheduled?       │                        │

│       └────────┬──────────────────────────┘                        │

│       ┌────────▼──────────────────────────┐                        │

│       │  4\. Dependency Graph Resolver      │                        │

│       │  What else is affected by this     │                        │

│       │  event? (cascading impact map)     │                        │

│       └────────┬──────────────────────────┘                        │

│       ┌────────▼──────────────────────────┐                        │

│       │  5\. Risk Classification Layer      │                        │

│       │  Is subject on a watchlist?        │                        │

│       │  Pre-existing risk flags?          │                        │

│       └────────┬──────────────────────────┘                        │

│                │                                                    │

│  Output: EnrichedEvent (raw event \+ context bundle)                 │

└─────────────────────────────────────────────────────────────────────┘

## **4.2 Enriched Event Schema**

interface EnrichedEvent extends MintrixEvent {

  context: {

    // ── Subject Profile ──────────────────────────────────────────────

    subject\_profile: {

      display\_name:       string;

      grade:              number | null;

      section:            string | null;

      enrollment\_date:    string | null;

      tags:               string\[\];       // e.g. \['new\_student', 'scholarship'\]

      parent\_contact:     ContactInfo | null;

    };

    // ── Historical Statistics (rolling window) ───────────────────────

    history: {

      attendance\_rate\_30d:    number | null;  // 0–100

      attendance\_streak:      number;          // consecutive absences (negative) or present (positive)

      fee\_payment\_track:      'good' | 'late' | 'defaulter' | null;

      academic\_risk\_score:    number | null;  // 0–1.0

      last\_parent\_contact:    string | null;  // ISO date

      previous\_incidents:     number;         // count of signals in last 30 days

    };

    // ── Calendar Context ─────────────────────────────────────────────

    calendar: {

      days\_to\_next\_exam:      number | null;

      days\_to\_term\_end:       number | null;

      is\_exam\_week:           boolean;

      is\_reporting\_period:    boolean;

      upcoming\_inspection:    string | null;  // ISO date or null

      academic\_week\_number:   number;

    };

    // ── Impact Map ───────────────────────────────────────────────────

    impact: {

      affected\_entities:    { id: string; type: string; relation: string }\[\];

      cascading\_risk:       'none' | 'low' | 'medium' | 'high';

    };

    // ── Risk Classification ──────────────────────────────────────────

    risk: {

      on\_watchlist:         boolean;

      existing\_open\_signals: number;

      risk\_level:           'green' | 'amber' | 'red';

      risk\_factors:         string\[\];

    };

  };

}

## **4.3 Context Loaders — Implementation Detail**

### **4.3.1 Subject Profile Loader**

The Subject Profile Loader fetches the complete institutional profile of the event's subject entity. It uses a multi-level cache to avoid repeated database reads for the same subject across burst events.

// Cache Strategy for Subject Profiles

// L1: In-process memory cache (1-minute TTL, LRU eviction)

// L2: Redis cache (15-minute TTL)

// L3: PostgreSQL primary (always fresh)

class SubjectProfileLoader {

  async load(subject\_id: string, school\_id: string): Promise\<SubjectProfile\> {

    const cacheKey \= \`profile:${school\_id}:${subject\_id}\`;

    return this.cache.getOrSet(cacheKey, async () \=\> {

      const student \= await this.db.query(\`

        SELECT s.\*, e.section\_id, e.grade, g.display\_name as grade\_name,

               sec.name as section\_name, p.contact as parent\_contact

        FROM students s

        JOIN enrollments e ON e.student\_id \= s.id

        JOIN grades g ON g.id \= e.grade\_id

        JOIN sections sec ON sec.id \= e.section\_id

        LEFT JOIN parents p ON p.student\_id \= s.id

        WHERE s.id \= $1 AND s.school\_id \= $2

        AND e.academic\_year \= current\_setting('app.academic\_year')

      \`, \[subject\_id, school\_id\]);

      return this.mapper.toProfile(student);

    }, { ttl: 900 }); // 15 min

  }

}

### **4.3.2 Historical Pattern Analyzer**

This loader computes rolling statistical measures for the subject. These are computationally more expensive than profile loading, so they use a dedicated materialized view that is refreshed nightly and on-demand when fresh data is critical.

\-- Materialized view for student risk metrics (refreshed nightly \+ on signal triggers)

CREATE MATERIALIZED VIEW student\_risk\_metrics AS

SELECT

  s.id AS student\_id,

  s.school\_id,

  \-- Attendance rate (last 30 days)

  ROUND(

    100.0 \* COUNT(\*) FILTER (WHERE a.status \= 'present') /

    NULLIF(COUNT(\*) FILTER (WHERE a.status IN ('present','absent','late')), 0\)

  , 2\) AS attendance\_rate\_30d,

  \-- Current consecutive absence streak (negative \= absences)

  (

    SELECT COALESCE(-COUNT(\*), 0\)

    FROM attendance\_records ar

    WHERE ar.student\_id \= s.id

    AND ar.status \= 'absent'

    AND ar.date \> (

      SELECT MAX(date) FROM attendance\_records

      WHERE student\_id \= s.id AND status \= 'present'

    )

  ) AS attendance\_streak,

  \-- Fee payment track

  CASE

    WHEN COUNT(\*) FILTER (WHERE fi.status \= 'overdue') \= 0 THEN 'good'

    WHEN COUNT(\*) FILTER (WHERE fi.status \= 'overdue') \<= 2 THEN 'late'

    ELSE 'defaulter'

  END AS fee\_payment\_track,

  \-- Academic risk score (composite 0-1.0)

  LEAST(1.0,

    0.4 \* (1 \- COALESCE(attendance\_rate\_30d, 100\) / 100.0) \+

    0.4 \* COALESCE(assessment\_risk\_component, 0\) \+

    0.2 \* COALESCE(engagement\_risk\_component, 0\)

  ) AS academic\_risk\_score

FROM students s

LEFT JOIN attendance\_records a ON a.student\_id \= s.id

  AND a.date \>= CURRENT\_DATE \- INTERVAL '30 days'

LEFT JOIN fee\_invoices fi ON fi.student\_id \= s.id

  AND fi.academic\_year \= EXTRACT(YEAR FROM CURRENT\_DATE)::text

GROUP BY s.id, s.school\_id;

CREATE UNIQUE INDEX ON student\_risk\_metrics (student\_id);

CREATE INDEX ON student\_risk\_metrics (school\_id, academic\_risk\_score DESC);

### **4.3.3 Calendar Context Injector**

The Calendar Context Injector maps the event's timestamp to the school's academic calendar, surfacing exam proximity, term progress, and scheduled institutional events that affect how signals should be interpreted.

class CalendarContextInjector {

  async inject(event: MintrixEvent): Promise\<CalendarContext\> {

    const calendar \= await this.calendarService.getForSchool(event.school\_id);

    const today \= new Date(event.occurred\_at);

    return {

      days\_to\_next\_exam:    calendar.nextExamDate

                             ? differenceInDays(calendar.nextExamDate, today)

                             : null,

      days\_to\_term\_end:     differenceInDays(calendar.termEndDate, today),

      is\_exam\_week:         calendar.examPeriods.some(p \=\> isWithinInterval(today, p)),

      is\_reporting\_period:  calendar.reportingPeriods.some(p \=\> isWithinInterval(today, p)),

      upcoming\_inspection:  calendar.inspectionDates.find(d \=\> d \> today)?.toISOString() ?? null,

      academic\_week\_number: calendar.getWeekNumber(today),

    };

  }

}

## **4.4 Context Enrichment — School Onboarding Requirements**

For the Context Enrichment Engine to function, the following data must be available in the Mintrix database before the engine can enrich any events:

| Required Data | Populated During | Impact if Missing |
| :---- | :---- | :---- |
| Student enrollment records | Onboarding Step 3 (Student Import) | Subject Profile Loader returns empty profile — event enriched with null context |
| Academic calendar (term dates, exam periods) | Onboarding Step 2 (School Config) | Calendar context defaults to generic estimates — signals may misfire around exam periods |
| Fee structure and invoice history | Onboarding Step 4 or ERP Sync | Fee payment track defaults to 'unknown' — finance signals have lower precision |
| Parent contact records | Onboarding Step 3 or ERP Sync | Parent notification signals cannot include contact context |
| Compliance document registry | Onboarding Step 2 (Departments) | Compliance signals cannot assess document freshness |
| Risk watchlist (pre-existing) | Optional — Admin configuration | Risk classification runs without pre-existing flags — first signals generated from scratch |
| **⚠ Enrichment Degradation Handling** The Context Enrichment Engine must NEVER fail or block event processing due to missing context data. If a context loader returns null or times out, the event is enriched with partial context and flagged with an enrichment\_quality score. Policy evaluation proceeds with whatever context is available — it never blocks on complete context. |  |  |

| POLICY ENGINE *Deterministic Institutional Rule Evaluation — No AI Involved* |
| :---: |

# **5\. Policy Engine**

The Policy Engine is the institutional intelligence layer that evaluates what an enriched event means in the context of a school's operational rules. It is, by architectural mandate, completely deterministic — no AI, no probabilistic inference, no machine learning. Every decision the Policy Engine makes must be fully traceable, auditable, and explainable to a school administrator.

This determinism is not a limitation — it is a deliberate design choice. Schools are governed institutions. When a parent asks 'why was I notified about my child's attendance?', the system must be able to provide an exact, rule-based explanation, not 'the AI decided this was important.'

## **5.1 Policy Engine Architecture**

┌──────────────────────────────────────────────────────────────────────┐

│                        POLICY ENGINE                                 │

│                                                                      │

│  Input: EnrichedEvent                                                │

│              │                                                       │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  1\. Policy Router                          │                    │

│    │  Finds all policies matching event\_type   │                    │

│    │  using dot-pattern matching               │                    │

│    └─────────┬─────────────────────────────────┘                    │

│              │  \[matched\_policies\]                                   │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  2\. Policy Condition Evaluator             │                    │

│    │  Evaluates each policy's conditions        │                    │

│    │  against the enriched event context        │                    │

│    └─────────┬─────────────────────────────────┘                    │

│              │  \[triggered\_policies\]                                 │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  3\. Conflict Resolver                      │                    │

│    │  If multiple policies fire on same subject │                    │

│    │  deduplicates and merges where possible    │                    │

│    └─────────┬─────────────────────────────────┘                    │

│              │  \[resolved\_policy\_outcomes\]                           │

│    ┌─────────▼─────────────────────────────────┐                    │

│    │  4\. Action Dispatcher                      │                    │

│    │  Executes policy actions:                  │                    │

│    │  → generate\_signal                         │                    │

│    │  → trigger\_notification                    │                    │

│    │  → create\_task                             │                    │

│    │  → update\_risk\_score                       │                    │

│    └────────────────────────────────────────────┘                   │

│                                                                      │

│  INVARIANT: No network calls to LLM APIs. All evaluation is         │

│  pure function over event data \+ school config.                      │

└──────────────────────────────────────────────────────────────────────┘

## **5.2 Policy Definition Schema**

interface PolicyDefinition {

  policy\_id:    string;          // e.g. 'attendance.consecutive\_absence'

  version:      string;

  display\_name: string;

  description:  string;

  // Which events trigger this policy for evaluation

  triggers: {

    event\_patterns: string\[\];    // e.g. \['academic.attendance.absent'\]

    // Dot-wildcard supported: 'academic.attendance.\*' matches all attendance events

  };

  // Conditions that must ALL be true for policy to fire

  conditions: PolicyCondition\[\];

  // Severity of the signal to generate

  severity: SignalSeverity;

  // Actions to execute when policy fires

  actions: PolicyAction\[\];

  // De-duplication: don't re-fire if already open signal of same type for same subject

  dedup: {

    enabled:         boolean;

    window\_hours:    number;     // don't re-fire within this window

    resolve\_on:      string\[\];   // event patterns that auto-resolve this signal

  };

  // School configurability

  configurable\_params: PolicyParam\[\];  // params schools can adjust

}

// Condition types supported by the condition evaluator

type PolicyCondition \=

  | { type: 'event\_count';   subject\_scope: string; event\_pattern: string; operator: '\>='|'\>'|'='|'\<'|'\<='; value: number; window\_days: number }

  | { type: 'context\_check'; path: string; operator: string; value: unknown }

  | { type: 'calendar\_check'; property: string; operator: string; value: unknown }

  | { type: 'composite';     operator: 'AND'|'OR'; conditions: PolicyCondition\[\] };

## **5.3 Built-In Policy Library — Complete Reference**

### **5.3.1 Academic Domain Policies**

| Policy ID | Trigger Condition | Signal Generated |
| :---- | :---- | :---- |
| attendance.consecutive\_absence | Student absent \>= N consecutive days (school-configurable: default 3\) | attendance\_risk / medium |
| attendance.cumulative\_threshold | Attendance rate \< school threshold (default 75%) in rolling 30 days | attendance\_risk / high |
| attendance.exam\_period\_absence | Student absent AND is\_exam\_week \= true | attendance\_risk / critical |
| assignment.mass\_non\_submission | Submission rate for an assignment \< 60% by due\_date | assignment\_gap / medium |
| assignment.student\_habitual\_late | Student has late submissions \>= 3 in last 30 days | academic\_engagement\_risk / low |
| syllabus.behind\_schedule | Syllabus completion \< 70% with days\_to\_term\_end \< 30 | syllabus\_risk / high |
| marks.significant\_decline | Student average score drops \> 15% vs previous assessment | academic\_decline / medium |
| teacher.absent\_no\_sub | Teacher leave approved AND substitution not assigned within 2 hours | coverage\_gap / high |

### **5.3.2 Finance Domain Policies**

| Policy ID | Trigger Condition | Signal Generated |
| :---- | :---- | :---- |
| fee.overdue\_first | Fee invoice not paid N days after due date (default: 7 days) | fee\_overdue / low |
| fee.overdue\_escalated | Fee invoice not paid N days after due date (default: 30 days) | fee\_overdue / high |
| fee.partial\_payment\_gap | Partial payment received but outstanding \> 50% of invoice after N days | fee\_partial\_risk / medium |
| fee.mass\_non\_payment | Section or grade with \> 30% students having overdue fees at term | institutional\_fee\_risk / high |
| payroll.deduction\_anomaly | Payroll deduction for a staff member changes \> 20% vs last month | payroll\_anomaly / medium |

### **5.3.3 Lifecycle & Compliance Policies**

| Policy ID | Trigger Condition | Signal Generated |
| :---- | :---- | :---- |
| admission.stale\_application | Application submitted \> 14 days ago with no status change | admission\_stale / medium |
| admission.seat\_capacity\_warning | Enrolled count \> 90% of section capacity | capacity\_risk / medium |
| compliance.document\_expiring | Compliance document validity \< 30 days remaining | compliance\_risk / high |
| compliance.document\_expired | Compliance document validity has passed | compliance\_critical / critical |
| compliance.inspection\_imminent | Inspection scheduled AND readiness score \< 80% | inspection\_risk / high |
| transport.unaccounted\_student | Student has no boarding record by 30 mins after route departure time | transport\_safety / critical |

## **5.4 Policy Condition Evaluation Examples**

### **Example 1: Consecutive Absence Policy**

// Policy: attendance.consecutive\_absence

// Condition: student absent \>= 3 consecutive days

const policy \= {

  policy\_id: 'attendance.consecutive\_absence',

  triggers: { event\_patterns: \['academic.attendance.absent'\] },

  conditions: \[{

    type: 'context\_check',

    path: 'context.history.attendance\_streak',

    operator: '\<=',        // streak is negative for consecutive absences

    value: \-3              // school config: abs(streak) \>= 3

  }\],

  severity: 'medium',

  actions: \[

    { type: 'generate\_signal', signal\_type: 'attendance\_risk' },

    { type: 'trigger\_notification', target: 'class\_teacher', template: 'absence\_alert' },

    { type: 'trigger\_notification', target: 'parent', template: 'absence\_parent\_sms' },

  \],

  dedup: { enabled: true, window\_hours: 24, resolve\_on: \['academic.attendance.present'\] }

};

// Evaluator checks:

// event.context.history.attendance\_streak \= \-4 (student absent 4 days in a row)

// \-4 \<= \-3  →  TRUE  →  policy fires

### **Example 2: Compound Condition — Exam Period Absence**

// Policy: attendance.exam\_period\_absence

// Condition: absent AND exam week AND risk score high

conditions: \[{

  type: 'composite',

  operator: 'AND',

  conditions: \[

    { type: 'event\_check', path: 'event\_type', operator: '=', value: 'academic.attendance.absent' },

    { type: 'calendar\_check', property: 'is\_exam\_week', operator: '=', value: true },

    {

      type: 'composite',

      operator: 'OR',

      conditions: \[

        { type: 'context\_check', path: 'context.risk.risk\_level', operator: '=', value: 'red' },

        { type: 'context\_check', path: 'context.history.attendance\_rate\_30d', operator: '\<', value: 75 }

      \]

    }

  \]

}\]

## **5.5 School-Specific Policy Configuration**

Schools configure policies by adjusting the configurable\_params registered on each policy definition. They do not write policy conditions — they adjust thresholds within safe ranges.

// School Policy Configuration — stored in school\_policy\_configs table

// Example: School adjusts absence threshold from 3 to 5 days

INSERT INTO school\_policy\_configs (school\_id, policy\_id, param\_overrides) VALUES (

  'school-uuid',

  'attendance.consecutive\_absence',

  '{

    "consecutive\_days\_threshold": 5,

    "notify\_parent": true,

    "notify\_class\_teacher": true,

    "notify\_coordinator": false

  }'

);

\-- School policy configs table

CREATE TABLE school\_policy\_configs (

  id             UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

  school\_id      UUID NOT NULL REFERENCES schools(id),

  policy\_id      VARCHAR(100) NOT NULL,

  param\_overrides JSONB NOT NULL DEFAULT '{}',

  enabled        BOOLEAN NOT NULL DEFAULT TRUE,

  configured\_by  UUID REFERENCES users(id),

  configured\_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

  UNIQUE (school\_id, policy\_id)

);

## **5.6 Policy Engine Onboarding Flow**

During school onboarding, the Policy Engine is configured through a guided policy activation wizard. This wizard runs as part of the onboarding sequence and must be completed before the operational pipeline is live.

1. Board Detection: System detects school's board (CBSE/ICSE/State) from school profile and loads the recommended policy preset for that board

2. Policy Activation Review: Admin is presented with a list of recommended policies with default parameters — they toggle on/off and can adjust thresholds

3. Department-Specific Activation: Only policies for activated departments are shown (e.g., if library is disabled, library policies are hidden)

4. Threshold Calibration: For each activated policy, admin sets school-specific thresholds within allowed ranges

5. Dry-Run Mode: System can run policies against any historical ERP-imported data to show what signals would have fired — this builds admin confidence before going live

6. Policy Store Committed: All activated policies and configurations written to school\_policy\_configs table — policy engine now live for this school

| ⬡ Policy Engine Independence from AI The Policy Engine MUST be independently testable without any AI services running. Every policy must be expressible as a pure function: PolicyEvaluator.evaluate(enrichedEvent, policyConfig) → PolicyOutcome. AI systems are consumers of signals produced by the Policy Engine — they are never producers of policy decisions. This boundary must be enforced in code through interface segregation. |
| :---- |

| SIGNAL GENERATION ENGINE *From Policy Outcomes to Actionable Institutional Intelligence* |
| :---: |

# **6\. Signal Generation Engine**

The Signal Generation Engine transforms raw policy outcomes into structured, typed, actionable institutional signals. A policy outcome says 'this rule was triggered'. A signal says 'here is what it means, here is its severity, here is what can be done about it, and here is when it expires if not addressed.'

Signals are the primary output surface of the operational intelligence layer. Everything the admin dashboard shows, everything the notification system delivers, and everything the Administrative AI Assistant queries against — it all flows from signals. Getting the signal structure right is foundational to the usability of the entire platform.

## **6.1 Signal Anatomy**

interface Signal {

  // ── Identity ──────────────────────────────────────────────────────

  id:                UUID;

  school\_id:         UUID;

  academic\_year:     string;

  // ── Classification ────────────────────────────────────────────────

  signal\_type:       SignalType;       // see 6.2 for taxonomy

  severity:          SignalSeverity;   // low | medium | high | critical

  domain:            EventDomain;

  category:          string;

  // ── Content ───────────────────────────────────────────────────────

  title:             string;           // short, actionable headline

  summary:           string;           // 1–2 sentence human-readable description

  detail:            string | null;    // extended context if available

  // ── Subject ───────────────────────────────────────────────────────

  subject\_type:      SubjectType;

  subject\_id:        UUID;

  subject\_display:   string;           // e.g. 'Arjun Mehta (Class 8B)'

  // ── Evidence ──────────────────────────────────────────────────────

  source\_events:     UUID\[\];           // events that triggered this signal

  policy\_id:         string;           // policy that generated this signal

  evidence\_summary:  string;           // e.g. 'Absent 4 consecutive days'

  // ── Audience ──────────────────────────────────────────────────────

  visible\_to\_roles:  UserRole\[\];       // who sees this in their dashboard

  assigned\_to:       UUID | null;      // specific user responsibility

  // ── Resolution ────────────────────────────────────────────────────

  resolution\_options: ResolutionOption\[\];

  auto\_resolves\_on:   string\[\];         // event patterns that auto-close

  escalation\_policy:  EscalationRule | null;

  // ── Lifecycle ─────────────────────────────────────────────────────

  status:            'open' | 'in\_progress' | 'resolved' | 'dismissed';

  resolved\_by:       UUID | null;

  resolved\_at:       TIMESTAMPTZ | null;

  resolution\_note:   string | null;

  expires\_at:        TIMESTAMPTZ | null;

  created\_at:        TIMESTAMPTZ;

}

## **6.2 Signal Type Taxonomy**

| Signal Type | Domain | Default Audience | Auto-Resolve Trigger |
| :---- | :---- | :---- | :---- |
| attendance\_risk | academic | class\_teacher, coordinator | academic.attendance.present (3 consecutive) |
| academic\_decline | academic | class\_teacher, subject\_teacher | academic.marks.improvement\_noted |
| syllabus\_risk | academic | coordinator, academic\_head | academic.syllabus.back\_on\_track |
| coverage\_gap | hr | admin, coordinator | hr.substitution.assigned |
| fee\_overdue | finance | finance\_admin, principal | finance.fee.paid |
| admission\_stale | lifecycle | admissions\_coordinator | lifecycle.admission.status\_updated |
| compliance\_risk | compliance | principal, compliance\_officer | compliance.document.uploaded |
| compliance\_critical | compliance | principal | compliance.document.uploaded |
| transport\_safety | logistics | transport\_admin, principal | logistics.transport.boarding\_recorded |
| inspection\_risk | compliance | principal, admin | compliance.inspection.preparation\_complete |
| capacity\_risk | lifecycle | admissions\_coordinator, principal | Signal expires after 7 days if unchanged |

## **6.3 Signal Lifecycle State Machine**

   OPEN ──────────────────────────────────────────────────────────────────┐

    │                                                                      │

    │  \[Auto-resolve event received\]         \[Manual resolution by user\]  │

    ▼                                                ▼                     │

  RESOLVED ◄───────────────────────────────── IN\_PROGRESS                │

    │                        \[User starts action\]                          │

    │  \[Signal age \> expiry AND no action\]                                 │

    ▼                                                                      │

  EXPIRED                             \[Admin dismisses as irrelevant\]      │

    │                                                ▼                     │

    │                                          DISMISSED ◄────────────────┘

    │

    │  \[Similar pattern re-detected after resolution\]

    ▼

  RE-OPENED (new signal created with causation\_id \= original signal id)

## **6.4 Escalation Rules**

Some signals must escalate automatically if not addressed within a defined time window. Escalation means increasing severity, widening the visible\_to\_roles, and triggering a higher-priority notification.

// Escalation Rule Example: Unaddressed transport safety signal

const escalationRule: EscalationRule \= {

  signal\_type:     'transport\_safety',

  initial\_severity: 'critical',

  escalate\_after\_minutes: 15,

  escalation\_actions: \[

    { type: 'add\_recipient', role: 'principal' },

    { type: 'add\_recipient', role: 'emergency\_contact' },

    { type: 'send\_notification', channel: 'sms', priority: 'immediate' },

    { type: 'log\_incident', category: 'student\_safety' },

  \]

};

// Escalation Job runs every 5 minutes checking for unresolved signals

// past their escalation window

## **6.5 Signal Text Generation**

Signal titles and summaries must be human-readable and actionable. They are generated from templates, not from LLMs, to ensure consistency and determinism. Each signal type has a registered text template with variable substitution.

// Signal Text Templates — registered per signal type

const templates \= {

  attendance\_risk: {

    title:   '{{subject\_display}} — Attendance Risk',

    summary: '{{subject\_name}} has been absent for {{streak}} consecutive school days.' \+

             ' Current attendance rate: {{attendance\_rate}}%. {{exam\_context}}',

    exam\_context\_present:  'Note: {{days\_to\_exam}} days until the next examination.',

    exam\_context\_absent:   '',

  },

  fee\_overdue: {

    title:   'Fee Overdue — {{subject\_display}}',

    summary: '₹{{amount\_outstanding}} overdue for {{student\_name}} ({{days\_overdue}} days).' \+

             ' Invoice \#{{invoice\_ref}}. Last payment: {{last\_payment\_date}}.',

  },

  coverage\_gap: {

    title:   'Class Coverage Gap — {{section\_name}} ({{date}})',

    summary: '{{teacher\_name}} is on leave and {{sections\_affected}} class(es) have no substitute' \+

             ' assigned. Affects {{student\_count}} students today.',

  }

};

| RESOLUTION ENGINE *Signal Lifecycle Management, Audit Trail & Institutional Accountability* |
| :---: |

# **7\. Resolution Engine**

The Resolution Engine manages the complete lifecycle of signals from creation through resolution, including escalation, assignment, audit trail, and institutional accountability. It ensures that no signal disappears without a recorded outcome, making the system a reliable governance tool for school administrators.

## **7.1 Resolution Options**

Every signal type has pre-defined resolution options. These options are presented as actionable buttons in the UI — not free-text input. This ensures resolution data is structured and queryable, not buried in free-form notes.

| Signal Type | Resolution Options | Resolution Data Captured |
| :---- | :---- | :---- |
| attendance\_risk | Called parent, Initiated counseling, Student returned, Marked medical leave, Dismissed as data error | contact\_timestamp, counselor\_id, return\_date, leave\_type |
| fee\_overdue | Payment received, Instalment plan agreed, Fee waived (admin), Family contacted, Sent to escalation | payment\_id, plan\_details, waiver\_reason, contact\_timestamp |
| coverage\_gap | Substitute assigned, Classes merged, Students sent to library, Classes cancelled | substitute\_id, merged\_section\_id, cancellation\_note |
| compliance\_risk | Document uploaded, Renewal initiated, Exemption applied, Dismissed | document\_id, renewal\_date, exemption\_reason |
| transport\_safety | Student located at school, Parent collected, Boarding error corrected, Incident reported | location\_confirmed\_by, incident\_id, correction\_note |

## **7.2 Audit Trail Schema**

\-- Every action on a signal is immutably logged

CREATE TABLE signal\_audit\_trail (

  id               UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

  signal\_id        UUID NOT NULL REFERENCES signals(id),

  school\_id        UUID NOT NULL,

  action\_type      VARCHAR(50) NOT NULL,  \-- 'created'|'viewed'|'assigned'|'escalated'|'resolved'|'dismissed'

  actor\_id         UUID REFERENCES users(id),

  actor\_role       VARCHAR(30),

  action\_data      JSONB,                 \-- resolution option chosen \+ params

  resolution\_note  TEXT,

  occurred\_at      TIMESTAMPTZ NOT NULL DEFAULT now()

);

\-- Audit trail is append-only. No updates or deletes permitted.

\-- Enforced via PostgreSQL policy:

CREATE POLICY signal\_audit\_no\_update ON signal\_audit\_trail

  FOR UPDATE USING (FALSE);

CREATE POLICY signal\_audit\_no\_delete ON signal\_audit\_trail

  FOR DELETE USING (FALSE);

## **7.3 Resolution Engine — Onboarding**

The Resolution Engine requires minimal onboarding configuration. The primary school-configurable element is assigning default resolution ownership to roles:

// Default resolution ownership — configured during onboarding

// 'Who is responsible for resolving signals of this type in this school?'

INSERT INTO school\_signal\_ownership (school\_id, signal\_type, primary\_owner\_role, secondary\_owner\_role) VALUES

  ('school-uuid', 'attendance\_risk',    'class\_teacher',           'coordinator'),

  ('school-uuid', 'fee\_overdue',        'finance\_admin',           'principal'),

  ('school-uuid', 'coverage\_gap',       'admin',                   'coordinator'),

  ('school-uuid', 'compliance\_risk',    'principal',               null),

  ('school-uuid', 'transport\_safety',   'transport\_admin',         'principal');

| ERP INTEGRATION ENGINE *Bi-Directional Sync Between External ERPs and the Mintrix Intelligence Layer* |
| :---: |

# **8\. ERP Integration Engine**

The ERP Integration Engine is one of the most strategically critical and technically complex components in Mintrix. It is what allows Mintrix to enter schools without displacing their existing ERP systems — it reads data from the ERP, normalizes it into the Mintrix data model, and feeds it into the Event Bus as first-class events, making ERP data participate in the intelligence pipeline alongside natively-generated Mintrix data.

The architecture must handle the reality that every ERP vendor has a different data model, different API capabilities, and different data quality. There is no standard school ERP API. The integration layer must be built for messiness, not for ideal conditions.

## **8.1 ERP Integration Architecture**

┌──────────────────────────────────────────────────────────────────────┐

│                     ERP INTEGRATION ENGINE                           │

│                                                                      │

│  \[School ERP System\]                                                 │

│         │                                                            │

│  ┌──────▼────────────────────────────────────────────────────────┐  │

│  │                  ERP CONNECTOR LAYER                           │  │

│  │                                                                │  │

│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌─────────┐ │  │

│  │  │  Fedena    │  │  Entab     │  │MyCampus    │  │ Generic │ │  │

│  │  │ Connector  │  │ Connector  │  │ Connector  │  │  CSV    │ │  │

│  │  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘  └────┬────┘ │  │

│  └────────┼───────────────┼───────────────┼──────────────┼──────┘  │

│           └───────────────┴───────────────┴──────────────┘         │

│                                   │                                  │

│  ┌────────────────────────────────▼──────────────────────────────┐  │

│  │                 DATA NORMALIZER                                │  │

│  │  Translates ERP-specific schema → Mintrix canonical schema    │  │

│  └──────────────────────────┬─────────────────────────────────-─┘  │

│                             │                                        │

│  ┌──────────────────────────▼────────────────────────────────────┐  │

│  │              DELTA DETECTOR                                    │  │

│  │  Compares current ERP snapshot vs last known state            │  │

│  │  Only changed records generate new events                     │  │

│  └──────────────────────────┬────────────────────────────────────┘  │

│                             │                                        │

│  ┌──────────────────────────▼────────────────────────────────────┐  │

│  │              EVENT FACTORY                                     │  │

│  │  Creates MintrixEvent from normalized delta records           │  │

│  └──────────────────────────┬────────────────────────────────────┘  │

│                             │                                        │

│                    \[MINTRIX EVENT BUS\]                               │

└──────────────────────────────────────────────────────────────────────┘

## **8.2 Integration Modes**

| Mode | How It Works | ERP Compatibility | Data Freshness |
| :---- | :---- | :---- | :---- |
| REST API Integration | Mintrix polls ERP's REST endpoints on schedule, or receives webhooks if ERP supports them | Fedena (partial), newer ERP versions | Near real-time (2–5 min with webhooks, 15 min with polling) |
| Database Direct Read | Mintrix is given read-only access to ERP's database. Queries key tables directly. | Self-hosted ERPs with accessible DB | 15–30 min polling schedule |
| Scheduled File Export | ERP exports CSV/Excel files to a shared folder or SFTP. Mintrix ingests on schedule. | All ERPs (universal fallback) | 30–60 min, once or twice daily |
| Manual Upload | Admin manually exports CSV from ERP and uploads to Mintrix import wizard | All ERPs (initial migration) | On-demand, not automated |

## **8.3 Data Normalizer — Schema Mapping**

The most technically challenging aspect of ERP integration is schema translation. Each ERP stores the same conceptual data (a student's attendance for a day) in wildly different table structures, column names, and data types.

// Example: Attendance record — normalized across 3 ERPs

// Fedena raw: { attendance\_id, student\_id, date, attendance\_type: 'A'|'P'|'L' }

// Entab raw:  { rec\_id, roll\_no, att\_date, att\_status: 1|0|2, period\_no }

// CSV raw:    { Student\_Roll, Date, Present: 'Yes'|'No', Remarks }

// Mintrix Normalized Attendance Record:

interface NormalizedAttendanceRecord {

  erp\_source\_id:    string;     // 'fedena' | 'entab' | 'csv\_import'

  erp\_record\_id:    string;     // original PK from ERP (for dedup)

  student\_erp\_id:   string;     // student's ID in ERP system

  student\_id:       string;     // Mintrix student UUID (after mapping)

  date:             string;     // ISO date 'YYYY-MM-DD'

  status:           'present' | 'absent' | 'late' | 'excused';

  subject\_id:       string | null;  // null if ERP records daily, not per-period

  period\_number:    number | null;

  recorded\_by:      string | null;  // teacher identifier if available

  source\_timestamp: string;         // when ERP recorded this

}

// Connector implementations transform ERP-specific raw data → NormalizedRecord

// Delta detector: compares against events table (erp\_record\_id \+ erp\_source\_id)

// If new: generate event   If changed: generate corrective event

// If deleted from ERP: generate reversal event (rare but must be handled)

## **8.4 Student Identity Resolution — The Hardest Problem**

When ERP data is imported, Mintrix must correctly identify which ERP student record corresponds to which Mintrix student record. This is harder than it sounds because ERPs often have inconsistent name spellings, duplicate records, or use roll numbers that change year to year.

// Student Identity Resolution Strategy (ranked by confidence)

// Method 1: Exact ERP ID match (if ERP student ID was captured during onboarding)

//   Confidence: HIGH — use as primary key when available

// Method 2: Admission number match

//   Confidence: HIGH — unique per school

// Method 3: Composite fuzzy match

//   Score \= 0.4 \* name\_similarity \+ 0.3 \* grade\_match \+ 0.2 \* dob\_match \+ 0.1 \* parent\_match

//   Threshold: Score \>= 0.85 → auto-map

//             Score 0.7–0.85 → flag for manual review

//             Score \< 0.7   → unresolved (excluded from sync until mapped)

// Unresolved records surface as 'ERP Sync Warning' signals in admin dashboard

// Admin manually confirms or rejects mappings through the identity resolution UI

## **8.5 ERP Integration Onboarding Sequence**

Connecting an ERP to Mintrix follows a precise sequence that cannot be shortened. Attempting to skip steps leads to data quality failures that are expensive to correct.

7. ERP Vendor Selection: Admin selects their ERP from the supported list, or selects 'Generic CSV' for unsupported ERPs

8. Connection Configuration: Connector-specific credentials are collected (API key, database credentials, SFTP path, depending on mode)

9. Connection Test: System attempts a connection and validates that required data tables/endpoints are accessible

10. Initial Data Pull: First full data extraction — typically 1–5 minutes for schools up to 2,000 students

11. Identity Mapping Session: Admin reviews auto-mapped student identities and resolves ambiguous cases through the mapping UI

12. Historical Event Generation: System generates historical events from the imported data (last 90 days by default) to populate the context enrichment engine

13. Sync Schedule Configuration: Admin sets sync frequency (default: every 30 minutes for API mode, every 60 minutes for file mode)

14. Ongoing Sync Monitoring: ERP sync health is surfaced as a system signal — integration errors surface as 'erp\_sync\_warning' signals

| ⚠ Data Sovereignty Principle Mintrix never writes student or financial data back to the ERP's primary database without explicit school administrator consent and a configured write-back policy. The default integration mode is read-only. Write-back is an advanced feature enabled only when the school has explicitly enabled bi-directional sync and the ERP connector supports it safely. |
| :---- |

| RAG KNOWLEDGE ENGINE *Curriculum-Grounded Retrieval for Student Tutor & Teacher Copilot* |
| :---: |

# **9\. RAG Knowledge Engine**

The RAG (Retrieval-Augmented Generation) Knowledge Engine is the academic intelligence infrastructure that makes the Student AI Tutor and Teacher AI Copilot curriculum-specific rather than generic. It is what ensures a student asking about 'photosynthesis' gets an answer grounded in their actual NCERT Biology textbook for Class 9, not a random internet-sourced explanation that may contradict their teacher's instruction.

The RAG Knowledge Engine is composed of two major sub-systems: the Ingestion Pipeline (which processes textbooks and curriculum documents into a searchable knowledge base) and the Retrieval Engine (which serves relevant knowledge to the AI orchestration layer at query time).

## **9.1 Ingestion Pipeline Architecture**

┌─────────────────────────────────────────────────────────────────────┐

│                  TEXTBOOK INGESTION PIPELINE                        │

│                                                                     │

│  Input: Textbook (PDF / EPUB / Scanned PDF)                        │

│              │                                                      │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  1\. DOCUMENT PREPROCESSOR                                     │  │

│  │  • PDF → structured text (pdfminer / docling)                 │  │

│  │  • EPUB → HTML → structured text                              │  │

│  │  • Scanned PDF → OCR (Tesseract with Hindi+English model)     │  │

│  │  • Math equations → LaTeX (via MathPix or pix2tex)           │  │

│  │  • Tables → structured markdown representation               │  │

│  │  • Image captions → ALT text via vision LLM                  │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  2\. STRUCTURE EXTRACTOR                                       │  │

│  │  Identifies document hierarchy:                               │  │

│  │  Chapter → Section → Sub-section → Paragraph → Exercise      │  │

│  │  Preserves: chapter\_number, section\_title, page\_number       │  │

│  │  Classifies content type: concept|example|exercise|summary   │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  3\. SEMANTIC CHUNKER                                          │  │

│  │  Splits text at semantic boundaries, NOT at token limits     │  │

│  │  Rules:                                                       │  │

│  │  • Never split inside a worked example                       │  │

│  │  • Never split mid-equation or mid-table                     │  │

│  │  • Keep definition \+ explanation in same chunk               │  │

│  │  • Max chunk size: 600 tokens (with 100-token overlap)       │  │

│  │  • Each chunk tagged with: type, chapter, section, position  │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  4\. SYLLABUS MAPPER                                           │  │

│  │  Maps each chunk → syllabus topic (from school's config)     │  │

│  │  Enables filtering retrieval to 'taught so far' topics only  │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  5\. EMBEDDING GENERATOR                                       │  │

│  │  Model: text-embedding-3-small (OpenAI) — 1536 dimensions    │  │

│  │  Batch processing: 500 chunks per API call                   │  │

│  │  Stored in: PostgreSQL (pgvector) per school namespace       │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  6\. QUALITY VALIDATOR                                         │  │

│  │  Random sample QA: checks 5% of chunks for:                  │  │

│  │  • Content coherence (not truncated mid-sentence)            │  │

│  │  • Metadata completeness                                     │  │

│  │  • Embedding dimensionality correctness                      │  │

│  └──────────────────────────────────────────────────────────────┘  │

└─────────────────────────────────────────────────────────────────────┘

## **9.2 Textbook Chunk Database Schema**

CREATE TABLE textbook\_chunks (

  id                UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

  school\_id         UUID NOT NULL,

  textbook\_id       UUID NOT NULL REFERENCES textbooks(id),

  subject\_id        UUID REFERENCES subjects(id),

  grade             SMALLINT NOT NULL,

  board             VARCHAR(20) NOT NULL,  \-- 'CBSE'|'ICSE'|'state\_board'

  \-- Document position

  chapter\_number    SMALLINT NOT NULL,

  chapter\_title     TEXT NOT NULL,

  section\_title     TEXT,

  page\_start        SMALLINT,

  page\_end          SMALLINT,

  chunk\_index       INTEGER NOT NULL,    \-- position within chapter

  \-- Content

  content           TEXT NOT NULL,

  content\_type      VARCHAR(30) NOT NULL,-- 'concept'|'example'|'exercise'|'summary'|'definition'

  language          VARCHAR(10) DEFAULT 'en',

  word\_count        INTEGER,

  \-- Embedding

  embedding         VECTOR(1536),

  \-- Syllabus linkage

  syllabus\_topic\_ids UUID\[\] DEFAULT '{}',

  is\_taught\_by\_default BOOLEAN DEFAULT FALSE,

  \-- Metadata

  metadata          JSONB DEFAULT '{}',

  ingested\_at       TIMESTAMPTZ DEFAULT now()

);

\-- HNSW index for fast approximate nearest-neighbor search

CREATE INDEX idx\_chunks\_embedding ON textbook\_chunks

  USING hnsw (embedding vector\_cosine\_ops)

  WITH (m \= 16, ef\_construction \= 64);

\-- Metadata indexes for filtered retrieval

CREATE INDEX idx\_chunks\_school\_subject\_grade ON textbook\_chunks

  (school\_id, subject\_id, grade, chapter\_number);

CREATE INDEX idx\_chunks\_content\_type ON textbook\_chunks

  (school\_id, subject\_id, content\_type);

## **9.3 Retrieval Engine — Query Time Architecture**

┌─────────────────────────────────────────────────────────────────────┐

│                    RETRIEVAL ENGINE — QUERY TIME                    │

│                                                                     │

│  Input: StudentQuery \+ StudentContext                               │

│              │                                                      │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  1\. QUERY CLASSIFIER                                          │  │

│  │  Classifies intent:                                           │  │

│  │  concept\_explanation | practice\_question | revision |         │  │

│  │  homework\_help | topic\_summary | doubt\_clarification          │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  2\. RETRIEVAL FILTER BUILDER                                  │  │

│  │  Constructs metadata filters from student context:            │  │

│  │  school\_id \= student.school\_id                                │  │

│  │  subject\_id \= current\_subject                                 │  │

│  │  grade \= student.grade                                        │  │

│  │  chapter\_number \<= syllabus\_progress.last\_taught\_chapter      │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  3\. HYBRID RETRIEVER                                          │  │

│  │  Parallel execution:                                          │  │

│  │  A) Vector Search: embed query → cosine similarity search     │  │

│  │     with metadata filters → top-20 candidates                │  │

│  │  B) BM25 Keyword Search: exact term matching → top-20        │  │

│  │  Merge: RRF (Reciprocal Rank Fusion) → top-30 combined       │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  4\. CROSS-ENCODER RERANKER                                    │  │

│  │  Reranks top-30 against full query for precision             │  │

│  │  Returns top-8 chunks for LLM context window                 │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  5\. CONTEXT ASSEMBLER                                         │  │

│  │  Formats retrieved chunks \+ student profile for LLM          │  │

│  └──────────────────────────────────────────────────────────────┘  │

└─────────────────────────────────────────────────────────────────────┘

## **9.4 Retrieval Quality & Hallucination Guards**

| Guard Layer | Implementation | What It Prevents |
| :---- | :---- | :---- |
| Syllabus gating | Filter retrieval to chapters \<= current syllabus position | Tutor explaining concepts not yet taught in class |
| Source citation enforcement | Every LLM response must cite textbook chapter \+ section or be flagged as general knowledge | Confident answers not grounded in textbook |
| Low-confidence detection | If max retrieval score \< 0.65, add uncertainty prefix: 'I do not have clear information from your textbook on this. Generally...' | Confident hallucination on out-of-scope topics |
| Domain restriction | System prompt explicitly restricts model to curriculum content \+ general academic knowledge | Off-topic responses, inappropriate content |
| Teacher override flag | If student query contradicts a known teacher instruction pattern, flag response for teacher review | Tutor contradicting classroom teaching |
| Response length guard | Responses capped at 400 words for concept explanations; 200 words for definition queries | Overwhelming students with unstructured walls of text |

## **9.5 RAG Engine School Onboarding Configuration**

The RAG Knowledge Engine requires the following to be configured and seeded during school onboarding before any AI academic features can be activated:

| Onboarding Step | What Happens | Time Required |
| :---- | :---- | :---- |
| Board & Grade Selection | Admin confirms board type and active grades. Mintrix loads pre-indexed public domain textbooks for that board/grade combination where available (NCERT is fully indexed). | 2 minutes |
| Custom Textbook Upload | Admin uploads school-specific or board-provided textbooks that differ from pre-indexed versions. Ingestion pipeline is queued. | 5 min upload; 30–90 min background processing per textbook |
| Syllabus Mapping | Admin maps school's chapter sequence to the textbook structure (may differ from standard order). Alternatively, accepts the standard board sequence. | 5–15 minutes per subject |
| Academic Calendar Linkage | System links syllabus chapters to academic calendar — which chapters should be completed by which week. Used for 'behind schedule' detection. | Automatic after calendar \+ syllabus are configured |
| AI Feature Activation | Once at least one subject has textbook chunks indexed, the Tutor and Copilot can be activated for that subject. | Immediate after indexing complete |

| AI ORCHESTRATION ENGINE *Context Assembly, Prompt Construction & LLM Routing for All AI Features* |
| :---: |

# **10\. AI Orchestration Engine**

The AI Orchestration Engine is the runtime coordinator for all AI-powered interactions in Mintrix. It assembles context, constructs system prompts, routes queries to the appropriate LLM model, manages conversation state, and enforces safety constraints. It is the layer that turns raw user queries into grounded, intelligent, contextually appropriate AI responses.

## **10.1 The Three AI Interaction Modes**

| Mode | User Type | Primary Data Sources | LLM Routing |
| :---- | :---- | :---- | :---- |
| Student Tutor | Students (Grades 6–12 primary) | Textbook chunks (RAG), student profile, attendance/academic history, syllabus position | claude-haiku for simple queries, claude-sonnet for complex explanations |
| Teacher Copilot | Class teachers, subject teachers | Textbook chunks (RAG), class performance data, syllabus progress, lesson history, academic calendar | claude-sonnet for planning and generation tasks |
| Admin Assistant | Principals, coordinators, admin staff | Signal database, operational metrics, admission pipeline, finance summaries, compliance status | claude-sonnet for analytical queries; claude-haiku for simple lookups |

## **10.2 AI Request Processing Pipeline**

class AIOrchestrationEngine {

  async process(request: AIRequest): Promise\<AIResponse\> {

    // Step 1: Validate and classify the request

    const classification \= await this.classifier.classify(request);

    // Step 2: Load user context bundle

    const userContext \= await this.contextLoader.load(

      request.user\_id, request.school\_id, classification.mode

    );

    // Step 3: Retrieve relevant knowledge (RAG — for academic modes)

    let retrievedKnowledge: KnowledgeChunk\[\] \= \[\];

    if (classification.mode \=== 'student\_tutor' || classification.mode \=== 'teacher\_copilot') {

      retrievedKnowledge \= await this.ragEngine.retrieve(

        request.query, userContext, classification.intent

      );

    }

    // Step 4: For admin mode, load operational context from signals DB

    let operationalContext: OperationalSummary | null \= null;

    if (classification.mode \=== 'admin\_assistant') {

      operationalContext \= await this.signalContextLoader.load(

        request.school\_id, classification.query\_scope

      );

    }

    // Step 5: Load conversation history (last N turns for continuity)

    const conversationHistory \= await this.memoryStore.getHistory(

      request.session\_id, { maxTurns: 8 }

    );

    // Step 6: Build the system prompt \+ message array

    const messages \= this.promptBuilder.build({

      classification,

      userContext,

      retrievedKnowledge,

      operationalContext,

      conversationHistory,

      query: request.query

    });

    // Step 7: Route to appropriate LLM model

    const model \= this.modelRouter.select(

      classification.complexity, classification.mode

    );

    // Step 8: Execute LLM call with timeout and retry

    const llmResponse \= await this.llmClient.complete(model, messages, {

      max\_tokens: 1000,

      timeout\_ms: 8000,

      retry\_attempts: 2

    });

    // Step 9: Post-process: extract citations, validate, format

    const processedResponse \= await this.postProcessor.process(

      llmResponse, retrievedKnowledge, classification

    );

    // Step 10: Save to conversation history

    await this.memoryStore.append(request.session\_id, {

      role: 'user', content: request.query

    }, {

      role: 'assistant', content: processedResponse.text,

      metadata: { sources: processedResponse.citations, model }

    });

    return processedResponse;

  }

}

## **10.3 System Prompt Architecture — Per Mode**

### **10.3.1 Student Tutor System Prompt Structure**

// Student Tutor System Prompt Components

const systemPrompt \= \[

  // 1\. Role definition (never changes)

  \`You are an academic tutor helping {{student\_name}} at {{school\_name}}.\`,

  // 2\. Curriculum constraint (critical for grounding)

  \`You are teaching {{subject}} for Grade {{grade}} following the {{board}} curriculum.\`,

  \`The student is currently on Chapter {{current\_chapter}}: {{chapter\_title}}.\`,

  \`Chapters already covered: {{covered\_chapters\_list}}.\`,

  \`Only explain concepts from chapters that have been covered in class.\`,

  // 3\. Student performance context

  \`Student performance context:\`,

  \`- Recent attendance rate: {{attendance\_rate}}%\`,

  \`- Known weak areas: {{weak\_topics\_list}}\`,

  \`- Last assessment score: {{last\_score}}/{{total\_marks}}\`,

  // 4\. Retrieved textbook context (injected per query)

  \`Relevant content from the textbook:\\n{{retrieved\_chunks\_formatted}}\`,

  // 5\. Behavioral constraints

  \`Rules:\`,

  \`- Ground explanations in the textbook content above\`,

  \`- Cite the chapter and section when referencing textbook content\`,

  \`- Do not introduce topics beyond the student's current chapter\`,

  \`- Keep explanations clear, structured, and grade-appropriate\`,

  \`- If the textbook content doesn't cover the question, say so clearly\`,

  \`- Never provide answers to exam questions — guide through understanding\`,

\].join('\\n');

### **10.3.2 Teacher Copilot System Prompt Structure**

// Teacher Copilot System Prompt Components

const systemPrompt \= \[

  // 1\. Role definition

  \`You are a teaching assistant for {{teacher\_name}} at {{school\_name}}.\`,

  // 2\. Class context

  \`Teaching: {{subject}} for {{section\_name}} (Grade {{grade}}, {{student\_count}} students).\`,

  \`Today's date: {{current\_date}}.\`,

  \`Current chapter: {{current\_chapter\_title}} (Chapter {{number}}).\`,

  \`Syllabus progress: {{percent\_complete}}% of {{subject}} completed for this term.\`,

  \`Days to next exam: {{days\_to\_exam}}.\`,

  // 3\. Class performance context

  \`Class performance summary:\`,

  \`- Average last assessment: {{class\_avg}}%\`,

  \`- Weak areas by student count: {{weak\_topics\_with\_counts}}\`,

  \`- Attendance last week: {{class\_attendance\_rate}}%\`,

  // 4\. Relevant textbook content

  \`Textbook reference for today's topic:\\n{{retrieved\_chunks}}\`,

  // 5\. Task constraints

  \`Assist with: lesson planning, assignment generation, quiz creation,\`,

  \`curriculum alignment, and classroom strategy. Be specific and actionable.\`,

\].join('\\n');

## **10.4 Conversation Memory Store**

Conversation continuity requires storing and retrieving multi-turn history within a session. The memory store must be fast, school-isolated, and automatically expire to manage storage costs.

\-- Conversation sessions table

CREATE TABLE ai\_sessions (

  id           UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

  school\_id    UUID NOT NULL,

  user\_id      UUID NOT NULL REFERENCES users(id),

  mode         VARCHAR(30) NOT NULL,  \-- 'student\_tutor'|'teacher\_copilot'|'admin\_assistant'

  subject\_id   UUID,

  started\_at   TIMESTAMPTZ DEFAULT now(),

  last\_active  TIMESTAMPTZ DEFAULT now(),

  expires\_at   TIMESTAMPTZ DEFAULT now() \+ INTERVAL '8 hours'

);

\-- Conversation turns table

CREATE TABLE ai\_session\_turns (

  id           UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

  session\_id   UUID NOT NULL REFERENCES ai\_sessions(id) ON DELETE CASCADE,

  school\_id    UUID NOT NULL,

  turn\_index   SMALLINT NOT NULL,

  role         VARCHAR(10) NOT NULL,  \-- 'user'|'assistant'

  content      TEXT NOT NULL,

  sources      JSONB DEFAULT '\[\]',    \-- textbook chunk citations

  model\_used   VARCHAR(50),

  tokens\_used  INTEGER,

  created\_at   TIMESTAMPTZ DEFAULT now()

);

\-- Auto-expire old sessions (scheduled cleanup job)

DELETE FROM ai\_sessions WHERE expires\_at \< now() \- INTERVAL '24 hours';

## **10.5 Model Router — Cost Optimization**

Running all queries through claude-sonnet would provide the best quality but at 5–8x the cost of claude-haiku. The model router selects the appropriate model based on query complexity and mode:

| Query Type | Model Selected | Rationale |
| :---- | :---- | :---- |
| Student: simple definition lookup | claude-haiku-4-5 | Textbook grounding does the heavy lifting; generation is straightforward |
| Student: multi-step problem explanation | claude-sonnet-4-6 | Requires coherent multi-step reasoning and structured output |
| Student: practice question generation | claude-haiku-4-5 | Templated generation; low creativity requirement |
| Teacher: lesson plan generation | claude-sonnet-4-6 | Complex structured output requiring curriculum understanding |
| Teacher: quick quiz generation | claude-haiku-4-5 | Templated question generation from retrieved content |
| Admin: operational query (simple) | claude-haiku-4-5 | Summarizing structured signal data; low reasoning complexity |
| Admin: cross-department analysis | claude-sonnet-4-6 | Requires synthesis across multiple data sources and domains |
| Admin: inspection readiness report | claude-sonnet-4-6 | Complex structured report requiring comprehensive analysis |

| SCHOOL ONBOARDING ENGINE *The Complete Configuration, Seeding & Activation System for New Schools* |
| :---: |

# **11\. School Onboarding Engine**

The School Onboarding Engine orchestrates the complete process of bringing a new school onto the Mintrix platform — from the first account creation through to full operational activation. It is not a single form or wizard; it is a multi-phase, stateful process that spans hours to days depending on school complexity and integration requirements.

Poor onboarding is the single largest predictor of churn in school software. If the school does not see value in the first 30 minutes, a switch to 'just use the old system' becomes politically easy for resistant staff. The Onboarding Engine must be engineered to deliver visible institutional value as fast as possible, even before full configuration is complete.

## **11.1 Onboarding State Machine**

type OnboardingPhase \=

  | 'account\_created'

  | 'school\_profile\_complete'

  | 'departments\_configured'

  | 'academic\_config\_complete'

  | 'staff\_imported'

  | 'students\_imported'

  | 'erp\_integration\_configured'     // optional

  | 'policy\_engine\_activated'

  | 'ai\_features\_initializing'       // background: textbook indexing running

  | 'ai\_features\_active'

  | 'fully\_operational'

// Phase dependencies (cannot proceed without completing prerequisite phases)

const phaseGraph \= {

  departments\_configured:       \['school\_profile\_complete'\],

  academic\_config\_complete:      \['departments\_configured'\],

  staff\_imported:                \['school\_profile\_complete'\],

  students\_imported:             \['staff\_imported'\],

  policy\_engine\_activated:       \['academic\_config\_complete', 'students\_imported'\],

  ai\_features\_initializing:      \['academic\_config\_complete'\],

  ai\_features\_active:            \['ai\_features\_initializing'\],  // auto-transitions when indexing completes

  fully\_operational:             \['policy\_engine\_activated', 'students\_imported'\],

};

// Schools can reach 'fully\_operational' without 'ai\_features\_active'

// Operational governance works independently of AI features

## **11.2 Phase-by-Phase Onboarding Detail**

### **Phase 1: School Profile & Board Configuration (5–10 minutes)**

The foundation of all subsequent configuration. Getting this right determines which presets are loaded.

| Field / Decision | Implementation Detail |
| :---- | :---- |
| School legal name, display name | Stored in schools table. Display name used across UI and notifications. |
| Board type (CBSE / ICSE / State / IB) | Triggers board preset loader: loads default policies, curriculum structure, compliance document types, holiday calendar template. |
| School type (Day / Boarding / Day+Boarding) | Affects which modules are recommended (boarding schools need transport \+ hostel). |
| Grades offered (e.g. Nursery to Class 12\) | Creates grade records; seeds section templates (e.g. Sections A–D per grade). |
| Estimated student count | Used for capacity planning in database provisioning tier. |
| Academic year start/end month | Seeds academic year record; used for all date-relative calculations. |
| School timezone | All timestamps stored in UTC; displayed in school timezone. |
| Primary admin account | Creates Super Admin user; sends activation email with onboarding guide. |

### **Phase 2: Department & Module Activation (10–15 minutes)**

Schools choose which operational systems are active. Inactive systems' modules, policies, and UI elements are hidden from all users.

// Departments available for activation

type Department \=

  | 'academics'          // MANDATORY — always active

  | 'finance'            // highly recommended

  | 'hr\_staff'           // required for substitution policies

  | 'admissions'         // if school manages admissions via Mintrix

  | 'transport'          // if school has buses

  | 'library'            // if school has a library

  | 'labs'               // if school has science/computer labs

  | 'events\_activities'  // for trips, Olympiads, cultural events

  | 'compliance'         // strongly recommended for formal schools

  | 'communication';     // parent communication features

// When a department is activated, the Onboarding Engine:

// 1\. Creates department record with default head role

// 2\. Loads department-specific activity definitions into school registry

// 3\. Loads department-specific policy templates

// 4\. Creates department-specific UI sections in admin dashboard

// 5\. Adds relevant onboarding sub-steps for that department

### **Phase 3: Academic Structure Configuration (15–20 minutes)**

Academic Configuration Checklist:

  □ Confirm section names per grade (e.g. 8A, 8B, 8C)

  □ Set maximum section capacity per grade

  □ Configure subject list per grade

  □ Map subjects to board curriculum codes (for syllabus preset loading)

  □ Set academic calendar:

     • Term 1 and Term 2 dates (or semester dates)

     • Holiday list (can import from board calendar template)

     • Examination dates (approximate — can be updated later)

  □ Set attendance configuration:

     • Attendance model: daily | per-period

     • Class period timing (for attendance window calculation)

  □ Enable AI academic features (triggers textbook indexing in background)

  RESULT: Academic structure is fully seeded. Timetable builder activated.

          Background: NCERT/board textbook indexing starts for configured grades.

### **Phase 4: Staff Import (10–15 minutes)**

// Staff import accepts CSV with the following columns:

// Required: full\_name, email, role

// Optional: employee\_id, phone, subjects\[\], sections\_assigned\[\], department

// Roles available during import:

// 'principal' | 'vice\_principal' | 'coordinator' | 'teacher'

// | 'admin' | 'finance\_admin' | 'transport\_admin' | 'librarian'

// After import, system:

// 1\. Creates user accounts for each staff member

// 2\. Sends activation emails with role-appropriate onboarding guide

// 3\. Creates teacher-subject-section mappings from import data

// 4\. For teachers with assigned sections: timetable scaffold is created

// Validation during import:

// \- Duplicate email detection

// \- Invalid role names flagged

// \- Missing required fields reported per row

// \- Maximum 500 staff per import batch (multiple batches allowed)

### **Phase 5: Student Import (15–20 minutes)**

// Student import CSV columns:

// Required: full\_name, grade, section

// Highly recommended: roll\_number, dob, admission\_number

// Optional: parent\_name, parent\_phone, parent\_email, address

//           erp\_student\_id (critical if ERP integration follows)

// After import, system:

// 1\. Creates student records with enrollment for current academic year

// 2\. Creates parent accounts if parent contact info provided

// 3\. Sends welcome SMS/email to parents if communication module active

// 4\. Initializes student risk metrics (all at default/null — will build over time)

// 5\. If ERP integration is configured, begins identity mapping

// Section assignment validation:

// \- Section must exist (created in Phase 3\)

// \- Section capacity check — warn if import would exceed configured max

// \- Duplicate roll numbers within section flagged as errors

### **Phase 6: Policy Engine Activation (5 minutes)**

The Policy Activation wizard presents the admin with the recommended policy set for their board type, pre-loaded with sensible defaults. The admin reviews and adjusts thresholds.

// Policy Activation Wizard — Admin sees this screen:

Recommended Policies for CBSE Schools:

  ATTENDANCE POLICIES

  ✓ \[ON\]  Consecutive Absence Alert       Threshold: \[3\] days

  ✓ \[ON\]  Attendance Rate Warning          Threshold: \[75\]%

  ✓ \[ON\]  Exam Period Absence              (auto-calibrates to exam dates)

  ACADEMIC POLICIES

  ✓ \[ON\]  Assignment Non-Submission Alert  Threshold: \[3\] consecutive

  ✓ \[ON\]  Syllabus Behind Schedule         Threshold: \[75\]% at term-30d

  ○ \[OFF\] Teacher Absent No Substitution   (requires hr\_staff module)

  FINANCE POLICIES

  ✓ \[ON\]  Fee Overdue (First Notice)       Threshold: \[7\] days

  ✓ \[ON\]  Fee Overdue (Escalated)          Threshold: \[30\] days

  COMPLIANCE POLICIES

  ✓ \[ON\]  Document Expiry Warning          Threshold: \[30\] days before expiry

  ✓ \[ON\]  Inspection Readiness Alert       Threshold: Score \< \[80\]%

\[Activate Selected Policies\]

// On activation: policies written to school\_policy\_configs table.

// Policy Engine is now LIVE for this school.

## **11.3 Onboarding Progress Tracking**

\-- Onboarding progress table — persists state across sessions

CREATE TABLE school\_onboarding\_state (

  school\_id        UUID PRIMARY KEY REFERENCES schools(id),

  current\_phase    VARCHAR(50) NOT NULL DEFAULT 'account\_created',

  completed\_phases TEXT\[\]      NOT NULL DEFAULT '{}',

  phase\_data       JSONB       NOT NULL DEFAULT '{}',

  started\_at       TIMESTAMPTZ DEFAULT now(),

  last\_activity    TIMESTAMPTZ DEFAULT now(),

  completed\_at     TIMESTAMPTZ,

  onboarding\_admin UUID REFERENCES users(id),

  completion\_score INTEGER,    \-- 0-100: how complete the setup is

  blockers         TEXT\[\]      \-- things preventing 'fully\_operational'

);

\-- Completion score calculation:

\-- 100% \= all phases complete \+ at least 1 textbook indexed

\-- 80%  \= policy engine active \+ students imported (minimum viable)

\-- 50%  \= departments configured \+ staff imported (basic operational)

\-- 25%  \= school profile complete only

## **11.4 Onboarding Escape Hatches**

A critical design principle: the onboarding process must never be a blocker. Administrators with competing priorities will abandon a rigid wizard. Every phase must have an escape hatch — skip for now — that allows them to proceed to the next phase and return later. The system tracks which phases are incomplete and surfaces reminders as low-severity signals in the admin dashboard.

| ✔ Day-One Value Milestone The system is designed so that after completing only Phases 1–3 (School Profile \+ Departments \+ Academic Config) — approximately 30 minutes — the admin can see a live operational dashboard with their school's structure visible, the Teacher AI Copilot active for English and Math (using pre-indexed NCERT textbooks for their grade range), and the policy engine in 'simulation mode' showing what signals would fire once students are imported. This is the day-one value moment. |
| :---- |

| BACKGROUND JOB ENGINE *Scheduled Tasks, Async Processing & Operational Automation* |
| :---: |

# **12\. Background Job Engine**

The Background Job Engine handles all asynchronous, scheduled, and triggered background processing in Mintrix. It is the operational nervous system that keeps data fresh, policies evaluated, notifications sent, and embeddings indexed — all without blocking user-facing requests.

Technology selection: BullMQ (Redis-backed) is the recommended job queue for Phase 1–2. It provides persistent job storage (jobs survive Redis restarts via AOF), priority queues, job scheduling (cron), dead-letter queues, and excellent TypeScript support. At Phase 3+ scale (\> 500 schools), consider splitting high-volume queues to dedicated worker instances.

## **12.1 Queue Architecture**

| Queue Name | Concurrency | Job Types |
| :---- | :---- | :---- |
| event\_processing | 10 workers | Context enrichment, policy evaluation, signal generation for all new events |
| erp\_sync | 3 workers | Scheduled ERP data pulls, delta detection, event generation from ERP changes |
| ai\_requests | 5 workers | AI tutoring queries, copilot requests, admin assistant queries |
| embedding\_generation | 2 workers | Textbook chunk embedding, incremental re-embedding on textbook updates |
| notifications | 5 workers | SMS, WhatsApp, email, push notification dispatch |
| analytics | 2 workers | Signal aggregation, risk metric refresh, weekly report generation |
| maintenance | 1 worker | Database partition creation, old event archival, session cleanup, index maintenance |
| scheduled\_policies | 2 workers | Time-based policy checks (e.g. daily fee overdue scan, nightly risk metric refresh) |

## **12.2 Critical Scheduled Jobs**

| Job | Schedule | What It Does |
| :---- | :---- | :---- |
| daily\_attendance\_policy\_scan | Daily at 4:00 PM school-local-time | Scans all students for attendance threshold policies (consecutive absence, cumulative rate) |
| fee\_overdue\_scan | Daily at 6:00 AM | Queries all unpaid invoices past due date, generates fee.overdue events for newly overdue invoices |
| compliance\_document\_expiry\_scan | Daily at 7:00 AM | Checks all compliance documents for upcoming expiry, generates compliance.document.expiring events |
| risk\_metrics\_refresh | Nightly at 2:00 AM | Refreshes MATERIALIZED VIEW student\_risk\_metrics for all active schools |
| erp\_sync\_{school\_id} | Configurable per school (default: every 30 min) | Polls ERP connector for changes since last sync timestamp |
| monthly\_partition\_create | 1st of every month at 00:00 UTC | Creates next month's event table partition |
| session\_cleanup | Daily at 3:00 AM | Deletes expired AI session turns older than 30 days |
| signal\_escalation\_check | Every 5 minutes | Checks all open critical signals for escalation window breach, triggers escalation actions |
| embedding\_index\_maintenance | Weekly on Sunday at 1:00 AM | Runs VACUUM ANALYZE on textbook\_chunks table, rebuilds HNSW index if drift detected |
| weekly\_school\_summary | Monday at 7:00 AM school-local-time | Generates weekly signal summary for Principal role — delivered via notification |

## **12.3 Job Failure Handling**

// BullMQ Job Configuration — standard defaults for Mintrix jobs

const defaultJobOptions \= {

  attempts: 3,

  backoff: { type: 'exponential', delay: 2000 },  // 2s, 4s, 8s

  removeOnComplete: { count: 100, age: 86400 },   // keep last 100 or 24h

  removeOnFail: { count: 500 },                   // keep failed for investigation

};

// Critical jobs (ERP sync, signal escalation) override backoff:

const criticalJobOptions \= {

  ...defaultJobOptions,

  attempts: 5,

  backoff: { type: 'exponential', delay: 1000 },  // faster retry

  priority: 1,                                     // higher priority queue

};

// Dead-letter monitoring:

// Jobs that exhaust all retry attempts are moved to failed queue.

// A monitoring job runs every hour and generates 'system\_warning' signals

// for any failed jobs older than 1 hour in the critical queues.

// Engineering team is alerted via Slack/PagerDuty for critical queue failures.

| REAL-TIME ENGINE *Live Dashboard Updates, Attendance Views & Bus Tracking via WebSocket \+ SSE* |
| :---: |

# **13\. Real-Time Engine**

The Real-Time Engine delivers live data updates to connected clients without requiring page refreshes. This is essential for features like the live signal dashboard, the attendance marking live view (where teachers see confirmation as students are marked), and parent bus tracking.

## **13.1 Real-Time Architecture**

┌──────────────────────────────────────────────────────────────────────┐

│                      REAL-TIME ARCHITECTURE                          │

│                                                                      │

│  \[App Server 1\]   \[App Server 2\]   \[App Server N\]                   │

│        │                │                │                           │

│  \[WebSocket/SSE Handlers — per server\]                               │

│        │                │                │                           │

│  ┌─────┴────────────────┴────────────────┴─────┐                    │

│  │            REDIS PUB/SUB                     │                    │

│  │  (channels: school:{id}:signals,             │                    │

│  │             school:{id}:attendance,          │                    │

│  │             school:{id}:transport)           │                    │

│  └──────────────────────┬───────────────────────┘                   │

│                         │                                            │

│  \[Event Bus\] → \[RT Publisher\] → publishes to Redis channels         │

└──────────────────────────────────────────────────────────────────────┘

// WHY REDIS PUB/SUB as intermediary:

// Multiple app server instances can each handle WebSocket connections

// Redis acts as the cross-instance broadcast mechanism

// Server 1's connected clients receive updates from events processed by Server 2

## **13.2 Real-Time Feature Registry**

| Feature | Protocol | Update Payload |
| :---- | :---- | :---- |
| Admin Signal Dashboard | WebSocket | { type: 'signal\_new' | 'signal\_updated', signal: Signal } |
| Live Attendance View | WebSocket | { type: 'attendance\_update', student\_id, status, section\_id } |
| Class Coverage Alerts | WebSocket | { type: 'coverage\_gap\_signal', affected\_sections\[\] } |
| Fee Payment Notification | WebSocket (admin) | { type: 'payment\_received', student\_id, amount, invoice\_id } |
| Parent Bus Tracking | SSE (one-way) | { type: 'bus\_position', bus\_id, lat, lng, eta\_minutes } |
| Exam Results Live Upload | WebSocket | { type: 'marks\_uploaded', section\_id, subject\_id, completion\_pct } |
| Admission Pipeline Updates | WebSocket | { type: 'application\_status\_changed', application\_id, new\_status } |

| NOTIFICATION & COMMUNICATION ENGINE *Multi-Channel Outbound Communication Infrastructure* |
| :---: |

# **14\. Notification & Communication Engine**

The Notification Engine handles all outbound communication from Mintrix to users across multiple channels. In the Indian school context, the communication stack is specific: WhatsApp is the dominant parent communication channel, SMS is the fallback, push notifications serve app users, and email serves staff and administrators.

## **14.1 Channel Architecture**

| Channel | Primary Audience | Provider | Use Cases |
| :---- | :---- | :---- | :---- |
| WhatsApp | Parents | Meta Business API / Twilio | Attendance alerts, fee reminders, exam schedules, general notices |
| SMS | Parents (fallback) | Twilio / AWS SNS / MSG91 | Critical alerts when WhatsApp delivery fails, OTP, emergency notices |
| Push Notification | Staff with mobile app | FCM (Firebase) | Signal alerts, attendance reminders, substitution requests |
| Email | Staff, administrators | AWS SES / SendGrid | Weekly summaries, report generation, compliance alerts, account management |
| In-App Notification | All users | Internal WebSocket | Real-time signals, task assignments, system messages |

## **14.2 Notification Dispatch Flow**

// Notification dispatch triggered by Signal Generator or direct triggers

class NotificationEngine {

  async dispatch(trigger: NotificationTrigger): Promise\<void\> {

    // 1\. Load notification template

    const template \= await this.templates.get(

      trigger.template\_id, trigger.school\_id

    );

    // 2\. Resolve recipient list

    const recipients \= await this.recipientResolver.resolve(

      trigger.target\_spec, trigger.school\_id

    );

    // 3\. Render message per recipient (personalized)

    const messages \= recipients.map(r \=\> ({

      recipient: r,

      content: this.renderer.render(template, { ...trigger.data, ...r.profile })

    }));

    // 4\. Apply DND rules (don't send after 9 PM school-local-time, etc.)

    const filtered \= messages.filter(m \=\> this.dnd.allowed(m.recipient));

    // 5\. Route each recipient to preferred/available channel

    for (const msg of filtered) {

      const channel \= this.channelRouter.select(msg.recipient, trigger.priority);

      await this.queue.add('notifications', {

        channel, message: msg.content, recipient: msg.recipient

      });

    }

    // 6\. Log dispatch record (for delivery tracking)

    await this.log.recordDispatch(trigger, messages.length);

  }

}

## **14.3 WhatsApp-Specific Implementation**

WhatsApp is the highest-priority channel for parent communication. Implementation requires Meta Business API registration and approved message templates. Key technical constraints:

* Only pre-approved WhatsApp template messages can be sent outside a 24-hour window — free-form messages can only be sent within 24 hours of the parent initiating a conversation

* Each notification type requires a separately approved WhatsApp template (attendance alert, fee reminder, exam notice, etc.)

* Templates are registered at the school level — each school's WhatsApp Business account has its own template set

* Delivery receipts (sent/delivered/read) are available via webhook and stored for compliance tracking

// WhatsApp Template Example: Attendance Alert

// Template name: 'attendance\_absent\_alert\_v1'

// Template body (as approved by Meta):

// 'Dear {{1}}, {{2}} was marked absent today ({{3}}). Please contact the school if needed.'

// Runtime rendering:

const whatsappMessage \= {

  template\_name: 'attendance\_absent\_alert\_v1',

  parameters: \[

    parent\_name,

    student\_name,

    format(attendance\_date, 'dd MMM yyyy')

  \]

};

## **14.4 Notification Preferences & DND Rules**

\-- Per-school notification preferences

CREATE TABLE school\_notification\_config (

  school\_id            UUID PRIMARY KEY REFERENCES schools(id),

  whatsapp\_enabled     BOOLEAN DEFAULT TRUE,

  sms\_enabled          BOOLEAN DEFAULT TRUE,

  email\_enabled        BOOLEAN DEFAULT TRUE,

  dnd\_start\_hour       SMALLINT DEFAULT 21,  \-- 9 PM

  dnd\_end\_hour         SMALLINT DEFAULT 7,   \-- 7 AM

  exam\_period\_dnd\_override BOOLEAN DEFAULT TRUE  \-- allow critical alerts in DND during exams

);

\-- Per-parent notification preferences

CREATE TABLE parent\_notification\_preferences (

  parent\_id              UUID REFERENCES parents(id),

  school\_id              UUID NOT NULL,

  preferred\_channel      VARCHAR(20) DEFAULT 'whatsapp',

  attendance\_alerts      BOOLEAN DEFAULT TRUE,

  fee\_reminders          BOOLEAN DEFAULT TRUE,

  exam\_notifications     BOOLEAN DEFAULT TRUE,

  general\_notices        BOOLEAN DEFAULT TRUE,

  language               VARCHAR(10) DEFAULT 'en'

);

# **15\. Cross-Engine Data Flow Reference**

This section documents the precise data flows between all engines for the five most operationally significant scenarios. These flows serve as the authoritative integration test specification — every stated data transformation and handoff must be verifiable in automated tests.

## **15.1 Flow: Student Absent on Consecutive Days**

Teacher marks student absent in mobile app

  │

  ▼  \[Activity Definition Engine\]

  Validates 'attendance.marking' activity payload

  Checks: is\_within\_attendance\_window? → YES

  Produces event\_type: 'academic.attendance.absent'

  │

  ▼  \[Event Bus\]

  Persists to events table (idempotency\_key: school+student+date+absent)

  Broadcasts on Redis channel: school:{id}:academics

  │

  ├──▶  \[Real-Time Engine\]

  │     Updates live attendance view for coordinator dashboard

  │

  └──▶  \[Context Enrichment Engine\]

        Loads: student profile, attendance\_streak (-3), calendar context

        Builds EnrichedEvent with context bundle

        │

        ▼  \[Policy Engine\]

        Routes to: attendance.consecutive\_absence policy

        Evaluates: attendance\_streak \<= \-3  →  CONDITION MET

        Also evaluates: is\_exam\_week \= FALSE  →  'exam\_period' policy: SKIP

        │

        ▼  \[Signal Generation Engine\]

        Creates Signal: type=attendance\_risk, severity=medium

        Title: 'Arjun Mehta — Attendance Risk'

        Summary: 'Arjun Mehta has been absent for 3 consecutive days.'

        Resolution options: \[Called parent, Initiated counseling, ...\]

        Assigns to: class\_teacher (per school signal ownership config)

        │

        ├──▶  \[Real-Time Engine\]

        │     Pushes signal\_new event to class teacher's WebSocket

        │

        └──▶  \[Notification Engine\]

              Sends WhatsApp to parent: 'Dear Mrs. Sharma, Arjun was absent...'

              Sends in-app notification to class teacher

## **15.2 Flow: Teacher Requests Leave**

Teacher submits leave request in app

  │

  ▼  \[Activity Definition Engine\]

  Validates 'leave.request' payload

  If school requires approval: creates pending approval record

  Produces event: 'hr.leave.requested'

  │

  ▼  \[Event Bus\] → \[Context Enrichment Engine\]

  Loads teacher profile, scheduled sections for leave dates

  Impact map: {affected\_entities: \[section\_8A, section\_9B, section\_10A\]}

  │

  ▼  \[Policy Engine\]

  Evaluates: does this leave affect any sections? → YES

  Triggers: 'hr.substitution.required' action

  │

  ▼  \[Signal Generation Engine\]

  Creates Signal: type=coverage\_gap, severity=high

  'Mrs. Priya Iyer on leave 12 Jan. 3 sections have no substitute assigned.'

  Resolution options: \[Assign substitute, Merge classes, Cancel classes\]

  │

  ├──▶  \[Background Job Engine\]

  │     Schedules: escalation check at \+2 hours if substitute not assigned

  │

  ├──▶  \[Real-Time Engine\]

  │     Pushes to admin dashboard immediately

  │

  └──▶  \[Notification Engine\]

        In-app notification to admin with quick-action: \[Assign Substitute\]

## **15.3 Flow: Student Queries AI Tutor**

Student opens AI Tutor, types: 'Explain photosynthesis with an example'

  │

  ▼  \[AI Orchestration Engine — Query Classifier\]

  Intent classified: concept\_explanation

  Mode: student\_tutor

  │

  ▼  \[AI Orchestration Engine — Context Loader\]

  Loads: student profile (Class 9B, Science, Chapter 6: Life Processes)

  Loads: syllabus position (Chapter 6 is current — Chapter 7 not yet covered)

  Loads: student risk (attendance\_rate\_30d: 82%, weak in: Nutrition)

  │

  ▼  \[RAG Knowledge Engine — Retrieval\]

  Query: 'photosynthesis example explanation'

  Filter: school\_id \+ subject=Science \+ grade=9 \+ chapter \<= 6

  Hybrid search: semantic \+ BM25

  Returns 8 chunks: definition, light reaction, dark reaction, 2 worked examples

  │

  ▼  \[AI Orchestration Engine — Prompt Builder\]

  Assembles system prompt with:

    \- Student context (Riya Sharma, Grade 9, Biology, Chapter 6\)

    \- 8 retrieved textbook chunks from NCERT Class 9 Science Chapter 6

    \- Conversation history (last 3 turns)

  │

  ▼  \[AI Orchestration Engine — LLM Client\]

  Routes to: claude-haiku-4-5 (concept explanation, moderate complexity)

  Response generated, citations extracted (Chapter 6, Section 6.1)

  │

  ▼  \[AI Orchestration Engine — Memory Store\]

  Saves turn to session history

  │

  ▼  Response delivered to student with textbook citation

## **15.4 Flow: School Onboarding — First Operational Day**

Day 0: School admin completes Phases 1-4 (Profile \+ Departments \+ Academic \+ Staff)

  │

  ▼  \[School Onboarding Engine\]

  Records phase: 'staff\_imported'

  Background: starts NCERT textbook indexing for configured grades

  │

Day 1 Morning: Admin imports 800 students via CSV

  │

  ▼  \[School Onboarding Engine\]

  Processes CSV: creates 800 enrollment records

  Sends parent welcome SMS to all parents with parent app link

  Records phase: 'students\_imported'

  Unlocks: Policy Activation Wizard

  │

Day 1 Afternoon: Admin activates policies

  │

  ▼  \[Policy Engine\]

  12 policies activated with CBSE defaults

  Policy engine status: LIVE

  Records phase: 'policy\_engine\_activated'

  Transitions to: 'fully\_operational'

  │

Day 1 4:00 PM: Background Job Engine runs daily\_attendance\_policy\_scan

  │  (No events yet — first day — no signals generated)

  │

Day 2 Morning: Teachers open mobile app, mark attendance

  │

  ▼  \[Activity Definition Engine\] → \[Event Bus\] → \[Policy Engine\]

  First real events generated. Signal pipeline fully operational.

  Admin Signal Dashboard shows first institutional intelligence.

# **16\. Engine Interdependency Map & Interface Contracts**

## **16.1 Full System Dependency Graph**

                    ┌─────────────────────────┐

                    │   Activity Definition    │

                    │        Engine           │

                    └────────────┬────────────┘

                                 │ produces: MintrixEvent

                                 ▼

                    ┌─────────────────────────┐

         ┌──────────│      EVENT BUS          │───────────────┐

         │          └────────────┬────────────┘               │

         │  RT push              │ event stream                │ event stream

         ▼                       ▼                             ▼

  ┌─────────────┐  ┌─────────────────────────┐    ┌───────────────────┐

  │  Real-Time  │  │  Context Enrichment     │    │  Analytics Sink   │

  │   Engine    │  │      Engine             │    │                   │

  └─────────────┘  └────────────┬────────────┘    └───────────────────┘

                                │ produces: EnrichedEvent

                                ▼

                   ┌─────────────────────────┐

                   │      POLICY ENGINE       │

                   └────────────┬────────────┘

                                │ produces: PolicyOutcome\[\]

                                ▼

                   ┌─────────────────────────┐

                   │   Signal Generation     │

                   │       Engine            │

                   └────────────┬────────────┘

              ┌─────────────────┼──────────────┐

              │                 │              │

              ▼                 ▼              ▼

     ┌──────────────┐  ┌──────────────┐  ┌────────────────┐

     │  Resolution  │  │ Notification  │  │  AI Context    │

     │   Engine     │  │   Engine      │  │  Provider      │

     └──────────────┘  └──────────────┘  └───────┬────────┘

                                                   │

                                                   ▼

                                      ┌─────────────────────┐

                                      │  AI Orchestration   │

                                      │     Engine          │

                                      └──────────┬──────────┘

                                                 │

                                      ┌──────────▼──────────┐

                                      │  RAG Knowledge      │

                                      │     Engine          │

                                      └─────────────────────┘

  ┌─────────────────────────────────────────────────────────────┐

  │  BACKGROUND JOB ENGINE — drives all scheduled operations    │

  │  ERP INTEGRATION ENGINE — feeds events into Event Bus       │

  │  SCHOOL ONBOARDING ENGINE — configures all other engines    │

  └─────────────────────────────────────────────────────────────┘

## **16.2 Interface Contracts Summary**

| From Engine | To Engine | Data Contract |
| :---- | :---- | :---- |
| Activity Definition Engine | Event Bus | MintrixEvent (fully formed, schema-validated, idempotency\_key set) |
| ERP Integration Engine | Event Bus | MintrixEvent with source='erp\_sync', erp\_record\_id in payload |
| Event Bus | Context Enrichment Engine | MintrixEvent (from persistence layer — guaranteed durable) |
| Context Enrichment Engine | Policy Engine | EnrichedEvent (raw event \+ context bundle — may have partial context) |
| Policy Engine | Signal Generation Engine | PolicyOutcome\[\] (triggered\_policy\_id, severity, actions\[\]) |
| Signal Generation Engine | Resolution Engine | Signal (fully formed with resolution\_options and audit trail initialized) |
| Signal Generation Engine | Notification Engine | NotificationTrigger (template\_id, target\_spec, data, priority) |
| Signal Generation Engine | Real-Time Engine | SignalEvent (lightweight: signal\_id, type, severity, school\_id) |
| RAG Knowledge Engine | AI Orchestration Engine | KnowledgeChunk\[\] (content, metadata, similarity\_score) |
| School Onboarding Engine | All Engines | SchoolConfig (activates and parameterizes each engine for new school) |

# **17\. Engineering Standards & Testing Doctrine**

Every engine described in this document must be implemented and tested to the standards defined in this section. These are not aspirational guidelines — they are engineering requirements. A pull request that ships a new engine feature without the required test coverage must not be merged.

## **17.1 Required Test Coverage Per Engine**

| Engine | Minimum Coverage | Mandatory Test Scenarios |
| :---- | :---- | :---- |
| Event Bus | 95% | Idempotency enforcement, dual-layer write ordering, Redis failure recovery, schema validation rejection, RLS isolation |
| Activity Definition Engine | 90% | Schema validation success/failure, authorization rejection, constraint enforcement, all 14 built-in activity types |
| Context Enrichment Engine | 85% | Null context graceful degradation, cache hit/miss, enrichment correctness for each context loader |
| Policy Engine | 99% | All 20+ built-in policies with correct condition evaluation, compound conditions, deduplication window, false-positive prevention |
| Signal Generation Engine | 90% | Signal schema correctness, escalation rule triggers, dedup prevention, lifecycle state machine transitions |
| ERP Integration Engine | 85% | Delta detection accuracy, identity resolution confidence tiers, schema normalization for each connector |
| RAG Knowledge Engine | 80% | Ingestion pipeline for PDF/EPUB, retrieval precision at grade/chapter filter, hallucination guard triggers |
| AI Orchestration Engine | 80% | Context assembly correctness, model routing logic, conversation history loading, system prompt construction |
| School Onboarding Engine | 90% | Phase transition validation, board preset loading, escape hatch correctness, policy activation simulation |
| Notification Engine | 85% | Channel routing logic, DND rules, template rendering, delivery logging |

## **17.2 Non-Negotiable Engineering Invariants**

15. Event Bus writes to PostgreSQL BEFORE Redis broadcast. This order must be enforced with a database transaction that wraps both operations.

16. Policy Engine NEVER makes network calls during condition evaluation. All data required for evaluation must be present in the EnrichedEvent.

17. All database queries MUST operate with app.current\_school\_id set before execution. RLS must be tested in integration tests with cross-tenant query attempts.

18. AI Orchestration Engine MUST NOT expose school B's data to school A's users — session IDs must be scoped to school\_id in the memory store.

19. Notification Engine MUST log every dispatch attempt (success or failure) to the notification\_log table before any retry logic executes.

20. ERP Integration Engine MUST NOT write to the ERP's primary data tables without explicit write-back configuration being active for the school.

21. Background Job Engine MUST drain the 'notifications' queue before 'analytics' queue on startup — user-facing communication is higher priority than analytics.

| END OF DOCUMENT *Mintrix Core Engines & Systems — Internal Engineering Reference v1.0* Confidential. Internal use only. All content proprietary to Mintrix AI. |
| :---: |

