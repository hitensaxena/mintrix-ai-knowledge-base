# **8\. ERP Integration Engine**

The ERP Integration Engine is one of the most strategically critical and technically complex components in Mintrix. It is what allows Mintrix to enter schools without displacing their existing ERP systems — it reads data from the ERP, normalizes it into the Mintrix data model, and feeds it into the Event Bus as first-class events, making ERP data participate in the intelligence pipeline alongside natively-generated Mintrix data.

The architecture must handle the reality that every ERP vendor has a different data model, different API capabilities, and different data quality. There is no standard school ERP API. The integration layer must be built for messiness, not for ideal conditions.

## **8.1 ERP Integration Architecture**

┌──────────────────────────────────────────────────────────────────────┐

│                     ERP INTEGRATION ENGINE                           │

│                                                                      │

│  [School ERP System]                                                 │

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

│                    [MINTRIX EVENT BUS]                               │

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

```typescript
// Example: Attendance record — normalized across 3 ERPs
// Fedena raw: { attendance_id, student_id, date, attendance_type: 'A'|'P'|'L' }
// Entab raw:  { rec_id, roll_no, att_date, att_status: 1|0|2, period_no }
// CSV raw:    { Student_Roll, Date, Present: 'Yes'|'No', Remarks }

// Mintrix Normalized Attendance Record:
interface NormalizedAttendanceRecord {
  erp_source_id:    string;     // 'fedena' | 'entab' | 'csv_import'
  erp_record_id:    string;     // original PK from ERP (for dedup)
  student_erp_id:   string;     // student's ID in ERP system
  student_id:       string;     // Mintrix student UUID (after mapping)
  date:             string;     // ISO date 'YYYY-MM-DD'
  status:           'present' | 'absent' | 'late' | 'excused';
  subject_id:       string | null;  // null if ERP records daily, not per-period
  period_number:    number | null;
  recorded_by:      string | null;  // teacher identifier if available
  source_timestamp: string;         // when ERP recorded this
}
```

// Connector implementations transform ERP-specific raw data → NormalizedRecord
// Delta detector: compares against events table (erp_record_id + erp_source_id)
// If new: generate event   If changed: generate corrective event
// If deleted from ERP: generate reversal event (rare but must be handled)

## **8.4 Student Identity Resolution — The Hardest Problem**

When ERP data is imported, Mintrix must correctly identify which ERP student record corresponds to which Mintrix student record. This is harder than it sounds because ERPs often have inconsistent name spellings, duplicate records, or use roll numbers that change year to year.

```typescript
// Student Identity Resolution Strategy (ranked by confidence)
// Method 1: Exact ERP ID match (if ERP student ID was captured during onboarding)
//   Confidence: HIGH — use as primary key when available
// Method 2: Admission number match
//   Confidence: HIGH — unique per school
// Method 3: Composite fuzzy match
//   Score = 0.4 * name_similarity + 0.3 * grade_match + 0.2 * dob_match + 0.1 * parent_match
//   Threshold: Score >= 0.85 → auto-map
//             Score 0.7–0.85 → flag for manual review
//             Score < 0.7   → unresolved (excluded from sync until mapped)
```

// Unresolved records surface as 'ERP Sync Warning' signals in admin dashboard
// Admin manually confirms or rejects mappings through the identity resolution UI

## **8.5 ERP Integration Onboarding Sequence**

Connecting an ERP to Mintrix follows a precise sequence that cannot be shortened. Attempting to skip steps leads to data quality failures that are expensive to correct.

1.  ERP Vendor Selection: Admin selects their ERP from the supported list, or selects 'Generic CSV' for unsupported ERPs
2.  Connection Configuration: Connector-specific credentials are collected (API key, database credentials, SFTP path, depending on mode)
3.  Connection Test: System attempts a connection and validates that required data tables/endpoints are accessible
4.  Initial Data Pull: First full data extraction — typically 1–5 minutes for schools up to 2,000 students
5.  Identity Mapping Session: Admin reviews auto-mapped student identities and resolves ambiguous cases through the mapping UI
6.  Historical Event Generation: System generates historical events from the imported data (last 90 days by default) to populate the context enrichment engine
7.  Sync Schedule Configuration: Admin sets sync frequency (default: every 30 minutes for API mode, every 60 minutes for file mode)
8.  Ongoing Sync Monitoring: ERP sync health is surfaced as a system signal — integration errors surface as 'erp_sync_warning' signals

| ⚠ Data Sovereignty Principle Mintrix never writes student or financial data back to the ERP's primary database without explicit school administrator consent and a configured write-back policy. The default integration mode is read-only. Write-back is an advanced feature enabled only when the school has explicitly enabled bi-directional sync and the ERP connector supports it safely. |
| :---- |

---
Parent Document: [[Core Engines Overview]]
Related: [[Event Bus Engine]], [[School Onboarding Engine]]
