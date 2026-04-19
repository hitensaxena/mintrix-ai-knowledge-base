# Extensibility Architecture

> How Mintrix handles everything it cannot predict. Three-layer architecture — Dimension Tables (L1) for groupings, JSONB Metadata (L2) for scalar attributes, Schema-Driven Activities (L3) for workflows. Prevents the schema-pollution trap that every school ERP has fallen into. Canonical reference for every schema or configuration decision.

---

## §0. Problem statement

Every school has accumulated institutional logic — terminology, classifications, workflows, custom groupings — built over decades. No product team can enumerate this in advance. 1.5 million schools means ~15 million locally-important concepts Mintrix has never heard of.

The instinct, when any school raises a gap, is to add a column or a table: `houses`, `blood_group`, `prefect_type`. This instinct is **wrong**. Not because the concepts are unimportant, but because the approach pollutes the schema permanently. By the 50th hardcoded-column decision, the `students` table has 340 columns (Fedena) and every new school requires a migration.

**The correct frame:** build a system that handles what we cannot predict. Not a bigger schema — a more adaptive one.

### 0.1 Taxonomy of unknowns

Four categories of concept Mintrix cannot pre-enumerate:

| Category | Examples |
|---|---|
| **Student groupings beyond class/section** | Houses (Raman, Tagore, ...), sports teams (Cricket XI, Athletics), cultural groups (Drama, Choir, Bharatanatyam), academic tracks (Advanced Math, Remedial Reading, Gifted), prefect/monitor system, NCC/NSS units, scholarship cohorts (Merit, RTE, Sports quota), special-needs groups (IEP, counselling, hearing-impaired) |
| **Entity attributes that vary by school** | Student: blood group, mother tongue, distance from school, mode of commute, religion, caste (compliance), uniform size, photo consent, medical conditions. Teacher: NCC rank, first-aid cert, specialisation certificates, alumni status. Parent: annual income, alumni status, employer, communication language |
| **Operational classifications that vary** | Fee heads (3–14 per school), leave types (varies by state labour rules + school policy), exam types (Unit Test / Half-Yearly / Pre-Board / Mock / Viva), attendance statuses (not just Present/Absent) |
| **Workflows that are school-specific** | Daily sick report (some schools have nurse, some don't), visitor register, canteen balance, alumni relations, lost-and-found log, textbook store issue |

None of this can be hardcoded. All of it must be configurable.

---

## §1. Five approaches evaluated

| Approach | Mechanism | Fit | Fatal flaw |
|---|---|---|---|
| 1. Hardcoded column expansion | Add a column per concept | ❌ No | Schema unmaintainable in 18 months; every new school = migration; permanent catch-up |
| 2. Entity-Attribute-Value (EAV) | `(entity_id, key, value)` triples | ⚠️ Partial | Performance degrades at scale; no type safety; complex reporting SQL. Magento used it — widely regretted. |
| 3. JSONB metadata column | JSONB blob per entity row | ✅ Layer 2 | No FKs inside JSONB; must validate at app layer |
| 4. Dimension / classification tables | Generic tables for any named grouping | ✅ Layer 1 | Requires thoughtful design; adds join complexity; worth it |
| 5. Schema-driven activity config | New workflows via JSON Schema | ✅ Layer 3 | High initial engineering; permanent solution; already partially in place via [[Activity Definition Engine]] |

No single approach solves all four categories. **The answer is the three layers used together.**

---

## §2. Three-layer architecture

| Layer | Purpose | Solves |
|---|---|---|
| **L1 Dimension Tables** | Generic grouping + classification tables. Any entity can belong to any named group. | Groupings (houses, teams, clubs), classifications (fee heads, leave types, attendance statuses, exam types) |
| **L2 JSONB Metadata** | JSONB column per core entity + a field-definition registry. | Custom scalar attributes (blood group, mother tongue, distance, uniform size) |
| **L3 Schema-Driven Activities** | New activity types defined by JSON Schema `payload_schema`. | Custom workflows (sick report, visitor register, canteen top-up) |

---

## §3. Layer 1 — Dimension Tables

### 3.1 Purpose

A House is a grouping of students. A Sports Team is a grouping. A Scholarship Category is a classification. A Leave Type is a classification on leave requests. All share the same structure: named category applied to entities, with optional metadata (colour, head person, icon), optionally accumulating a score. Three generic tables + one log handle all of them permanently.

### 3.2 Schema

```sql
-- ==========================================================
-- TABLE 1 · dimension_types — defines the category of grouping
-- ==========================================================
CREATE TABLE dimension_types (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id       UUID NOT NULL REFERENCES schools(id),
  name            VARCHAR(100) NOT NULL,   -- "House" | "Sport" | "Leave Type" | "Fee Head"
  slug            VARCHAR(100) NOT NULL,   -- "house" | "sport" | "leave_type" | "fee_head"
  applies_to      TEXT[] NOT NULL,          -- ["student"] | ["teacher"] | ["student","teacher"]
  has_points      BOOLEAN DEFAULT FALSE,    -- does this type accumulate a score?
  has_head        BOOLEAN DEFAULT FALSE,    -- does each value have a designated head actor?
  has_colour      BOOLEAN DEFAULT FALSE,
  is_exclusive    BOOLEAN DEFAULT FALSE,    -- entity can belong to only ONE value?
  is_required     BOOLEAN DEFAULT FALSE,    -- every entity must have a value of this type?
  config          JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT now(),
  UNIQUE (school_id, slug)
);

-- ==========================================================
-- TABLE 2 · dimension_values — the actual instances
-- ==========================================================
CREATE TABLE dimension_values (
  id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id          UUID NOT NULL REFERENCES schools(id),
  dimension_type_id  UUID NOT NULL REFERENCES dimension_types(id),
  name               VARCHAR(100) NOT NULL,  -- "Raman" | "Red House" | "Casual Leave"
  slug               VARCHAR(100) NOT NULL,
  colour             VARCHAR(7),              -- "#DC2626" hex
  symbol             VARCHAR(10),             -- emoji / icon
  head_actor_id      UUID REFERENCES actors(id),
  display_order      INTEGER DEFAULT 0,
  metadata           JSONB DEFAULT '{}',      -- motto, founding year, ...
  is_active          BOOLEAN DEFAULT TRUE,
  created_at         TIMESTAMPTZ DEFAULT now(),
  UNIQUE (school_id, dimension_type_id, slug)
);

-- ==========================================================
-- TABLE 3 · entity_dimension_memberships — many-to-many link
-- ==========================================================
CREATE TABLE entity_dimension_memberships (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id           UUID NOT NULL REFERENCES schools(id),
  dimension_value_id  UUID NOT NULL REFERENCES dimension_values(id),
  entity_type         VARCHAR(50) NOT NULL,   -- "student" | "teacher" | "event" | ...
  entity_id           UUID NOT NULL,
  academic_year       VARCHAR(10),             -- "2025-26" | NULL = permanent
  role_in_group       VARCHAR(100),            -- "captain" | "vice_captain" | "member" | "house_master"
  assigned_at         TIMESTAMPTZ DEFAULT now(),
  assigned_by         UUID REFERENCES actors(id),
  UNIQUE (entity_type, entity_id, dimension_value_id, academic_year)
);

-- ==========================================================
-- TABLE 4 · dimension_points_log — APPEND-ONLY
-- No UPDATE, no DELETE. Corrections are new rows with negative points.
-- ==========================================================
CREATE TABLE dimension_points_log (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id           UUID NOT NULL REFERENCES schools(id),
  dimension_value_id  UUID NOT NULL REFERENCES dimension_values(id),
  points              INTEGER NOT NULL,        -- positive award / negative correction
  reason              TEXT NOT NULL,
  event_id            UUID,                     -- links to school_events if applicable
  awarded_by          UUID REFERENCES actors(id),
  awarded_at          TIMESTAMPTZ DEFAULT now()
);

-- Enforcement: append-only
CREATE RULE no_update_points AS ON UPDATE TO dimension_points_log DO INSTEAD NOTHING;
CREATE RULE no_delete_points AS ON DELETE TO dimension_points_log DO INSTEAD NOTHING;

-- Live leaderboard query (no materialised view at MLP scale)
SELECT
  dv.name,
  dv.colour,
  COALESCE(SUM(p.points), 0) AS total_points
FROM dimension_values dv
LEFT JOIN dimension_points_log p ON dv.id = p.dimension_value_id
JOIN dimension_types dt ON dv.dimension_type_id = dt.id
WHERE dt.slug = 'house' AND dt.school_id = :school_id
GROUP BY dv.id, dv.name, dv.colour
ORDER BY total_points DESC;
```

### 3.3 Every known school concept mapped to L1

| School concept | `applies_to` | Sample values | `is_exclusive` | `has_points` |
|---|---|---|---|---|
| Houses | `[student, teacher]` | Raman, Tagore, Subhash, Azad | ✓ | ✓ |
| Sports Teams | `[student]` | Cricket XI, Football XI, Chess | ✗ | ± |
| School Clubs | `[student, teacher]` | Drama, Eco, Science, Robotics | ✗ | ± |
| NCC Squadrons | `[student, teacher]` | Alpha, Bravo, Charlie | ✗ | ✗ |
| Leave Types | `[leave_request]` | Casual, Medical, Duty, Maternity | ✓ | ✗ |
| Fee Heads | `[fee_invoice]` | Tuition, Transport, Lab, Activity, Development | ✗ | ✗ |
| Prefect Roles | `[student]` | School Prefect, House Captain, Class Monitor | ✗ | ✗ |
| Scholarship Types | `[student]` | Merit, RTE, Sports, Need-based | ✗ | ✗ |
| Attendance Statuses | `[attendance_record]` | Present, Absent, Late, On Duty, Medical | ✓ | ✗ |
| Exam Types | `[exam]` | Unit Test, Half-Yearly, Pre-Board, Annual | ✓ | ✗ |
| Visitor Types | `[visitor_record]` | Parent, Official, Vendor, Contractor | ✓ | ✗ |
| Wing / Vertical | `[student, teacher]` | North Wing, South Wing | ✓ | ✓ |

**Core principle:** when the next school says they have Wings instead of Houses, or Battalions instead of Squadrons — **zero new code**. Admin creates a DimensionType in Settings; system handles it identically.

---

## §4. Layer 2 — JSONB Metadata

### 4.1 Purpose

A student's blood group does not generate governance signals. It does not affect the event pipeline. But the nurse needs it in emergencies. Adding a `blood_group` column — then `mother_tongue`, then `distance_km`, then `uniform_size` — is schema pollution.

The correct pattern: **every core entity has a `metadata JSONB` column. Schools define which custom fields they track via a field-definition registry.** Validation at app layer. Renderer reads definitions and displays the right widget automatically.

### 4.2 Schema

```sql
-- Step 1 · Add metadata column to every core entity table
ALTER TABLE students ADD COLUMN IF NOT EXISTS metadata JSONB DEFAULT '{}';
ALTER TABLE actors   ADD COLUMN IF NOT EXISTS metadata JSONB DEFAULT '{}';
ALTER TABLE events   ADD COLUMN IF NOT EXISTS metadata JSONB DEFAULT '{}';
-- events is append-only — metadata set at INSERT only, never updated

-- Step 2 · Field-definition registry
CREATE TABLE custom_field_definitions (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id         UUID NOT NULL REFERENCES schools(id),
  entity_type       VARCHAR(50) NOT NULL,    -- "student" | "teacher" | "parent"
  field_key         VARCHAR(100) NOT NULL,   -- "blood_group" | "mother_tongue"
  label             VARCHAR(200) NOT NULL,   -- "Blood Group" (UI)
  field_type        VARCHAR(50) NOT NULL,
    -- "text" | "number" | "date" | "boolean" | "select" | "multi_select"
  options           JSONB,                    -- for select: ["A+","A-","B+","B-","O+","O-","AB+","AB-"]
  is_required       BOOLEAN DEFAULT FALSE,
  is_visible_to     TEXT[] DEFAULT '{}',      -- ["parent","teacher","admin","nurse"]
  display_section   VARCHAR(100),             -- "Medical" | "Contact" | "Academic"
  display_order     INTEGER DEFAULT 0,
  validation_regex  VARCHAR(500),
  help_text         TEXT,
  created_at        TIMESTAMPTZ DEFAULT now(),
  UNIQUE (school_id, entity_type, field_key)
);
```

### 4.3 Fully-populated example

```json
{
  "blood_group":        "B+",
  "mother_tongue":      "Bhojpuri",
  "transport_zone":     "Zone-4-Sigra",
  "medical_conditions": "Mild asthma — carry inhaler",
  "previous_school":    "St. Mary Convent, Varanasi",
  "uniform_size":       "M",
  "rte_quota":          true,
  "distance_km":        4.2,
  "photo_consent":      true
}
```

### 4.4 Visibility enforcement

`is_visible_to[]` is enforced **at the API response layer**, not DB. Database stores everything. API strips fields that the requesting actor's role isn't allowed to see before returning. Parent requesting a student profile gets `blood_group` (if `visible_to` includes `parent`) but never `medical_conditions` (if `visible_to` = `[nurse, admin]` only).

### 4.5 What JSONB cannot do

- **No foreign keys inside JSONB.** You cannot link a student to a house via JSONB. Relationships always go through Layer 1 (`entity_dimension_memberships`) or a proper FK column.
- **No RLS inside JSONB.** RLS applies only at row level.
- **No referential integrity inside JSONB.** If a referenced record is deleted, the JSONB pointer silently breaks.

JSONB is for **scalar attributes only**: text, number, date, boolean, select, multi-select.

---

## §5. Layer 3 — Schema-Driven Activities

### 5.1 Purpose

Already partially in place via [[Activity Definition Engine]]. The `payload_schema` (JSON Schema v7) defines what data each activity captures. New workflow types can be added by writing a new JSON Schema — the form renders automatically, the event fires, signals can watch.

### 5.2 Example — custom Daily Sick Report

```sql
INSERT INTO activity_definitions (
  school_id, activity_type, display_name, domain,
  allowed_roles, payload_schema, produces_events, ui
) VALUES (
  :school_id,
  'health.sick_report',
  'Daily Sick Report',
  'health',
  '{"school_nurse","admin"}',
  $schema$
  {
    "type": "object",
    "required": ["student_id", "complaint", "action_taken"],
    "properties": {
      "student_id":      { "type": "string", "format": "uuid" },
      "complaint":       { "type": "string" },
      "temperature":     { "type": "number", "minimum": 95, "maximum": 106 },
      "action_taken":    { "type": "string", "enum": ["rest","medication","parent_called","sent_home"] },
      "parent_notified": { "type": "boolean" },
      "notes":           { "type": "string" }
    }
  }
  $schema$,
  '{"health.sick_report.submitted"}',
  '{"form_type":"modal","render_context":"admin_view"}'
);
```

Result: form renders automatically from the schema. Event fires on submit. Policy engine can evaluate it. **Zero new backend code written.**

### 5.3 When to use L3 vs L1

- **L3** when the concept is a *workflow that captures data on every occurrence* (sick report, visitor check-in, library book issue, lost-and-found entry).
- **L1** when the concept is a *stable classification applied to entities* (house, club, fee head).

Some concepts use both. *Leave request* uses L1 for leave-type classification + L3 (existing `leaves.request` activity) for the submission workflow.

---

## §6. Worked example — complete house system, zero hardcoded schema

### 6.1 Setup SQL

```sql
-- STEP 1 · Admin creates the House dimension type during onboarding
INSERT INTO dimension_types
  (school_id, name, slug, applies_to, has_points, has_colour, is_exclusive, has_head)
VALUES
  (:sgvm_id, 'House', 'house', '{"student","teacher"}',
   TRUE,  -- has_points
   TRUE,  -- has_colour
   TRUE,  -- is_exclusive
   TRUE); -- has_head

-- STEP 2 · Create the four houses
INSERT INTO dimension_values
  (school_id, dimension_type_id, name, slug, colour, symbol, head_actor_id)
VALUES
  (:sgvm_id, :house_type_id, 'Raman',   'raman',   '#DC2626', '🔴', :ramakant_sir_id),
  (:sgvm_id, :house_type_id, 'Tagore',  'tagore',  '#2563EB', '🔵', :sunita_maam_id),
  (:sgvm_id, :house_type_id, 'Subhash', 'subhash', '#059669', '🟢', :rakesh_sir_id),
  (:sgvm_id, :house_type_id, 'Azad',    'azad',    '#D97706', '🟡', :priya_maam_id);

-- STEP 3 · Assign students (at import or bulk assignment)
INSERT INTO entity_dimension_memberships
  (school_id, dimension_value_id, entity_type, entity_id, academic_year, role_in_group)
VALUES
  (:sgvm_id, :raman_id,  'student', :vikas_id,  '2025-26', 'member'),
  (:sgvm_id, :raman_id,  'student', :arjun_id,  '2025-26', 'house_captain'),
  (:sgvm_id, :tagore_id, 'student', :ananya_id, '2025-26', 'member'),
  (:sgvm_id, :raman_id,  'teacher', :sunita_id, '2025-26', 'house_master');

-- STEP 4 · Award points after Sports Day inter-house relay
INSERT INTO dimension_points_log
  (school_id, dimension_value_id, points, reason, event_id, awarded_by)
VALUES
  (:sgvm_id, :raman_id,   50, 'Sports Day: 100m Relay — 1st Place', :sports_day_id, :coord_id),
  (:sgvm_id, :tagore_id,  35, 'Sports Day: 100m Relay — 2nd Place', :sports_day_id, :coord_id),
  (:sgvm_id, :subhash_id, 20, 'Sports Day: 100m Relay — 3rd Place', :sports_day_id, :coord_id),
  (:sgvm_id, :raman_id,   15, 'Class IX Debate: 1st Place',         :debate_id,     :teacher_id);

-- STEP 5 · Correct a wrong points entry (append-only — no delete)
INSERT INTO dimension_points_log (school_id, dimension_value_id, points, reason, awarded_by)
VALUES (:sgvm_id, :tagore_id, -10, 'Correction: debate points overcounted by 10', :coord_id);
```

### 6.2 What L1 unlocks without new code

| Feature | Mechanism | Code required |
|---|---|---|
| House badge on student profile | Generic dimension reader queries memberships → returns name + colour | **None** |
| House colour in parent app | `dimension_values.colour` returned in student context | **None** |
| Inter-house event scoring | Event UI reads `dimension_values WHERE type=house`; writes `dimension_points_log` | Minor — event UI addition |
| Live leaderboard on Principal dashboard | Widget queries SUM(points) GROUP BY house | Minor — dashboard widget |
| House Master role | `head_actor_id` on dimension_value; signals visibility extended | Minor — role context |
| AI Copilot context | Context assembly reads student dimensions: "Vikas is House Captain of Raman." | **None** |
| Sibling house rule at admission | Lookup older sibling's house → assign same | Minor — admission logic |
| Signal: house falling behind | Policy: `points < avg * 0.5` at 30 days before Annual Day → House Master alert | Minor — one policy |

**Zero hardcoded schema.** The complete house system — house masters, points, leaderboard, sibling rule, badge, AI context, signals — runs on four generic dimension tables.

---

## §7. Validation rules — non-negotiables

### 7.1 L1 constraints

| Rule | Enforcement | Rationale |
|---|---|---|
| `is_exclusive=TRUE` → entity belongs to at most ONE value per type per academic year | UNIQUE trigger: `(entity_type, entity_id, dimension_type_id, academic_year)` | Houses are exclusive; sports teams are not. Constraint must match the flag. |
| `dimension_points_log` is APPEND-ONLY | DB rules: DO INSTEAD NOTHING on UPDATE/DELETE | Points history auditable. Corrections = new row with negative points + reason. |
| `entity_type` must be in `dimension_type.applies_to[]` | App-level check before INSERT | Cannot assign a student to a Fee Head. |
| `head_actor_id` must reference actor in same school | FK + RLS on `school_id` | Prevents cross-school corruption. |
| Cannot delete a dimension_type with active memberships | App guard: count memberships → 409 with count | Orphaned memberships break queries. |

### 7.2 L2 constraints

| Rule | Enforcement | Rationale |
|---|---|---|
| All metadata keys exist in `custom_field_definitions` | App validates keys before write; unknown → 400 | Prevents garbage accumulation |
| `field_type='select'`: value in `options[]` | App checks vs definition.options | Invalid option rejected |
| `is_visible_to[]` enforced at API response layer | API strips fields not in actor role | Medical data never exposed to parents |
| `is_required=TRUE`: warn, don't block entity creation | UI warning + flag in completeness score | Data can be filled gradually |
| No FKs inside JSONB | Code review | RLS + referential integrity cannot be enforced inside JSONB |

### 7.3 Hard anti-patterns (NEVER)

**Anti-pattern 1 — hardcoding school-specific fields as columns.** Never add `blood_group`, `house_id`, `mother_tongue`, `prefect_type` as columns to `students`, `actors`, or any core table. Grouping → L1. Scalar → L2. Hardcoded columns cannot be removed and accumulate as permanent dead weight.

**Anti-pattern 2 — separate tables for each grouping type.** Never create `houses`, `sports_teams`, `clubs` tables. Each duplicates membership logic and requires code per new type. Three dimension tables handle every grouping.

**Anti-pattern 3 — relationships inside JSONB.** Never store FKs/entity IDs inside JSONB. `{house_id: "uuid"}` in `student.metadata` bypasses referential integrity and RLS. All relationships go through `entity_dimension_memberships` or proper FK columns.

---

## §8. Product team decision tree

When a school requests something new, walk this tree **before writing any code**:

```
Q1: Is X a GROUP of entities?
    e.g. "our students are in houses / wings / squadrons / teams"
    YES → L1. Create DimensionType + DimensionValues. Admin configures. No code.
    NO  → Q2.

Q2: Is X an ATTRIBUTE of a single entity?
    e.g. "we track blood group for each student"
    YES → L2. Define a CustomFieldDefinition. Admin adds field. No code.
    NO  → Q3.

Q3: Is X a WORKFLOW that generates data?
    e.g. "our nurse submits a daily sick report"
    YES → L3. Define a new ActivityDefinition with JSON Schema.
         Small engineering: write the JSON Schema. No new backend code.
    NO  → Q4.

Q4: Do MANY schools need this?
    YES → Add to built-in Activity Library or board template presets.
    NO  → Leave as school-configurable.

Q5: Does X require a NET-NEW UI SURFACE?
    e.g. "a dedicated inter-house leaderboard screen"
    YES → Product feature. Scope + schedule it.
         But the data model is already ready. UI is new, not the architecture.
    NO  → Generic UI (profile fields, dimension display, points log) handles it.
```

### 8.1 Pre-answered request catalogue

| School asks for | Layer | Solution | Engineering effort |
|---|---|---|---|
| "We have a house system" | L1 | DimensionType: house · 4 DimensionValues · bulk assignment · points log | **None** — admin configures |
| "We track blood group" | L2 | `field_key=blood_group`, `field_type=select`, `options=[A+,A-,B+,B-,O+,O-,AB+,AB-]` | **None** — admin |
| "We have NCC squadrons" | L1 | DimensionType: NCC Squadron · applies_to=[student,teacher] · is_exclusive=FALSE | **None** — admin |
| "We have 8 fee heads" | L1 | DimensionType: Fee Head · applies_to=[fee_invoice] · 8 values | Minor — fee UI reads dimension |
| "Nurse files daily sick report" | L3 | ActivityDefinition: `health.sick_report` with JSON Schema | Small — write JSON Schema |
| "Scholarship type per student" | L1 | DimensionType: Scholarship · is_exclusive=FALSE | **None** — admin |
| "6 attendance statuses, not 2" | L1 | DimensionType: Attendance Status · is_exclusive=TRUE · 6 values | Medium — attendance UI + activity update |
| "Track how far students live" | L2 | `field_key=distance_km`, `field_type=number`, min=0, max=200 | **None** — admin |
| "Some parents are alumni" | L2 | On actor (parent): `field_key=is_alumni`, `field_type=boolean` | **None** — admin |
| "Inter-house Science Quiz scoring" | L1 + Event | Event in house_competition mode; point entry reads values; writes log | Minor — event UI |
| "Visitor register at gate" | L3 | ActivityDefinition: `admin.visitor.checkin`; gate guard as custom role via L1 | Medium — new role + activity |
| "Canteen balance top-up" | Novel | New financial ledger entity — NOT handled by L1/L2/L3 alone. Escalate. | Large — design first |

### 8.2 When to escalate to engineering

Escalate when the request requires:

- New UI surface (dedicated leaderboard, custom report page)
- New signal type not in the policy library
- Money movement or new financial ledger entity
- New hardware integration (biometric, GPS, tally)
- Student safety / medical data needing special access control design
- New approval-chain workflow not currently modelled

---

## §9. Build order

| Phase | Weeks | Deliverable | Blocked by |
|---|---|---|---|
| **Phase 0 — Foundation** | 1–2 | `ALTER TABLE students/actors/events ADD COLUMN metadata JSONB`. Create 4 dimension tables + `custom_field_definitions`. Enable RLS. Add UNIQUE for exclusive membership. Install APPEND-ONLY rules on points log. | Nothing |
| **Phase 1 — Admin UI: Dimensions** | 3–4 | Onboarding "Configure Groupings" screen. CRUD for DimensionTypes, DimensionValues. Bulk assignment post-student-import. Points entry form. | Phase 0 |
| **Phase 2 — Admin UI: Custom Fields** | 3–4 (parallel) | Custom Field Manager in Settings. Field type selector. Visibility controls. Dynamic renderer integrated into Student/Staff Profile. | Phase 0 |
| **Phase 3 — House Points UI** | 5–6 | Live leaderboard widget on Principal dashboard. House badge on student profile + parent app. House-aware event scoring mode. | Phase 1 |
| **Phase 4 — Context Integration** | 7–8 | Context Enrichment reads memberships. Teacher Copilot context includes house + clubs + prefect roles. Student profile in AI context includes house affiliation. | Phases 1–3 |
| **Phase 5 — New Signal Types** | 9–10 | `house_balance_critical` signal. `student_overloaded_groups` signal. `custom_field_incomplete` signal. | Phase 4 |

---

## §10. API contracts

### 10.1 Dimensions

```
GET  /api/v1/schools/:id/dimension-types
  → { dimension_types: [{
      id, name, slug, applies_to, has_points, is_exclusive,
      values: [
        { id, name, colour, total_points, member_count }, ...
      ]
    }, ...] }

POST /api/v1/schools/:id/entity-dimensions
  body: { entity_type, entity_id, dimension_value_id, role_in_group, academic_year }
  PRE-CHECK: if is_exclusive=TRUE, reject if existing membership for (entity,type,year) → 409
  (e.g. "Vikas is already in Raman House")

POST /api/v1/schools/:id/dimension-points
  body: { dimension_value_id, points, reason, event_id }
  PRE-CHECK: dimension_type.has_points must be TRUE → otherwise 400
  IMPORTANT: No PUT /dimension-points/:id endpoint exists — append-only
```

### 10.2 Custom Fields

```
GET  /api/v1/schools/:id/custom-fields?entity_type=student
  → { fields: [
      { field_key, label, field_type, options, is_required,
        display_section, is_visible_to }, ...
    ] }

PATCH /api/v1/students/:id/metadata
  body: { blood_group: "B+", mother_tongue: "Bhojpuri" }
  VALIDATE: every key exists in custom_field_definitions for this school/entity_type
  VALIDATE: select fields: value in options[]
  REJECT: unknown keys → 400 { error: "Unknown field: xyz" }

GET  /api/v1/students/:id
  Response's metadata field FILTERED by is_visible_to[] vs requesting actor role.
  Parent sees blood_group (if is_visible_to includes "parent").
  Parent does NOT see medical_conditions (is_visible_to = ["nurse","admin"] only).
```

### 10.3 RLS extension

```sql
ALTER TABLE dimension_types              ENABLE ROW LEVEL SECURITY;
ALTER TABLE dimension_values             ENABLE ROW LEVEL SECURITY;
ALTER TABLE entity_dimension_memberships ENABLE ROW LEVEL SECURITY;
ALTER TABLE dimension_points_log         ENABLE ROW LEVEL SECURITY;
ALTER TABLE custom_field_definitions     ENABLE ROW LEVEL SECURITY;

CREATE POLICY school_isolation ON dimension_types
  USING (school_id = current_setting('app.school_id', TRUE)::uuid);
-- Repeat for all five tables
```

---

## §11. Test gates — required before shipping

| Test | Passes when | Guards against |
|---|---|---|
| Exclusive dimension enforcement | Student in Raman → second assignment to Tagore (same year) → 409 | Student in two houses |
| Non-exclusive allows multiple | Student in Cricket XI AND Drama Club → both accepted | Non-exclusive incorrectly rejected |
| Cross-school RLS isolation | School A creates dimension type → School B cannot read/write/enumerate | Cross-tenant leak |
| JSONB unknown-key rejection | POST metadata `{xyz: "val"}` where xyz undefined → 400 | Garbage accumulation |
| JSONB select validation | POST `{blood_group: "XYZ"}` where options=[A+,B+] → 400 | Invalid option accepted |
| Visibility filter | Parent requests student profile → `medical_conditions` not in response (visible_to=[nurse]) | Medical data exposed |
| Points log append-only | UPDATE/DELETE on `dimension_points_log` → silently rejected by rule | Historical manipulation |
| Dimension-type deletion guard | Delete type with 500 memberships → 409 with count | Orphaned memberships |
| Completeness score | `is_required=TRUE` field missing → completeness_score < 100 | Required-field gaps undetected |

---

## §12. AI + signal integration

### 12.1 Dimension data in Context Enrichment

```ts
const enrichedContext = {
  // ... existing: attendance history, calendar, risk tags

  // NEW: student dimension memberships
  student_dimensions: {
    house:         { name: "Raman", colour: "#DC2626", role: "house_captain" },
    clubs:         ["Science Club", "Drama Club"],
    ncc_squadron:  null,
    scholarships:  ["Merit Scholarship 2024-25"],
    prefect_roles: ["House Captain"],
  },

  // NEW: relevant custom fields (filtered by event domain)
  student_metadata: {
    blood_group:        "B+",          // always loaded
    medical_conditions: "mild asthma", // loaded for health domain events only
  },
};
```

### 12.2 New signal types unlocked

| Signal | Trigger | Value |
|---|---|---|
| `house_balance_critical` | House has < 25% of top house's points, 14 days to Annual Day, ≥ 2 events remaining | House Master alerted; can focus efforts on upcoming scoring events |
| `student_overloaded_groups` | Student active in 5+ groups/teams; attendance risk on event-heavy weeks | Coordinator alerted; activity conflict likely |
| `custom_field_incomplete` | School set `is_required=TRUE` for blood_group (nursing compliance); 47 students missing value | Admin notified; compliance gap |
| `exclusive_assignment_conflict` | Data audit detects student in two values of an exclusive dimension | Data-integrity alert |

### 12.3 AI Copilot — teacher gets house context

```
House distribution in 9-A:
  Raman: 14 students | Tagore: 12 | Subhash: 10 | Azad: 6
House Captains in this class: Arjun (Raman), Priya (Tagore)
Sports commitments: 8 students have Cricket XI practice Fridays
  — affects Period 7 attendance.
NCC cadets: 3 students — NCC parade last Saturday of every month.
Special needs: 1 student has IEP — detailed in medical records.
```

---

## §13. The extensibility moat (long-term)

### 13.1 Network effect

Every DimensionType, CustomFieldDefinition, ActivityDefinition configured by any school becomes a data point in Mintrix's understanding of schools. Across 500 schools, patterns emerge automatically:

- 93% of schools with 500+ students have a house system → promoted to first-class onboarding step with pre-built templates.
- 78% of CBSE schools track blood group → becomes a default CustomFieldDefinition in the CBSE board template.
- 42% of science-wing schools run inter-house science fairs → becomes a built-in event template.
- 31% of schools have a daily sick report → added to built-in Activity Library.

The extensibility system is not just a safety net — it is a product-intelligence engine. School #1,000 benefits from every configuration schools 1–999 ever made.

### 13.2 Why competitors cannot catch up

| Competitor | Their approach | Why stuck |
|---|---|---|
| Fedena | Hardcoded columns over 10 years. ~340+ columns on `students` | Cannot remove columns without migrating all customers. Schema permanently polluted. Every new need = consulting invoice. |
| Entab | "Custom forms" as a separate product. Data doesn't flow into governance or analytics. | Custom data siloed. No signals, no AI context. |
| SchoolSoft | School IT staff extends — requires SQL access. Most schools have no IT staff. | Extension impossible without technical resources schools don't have. |
| Mintrix (today) | Missing extensibility layer — hardcoding houses would put us on Fedena's path. | This document fixes it. Build L1–L3 now, avoid the trap permanently. |
| Mintrix (post-this-doc) | Three-layer extensibility. Any concept → configurable, feeds event pipeline, feeds AI context. | No competitor can replicate without rebuilding their entire data model. **Moat.** |

### 13.3 Three-year view

| Year | State | Outcome |
|---|---|---|
| Year 1 (now) | L1–L2 built. L3 schema-driven. Admin UI for dimension + field management. | Schools configure houses, custom fields, new fee heads themselves. No code. Product team uses the decision tree. |
| Year 2 | Mintrix observes which dimensions + fields are common across 500 schools. Top 20 promoted to board templates. Onboarding auto-suggests common configurations. | Onboarding drops from 90 min to 45 min for typical CBSE school. Mintrix "already knows" what schools need. |
| Year 3 | Anonymised cross-school dimension data feeds new signal types. "Schools with house systems showing >30% points imbalance by October have 18% lower Annual Day participation." Proactive signal. | Mintrix becomes institutionally intelligent in a way no competitor can replicate. |

---

## §14. Closing principle

**You do not solve extensibility with a bigger schema. You solve it with an adaptive one.**

Three tables + one JSONB column + one activity-definition row covers:

- Every school's houses, sports teams, clubs, NCC squadrons, prefects, scholarships.
- Every school's fee heads, leave types, exam types, attendance statuses.
- Every school's custom student/teacher/parent attributes.
- Every school's specific workflows (sick report, visitor register, lost-and-found).

When the 1,501st school arrives with a concept none of the first 1,500 had — Mintrix handles it in under 5 minutes of admin configuration, with zero engineering involvement, and it flows into AI context, signals, and analytics alongside every other concept already modelled.

That is the architecture.

---
Parent Document: [[MOC]]
Related: [[Non-Negotiable Rules]], [[Core Engines Overview]], [[Activity Definition Engine]], [[Policy Engine]], [[Signal Generation Engine]], [[Context Enrichment Engine]], [[Academic Structure System]], [[School Onboarding Engine]], [[Financial Operating System]], [[Event Pipeline System]]
Source: `Mintrix_Extensibility_Architecture.docx.md` v1.0 (INTERNAL · ENGINEERING + PRODUCT · CONFIDENTIAL). Ported into vault style 2026-04-19. Implementation-grade; the canonical reference for every new school-concept decision. No schema change should bypass this document.
