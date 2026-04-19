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

│  Output: EnrichedEvent (raw event + context bundle)                 │

└─────────────────────────────────────────────────────────────────────┘

## **4.2 Enriched Event Schema**

```typescript
interface EnrichedEvent extends MintrixEvent {
  context: {
    // ── Subject Profile ──────────────────────────────────────────────
    subject_profile: {
      display_name:       string;
      grade:              number | null;
      section:            string | null;
      enrollment_date:    string | null;
      tags:               string[];       // e.g. ['new_student', 'scholarship']
      parent_contact:     ContactInfo | null;
    };

    // ── Historical Statistics (rolling window) ───────────────────────
    history: {
      attendance_rate_30d:    number | null;  // 0–100
      attendance_streak:      number;          // consecutive absences (negative) or present (positive)
      fee_payment_track:      'good' | 'late' | 'defaulter' | null;
      academic_risk_score:    number | null;  // 0–1.0
      last_parent_contact:    string | null;  // ISO date
      previous_incidents:     number;         // count of signals in last 30 days
    };

    // ── Calendar Context ─────────────────────────────────────────────
    calendar: {
      days_to_next_exam:      number | null;
      days_to_term_end:       number | null;
      is_exam_week:           boolean;
      is_reporting_period:    boolean;
      upcoming_inspection:    string | null;  // ISO date or null
      academic_week_number:   number;
    };

    // ── Impact Map ───────────────────────────────────────────────────
    impact: {
      affected_entities:    { id: string; type: string; relation: string }[];
      cascading_risk:       'none' | 'low' | 'medium' | 'high';
    };

    // ── Risk Classification ──────────────────────────────────────────
    risk: {
      on_watchlist:         boolean;
      existing_open_signals: number;
      risk_level:           'green' | 'amber' | 'red';
      risk_factors:         string[];
    };
  };
}
```

## **4.3 Context Loaders — Implementation Detail**

### **4.3.1 Subject Profile Loader**

The Subject Profile Loader fetches the complete institutional profile of the event's subject entity. It uses a multi-level cache to avoid repeated database reads for the same subject across burst events.

```typescript
// Cache Strategy for Subject Profiles
// L1: In-process memory cache (1-minute TTL, LRU eviction)
// L2: Redis cache (15-minute TTL)
// L3: PostgreSQL primary (always fresh)

class SubjectProfileLoader {
  async load(subject_id: string, school_id: string): Promise<SubjectProfile> {
    const cacheKey = `profile:${school_id}:${subject_id}`;
    return this.cache.getOrSet(cacheKey, async () => {
      const student = await this.db.query(`
        SELECT s.*, e.section_id, e.grade, g.display_name as grade_name,
               sec.name as section_name, p.contact as parent_contact
        FROM students s
        JOIN enrollments e ON e.student_id = s.id
        JOIN grades g ON g.id = e.grade_id
        JOIN sections sec ON sec.id = e.section_id
        LEFT JOIN parents p ON p.student_id = s.id
        WHERE s.id = $1 AND s.school_id = $2
        AND e.academic_year = current_setting('app.academic_year')
      `, [subject_id, school_id]);
      return this.mapper.toProfile(student);
    }, { ttl: 900 }); // 15 min
  }
}
```

### **4.3.2 Historical Pattern Analyzer**

This loader computes rolling statistical measures for the subject. These are computationally more expensive than profile loading, so they use a dedicated materialized view that is refreshed nightly and on-demand when fresh data is critical.

```sql
-- Materialized view for student risk metrics (refreshed nightly + on signal triggers)
CREATE MATERIALIZED VIEW student_risk_metrics AS
SELECT
  s.id AS student_id,
  s.school_id,
  -- Attendance rate (last 30 days)
  ROUND(
    100.0 * COUNT(*) FILTER (WHERE a.status = 'present') /
    NULLIF(COUNT(*) FILTER (WHERE a.status IN ('present','absent','late')), 0)
  , 2) AS attendance_rate_30d,
  -- Current consecutive absence streak (negative = absences)
  (
    SELECT COALESCE(-COUNT(*), 0)
    FROM attendance_records ar
    WHERE ar.student_id = s.id
    AND ar.status = 'absent'
    AND ar.date > (
      SELECT MAX(date) FROM attendance_records
      WHERE student_id = s.id AND status = 'present'
    )
  ) AS attendance_streak,
  -- Fee payment track
  CASE
    WHEN COUNT(*) FILTER (WHERE fi.status = 'overdue') = 0 THEN 'good'
    WHEN COUNT(*) FILTER (WHERE fi.status = 'overdue') <= 2 THEN 'late'
    ELSE 'defaulter'
  END AS fee_payment_track,
  -- Academic risk score (composite 0-1.0)
  LEAST(1.0,
    0.4 * (1 - COALESCE(attendance_rate_30d, 100) / 100.0) +
    0.4 * COALESCE(assessment_risk_component, 0) +
    0.2 * COALESCE(engagement_risk_component, 0)
  ) AS academic_risk_score
FROM students s
LEFT JOIN attendance_records a ON a.student_id = s.id
  AND a.date >= CURRENT_DATE - INTERVAL '30 days'
LEFT JOIN fee_invoices fi ON fi.student_id = s.id
  AND fi.academic_year = EXTRACT(YEAR FROM CURRENT_DATE)::text
GROUP BY s.id, s.school_id;

CREATE UNIQUE INDEX ON student_risk_metrics (student_id);
CREATE INDEX ON student_risk_metrics (school_id, academic_risk_score DESC);
```

### **4.3.3 Calendar Context Injector**

The Calendar Context Injector maps the event's timestamp to the school's academic calendar, surfacing exam proximity, term progress, and scheduled institutional events that affect how signals should be interpreted.

```typescript
class CalendarContextInjector {
  async inject(event: MintrixEvent): Promise<CalendarContext> {
    const calendar = await this.calendarService.getForSchool(event.school_id);
    const today = new Date(event.occurred_at);
    return {
      days_to_next_exam:    calendar.nextExamDate
                             ? differenceInDays(calendar.nextExamDate, today)
                             : null,
      days_to_term_end:     differenceInDays(calendar.termEndDate, today),
      is_exam_week:         calendar.examPeriods.some(p => isWithinInterval(today, p)),
      is_reporting_period:  calendar.reportingPeriods.some(p => isWithinInterval(today, p)),
      upcoming_inspection:  calendar.inspectionDates.find(d => d > today)?.toISOString() ?? null,
      academic_week_number: calendar.getWeekNumber(today),
    };
  }
}
```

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

| ⚠ Enrichment Degradation Handling The Context Enrichment Engine must NEVER fail or block event processing due to missing context data. If a context loader returns null or times out, the event is enriched with partial context and flagged with an enrichment_quality score. Policy evaluation proceeds with whatever context is available — it never blocks on complete context. |
| :---- |

---
Parent Document: [[Core Engines Overview]]
Related: [[Event Bus Engine]], [[Policy Engine]]
