# Academic Structure System

> The academic model of a school inside Mintrix. Built entirely on the three-layer extensibility architecture — zero hardcoded school-specific concepts. Covers hierarchy, academic year, subjects, student groupings, teacher roles, tracks/streams, progression, board variations, and the workflow catalog. Companion to [[Extensibility Architecture]] — this document is the academic application of that foundation.

---

## §0. Charter

Every school in India organises its academic life around a handful of fixed abstractions (grades, sections, subjects, terms) wrapped in an unbounded number of school-specific ones (houses, cohorts, wings, academic tracks, NCC squadrons, prefect lines, scholarship pools, house competitions). Mintrix models the fixed ones as first-class entities and the unbounded ones via [[Extensibility Architecture]] Layer 1 / Layer 2 / Layer 3 — **never** as hardcoded columns or per-concept tables.

This document defines:

1. The fixed academic abstractions as schema (hierarchy, year, subject, section, batch, teacher-role).
2. Every academic grouping that varies school-by-school, mapped to L1 (DimensionTypes).
3. Every student/teacher/parent attribute that varies, mapped to L2 (CustomFieldDefinitions).
4. Every academic workflow that varies, mapped to L3 (ActivityDefinitions).
5. Board-specific patterns (CBSE / ICSE / IB / Cambridge / State / Hybrid).
6. Multi-board + multi-branch composition rules.
7. Progression state machine (admission → promotion / retention → graduation / transfer).
8. Integration contracts with Timetable, Calendar, Financial OS, Event Pipeline, Chatbot Receptionist.

Implementation-grade. A backend engineer can migrate from §2. A product manager can sequence from §14. Operations can onboard a school from §11.

---

## §1. Why academic structure is uniquely hard

### 1.1 The triple-dimension problem

A student belongs to:

- **A grade** (Grade 9) — structural
- **A section** (9-A) — administrative
- **A stream** (Science) — curricular
- **A batch** (Physics-Lab-1) — operational
- **Zero or more houses, teams, clubs, cohorts, scholarship pools, prefect roles, NCC squadrons, special-needs groups** — cultural / extracurricular / compliance

All simultaneously. All change per term. All need to be queryable in every direction (all students in Red House AND Grade 9 AND with RTE quota).

A rigid schema that models 3 dimensions breaks at the 4th school that adds a 4th. Every school adds a 4th.

### 1.2 The board-taxonomy problem

CBSE, ICSE, IB, Cambridge, State boards disagree on:

- What a "term" is (CBSE: 2; ICSE: 3 for some; IB: trimesters; Cambridge: 6-term cycle)
- What a "grade" means (IB PYP / MYP / DP; CBSE 1–12; ICSE 1–10 + ISC 11–12)
- What subjects are core vs optional
- What practical/theory split is
- What assessments are mandatory (CBSE board vs ICSE board vs IB IA vs Cambridge IGCSE)

A school may offer ALL of these in parallel (CBSE main, ICSE wing, IB diploma programme). The system must model them simultaneously without forcing one to inherit from another.

### 1.3 The progression problem

Students don't stay in one grade. They advance (usually annually, sometimes semestrally), retention happens, they transfer across streams, they pick electives mid-year, some repeat a board year, some graduate and become alumni. Every state change must:

- Preserve historical records (audit for board compliance)
- Carry forward or break forward relevant memberships (house usually carries forward; class monitor role resets)
- Trigger financial events (term fees, admission fees, transfer certificates)
- Notify relevant actors (parents, new class teacher, new HOD)

### 1.4 The cohort-vs-structure problem

Schools constantly invent ad-hoc cohorts: "students who joined post-2020 under RTE," "students scoring ≥ 85% in Q1 Mathematics," "2024 admission cohort," "children of staff," "NRI families." These are NOT grades, sections, or streams. They are queryable groupings that need to be first-class for reporting, events, and communication.

[[Extensibility Architecture]] Layer 1 solves this.

### 1.5 Why existing ERPs fail here

Fedena, Teachmint, Entab, MyClassCampus all model grade/section/stream as fixed tables. None properly model cross-grade groupings. Schools end up with "Custom Form" modules that store the data but don't flow into governance, signals, or AI context. The data becomes "second-class" — visible in reports but invisible to the rest of the system.

Mintrix's approach: everything flows through the same `entity_dimension_memberships` pipe. Houses, NCC squadrons, scholarship cohorts, and "custom 2024 admission cohort" all use identical plumbing and therefore appear identically in signals, AI context, parent comms, and the event pipeline.

---

## §2. Fixed academic hierarchy

These entities are first-class schema — not extensibility layer. Everything else is layered on top.

### 2.1 Entity tree

```
Organization (Chain Owner / Trust / Foundation)
└── School
    ├── Branch                          (null-allowed; multi-branch schools)
    │   ├── Building
    │   │   └── Floor
    │   │       └── Room                (Classroom | Lab | Sports | Library | Hall)
    │   └── Wing                        (e.g. Primary Wing, Senior Wing)
    ├── AcademicYear
    │   ├── Term                        (1..N per academic year)
    │   └── Shift                       (Morning | Afternoon | Full-day | Special)
    ├── Board                           (CBSE | ICSE | IB | Cambridge | State | Custom)
    │   └── Programme                   (IB PYP | IB MYP | IB DP | IGCSE | AS/A-Level | null)
    └── GradeStructure
        └── Grade (LKG..12 or Y1..Y13)
            ├── Stream                  (Science | Commerce | Humanities | null)
            └── Section (A, B, C, ...)
                └── Batch               (Physics-Lab-1, Math-Advanced, ...)
                    └── Student
```

All entities scoped by `school_id` with RLS per [[Non-Negotiable Rules]].

### 2.2 Schema — hierarchy spine

```sql
CREATE TABLE school (
  id                uuid PRIMARY KEY,
  org_id            uuid REFERENCES organization(id),   -- chain / trust
  name              text NOT NULL,
  primary_board     text NOT NULL,  -- 'CBSE' | 'ICSE' | 'IB' | 'CAMBRIDGE' | 'STATE' | 'CUSTOM'
  boards_offered    text[] NOT NULL, -- can offer multiple in parallel
  medium            text[] NOT NULL, -- ['english', 'hindi', 'kannada', ...]
  established_year  int,
  meta              jsonb
);

CREATE TABLE branch (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL REFERENCES school(id),
  name              text NOT NULL,
  code              text NOT NULL,
  address           text,
  is_primary        boolean DEFAULT false,
  UNIQUE (school_id, code)
);

CREATE TABLE wing (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  branch_id         uuid REFERENCES branch(id),
  name              text NOT NULL,          -- 'Primary Wing', 'Senior Wing', 'IB Wing'
  grades_covered    int[] NOT NULL,
  programme         text                     -- 'PYP' | 'MYP' | 'DP' | null
);

CREATE TABLE academic_year (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  label             text NOT NULL,           -- '2025-26'
  start_date        date NOT NULL,
  end_date          date NOT NULL,
  is_current        boolean DEFAULT false,
  UNIQUE (school_id, label)
);

CREATE TABLE term (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  academic_year_id  uuid NOT NULL REFERENCES academic_year(id),
  name              text NOT NULL,           -- 'Term 1' | 'Autumn' | 'Trimester 2'
  sequence          int NOT NULL,
  start_date        date NOT NULL,
  end_date          date NOT NULL,
  UNIQUE (academic_year_id, sequence)
);

CREATE TABLE grade (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  wing_id           uuid REFERENCES wing(id),
  board             text NOT NULL,           -- what board this grade runs under
  programme         text,                     -- 'PYP' etc.
  level             text NOT NULL,           -- 'LKG' | 'UKG' | '1'..'12' | 'Y1'..'Y13' | 'DP-1' | 'DP-2'
  level_sort        int NOT NULL,            -- numeric sort order
  display_name      text NOT NULL,
  is_board_class    boolean DEFAULT false,   -- 10 & 12 for CBSE, etc.
  UNIQUE (school_id, board, level)
);

CREATE TABLE stream (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  grade_id          uuid NOT NULL REFERENCES grade(id),
  name              text NOT NULL,           -- 'Science' | 'Commerce' | 'Humanities' | 'PCM' | 'PCB'
  UNIQUE (grade_id, name)
);

CREATE TABLE section (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  grade_id          uuid NOT NULL REFERENCES grade(id),
  stream_id         uuid REFERENCES stream(id),
  name              text NOT NULL,           -- 'A' | 'B' | 'SCI-1'
  capacity          int,
  class_teacher_id  uuid REFERENCES teacher(id),
  assistant_id      uuid REFERENCES teacher(id),
  home_room_id      uuid REFERENCES room(id),
  UNIQUE (grade_id, stream_id, name)
);

CREATE TABLE batch (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  section_id        uuid REFERENCES section(id), -- may span sections
  name              text NOT NULL,           -- 'Physics-Lab-1' | 'Math-Advanced-9'
  batch_type        text NOT NULL,           -- 'lab' | 'elective' | 'advanced' | 'remedial' | 'language'
  subject_id        uuid REFERENCES subject(id),
  capacity          int,
  meta              jsonb
);
```

### 2.3 Student enrolment

Students hold enrolments — effective-dated so we can track progression.

```sql
CREATE TABLE enrolment (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  student_id        uuid NOT NULL REFERENCES student(id),
  academic_year_id  uuid NOT NULL REFERENCES academic_year(id),
  section_id        uuid NOT NULL REFERENCES section(id),
  stream_id         uuid REFERENCES stream(id),
  roll_number       int,
  admission_number  text,
  effective_from    date NOT NULL,
  effective_to      date,
  status            text NOT NULL,
    -- 'active' | 'promoted' | 'retained' | 'transferred_out' | 'withdrawn' | 'graduated' | 'suspended'
  UNIQUE (student_id, academic_year_id, section_id)
);

CREATE TABLE batch_membership (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  batch_id          uuid NOT NULL REFERENCES batch(id),
  student_id        uuid NOT NULL REFERENCES student(id),
  effective_from    date NOT NULL,
  effective_to      date,
  UNIQUE (batch_id, student_id, effective_from)
);
```

**Why this is hierarchy, not L1:** Grade and Section are mandatory, schema-enforced, join-heavy. L1 is for things that are *optional and varied* across schools. Grade / Section / Batch are fixed for any school that claims to be a school.

---

## §3. Subject model

Subjects are first-class — every school has them, they're referenced from timetable, exam, and report systems. But *which* subjects and *how* they're structured varies enough that we need flexibility.

### 3.1 Schema

```sql
CREATE TABLE subject (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  code                  text NOT NULL,             -- 'MATH_9_CBSE', 'PHY_IB_HL_DP1'
  name                  text NOT NULL,             -- 'Mathematics'
  display_name          text,                       -- 'Math' (short)
  category              text NOT NULL,
    -- 'core' | 'elective' | 'lab' | 'practical' | 'co_curricular'
    -- | 'remedial' | 'gifted' | 'language' | 'extra'
  board                 text NOT NULL,             -- 'CBSE' | 'ICSE' | 'IB' | 'CAMBRIDGE' | 'STATE' | 'CUSTOM'
  programme             text,                       -- 'PYP' | 'MYP' | 'DP' | 'IGCSE' | 'AS' | 'A' | null
  grade_applicable      int[] NOT NULL,
  weekly_periods_min    int NOT NULL,
  weekly_periods_max    int NOT NULL,
  is_board_assessed     boolean DEFAULT false,     -- external board exam
  is_internal_assessed  boolean DEFAULT true,
  requires_room_type    text[],                     -- ['physics_lab', 'chem_lab']
  paired_with           uuid REFERENCES subject(id), -- lab paired with theory
  level                 text,                       -- 'HL' | 'SL' | 'Standard' | 'Foundation' | 'Higher'
  meta                  jsonb,
  UNIQUE (school_id, code)
);

CREATE TABLE section_subject (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  section_id            uuid NOT NULL,
  subject_id            uuid NOT NULL REFERENCES subject(id),
  weekly_periods        int NOT NULL,
  batch_split           jsonb,                      -- if periods split by batch
  effective_from        date NOT NULL,
  effective_to          date,
  UNIQUE (section_id, subject_id, effective_from)
);

-- Student-subject relationship (for electives)
CREATE TABLE student_subject (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  student_id            uuid NOT NULL,
  subject_id            uuid NOT NULL,
  academic_year_id      uuid NOT NULL,
  level                 text,                       -- 'HL' / 'SL' for IB
  opted_at              timestamptz,
  UNIQUE (student_id, subject_id, academic_year_id)
);
```

### 3.2 What goes in L1 vs what stays in schema

- **Schema** — Subject, Section-Subject mapping, Student-Subject elective choice. These have rich FKs into timetable, exam, assessment.
- **L1 (DimensionTypes)** — Subject *classifications* that vary: "Board Assessed Subject", "Mandatory for Year-End Promotion", "Third Language Option". Reports and policies query these as DimensionType slugs.

---

## §4. Student groupings — mapped to L1

Every cross-grade grouping a school has, handled via [[Extensibility Architecture]] Layer 1 (DimensionTypes + DimensionValues + entity_dimension_memberships).

Schools declare these in onboarding; admin manages in Settings; zero code per new grouping type.

### 4.1 Catalog — canonical DimensionTypes the academic domain uses

| DimensionType | slug | `applies_to` | `is_exclusive` | `has_points` | `has_head` |
|---|---|---|---|---|---|
| **House** | `house` | student, teacher | ✓ | ✓ | ✓ |
| **Sports Team** | `sports_team` | student | ✗ | ± | ✓ |
| **School Club** | `club` | student, teacher | ✗ | ± | ✓ |
| **Cultural Group** | `cultural_group` | student, teacher | ✗ | ± | ✓ |
| **Prefect Role** | `prefect_role` | student | ✗ | ✗ | ✗ |
| **NCC Squadron** | `ncc_squadron` | student, teacher | ✗ | ✗ | ✓ |
| **NSS Unit** | `nss_unit` | student, teacher | ✗ | ✗ | ✓ |
| **Scholarship Category** | `scholarship` | student | ✗ | ✗ | ✗ |
| **Quota / Reservation** | `quota` | student | ✓ | ✗ | ✗ |
| **Academic Track** | `academic_track` | student | ✗ | ✗ | ✗ |
| **Special-Needs Group** | `special_needs` | student | ✗ | ✗ | ✓ |
| **Language Group** | `language_group` | student | ✗ | ✗ | ✗ |
| **Cohort** | `cohort` | student | ✗ | ✗ | ✗ |
| **Transport Route** | `transport_route` | student | ✓ | ✗ | ✓ |
| **Wing / Vertical** | `wing` | student, teacher | ✓ | ± | ✓ |
| **Hostel / Dorm** | `hostel_dorm` | student | ✓ | ✗ | ✓ |
| **Mentor Circle** | `mentor_circle` | student, teacher | ✗ | ✗ | ✓ |
| **Exam Seating Block** | `exam_seat_block` | student | ✓ | ✗ | ✗ |

### 4.2 Example configurations

```sql
-- Houses — classic inter-house competition setup
INSERT INTO dimension_types (school_id, name, slug, applies_to, has_points, has_colour, is_exclusive, has_head)
VALUES (:sid, 'House', 'house', '{"student","teacher"}', TRUE, TRUE, TRUE, TRUE);

-- Sports teams — a student can be in multiple teams
INSERT INTO dimension_types (school_id, name, slug, applies_to, has_points, is_exclusive, has_head)
VALUES (:sid, 'Sports Team', 'sports_team', '{"student"}', FALSE, FALSE, TRUE);

-- Academic tracks within a class — advanced / standard / remedial
INSERT INTO dimension_types (school_id, name, slug, applies_to, has_points, is_exclusive, is_required)
VALUES (:sid, 'Math Track', 'math_track', '{"student"}', FALSE, TRUE, FALSE);
-- (is_required=FALSE because not all students are on tracks; only those who qualified)

-- Prefect roles — a student may hold multiple (House Captain + School Prefect)
INSERT INTO dimension_types (school_id, name, slug, applies_to, has_points, is_exclusive, has_head)
VALUES (:sid, 'Prefect Role', 'prefect_role', '{"student"}', FALSE, FALSE, FALSE);

-- Quota / RTE / Management — mutually exclusive
INSERT INTO dimension_types (school_id, name, slug, applies_to, has_points, is_exclusive, is_required)
VALUES (:sid, 'Admission Quota', 'quota', '{"student"}', FALSE, TRUE, TRUE);
```

### 4.3 Role-in-group semantics

`entity_dimension_memberships.role_in_group` holds the student's role within that grouping:

| Grouping | Common roles |
|---|---|
| `house` | `member`, `house_captain`, `vice_captain`, `house_master` (teacher) |
| `sports_team` | `player`, `captain`, `vice_captain`, `coach` (teacher), `manager` |
| `club` | `member`, `president`, `secretary`, `faculty_advisor` |
| `prefect_role` | `school_prefect`, `house_captain`, `class_monitor`, `library_monitor`, `eco_prefect`, `sports_captain` |
| `ncc_squadron` | `cadet`, `senior_cadet`, `squad_leader`, `officer` (teacher) |
| `scholarship` | `holder`, `conditional_holder`, `alumni_scholar` |
| `academic_track` | `member`, `mentor_student`, `mentor_teacher` |
| `special_needs` | `student`, `coordinator`, `counsellor` (teacher) |

### 4.4 Querying memberships

```sql
-- All students in Raman House in 9-A
SELECT s.*, edm.role_in_group
FROM student s
JOIN enrolment e           ON e.student_id = s.id
JOIN section sec           ON sec.id = e.section_id
JOIN entity_dimension_memberships edm
      ON edm.entity_type = 'student' AND edm.entity_id = s.id
JOIN dimension_values dv   ON dv.id = edm.dimension_value_id
JOIN dimension_types dt    ON dt.id = dv.dimension_type_id
WHERE dt.slug = 'house'
  AND dv.slug = 'raman'
  AND sec.name = 'A'
  AND e.academic_year_id = :current_year_id
  AND e.status = 'active';

-- Every grouping a student belongs to
SELECT dt.name AS type, dv.name AS value, edm.role_in_group
FROM entity_dimension_memberships edm
JOIN dimension_values dv  ON dv.id = edm.dimension_value_id
JOIN dimension_types dt   ON dt.id = dv.dimension_type_id
WHERE edm.entity_type = 'student'
  AND edm.entity_id   = :student_id
  AND (edm.academic_year IS NULL OR edm.academic_year = :current_year)
ORDER BY dt.display_order, dv.display_order;
```

### 4.5 Progression rules for memberships

When a student advances from 9-A to 10-A, which memberships carry forward?

| Grouping type | Default carry-forward | Reason |
|---|---|---|
| House | ✓ carry | House = lifetime affiliation |
| Sports Team | ✗ reset | Team rosters re-decided per year |
| Club | ✗ reset | Students re-opt yearly |
| Prefect Role | ✗ reset | Elected yearly |
| NCC / NSS | ✓ carry | Unit tenure continues |
| Scholarship | ✓ carry (subject to review) | Multi-year grants typical |
| Quota / RTE | ✓ carry | Legal / structural |
| Academic Track | ✗ reset | Re-qualified per year |
| Special Needs | ✓ carry (IEP reviewed) | Continuous support |
| Language Group | ✗ reset | Elective choice renewed |
| Transport Route | ✗ reset | Parents may re-opt |
| Hostel | ✗ reset | Re-application each year |
| Mentor Circle | ± configurable | School-specific |

Implemented as a `default_carry_forward` flag on `dimension_types.config`:

```json
{ "carry_forward_on_promotion": true | false }
```

### 4.6 Cohort modelling example

```sql
-- "2024 CBSE Grade-9 admission cohort who took Advanced Math"
INSERT INTO dimension_types (school_id, name, slug, applies_to, is_exclusive, config)
VALUES (:sid, 'Cohort', 'cohort', '{"student"}', FALSE,
        '{"auto_assign":true,"carry_forward_on_promotion":true}');

INSERT INTO dimension_values (school_id, dimension_type_id, name, slug, metadata)
VALUES (:sid, :cohort_type_id,
        '2024 CBSE G9 Adv-Math', 'coh_2024_cbse_g9_adv_math',
        '{"admission_year":2024,"board":"CBSE","initial_grade":9,"initial_track":"advanced_math"}');

-- Auto-populated via policy: any student matching the metadata definition at admission
-- is assigned to this cohort membership with carry_forward=true
```

Cohorts become queryable for analytics: retention, academic trajectory, post-graduation outcomes — all sliceable by cohort.

---

## §5. Student / teacher / parent attributes — mapped to L2

Custom scalar attributes per school, stored in JSONB metadata column with field definitions.

### 5.1 Canonical student CustomFieldDefinitions

Pre-seeded defaults for a CBSE school (admins can add/remove/edit):

| field_key | label | type | options / constraints | default `is_visible_to` |
|---|---|---|---|---|
| `blood_group` | Blood Group | select | A+, A-, B+, B-, O+, O-, AB+, AB- | parent, nurse, admin, teacher |
| `mother_tongue` | Mother Tongue | text | — | parent, teacher, admin |
| `religion` | Religion | select | Hindu, Muslim, Christian, Sikh, Buddhist, Jain, Other, Prefer not to say | admin (compliance) |
| `caste` | Category (Compliance) | select | General, OBC, SC, ST, EWS, Other | admin only |
| `nationality` | Nationality | text | — | admin, teacher |
| `rte_quota` | RTE Admission | boolean | — | admin only |
| `disability_status` | Physically Challenged | boolean | — | nurse, admin, counsellor |
| `disability_details` | Disability Details | text | — | nurse, admin, counsellor |
| `medical_conditions` | Medical Conditions | text | — | nurse, admin |
| `allergies` | Allergies | text | — | nurse, admin, teacher |
| `medications` | Regular Medications | text | — | nurse, admin |
| `uniform_size` | Uniform Size | select | XS, S, M, L, XL, XXL, Custom | admin, parent |
| `transport_zone` | Transport Zone | select | (school-configured) | transport, admin, parent |
| `transport_mode` | Commute Mode | select | School Bus, Private Bus, Walk, Cycle, Parent Drop, Other | admin, transport, parent |
| `distance_km` | Distance from School (km) | number | min 0, max 200 | admin, transport |
| `previous_school` | Previous School | text | — | admin, teacher |
| `previous_school_year` | Year Left Previous School | number | min 1990, max current_year | admin |
| `photo_consent` | Photo/Media Consent | boolean | — | admin, comms |
| `emergency_contact_2` | Emergency Contact 2 | text | phone format regex | admin, nurse |
| `emergency_contact_3` | Emergency Contact 3 | text | phone format regex | admin, nurse |
| `aadhaar_last4` | Aadhaar (last 4) | text | 4 digits | admin only (compliance) |
| `pan_available` | PAN Submitted | boolean | — | admin only |

### 5.2 Canonical teacher CustomFieldDefinitions

| field_key | label | type | options |
|---|---|---|---|
| `highest_qualification` | Highest Qualification | select | B.Ed, M.Ed, M.A, M.Sc, Ph.D, Other |
| `years_total_experience` | Total Experience (yrs) | number | min 0, max 60 |
| `is_alumni` | Alumni of This School | boolean | — |
| `ncc_officer_rank` | NCC Officer Rank | select | None, 2nd Lt, Lt, Capt, Major |
| `first_aid_certified` | First-Aid Certified | boolean | — |
| `pf_number` | PF Number | text | (encrypted) |
| `esi_number` | ESI Number | text | (encrypted) |
| `uan` | UAN | text | (encrypted) |
| `preferred_language` | Preferred Communication | select | English, Hindi, Kannada, Tamil, Telugu, Marathi, Other |
| `teaching_methodology` | Methodology | text | — |
| `specialisation_certificates` | Specialisation Certs | multi_select | (configurable list) |

### 5.3 Canonical parent CustomFieldDefinitions

| field_key | label | type |
|---|---|---|
| `occupation` | Occupation | text |
| `annual_income_bracket` | Income Bracket (for scholarship eligibility) | select (< 1L, 1–3L, 3–6L, 6–12L, 12L+, Prefer not to say) |
| `educational_qualification` | Educational Qualification | select |
| `is_alumni` | Alumni of This School | boolean |
| `preferred_communication` | Preferred Language | select |
| `employer_name` | Employer | text |
| `work_address` | Work Address | text |
| `relationship_to_student` | Relationship | select (Father, Mother, Guardian, Grandparent, Sibling, Other) |

### 5.4 Visibility matrix

Stored in `custom_field_definitions.is_visible_to[]`. Enforced at API response layer.

| Role | Sees medical fields | Sees financial fields | Sees compliance fields |
|---|---|---|---|
| Parent | `blood_group`, `allergies` | own fees only | own quota/RTE |
| Teacher | `allergies` (if relevant to field trips) | — | — |
| Class Teacher | all of above + `disability_status` | — | all quota |
| Nurse | ALL medical | — | — |
| Counsellor | `disability_status`, `disability_details` | — | — |
| Admin | all | all | all |
| Principal | all | all | all |
| Student | self-read of their own (except compliance) | — | — |

### 5.5 Completeness scoring

`is_required=TRUE` fields contribute to a **student completeness score** visible in onboarding and profile views.

```sql
-- Materialised view refreshed nightly
CREATE MATERIALIZED VIEW student_completeness AS
SELECT
  s.id AS student_id,
  s.school_id,
  COUNT(DISTINCT cfd.id) AS required_count,
  COUNT(DISTINCT cfd.id) FILTER (
    WHERE s.metadata ? cfd.field_key
      AND s.metadata ->> cfd.field_key IS NOT NULL
      AND s.metadata ->> cfd.field_key <> ''
  ) AS provided_count,
  CASE WHEN COUNT(DISTINCT cfd.id) = 0 THEN 100
       ELSE ROUND(100.0 * COUNT(DISTINCT cfd.id) FILTER (
         WHERE s.metadata ? cfd.field_key
       ) / COUNT(DISTINCT cfd.id))
  END AS completeness_pct
FROM student s
LEFT JOIN custom_field_definitions cfd
       ON cfd.school_id = s.school_id
      AND cfd.entity_type = 'student'
      AND cfd.is_required = TRUE
GROUP BY s.id, s.school_id;
```

The `custom_field_incomplete` signal (§ 8 in [[Extensibility Architecture]]) fires for schools where ≥ 10% of students drop below 90% completeness on any `is_required` field.

---

## §6. Teacher structure

### 6.1 Fixed schema — teacher as first-class

```sql
CREATE TABLE teacher (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  person_id         uuid NOT NULL,            -- [[Person Node]]
  employment_type   text NOT NULL,            -- 'full_time' | 'part_time' | 'visiting' | 'substitute_pool' | 'shared_multi_branch'
  seniority_level   int NOT NULL,             -- 1..10 (data point for solver preferences)
  joined_at         date NOT NULL,
  left_at           date,
  active            boolean DEFAULT true,
  metadata          jsonb DEFAULT '{}'         -- L2 fields land here
);

CREATE TABLE teacher_qualification (
  id                uuid PRIMARY KEY,
  teacher_id        uuid NOT NULL REFERENCES teacher(id),
  subject_code      text NOT NULL,
  grade_min         int NOT NULL,
  grade_max         int NOT NULL,
  level             text,                      -- 'HL' | 'SL' etc. for IB
  board             text,                       -- which board qualifies them
  years_teaching    int,
  verified          boolean DEFAULT false,
  verified_by       uuid,
  verified_at       timestamptz
);

CREATE TABLE teacher_assignment (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  teacher_id        uuid NOT NULL,
  section_id        uuid NOT NULL,
  subject_id        uuid NOT NULL,
  role              text NOT NULL,             -- 'primary' | 'co_teacher' | 'observer' | 'mentor'
  effective_from    date NOT NULL,
  effective_to      date,
  UNIQUE (teacher_id, section_id, subject_id, effective_from)
);
```

### 6.2 Teacher functional roles — L1

Roles like "HOD", "Class Teacher", "Examination In-Charge", "House Master", "Sports Co-ordinator" are **functional roles**, not fixed employment types. They vary school-by-school. Handled via L1.

```sql
INSERT INTO dimension_types (school_id, name, slug, applies_to, is_exclusive, has_head, config)
VALUES (:sid, 'Functional Role', 'functional_role', '{"teacher"}', FALSE, FALSE,
        '{"describes":"teacher_role","carry_forward_on_promotion":false}');

-- Values
INSERT INTO dimension_values (school_id, dimension_type_id, name, slug)
VALUES
  (:sid, :fr_id, 'HOD',                            'hod'),
  (:sid, :fr_id, 'Examination In-Charge',          'exam_in_charge'),
  (:sid, :fr_id, 'Sports Co-ordinator',            'sports_coord'),
  (:sid, :fr_id, 'House Master',                   'house_master'),
  (:sid, :fr_id, 'Academic Co-ordinator',          'academic_coord'),
  (:sid, :fr_id, 'NCC Officer',                    'ncc_officer'),
  (:sid, :fr_id, 'Vice Principal',                 'vice_principal'),
  (:sid, :fr_id, 'Discipline Committee Member',    'discipline_member');
```

### 6.3 Shared / visiting / substitute teachers

```sql
CREATE TABLE teacher_availability_window (
  id                uuid PRIMARY KEY,
  teacher_id        uuid NOT NULL,
  day_of_week       int,                       -- null = all days
  period_range      int4range,                 -- periods [start, end]
  effective_from    date,
  effective_to      date,
  status            text NOT NULL              -- 'available' | 'blocked' | 'other_branch' | 'leave'
);

CREATE TABLE cross_branch_teacher_link (
  id                uuid PRIMARY KEY,
  teacher_id        uuid NOT NULL,
  primary_branch_id uuid NOT NULL,
  secondary_branch_id uuid NOT NULL,
  days_per_week_at_secondary int,              -- e.g. 2 days at secondary branch
  UNIQUE (teacher_id, secondary_branch_id)
);
```

### 6.4 Substitute pool

Substitute teachers are a special case: they don't have section_assignments. Instead they appear in the substitute cascade (see [[Timetable Intelligence Engine]] §7.2).

They carry a teacher record with `employment_type='substitute_pool'` and qualifications. The TIE's Substitute Agent queries them first when no in-school candidate matches.

---

## §7. Academic tracks and streams

### 7.1 Fixed stream (structural, one-of-set per section)

- Stream is a schema-level FK on `section` and `student_subject` (for IB HL/SL).
- Only 3–5 values per school (Science / Commerce / Humanities / PCM / PCB / IB HL / IB SL / ISC-Science / ISC-Arts).
- Enumerable, queryable via rigid schema.

### 7.2 Flexible track (cross-grade groupings)

- Track = "Advanced Math Group", "Remedial Reading", "Gifted Science" — not enforced by the section/stream schema. Handled via L1 DimensionType `academic_track`.
- Membership decided by qualification rules (pre-test score, teacher recommendation, parent opt-in).
- Students move in/out across terms. Membership effective-dated.

### 7.3 IB programme modelling

IB schools are structurally different:

- PYP (Primary Years Programme): Y1–Y5 with no subject-stream split.
- MYP (Middle Years Programme): Y6–Y10, 8 subject groups, no stream split but cross-subject "Personal Project" in Y10.
- DP (Diploma Programme): Y11–Y12, 6 subjects at HL or SL + TOK + CAS + EE.

Modelled as:

- `grade.programme = 'PYP' | 'MYP' | 'DP'`
- `student_subject.level = 'HL' | 'SL' | 'Standard'`
- `subject.level` matches
- DP requirements (TOK, CAS, EE) as L3 ActivityDefinitions with mandatory completion tracking
- **Subject group constraints** (exactly 1 from each of 6 IB groups) enforced at enrolment-time via Policy Engine rule

### 7.4 Cambridge / IGCSE / A-Level modelling

- `grade.programme = 'IGCSE' | 'AS' | 'A'`
- Students pick 6–10 IGCSE subjects, 3–5 AS, 3–4 A-Level.
- Same `student_subject` table; `level` field distinguishes.
- Cambridge-specific assessments (Mocks + CAIE externals) modelled in Exam module with `exam.type = 'caie_external'`.

---

## §8. Academic workflows — mapped to L3

Any school-specific workflow that captures structured data on each occurrence goes through [[Activity Definition Engine]] + L3 of [[Extensibility Architecture]]. The form renders from JSON Schema; events fire; signals can watch; zero new backend code per workflow.

### 8.1 Catalog — common academic workflows

| Workflow | ActivityDefinition key | Captures |
|---|---|---|
| Daily attendance | `academic.attendance.marked` (built-in) | student, status, period, reason |
| Homework submission | `academic.homework.submitted` | student, subject, on-time, quality_rating |
| Lab safety briefing | `academic.lab.safety_briefing` | batch, teacher, hazards covered, signatures |
| Lab equipment damage log | `academic.lab.damage_log` | equipment, student, damage type, cost estimate |
| Textbook issue | `academic.library.book_issued` | student, book, issue_date, due_date |
| Textbook return | `academic.library.book_returned` | student, book, condition, late_fine |
| Lost-and-found entry | `admin.lost_and_found.logged` | description, found_date, claimed_date, claimed_by |
| Sick report (nurse) | `health.sick_report` | student, complaint, temperature, action, parent_notified |
| Counsellor session | `health.counsellor_session` | student, session_type, notes (restricted visibility) |
| IEP review (special needs) | `academic.iep.reviewed` | student, period covered, goals met, goals revised |
| Parent-teacher meeting (1:1) | `academic.ptm.session` | student, teacher, parent, notes, action items |
| Concession application | `finance.concession.applied` | student, category, reason, supporting_docs |
| Transfer certificate request | `admin.tc.requested` | student, target_school, reason, signed_by |
| Detention log | `discipline.detention` | student, period, teacher, reason, completed |
| Suspension order | `discipline.suspension` | student, days, reason, principal_signoff |
| Field trip incident | `academic.field_trip.incident` | trip_event_id, student, severity, action |
| Fire / safety drill | `admin.safety.drill` | type, attendance %, evacuation time, notes |
| Uniform check | `admin.uniform.check` | student, compliant, items missing |
| Visitor to classroom | `admin.visitor.classroom` | visitor, teacher, period, purpose |
| Lost ID card / re-issue | `admin.id_card.reissue` | student, reason, fee charged |

Every one of these is a `activity_definitions` row with a JSON Schema payload. No new backend code per workflow.

### 8.2 Example — homework submission workflow

```json
{
  "activity_type": "academic.homework.submitted",
  "display_name": "Homework Submission",
  "domain": "academic",
  "allowed_roles": ["teacher", "class_teacher"],
  "payload_schema": {
    "type": "object",
    "required": ["student_id", "subject_id", "status"],
    "properties": {
      "student_id":  { "type": "string", "format": "uuid" },
      "subject_id":  { "type": "string", "format": "uuid" },
      "assignment_title": { "type": "string" },
      "status":      { "type": "string", "enum": ["submitted_on_time", "submitted_late", "not_submitted"] },
      "quality_rating": { "type": "integer", "minimum": 1, "maximum": 5 },
      "late_days":   { "type": "integer", "minimum": 0 },
      "teacher_feedback": { "type": "string" }
    }
  },
  "produces_events": ["academic.homework.submitted"],
  "ui": { "form_type": "inline", "render_context": "class_list" }
}
```

Policy Engine can watch `academic.homework.submitted` events:

- 3 consecutive `not_submitted` for a student → `academic_risk` signal to class teacher + parent
- `quality_rating ≤ 2` for 4 submissions → `pedagogical_support_needed` signal to HOD

### 8.3 Signal library extensions

New signal types enabled by academic workflows + extensibility:

| Signal | Trigger | Target |
|---|---|---|
| `house_balance_critical` | Any house < 25% of top, 14 d to Annual Day, ≥ 2 events remaining | House Master |
| `student_overloaded_groups` | Active in ≥ 5 groups; event-heavy week | Coordinator |
| `custom_field_incomplete` | `is_required=TRUE` field missing across ≥ 10% of students | Admin |
| `track_underperformance` | Advanced Track member quiz avg < 70% | HOD + Class Teacher |
| `prefect_engagement_low` | Prefect hasn't logged any duty in 14 d | Principal |
| `cohort_outlier` | Cohort academic trajectory > 1σ from peer cohort | Academic Coord |
| `special_needs_missed_review` | IEP review due > 30 d ago | Counsellor |
| `scholarship_criterion_violation` | Scholarship holder GPA drops below threshold | Finance + Principal |
| `club_dormant` | Club has no activity in 6 weeks | Club head |

---

## §9. Progression state machine

### 9.1 Lifecycle states

```
PROSPECT                            (admissions lead)
  ↓ applied + docs complete
APPLICANT
  ↓ interview + offer
OFFERED
  ↓ fee paid + records received
ADMITTED                            (first enrolment created)
  ↓ first attendance marked
ACTIVE (enrolled)                   (default state while studying)
  ├→ SUSPENDED                       (discipline; temporary)
  ├→ ON_LEAVE                        (medical; ≥ 30 d)
  ├→ TRANSFERRED_OUT                 (TC issued)
  ├→ WITHDRAWN                       (parent-initiated)
  ├→ RETAINED                        (year-end; repeats current grade)
  ├→ PROMOTED                        (year-end; advances to next grade)
  ├→ GRADUATED                       (completes final grade; becomes ALUMNI)
  └→ DECEASED                        (sensitive; all active records archived)
```

### 9.2 Year-end promotion workflow

Runs annually, typically late March / early April (per academic year calendar).

```
PRE-FLIGHT CHECKS
  → Every student has a resolved promotion_status for current year
    (promoted | retained | transferred | withdrawn | graduated)
  → All required exams have results recorded
  → Board-class results published (CBSE / ICSE external)
  → All fees for current year reconciled

BATCH PROMOTION
  → For each `promoted` student:
      new enrolment row for next academic_year + next grade + target section
      effective_from = new_academic_year.start_date
      old enrolment.effective_to = old academic_year end + 1 day
      old enrolment.status = 'promoted'
  → For `retained` students:
      new enrolment row, same grade, new academic_year
      flagged as 'retained'; parent communication triggered
  → For `graduated`:
      no new enrolment; person record updated to alumni; move to alumni roster
      alumni-DimensionType membership created

MEMBERSHIP CARRY-FORWARD
  → For each DimensionType with `carry_forward_on_promotion=TRUE`:
      create new membership for new_academic_year copying the old
  → For `carry_forward=FALSE`:
      old memberships close with effective_to = old academic_year end
      new memberships created on demand (student re-opts)

FINANCIAL ROLL-FORWARD
  → Next year's fee invoices generated per fee_structure (effective-dated)
  → Outstanding dues from current year roll forward (flagged)
  → Scholarship memberships re-evaluated per criteria

ACTIVITY EVENTS EMITTED
  → academic.year.promotion_completed  (per student)
  → academic.year.retention            (per student)
  → academic.year.graduation           (per student)
  → academic.year.rollover_completed   (school-level)
```

Every step logged as Activities. Rollback: new `promotion_rollback` Activity that creates reversing enrolments (never deletes originals).

### 9.3 Transfer during year (not at year-end)

```
INITIATE
  → Parent files TC request (L3 activity: admin.tc.requested)
  → Principal approves

CLOSEOUT
  → Fees settled / refunded per policy
  → Academic records (mark-sheets, attendance) compiled
  → TC generated via board-specific template

FINALISE
  → enrolment.effective_to = today
  → enrolment.status = 'transferred_out'
  → All open memberships close
  → Student moves to 'transferred' state in person record
  → Records retained 7+ years per regulation
```

### 9.4 Mid-year stream change (CBSE / ICSE Grade 11)

Student opted Science but wants to move to Commerce at mid-year:

```
SAFETY-CHECK
  → Commerce has capacity?
  → Student meets minimum criteria per school policy?
  → Principal + parent approval

EXECUTE
  → Current Science section enrolment closes (effective_to = transition_date)
  → New Commerce section enrolment opens
  → student_subject rows updated: drop Physics/Chem/Math, add Accounts/Economics/BST
  → Timetable re-solve triggered (see [[Timetable Intelligence Engine]])
  → Academic history preserved (mark-sheet shows both partial records)

MEMBERSHIP IMPACT
  → Stream-specific DimensionValues updated
  → House / Cohort / Scholarship memberships preserved
```

---

## §10. Board-specific patterns

### 10.1 Pre-seeded board templates

At onboarding, admin picks primary board → system pre-seeds:

- Grade structure (1..12 for CBSE; 1..10 + ISC 11..12 for ICSE; Y1..Y13 + IB for IB schools)
- Subject catalog with board-mandated periods
- Exam structure (Unit Test, Half-Yearly, Annual for CBSE; ICSE trimesters; IB IA schedule)
- Default CustomFieldDefinitions (compliance-required: caste for govt., RTE status for aided)
- Default fee heads (Tuition, Lab, Library, Development Fund — CBSE common set)
- Default attendance statuses (Present, Absent, Late, Medical Leave — adjustable)

Templates live in code as JSON seeds, loaded on school creation.

### 10.2 Board-specific schema notes

| Board | Grade range | Terms | Board exams | Notable |
|---|---|---|---|---|
| **CBSE** | 1–12 | 2 (some 3) | Grade 10 + 12 external | PT (Periodic Tests) × 2/term; Half-Yearly; Annual |
| **ICSE / ISC** | 1–10 ICSE + 11–12 ISC | 3 trimesters common | Grade 10 + 12 external | Larger mandatory subject set |
| **IB PYP** | Y1–Y5 | 2–3 | None external | Transdisciplinary themes; no formal exams |
| **IB MYP** | Y6–Y10 | 2 | MYP eAssessments optional | Personal Project in Y10 |
| **IB DP** | Y11–Y12 | 2 | External in Y12 | 6 subjects (HL/SL) + TOK + CAS + EE |
| **Cambridge IGCSE** | Y10–Y11 | 3 | Externals | 6–10 subjects |
| **Cambridge AS/A** | Y12–Y13 | 3 | Externals | 3–4 subjects |
| **State (varies)** | 1–12 | Varies | State Boards | High variance in period counts, fee heads |

### 10.3 Multi-board school composition

Some schools offer multiple boards in parallel. Structure:

```
School "DPS World"
├── Wing "Main" (CBSE)        → grades 1–12 CBSE
├── Wing "IB"                  → Y1 PYP – Y12 DP
├── Wing "Cambridge"           → Y1 – Y11 IGCSE
└── Wing "IB+CBSE Hybrid"      → Y6–Y10 MYP + Y11–12 CBSE
```

`wing` entity + `grade.board` + `grade.programme` fields carry this. Every query that returns "Grade 9 students" must qualify by (board, programme) OR return all with board-tagged rows.

---

## §11. Real onboarding flow — academic structure setup

From Day 0 (school signup) to Day 7 (academic structure live). Builds on [[School Onboarding Engine]] and [[Timetable Intelligence Engine]] §9.

### 11.1 Day 0 — Account

Chain Owner / admin signs up → school row created → primary admin invited.

### 11.2 Day 1 — Academic structure conversational onboarding

Setup Agent initiates a chat flow:

```
Setup Agent: "What board is your school? You can pick multiple if you offer them."
Admin: "CBSE primary + some IB MYP sections in Grade 7-9"

[system loads CBSE + IB MYP templates]

Setup Agent: "Good. How many academic years at a time — single year or rolling?"
Admin: "Single year, Apr–Mar"
[creates academic_year 2026-27]

Setup Agent: "How many terms?"
Admin: "Two. Half-yearly in October, Annual in March"

Setup Agent: "Let's set up grades. I'll pre-fill CBSE 1–12 and IB MYP Y6–Y10.
              Want to confirm or edit?"
[grade + wing + programme rows seeded]

Setup Agent: "How many sections per grade? Default 2-3 per grade, but you can vary."
Admin: [fills per-grade section count]
[section rows generated]

Setup Agent: "Streams? CBSE Grade 11-12 usually splits PCM, PCB, Commerce, Humanities."
Admin: "PCM, PCB, Commerce in Grade 11 and 12"
[stream rows generated; Grade 11-12 sections get stream assigned]

Setup Agent: "Custom groupings — do you have a house system?"
Admin: "Yes, 4 houses — Raman, Tagore, Subhash, Azad"
[DimensionType `house` created; 4 DimensionValues created]

Setup Agent: "NCC, NSS, clubs?"
Admin: "NCC Alpha + Bravo squadrons; 3 clubs — Science, Drama, Eco"
[DimensionTypes ncc_squadron + club created + values]

Setup Agent: "Reservation quotas?"
Admin: "RTE 25%, Management 10%"
[DimensionType quota, values RTE/Management/General created; is_exclusive=TRUE]

Setup Agent: "Custom fields for students — I recommend blood group, mother tongue,
              transport zone, medical conditions. Want to add or skip any?"
Admin: [confirms standard set + adds "Previous School" and "Caste (compliance)"]
[CustomFieldDefinition rows created with appropriate visibility]
```

**Total admin time in conversational setup:** 25–40 minutes.

### 11.3 Day 2–3 — Subject + teacher mapping

- Subjects pre-seeded from board templates; admin adjusts.
- Teachers imported via CSV (qualifications + subjects eligible per grade) or WhatsApp-invite.
- Validation: every `(section × subject)` has ≥ 1 qualified teacher assigned.

### 11.4 Day 3–4 — Student bulk import

- CSV: student + parent + initial enrolment + optional house assignment.
- Post-import bulk assignment UIs for house, team, club, scholarship, quota.
- Custom-field defaults applied per row (mother_tongue from state default, etc.).

### 11.5 Day 4–5 — Academic pipelines

- Activity Definitions for academic workflows turned on (attendance, homework, lab safety, etc.).
- Policy rules turned on (attendance threshold, academic risk, completeness).
- Signals starting to fire.

### 11.6 Day 6–7 — Go-live

- Timetable generated (see [[Timetable Intelligence Engine]] §9).
- Parents / students receive app invites.
- Teachers see "My Week" view.
- Chatbot Receptionist (if subscribed) is seeded with academic facts.

### 11.7 Day 30 — calibration review

Setup Agent produces:
- Student completeness % across L2 required fields
- Membership coverage % (e.g. 94% of students in a house)
- L3 activity volume (attendance marked, homework logged)
- AI-usage patterns
- Recommended autonomy upgrades

---

## §12. Integration contracts

| Mintrix system | How Academic Structure feeds it |
|---|---|
| **[[Timetable Intelligence Engine]]** | Section, subject, batch, teacher assignments + qualifications → solver. L1 groupings consulted for parity (house-fair seating etc.). |
| **[[Calendar & Timetable System]]** | Academic calendar backbone. Stream/track-specific events routed via custom_field + L1 filters. |
| **[[Event Pipeline System]]** | Event audience targeting by grade/section/stream/house/cohort/custom. All scoped via L1 + L2 filters. |
| **[[Financial Operating System]]** | Fee assignments keyed by (grade, stream, track, quota, scholarship). Payroll by teacher qualification + assignment. |
| **[[School Chatbot Receptionist]]** | Reads grade structure, subjects, stream options, fees per grade from academic schema + L2 + board templates. |
| **[[School Onboarding Engine]]** | Sequences onboarding Phase 3 (Academic Structure) using the Day-1 flow (§ 11.2). |
| **[[Activity Definition Engine]]** | Every academic workflow registered as an ActivityDefinition row. |
| **[[Policy Engine]]** | Academic risk, attendance thresholds, scholarship criteria, track-promotion rules evaluated. |
| **[[Signal Generation Engine]]** | All §8.3 signals fire through here. |
| **[[Context Enrichment Engine]]** | Loads student dimensions + metadata + enrolment history into AI context. |
| **[[Resolution Engine]]** | Academic-issue escalation chains (homework not submitted → class teacher → HOD → parent). |

---

## §13. Progression examples — edge cases

### 13.1 Student transferred from CBSE G9 mid-year into ICSE G9

- `admission_number` issued (new).
- Current enrolment in target ICSE Grade 9 section.
- `student_subject` rows reset based on ICSE curriculum.
- Board gap bridging: mark gaps where ICSE covers content CBSE did not (typically: 2nd Language, Environmental Studies depth).
- Remedial sessions auto-scheduled in first 4 weeks (L3 activity `academic.bridging_session`).
- House / scholarship memberships re-decided by new school policy.
- Financial: admission fee + mid-year pro-rated tuition.

### 13.2 IB DP student changes from Math HL to Math SL mid-Year-11

- Subject group constraint re-validated (still 3 HL + 3 SL required).
- `student_subject.level` updated with effective_from.
- Historical IA results archived but not invalidated.
- Teacher assignment updated; timetable re-solved.
- Principal / IB Coordinator approval required.

### 13.3 Student granted RTE status mid-year

- `quota` DimensionType value changed from `general` to `rte`.
- Fee assignment updated: `rte_exemption` concession applied from effective_from.
- Ledger reverses partial fee invoices; compliance reporting updated.
- Parent notification + compliance letter generated.

### 13.4 Student joins a mid-year remedial track

- New `entity_dimension_memberships` row for `academic_track = math_remedial`.
- Batch membership added to `batch_membership` for the remedial Math batch.
- Timetable updated if batch has separate period.
- Parent + teacher notified; IEP triggers if pattern recurs.

---

## §14. Implementation roadmap

### 14.1 MLP (weeks 0–8)

- Fixed hierarchy schema (school → academic_year → grade → section → batch).
- Student, teacher, enrolment, teacher_assignment.
- Subject + section_subject.
- L2 JSONB metadata + custom_field_definitions (core set pre-seeded).
- Basic import CSVs for students, teachers, subject catalog.
- Board template seeds for CBSE (highest priority); ICSE, IB MYP, IB DP, Cambridge next.

### 14.2 V1 (weeks 8–16)

- L1 DimensionTypes + DimensionValues + entity_dimension_memberships.
- Houses + points + leaderboard.
- Prefect + club + team memberships.
- Quota + scholarship memberships with fee-integration.
- Year-end promotion workflow.
- Mid-year transfer + stream change.

### 14.3 V2 (weeks 16–28)

- Full L3 ActivityDefinition catalog (20 academic workflows).
- Policy rules + Signal Generation extensions (all §8.3 signals).
- IB MYP / DP requirements tracking (TOK / CAS / EE as ActivityDefinitions).
- Cambridge IGCSE / A-Level programme modelling.
- Cross-school cohort analytics.

### 14.4 V3 (weeks 28+)

- Cohort outcome studies (which admission years graduated to which universities, which tracks predicted stronger board scores).
- Automated track-recommendation ML based on historical cohort trajectories.
- Alumni integration (post-graduation lifetime tracking for networking, philanthropy).

---

## §15. Failure modes

### 15.1 The schema-pollution trap
**Symptom.** Someone adds `house_id`, `blood_group`, `ncc_rank` columns.
**Avoidance.** [[Extensibility Architecture]] decision tree. Schema review flags any new column on core entity.

### 15.2 The hidden-data trap
**Symptom.** "Custom Forms" module that captures data but doesn't flow into signals / AI / governance.
**Avoidance.** Every L1 / L2 / L3 configuration participates in Context Enrichment, Signal Generation, and Policy Engine by default. Data never gets siloed.

### 15.3 The multi-board breakage trap
**Symptom.** School adds IB wing. CBSE-assumed queries start returning wrong results or nulls.
**Avoidance.** Every query scoped by (school, board, programme). `grade` always carries `board` + `programme`. Reports filter by board where appropriate.

### 15.4 The progression-data-loss trap
**Symptom.** Year rollover happens; last year's memberships / attendance / marks become inaccessible.
**Avoidance.** Effective-dating on every enrolment, section_subject, teacher_assignment, membership. Historical queries fully supported.

### 15.5 The custom-field-fatigue trap
**Symptom.** School adds 47 custom fields in first month. Admin gets confused; data entry fatigues parents.
**Avoidance.** Limit CustomFieldDefinitions per entity to ~15 by default; warn after 20. Use L1 for anything that is a group — not a field.

### 15.6 The visibility-leak trap
**Symptom.** Parent sees student medical records because visibility wasn't enforced.
**Avoidance.** `is_visible_to[]` mandatory on every CustomFieldDefinition. API response filter is a framework-level gate; bypass is a code-review blocker.

### 15.7 The IB-elective-miscount trap
**Symptom.** IB DP student mistakenly enrolled with 2 HLs + 4 SLs (must be 3 + 3).
**Avoidance.** Policy Engine rule on `student_subject`: IB DP enrolments must have exactly 3 HL and 3 SL across the 6 subject groups. Violation = cannot save enrolment.

### 15.8 The stream-change cascade trap
**Symptom.** Student switches from PCM to Commerce; timetable / exam schedule / mark records stay in PCM state.
**Avoidance.** Stream change = atomic transaction that updates enrolment, student_subject, batch_membership, and emits stream_changed event → triggers downstream re-computation (timetable re-solve, exam re-registration, mark-sheet re-compilation).

### 15.9 The cohort-drift trap
**Symptom.** Auto-populated cohorts (e.g. "2024 admission cohort") drift over time due to transfers; metrics become inconsistent.
**Avoidance.** Cohort memberships have immutable `cohort_defining_event_id` — the Activity that defined membership. Cohort membership can be revoked (effective_to) but never changed.

### 15.10 The L1-abuse trap
**Symptom.** School wants to model a workflow (e.g. "library book issue") as a DimensionType.
**Avoidance.** Workflows ≠ groupings. Library book issue = L3 ActivityDefinition, not L1. Decision tree (§ 8 in [[Extensibility Architecture]]) catches this — Q1 "is it a group of entities?" forces clarity.

---

## §16. Closing

The academic structure of a school is not a fixed schema that every school shares. It is a fixed spine (grade / section / subject / enrolment) wrapped in an ever-varying set of school-specific groupings, attributes, and workflows. Modelling the spine as schema and the variation through the three extensibility layers gives Mintrix two things no competitor has:

1. **Immediate school adaptability** — a 1,501st school with a unique concept configures it in Settings and the concept participates in signals, AI context, and analytics from Day 1.
2. **Cross-school intelligence** — every school's configuration becomes training data for better defaults, better pre-seeded templates, and better policy recommendations.

When the academic model is locked into schema per-concept, the product hits the Fedena wall. When it's fully extensibility-driven, the product compounds. This document locks the latter path.

---
Parent Document: [[MOC]]
Related: [[Extensibility Architecture]], [[Non-Negotiable Rules]], [[Core Engines Overview]], [[Activity Definition Engine]], [[Policy Engine]], [[Signal Generation Engine]], [[Context Enrichment Engine]], [[Calendar & Timetable System]], [[Timetable Intelligence Engine]], [[Financial Operating System]], [[Event Pipeline System]], [[School Chatbot Receptionist]], [[School Onboarding Engine]], [[Principal]], [[HOD]], [[Academic Coordinator]], [[Teacher]], [[Student]], [[Parent]], [[Admin]], [[Chain Owner]]
Source: Academic application of [[Extensibility Architecture]] (v1.0 `Mintrix_Extensibility_Architecture.docx.md`). Produced 2026-04-19. Implementation-grade. Defines the academic spine (fixed schema) and maps every varying school-academic concept to the three-layer extensibility model. No academic feature should bypass this structure.
