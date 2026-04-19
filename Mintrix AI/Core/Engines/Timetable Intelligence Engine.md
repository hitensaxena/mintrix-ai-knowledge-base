# Timetable Intelligence Engine

> The scheduling brain of Mintrix. Constraint solver + workflow engine + AI co-pilot + override layer + explainability. Implementation-grade reference for engineering, product, and operations. Companion to the strategic spec in [[Calendar & Timetable System]] — this doc goes 3× deeper on solver math, constraint mechanics, onboarding flow, and trust architecture.

---

## §0. Charter

The Timetable Intelligence Engine (TIE) is **the most load-bearing module** in Mintrix. Every academic operation — attendance, substitution, syllabus pacing, parent communication, transport, fee-collection cadence, teacher payroll — depends on a published, accurate, conflict-free timetable.

If TIE fails, every downstream agent fails with it.

This document defines:

1. The problem in full institutional depth.
2. The complete backend schema (core + override + audit + versioning + rollback).
3. The constraint engine: hard / soft / weighted, scoring, penalty, feasibility, impossibility, worked math.
4. The solver stack: CP-SAT, MIP, graph coloring, GA, SA, heuristic, RL, LLM — when to use which.
5. AI layer: prediction, NL→constraint translation, override learning, explainability.
6. Generation modes (Manual, Assisted, AI, Approval, Emergency).
7. Substitute + exception engine (13 exception types with response paths).
8. UX system for the builder (grid + constraint builder + heatmap + load viz + sim mode).
9. Exact real setup flow, Day 0 to Final Publish (screens, backend processes, validation checkpoints, failure paths).
10. Implementation roadmap (MLP → V1 → V2 → V3).
11. Failure modes and how to avoid each.

This document is execution-grade. A backend engineer can schema-migrate from §2. A solver engineer can implement §§3–4. A UX designer can build from §8. A PM can sequence from §10.

---

## §1. Problem deconstruction

Weekly timetable creation is one of the hardest operational problems in institutional operations. It is:

### 1.1 Combinatorially enormous

A 900-student school with 10 grades × 3 sections × 35 periods/week × 60 teachers × 40 rooms has ~10⁵ decision variables before constraints. The feasible region is narrow; the feasible-and-optimal region is needle-thin.

### 1.2 Constraint-dense

A real school has 40–150 active constraints:

- Hard: teacher double-booking, room conflicts, lab equipment availability, board-class priority
- Soft: subject distribution, teacher fatigue, morning difficult subjects, lab-after-theory pairing
- Institutional: principal-blocked slots, senior-teacher preferences, visiting-faculty windows, shared-teacher-across-branches constraints
- Regulatory: minimum subject periods per board (CBSE mandates 5 periods/week of Math in grade 9; ICSE 4), lab periods per practical subject

### 1.3 Politically loaded

Timetables are never merely schedules. They encode:

- Status (who gets the first period, who gets the last)
- Power (who can override)
- Loyalty (which teacher got the "good" section)
- Workload fairness (who teaches more, who gets more free periods)

A technically correct schedule that violates political norms gets rejected. A politically acceptable schedule that violates hard constraints is operationally broken.

### 1.4 Dynamic in production

Once published, timetables face constant pressure:

- Teacher sick leave (2–4 per week in a 60-teacher school)
- Emergency holidays
- Exam-block insertions
- Sports events, inspections, VIPs, PTMs
- Room unavailability (AC breakdown, construction, AV issues)

Every disruption requires a partial re-solve while preserving published continuity.

### 1.5 Why current systems fail

| Category | Examples | Why fails |
|---|---|---|
| Excel / manual | 2–4 weeks of principal + coordinator time every year | No constraint validation; silent conflicts; no substitute engine; no audit trail; no re-solve |
| School ERPs | Fedena, Teachmint, MyClassCampus | Rule-based generators with opaque failures. No explainability. Weak override workflow. No AI. |
| Dedicated timetable solvers | aSc TimeTables, FET, Untis | Strong solvers but batch-mode, desktop-only, zero workflow integration. Output is a PDF. |
| Generic scheduling | When I Work, Deputy | Not academic. No lab/subject/room semantics. No academic calendar awareness. |

**The gap:** no system combines a real constraint solver + a real workflow engine + an AI co-pilot + explainability + override-with-audit. This is Mintrix's lane.

### 1.6 What "truly valuable" looks like

- **Day 1 value:** a school goes from 2-week Excel process to 4-hour draft in Mintrix.
- **Day 30 value:** 80% of teacher absences resolve automatically; principal intervenes only on tier-5+ cascades.
- **Day 90 value:** solver learns the school's implicit preferences from overrides; override rate drops below 5%.
- **Day 180 value:** autonomous mode — Friday-generate, auto-publish Saturday 6am, principal reviews only exceptions.

These are benchmarks, not aspirations. We design to hit them.

---

## §2. Backend architecture

### 2.1 Academic hierarchy

```
Organization (Chain Owner, Trust, Foundation)
└── School
    ├── Branch                       (if multi-branch school)
    │   └── Building
    │       └── Floor
    │           └── Room   (Classroom | Lab | Sports | Library | Hall | Other)
    ├── AcademicYear
    │   ├── Term (1..N)
    │   └── Shift (Morning | Afternoon | Full-day | Special)
    └── GradeStructure
        └── Grade (LKG ... 12)
            ├── Stream (Science | Commerce | Humanities | null)
            └── Section (A, B, C, ...)
                └── Batch (Math group 1, Math group 2, Lab batch 1, ...)
```

All scoped by `school_id` with RLS per [[Non-Negotiable Rules]]. Chain Owner access is aggregation-only; writes are always school-local unless explicitly cross-scoped.

### 2.2 Subject + pedagogical model

```sql
CREATE TABLE subject (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  name                  text NOT NULL,
  code                  text NOT NULL,            -- 'MATH_9', 'PHY_LAB_11'
  category              text NOT NULL,
    -- 'core' | 'elective' | 'lab' | 'practical' | 'sports' | 'arts'
    -- | 'assembly' | 'library' | 'remedial' | 'special_intervention'
  board                 text,                      -- 'CBSE', 'ICSE', 'IB', 'State', ...
  grade_applicable      int[] NOT NULL,
  weekly_periods_min    int NOT NULL,              -- from board syllabus
  weekly_periods_max    int NOT NULL,
  consecutive_max       int DEFAULT 2,
  requires_room_type    text[],                    -- ['physics_lab', 'chem_lab']
  paired_with           uuid REFERENCES subject(id), -- lab paired with theory
  eligibility_criteria  jsonb,                      -- teacher qualification rules
  created_at            timestamptz DEFAULT now()
);

CREATE TABLE section_subject (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  section_id            uuid NOT NULL,
  subject_id            uuid NOT NULL REFERENCES subject(id),
  weekly_periods        int NOT NULL,              -- overrides subject default
  assigned_teacher_id   uuid REFERENCES teacher(id),
  batch_split           jsonb,                      -- if periods split by batch
  effective_from        date NOT NULL,
  effective_to          date,
  UNIQUE (school_id, section_id, subject_id, effective_from)
);
```

### 2.3 Teacher model

```sql
CREATE TABLE teacher (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  person_id             uuid NOT NULL,             -- [[Person Node]]
  type                  text NOT NULL,
    -- 'full_time' | 'part_time' | 'visiting' | 'substitute_pool' | 'shared_multi_branch'
  seniority_level       int NOT NULL,              -- 1 (junior) ... 10 (senior)
  is_class_teacher      boolean DEFAULT false,
  class_teacher_of      uuid REFERENCES section(id),
  joined_at             date NOT NULL,
  active                boolean DEFAULT true
);

CREATE TABLE teacher_qualification (
  id                    uuid PRIMARY KEY,
  teacher_id            uuid NOT NULL REFERENCES teacher(id),
  subject_code          text NOT NULL,             -- FK to subject.code universe
  grade_min             int NOT NULL,
  grade_max             int NOT NULL,
  years_experience      int,
  verified              boolean DEFAULT false,
  verified_by           uuid,
  verified_at           timestamptz
);

CREATE TABLE teacher_availability (
  id                    uuid PRIMARY KEY,
  teacher_id            uuid NOT NULL,
  day_of_week           int,                        -- 1..7; NULL = applies to all days
  period_number         int,                        -- NULL = applies to all periods
  status                text NOT NULL,
    -- 'available' | 'preferred' | 'blocked' | 'meeting' | 'other_branch'
  reason                text,
  effective_from        date,
  effective_to          date
);

CREATE TABLE teacher_workload_limit (
  id                    uuid PRIMARY KEY,
  teacher_id            uuid NOT NULL,
  period                text NOT NULL,              -- 'daily' | 'weekly' | 'monthly'
  max_teaching_periods  int NOT NULL,
  max_consecutive       int NOT NULL DEFAULT 4,
  max_free_in_day       int NOT NULL DEFAULT 3,
  min_gap_between_heavy int DEFAULT 1,              -- periods of rest after 3+ consecutive
  effective_from        date NOT NULL,
  effective_to          date
);

CREATE TABLE teacher_preference (
  id                    uuid PRIMARY KEY,
  teacher_id            uuid NOT NULL,
  preference_type       text NOT NULL,
    -- 'prefer_morning' | 'avoid_last_period' | 'prefer_specific_section' | ...
  preference_value      jsonb NOT NULL,
  weight                numeric(3,2) DEFAULT 1.0,   -- user-set priority
  source                text NOT NULL,
    -- 'onboarding' | 'self_declared' | 'nl_parse' | 'learned_from_overrides'
  created_at            timestamptz DEFAULT now()
);
```

### 2.4 Room + infrastructure model

```sql
CREATE TABLE room (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  building_id           uuid,
  floor_number          int,
  name                  text NOT NULL,
  code                  text NOT NULL,             -- 'B1F2R03', 'PHY_LAB_A'
  type                  text NOT NULL,
    -- 'classroom' | 'physics_lab' | 'chem_lab' | 'bio_lab' | 'computer_lab'
    -- | 'library' | 'sports_ground' | 'auditorium' | 'activity_room' | 'other'
  capacity              int,
  equipment             jsonb,                      -- {"projector": true, "ac": true, ...}
  assigned_to_section   uuid REFERENCES section(id),-- "home" section for homeroom
  available             boolean DEFAULT true,
  unavailable_reason    text,
  unavailable_from      date,
  unavailable_to        date
);

CREATE TABLE room_subject_compatibility (
  id                    uuid PRIMARY KEY,
  room_id               uuid NOT NULL REFERENCES room(id),
  subject_id            uuid NOT NULL REFERENCES subject(id),
  compatibility         text NOT NULL,              -- 'required' | 'suitable' | 'acceptable' | 'unsuitable'
  priority              int DEFAULT 5
);
```

### 2.5 Timetable model (versioned, immutable)

```sql
CREATE TABLE timetable (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  academic_year         text NOT NULL,
  term_id               uuid,
  week_start            date NOT NULL,
  version_number        int NOT NULL,
  parent_version_id     uuid REFERENCES timetable(id),
  solver_run_id         uuid REFERENCES solve_run(id),
  status                text NOT NULL,
    -- 'draft' | 'solver_running' | 'solver_done' | 'under_review'
    -- | 'approved' | 'published' | 'active' | 'superseded' | 'archived' | 'failed'
  generation_mode       text NOT NULL,
    -- 'manual' | 'assisted' | 'ai_generated' | 'emergency_override' | 'autonomous'
  solver_score          numeric(10,4),
  hard_violations       int DEFAULT 0,
  soft_violation_cost   numeric(10,2),
  approved_by           uuid,
  approved_at           timestamptz,
  published_at          timestamptz,
  superseded_at         timestamptz,
  created_by            uuid NOT NULL,
  created_at            timestamptz DEFAULT now(),
  UNIQUE (school_id, academic_year, week_start, version_number)
);
-- Timetable rows are immutable once status = 'published'.
-- Corrections = new version that supersedes.

CREATE TABLE period (
  id                    uuid PRIMARY KEY,
  timetable_id          uuid NOT NULL REFERENCES timetable(id) ON DELETE RESTRICT,
  school_id             uuid NOT NULL,
  day_of_week           int NOT NULL,              -- 1..7
  period_number         int NOT NULL,              -- 1..N
  section_id            uuid NOT NULL REFERENCES section(id),
  batch_id              uuid REFERENCES batch(id),
  subject_id            uuid REFERENCES subject(id),
  teacher_id            uuid REFERENCES teacher(id),
  secondary_teacher_id  uuid REFERENCES teacher(id),-- co-teach
  room_id               uuid REFERENCES room(id),
  fixed_block_id        uuid REFERENCES fixed_block(id),  -- for assembly/lunch/sports
  ai_proposed           boolean DEFAULT false,
  confidence            numeric(3,2),
  placement_rationale   jsonb,                       -- explainability payload
  constraint_hash       text,                         -- deduplication key
  UNIQUE (timetable_id, day_of_week, period_number, section_id, batch_id)
);

CREATE INDEX period_teacher_slot_idx
  ON period (school_id, teacher_id, day_of_week, period_number)
  WHERE teacher_id IS NOT NULL;

CREATE INDEX period_room_slot_idx
  ON period (school_id, room_id, day_of_week, period_number)
  WHERE room_id IS NOT NULL;

CREATE INDEX period_section_day_idx
  ON period (school_id, section_id, day_of_week);
```

### 2.6 Constraint model

Constraints are first-class data.

```sql
CREATE TABLE constraint_def (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  code                  text NOT NULL,             -- 'H_01_teacher_no_double_book'
  category              text NOT NULL,             -- 'hard' | 'soft' | 'weighted'
  scope                 text NOT NULL,             -- 'global' | 'teacher' | 'section' | 'subject' | 'room' | 'grade'
  expression            jsonb NOT NULL,             -- DSL expressing the rule
  weight                numeric(5,2) DEFAULT 0,     -- for soft
  priority              int DEFAULT 5,              -- for hard tie-break at override
  severity              text,                       -- 'blocking' | 'warning' | 'info'
  source                text NOT NULL,
    -- 'system_default' | 'board_requirement' | 'principal_policy'
    -- | 'onboarding_nl' | 'admin_explicit' | 'learned'
  origin_doc            text,                       -- reference to school handbook / board notice
  effective_from        date,
  effective_to          date,
  active                boolean DEFAULT true,
  created_by            uuid,
  created_at            timestamptz DEFAULT now()
);

CREATE TABLE constraint_violation (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  timetable_id          uuid NOT NULL REFERENCES timetable(id),
  constraint_id         uuid NOT NULL REFERENCES constraint_def(id),
  affected_periods      uuid[] NOT NULL,
  severity              text NOT NULL,
  cost                  numeric(10,2),              -- for soft
  explanation           text NOT NULL,
  suggested_fixes       jsonb,
  override_id           uuid REFERENCES override_record(id),
  resolved              boolean DEFAULT false,
  resolved_at           timestamptz
);

CREATE TABLE override_record (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  timetable_id          uuid NOT NULL,
  period_id             uuid REFERENCES period(id),
  constraint_id         uuid REFERENCES constraint_def(id),
  override_type         text NOT NULL,
    -- 'constraint_waiver' | 'manual_placement' | 'drag_drop_bypass'
    -- | 'emergency_swap' | 'principal_lock'
  reason                text NOT NULL,
  approved_by           uuid NOT NULL,
  approval_chain        jsonb,
  original_value        jsonb,
  new_value             jsonb,
  created_at            timestamptz DEFAULT now(),
  immutable_after       timestamptz DEFAULT (now() + interval '24 hours')
);
```

### 2.7 Solve-run history + versioning + rollback

```sql
CREATE TABLE solve_run (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  requested_by          uuid NOT NULL,
  requested_at          timestamptz DEFAULT now(),
  mode                  text NOT NULL,             -- 'full' | 'incremental' | 'partial' | 'repair'
  solver                text NOT NULL,             -- 'cp_sat' | 'mip' | 'sa' | 'ga' | 'hybrid'
  input_snapshot_id     uuid,                       -- ref to the config state
  warm_start_from       uuid REFERENCES timetable(id),
  time_limit_ms         int NOT NULL,
  status                text NOT NULL,             -- 'queued' | 'running' | 'succeeded' | 'infeasible' | 'timeout' | 'failed'
  objective_value       numeric(12,4),
  hard_violations       int DEFAULT 0,
  soft_violations_cost  numeric(12,2),
  solver_stats          jsonb,                      -- branches, conflicts, propagations, etc.
  duration_ms           int,
  output_timetable_id   uuid REFERENCES timetable(id),
  error                 text,
  completed_at          timestamptz
);

CREATE TABLE timetable_snapshot (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  timetable_id          uuid NOT NULL,
  snapshot_reason       text NOT NULL,              -- 'pre_publish' | 'pre_override' | 'pre_substitution' | 'pre_emergency' | 'manual_save'
  snapshot_data         jsonb NOT NULL,              -- full serialized state
  created_by            uuid,
  created_at            timestamptz DEFAULT now()
);

-- Rollback is always a CREATE of a new timetable version from a snapshot.
-- Never an UPDATE. Immutable audit.
```

### 2.8 Substitution + exception log

```sql
CREATE TABLE substitution (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  period_id             uuid NOT NULL REFERENCES period(id),
  original_teacher_id   uuid NOT NULL,
  substitute_teacher_id uuid,
  resolution_tier       int NOT NULL,               -- 1..6 per [[Calendar & Timetable System]] § 4.5
  reason_code           text NOT NULL,
  reason_free_text      text,
  resolved_at           timestamptz,
  resolved_by           uuid,
  resolution_latency_ms int,
  notified              jsonb,                       -- {teacher:true, section:true, parents:true}
  audit                 jsonb
);

CREATE TABLE exception_event (
  id                    uuid PRIMARY KEY,
  school_id             uuid NOT NULL,
  type                  text NOT NULL,
    -- 'teacher_absent_sameday' | 'teacher_absent_extended' | 'emergency_holiday'
    -- | 'exam_insertion' | 'sports_day' | 'inspection' | 'ptm'
    -- | 'festival' | 'transport_disrupted' | 'room_unavailable'
    -- | 'faculty_resignation' | 'section_reshuffle' | 'other'
  detected_at           timestamptz,
  detected_by           text,                        -- 'system' | 'teacher' | 'principal' | 'parent' | 'agent'
  response_path         text,                        -- state machine node
  affected_periods      uuid[],
  auto_resolved         boolean,
  resolved_at           timestamptz,
  resolution_notes      text
);
```

### 2.9 Audit trail

Every mutation to a timetable, constraint, or override creates an audit record. Append-only. Enforced by trigger + [[Non-Negotiable Rules]] single-write-point via `ActivityEngine.submit()`.

---

## §3. Constraint engine — deep

This is the heart of the system.

### 3.1 Three constraint classes

1. **Hard** — MUST NOT be violated. Solver treats as infeasibility. If impossible, solver reports which constraint set is UNSAT; admin must relax.
2. **Soft** — SHOULD NOT be violated. Solver minimises total soft-violation cost (weighted sum).
3. **Weighted** — a soft constraint with a per-school weight. All soft constraints are technically weighted; "weighted" as a class refers to school-specific explicit weights set by admin.

### 3.2 Constraint catalog (excerpt — full catalog has ~150 entries)

#### Hard

| Code | Description |
|---|---|
| `H_01` | No teacher double-booked at same (day, period) |
| `H_02` | No room double-booked at same (day, period) |
| `H_03` | No section has two subjects at same (day, period) |
| `H_04` | Subject requires a room of compatible type (lab → lab room) |
| `H_05` | Teacher assigned only to grades/subjects they're qualified for |
| `H_06` | Fixed blocks (assembly, lunch, sports) inviolable |
| `H_07` | Teacher weekly teaching periods ≤ `max_teaching_periods` |
| `H_08` | Teacher daily consecutive periods ≤ `max_consecutive` |
| `H_09` | Section has required weekly periods for each assigned subject |
| `H_10` | Board-mandated minimum periods per subject per grade met |
| `H_11` | Teacher blocked slots honoured |
| `H_12` | Board-class (10, 12) slots locked from substitution cascading |
| `H_13` | Principal-locked cells not modified by solver |
| `H_14` | Lab-paired subject (Physics practical) scheduled after theory within same week |
| `H_15` | Shared teacher cross-branch availability respected |
| `H_16` | Part-time teacher only in declared windows |

#### Soft (default weights; school-tunable)

| Code | Description | Weight |
|---|---|---|
| `S_01` | Difficult subjects (Math, Physics, Chem) in periods 1–4 | 3.0 |
| `S_02` | Max 2 consecutive periods of the same subject | 4.0 |
| `S_03` | Teacher preferred slots honoured | 2.0 |
| `S_04` | Teacher daily load ≤ 75% of max | 3.5 |
| `S_05` | Teacher free-periods-in-active-window ≤ 2 | 3.5 |
| `S_06` | Cross-section parity (9-A / 9-B same chapter same week) | 3.0 (4.5 for board) |
| `S_07` | Senior teachers earlier slots | 1.5 |
| `S_08` | Lab after theory (same subject, same week) | 2.5 |
| `S_09` | Avoid difficult subject in last period | 2.8 |
| `S_10` | Avoid Math after Games/PE | 2.5 |
| `S_11` | Avoid back-to-back heavy subjects | 3.0 |
| `S_12` | Balance weekly subject distribution (no clumping) | 2.5 |
| `S_13` | Teacher-preferred section matching | 2.0 |
| `S_14` | New teachers paired with mentor adjacent slot (first term) | 1.2 |
| `S_15` | Minimise room changes for a section within a day | 1.8 |
| `S_16` | Sports/Arts evenly distributed, not clustered | 2.0 |

### 3.3 Mathematical formulation

#### 3.3.1 Decision variables

```
x[t, d, p, s, sub, r]  ∈ {0, 1}
```

- `t` = teacher, `d` = day, `p` = period, `s` = section, `sub` = subject, `r` = room
- `x = 1` iff teacher t teaches subject sub in section s in room r at (d, p)

Derived indicator variables for readability:

```
teaching[t, d, p]   = Σ_{s, sub, r} x[t, d, p, s, sub, r]     # 1 if teacher teaching at (d,p)
hosted[s, d, p]     = Σ_{t, sub, r} x[t, d, p, s, sub, r]     # 1 if section has a period
occupied[r, d, p]   = Σ_{t, sub, s} x[t, d, p, s, sub, r]     # 1 if room occupied
subject_run[s, sub, d, p] = Σ_{t, r} x[t, d, p, s, sub, r]    # 1 if section has this subject
```

#### 3.3.2 Hard constraints — linear formulations

**H_01 (no teacher double-book):**
```
For all t, d, p:
  teaching[t, d, p] ≤ 1
```

**H_02 (no room double-book):**
```
For all r, d, p:
  occupied[r, d, p] ≤ 1
```

**H_03 (section single-class):**
```
For all s, d, p:
  hosted[s, d, p] ≤ 1
```

**H_07 (teacher weekly max):**
```
For all t:
  Σ_{d, p} teaching[t, d, p] ≤ max_teaching_periods[t]
```

**H_08 (consecutive cap):**
```
For all t, d, and every sliding window [p, p+1, ..., p+k]
  with k = max_consecutive[t]:
    Σ_{i=0}^{k} teaching[t, d, p+i] ≤ max_consecutive[t]
```

**H_09 (section weekly minimum per subject):**
```
For all s, sub:
  Σ_{d, p, t, r} x[t, d, p, s, sub, r] ≥ weekly_periods_min[s, sub]
```

#### 3.3.3 The worked example — "no teacher > 2 free periods per day"

This is a **gap constraint in an active window**. It does not mean absolute free periods (those are allowed at start/end of day); it means gaps within teaching.

Formal statement:

For a teacher t on day d, let the **active window** be [first_p, last_p] where first_p = min of periods they teach, last_p = max. If teacher does not teach at all that day, no constraint applies.

The number of free periods within the active window is:

```
free_in_window[t, d] = (last_p - first_p + 1) - Σ_{p ∈ [first_p, last_p]} teaching[t, d, p]
```

Constraint: `free_in_window[t, d] ≤ 2`.

**CP-SAT encoding (Python-flavoured pseudo-code):**

```python
from ortools.sat.python import cp_model

def add_gap_constraint(model, teaching, t, d, periods, max_gap=2):
    """
    teaching : dict[(t,d,p)] -> BoolVar
    Enforces that within teacher t's active window on day d,
    free-period count <= max_gap.
    """
    P = len(periods)
    # Aux: is_active_window_start[p] = 1 iff p is the first period t teaches on day d
    # Aux: is_active_window_end[p]   = 1 iff p is the last period t teaches on day d

    first_p = model.NewIntVar(0, P - 1, f'first_p_{t}_{d}')
    last_p  = model.NewIntVar(0, P - 1, f'last_p_{t}_{d}')
    teaches_anything = model.NewBoolVar(f'teaches_{t}_{d}')

    # teaches_anything iff sum(teaching[t,d,p]) >= 1
    sum_teach = sum(teaching[(t, d, p)] for p in periods)
    model.Add(sum_teach >= 1).OnlyEnforceIf(teaches_anything)
    model.Add(sum_teach == 0).OnlyEnforceIf(teaches_anything.Not())

    # first_p = min index where teaching[t,d,p] = 1
    # last_p  = max index where teaching[t,d,p] = 1
    # Encoded via: for each p, teaching[t,d,p] = 1 -> first_p <= p, last_p >= p
    for p_idx, p in enumerate(periods):
        model.Add(first_p <= p_idx).OnlyEnforceIf(teaching[(t, d, p)])
        model.Add(last_p  >= p_idx).OnlyEnforceIf(teaching[(t, d, p)])

    # And first_p is exact: there exists p with teaching = 1 AND p == first_p
    # Implement via reified:
    for p_idx, p in enumerate(periods):
        # If first_p == p_idx, teaching[t,d,p] must be 1
        eq = model.NewBoolVar(f'first_eq_{t}_{d}_{p_idx}')
        model.Add(first_p == p_idx).OnlyEnforceIf(eq)
        model.Add(first_p != p_idx).OnlyEnforceIf(eq.Not())
        model.Add(teaching[(t, d, p)] == 1).OnlyEnforceIf([eq, teaches_anything])

    # Symmetric for last_p
    for p_idx, p in enumerate(periods):
        eq = model.NewBoolVar(f'last_eq_{t}_{d}_{p_idx}')
        model.Add(last_p == p_idx).OnlyEnforceIf(eq)
        model.Add(last_p != p_idx).OnlyEnforceIf(eq.Not())
        model.Add(teaching[(t, d, p)] == 1).OnlyEnforceIf([eq, teaches_anything])

    # active_span = last_p - first_p + 1
    # free_in_window = active_span - sum_teach
    active_span = model.NewIntVar(0, P, f'active_span_{t}_{d}')
    model.Add(active_span == last_p - first_p + 1).OnlyEnforceIf(teaches_anything)
    model.Add(active_span == 0).OnlyEnforceIf(teaches_anything.Not())

    free_in_window = model.NewIntVar(0, P, f'free_in_window_{t}_{d}')
    model.Add(free_in_window == active_span - sum_teach)

    model.Add(free_in_window <= max_gap)

    return free_in_window
```

**MIP Big-M linearisation** (for solvers that don't support reified constraints efficiently):

```
Let M = P (upper bound on period index).

For each teacher t, day d:
  sum_teach[t,d]       = Σ_p y[t,d,p]             # integer, 0..P
  teaches_any[t,d]     binary
  first_p[t,d]         integer, 0..P
  last_p[t,d]          integer, 0..P

Linking:
  sum_teach[t,d] <= M · teaches_any[t,d]          # teaches_any >= 1 when any teaching
  sum_teach[t,d] >= teaches_any[t,d]              # teaches_any = 0 implies no teaching

For each p:
  first_p[t,d] <= p + M · (1 - y[t,d,p])          # if y=1, first_p <= p
  last_p[t,d]  >= p - M · (1 - y[t,d,p])          # if y=1, last_p >= p

Exact-first:
  Σ_p y[t,d,p] · (position of p) ... handled with aux binaries per period

Window constraint:
  last_p - first_p + 1 - sum_teach <= 2 + M · (1 - teaches_any[t,d])
```

CP-SAT handles the reified version far more cleanly. Use CP-SAT.

#### 3.3.4 Soft constraint — penalty formulation

Soft constraints contribute to the **objective function**. The solver minimises total cost.

**S_01 (difficult subjects in morning):**

```
For each section s, difficult subject sub, day d, period p where p > 4:
  cost += weight_S01 · x[·, d, p, s, sub, ·]

Total cost contribution:
  C_S01 = weight_S01 · Σ_{s, d, sub ∈ difficult, p > 4}  subject_run[s, sub, d, p]
```

**S_02 (max 2 consecutive same subject):**

```
For every window of 3 consecutive periods (p, p+1, p+2) in same section s:
  consecutive_run[s, sub, d, p] =
      subject_run[s, sub, d, p] + subject_run[s, sub, d, p+1] + subject_run[s, sub, d, p+2]
  violation = max(0, consecutive_run - 2)
  cost += weight_S02 · violation
```

**Objective:**

```
minimize:  Σ_i (weight_i · violation_count_i)  for all soft constraints i
```

### 3.4 Scoring + feasibility

A solve_run ends in one of four states:

1. **OPTIMAL** — all hard constraints satisfied, objective minimised to proven optimum (within gap).
2. **FEASIBLE** — all hard constraints satisfied, objective is current-best but not proven optimal (solver hit time limit).
3. **INFEASIBLE** — no assignment satisfies all hard constraints.
4. **UNKNOWN** — solver didn't converge.

On `INFEASIBLE`, the solver returns the **irreducible infeasible subsystem (IIS)** — the minimal set of hard constraints that together are UNSAT. We expose this via the Explainer:

> *"Cannot schedule: Grade 9 Physics requires 5 periods/week (board-mandated), but only 2 qualified teachers are available and their combined capacity is 4 periods/week for Grade 9. Options: (a) reduce to board minimum of 4 periods; (b) qualify another teacher; (c) increase weekly capacity."*

### 3.5 Conflict resolution hierarchy

When a hard-constraint relaxation is requested:

| Authority | What they can relax | Override expires |
|---|---|---|
| Principal | Any hard constraint with `source != 'board_requirement'` | 24 hours (revocable) |
| Chain Owner | Any hard constraint including board-requirement (with audit flag) | 24 hours |
| Academic Coordinator | Soft-constraint weights only | Immediate |
| Administrator | Cannot relax hard constraints; can re-run solver | N/A |

Any override creates an `override_record` (§ 2.6). Overrides of board-requirements automatically notify Chain Owner and log to compliance calendar per [[Calendar & Timetable System]] § 3.J.

---

## §4. Solver architecture

### 4.1 Solver-strategy matrix

| School scale | Typical teachers | Typical daily periods | Recommended solver | Notes |
|---|---|---|---|---|
| Small | ≤ 30 | ≤ 7 | CP-SAT | Solves in < 30s |
| Medium | 30–80 | 7–8 | CP-SAT + warm start | 30s – 2 min |
| Large | 80–150 | 8 | CP-SAT with decomposition | 2–5 min; may decompose by grade-block |
| Very large | 150+ | 8+ | CP-SAT + SA polish OR GA | CP-SAT for feasibility; SA/GA for local optimisation |
| Extreme | 200+ with multi-branch shared teachers | 8+ | Hybrid: MIP for allocation, CP-SAT per-branch | Distribute problem |

### 4.2 The pipeline

```
INPUT
  ├── school_config snapshot
  ├── constraint_def (active, sorted by category + priority)
  ├── previous_timetable (warm start seed)
  ├── overrides (principal locks, manual placements)
  └── solver_run parameters (time_limit, mode)
        │
        ▼
PHASE 1 — PRE-FLIGHT
  ├── Sanity: does school config validate?
  ├── Capacity: Σ teacher capacity >= Σ section demand per subject?
  ├── Eligibility: every assigned subject has ≥ 1 qualified teacher?
  ├── Room coverage: every lab subject has a compatible lab?
  └── IIS detection: are any hard constraint pairs provably UNSAT?
        │   (fail fast with actionable error)
        ▼
PHASE 2 — SKELETON PLACEMENT
  ├── Place all fixed blocks (assembly, lunch, sports, PTM, exam blocks)
  ├── Place all principal-locked cells
  ├── Place all lab sessions (hard room + teacher + subject trinity — low-flex, do first)
  └── Place all board-class (10, 12) periods (highest priority cohorts first)
        │
        ▼
PHASE 3 — MAIN SOLVE
  ├── CP-SAT model built from remaining free slots
  ├── Warm start: copy all kept cells from previous timetable
  ├── Solver time limit: 60s / 120s / 300s (school-scale dependent)
  ├── Multi-restart with different random seeds if objective is poor
  └── Best-solution callback updates periodically for long solves
        │
        ▼
PHASE 4 — POLISH (optional, if time remaining)
  ├── Local search over soft-constraint violations
  ├── Swap neighbours to reduce objective
  └── Bounded: max 10s or 100 improvements
        │
        ▼
PHASE 5 — EXPLAIN
  ├── For each period, compute placement_rationale
  ├── For each soft violation, annotate cost contribution
  ├── For each hard constraint, note satisfaction
  └── Generate human-readable summary
        │
        ▼
OUTPUT
  ├── Timetable (draft version)
  ├── Solver stats (branches, conflicts, propagations, walltime)
  ├── Explainer payload
  └── Next-step recommendations (publish / review / regenerate)
```

### 4.3 When each solver strategy fits

**CP-SAT (primary):**
- Default for all standard school sizes.
- Native support for reified constraints, AddMaxEquality, AddMinEquality, channelling.
- Excellent at mixed hard + weighted soft.
- Proven scalable to 100+ teachers with decomposition.

**MIP (supplementary):**
- For pure allocation problems (assign teacher to section-subject without period grid).
- Better LP relaxation bounds for verifying optimality gap.
- Tool: Gurobi (commercial) / HiGHS (open source).

**Graph coloring (theoretical lens):**
- Useful framing, not usually the implementation. Timetabling is a generalised coloring problem; understanding this guides constraint formulation but modern CP-SAT outperforms dedicated coloring heuristics.

**Genetic Algorithms (GA):**
- Useful for very large schools where CP-SAT slows.
- Also useful for multi-objective Pareto-front exploration (minimise teacher travel AND minimise parity deviation — give admin 3 options).
- Tool: DEAP framework.

**Simulated Annealing (SA):**
- Post-solve polish. CP-SAT finds a feasible solution; SA local-searches to improve objective.
- Cheap, fast, embarrassingly parallel.

**Heuristic search (first-fit / best-fit):**
- For emergency mode only. Give a usable schedule in < 1s. Quality-compromised by design.

**Reinforcement Learning (learned solvers):**
- Not for v1. Research-level. Interesting for long-term preference learning but not ready for production scheduling.

**LLM:**
- Never as the solver. Always as the NL interpreter (user query → formal constraint) and explainer (solver output → human narrative).

### 4.4 Incremental / partial re-solve

When an override happens or an exception triggers:

1. Identify affected cells: direct + transitive (cells that depend on the affected ones via shared teacher/room).
2. Freeze unaffected cells.
3. Re-solve only the affected region with the rest locked.
4. Typical latency: < 5s for single-cell exception; < 30s for full-day re-solve.

### 4.5 Warm start

Previous week's timetable is the warm-start seed. With school configurations changing < 10% week-to-week, CP-SAT typically converges in 5–10s. This is the difference between a batch-job solver and an interactive system.

### 4.6 Explainability output

Every published period carries a `placement_rationale` JSON blob:

```json
{
  "cell": { "section": "9-A", "day": 1, "period": 3, "subject": "physics", "teacher": "t-042", "room": "r-12" },
  "hard_constraints_satisfied": ["H_01","H_02","H_03","H_05","H_07","H_08"],
  "soft_constraints_optimised": [
    { "code": "S_01", "benefit": "difficult subject in period 3 (morning slot)" },
    { "code": "S_08", "benefit": "theory Mon P3; lab scheduled Wed P5" }
  ],
  "soft_constraints_compromised": [
    { "code": "S_10", "cost": 2.5, "reason": "Math follows PE — suboptimal but only feasible placement given teacher availability" }
  ],
  "alternatives_considered": [
    { "placement": "Mon P2", "rejected_reason": "Physics lab conflict — H_02" },
    { "placement": "Tue P1", "rejected_reason": "teacher t-042 max-consecutive already 4 on Tue" }
  ],
  "confidence": 0.91
}
```

Rendered in UI on cell hover / tap. Full version on dedicated "why" panel.

---

## §5. AI layer

AI in TIE is a **co-pilot and interpreter**, not the solver. The solver is deterministic. AI wraps it.

### 5.1 Agent fleet

| Agent | Role |
|---|---|
| **NL Constraint Agent** | Natural-language input → formal `constraint_def` |
| **Conflict Forecasting Agent** | Predicts constraint violations based on incoming changes (teacher leave, room outage) before solve |
| **Overload Agent** | Predicts teacher burnout risk from load patterns |
| **Substitute Recommendation Agent** | Ranks candidate substitutes per period |
| **Override Learning Agent** | Observes manual overrides, infers implicit preferences, proposes new soft constraints |
| **Fatigue / Pedagogy Agent** | Reviews proposed timetable for pedagogical quality (subject flow, cognitive load curve) |
| **Explanation Agent** | Converts solver rationale into natural language for principal / teacher / admin |
| **Principal Co-Pilot** | Daily briefing + "what changed overnight" summary |

### 5.2 Natural-language constraint pipeline

Admin says:

> *"Our senior teachers should never have the last period."*

Pipeline:

```
1. LLM parse
   → intent: add_soft_constraint
   → subject: teacher
   → filter: seniority_level >= 7   (school-specific threshold — ask if ambiguous)
   → rule: avoid period P_N

2. Structured draft:
   {
     code: 'S_custom_no_senior_last',
     category: 'soft',
     scope: 'teacher',
     expression: {
       if: { teacher.seniority_level: { gte: 7 } },
       avoid: { period_number: { eq: 'last' } }
     },
     weight: 2.5,   // default; admin adjusts
     source: 'onboarding_nl'
   }

3. Human-readable confirmation shown to admin:
   "I'll add a soft rule: prefer not scheduling senior teachers (seniority ≥ 7)
    in the last period of the day. Weight: medium (2.5). Confirm?"

4. Admin confirms / edits / rejects
5. On confirm → constraint_def inserted + active

6. Next solve run respects it
```

If the LLM parse is ambiguous, it **asks back** before formalising. No silent auto-insertion. This is the trust contract.

### 5.3 Override learning

Every manual override generates training signal:

```
User overrode: place teacher X at period P (despite S_01 cost 3.0)
Observation: this happens 4 times in a month for similar patterns
Agent inference: teacher X has an implicit preference for that slot
Proposal: add soft constraint S_custom_teacher_X_pref at weight 2.0

Admin reviews proposal → accepts → solver learns
```

This is a slow loop (weeks, not hours). By month 3, solver override rate drops 30–50%.

### 5.4 Trust architecture

Components:

1. **Transparency** — every AI-proposed placement shows its rationale (§ 4.6).
2. **Revocability** — every AI action is revocable for 24 hours with no friction.
3. **Progressive autonomy** — autonomy levels L1 (suggest) → L2 (queue) → L3 (auto with digest) → L4 (auto except exceptions). Never jump tiers; earned via 6-week clean track.
4. **Confidence disclosure** — below 0.75 confidence → shown with explicit "review" flag.
5. **Failure memory** — past mistakes stored per school; agents explicitly avoid repeating.
6. **Explainer** — every weird-looking schedule has a "why this?" panel.

### 5.5 Conflict forecasting

Before teacher T files extended leave, system predicts:

- Periods affected
- Substitute availability across the leave window
- Projected parent-notification volume
- Board-class impact
- Forward-looking recommendation ("schedule leave Week 32 instead — 3 fewer conflicts")

This is computed via a what-if solve (same solver, hypothetical input). Sub-second via warm start.

---

## §6. Generation modes

Five modes. Which one is active depends on school's autonomy level and specific action.

### 6.1 Mode A — Manual

Admin authors every cell. Real-time validator flags violations instantly.

| Characteristic | Manual mode |
|---|---|
| Who | Academic Coordinator, Principal |
| When | Day 1–14 (Calibration), high-trust-on-humans schools |
| AI role | Validator only; no proposals |
| Approvals | Coordinator fills, Principal approves, publish |
| Audit | Every cell action tagged `source: manual` |

### 6.2 Mode B — Assisted

Coordinator places skeleton (fixed blocks, labs, board-class priority). AI fills the rest. Every AI-placed cell is marked `ai_proposed: true`.

| Characteristic | Assisted mode |
|---|---|
| Who | Academic Coordinator |
| When | Post-Calibration steady state for most schools |
| AI role | Proposes; human accepts/overrides per cell |
| Approvals | Same as Manual |
| Audit | AI-placed cells carry confidence + rationale |

### 6.3 Mode C — AI Generated

Full solve. Coordinator reviews output and edits.

| Characteristic | AI Generated |
|---|---|
| Who | Academic Coordinator triggers; Principal approves |
| When | Pre-term rollovers, major config changes |
| AI role | Owns placement for all non-locked cells |
| Approvals | Required — does not auto-publish |
| Audit | Full solve_run record + per-cell rationale |

### 6.4 Mode D — Approval

Not a solver mode, a workflow mode. Applies on top of A/B/C. Every publish transition requires approval.

### 6.5 Mode E — Emergency Override

Fast operational fixes. Short path. Full audit.

| Characteristic | Emergency mode |
|---|---|
| Who | Principal or VP (configurable) |
| When | Day-of disruptions — teacher absent discovered at 7:40am; fire drill; power cut |
| AI role | Runs substitute cascade or partial re-solve in < 5s |
| Approvals | Post-hoc; emergency action taken first, logged, reviewed within 24h |
| Audit | Every emergency action carries `override_type: emergency_swap` |

### 6.6 Mode state machine

```
IDLE → MANUAL_EDITING → VALIDATING → SAVED_DRAFT
                     ↘ CONFLICT_BLOCKED → ESCALATE_OR_REVISE

IDLE → ASSISTED_SUGGEST → REVIEW → SAVED_DRAFT
                                ↘ REJECT → REGENERATE

IDLE → AI_SOLVING → SOLUTION | INFEASIBLE | TIMEOUT
          SOLUTION → REVIEW → PUBLISHED | REVISE
          INFEASIBLE → IIS_DIAGNOSTIC → RELAX_CONSTRAINT → AI_SOLVING

SAVED_DRAFT → APPROVAL_PENDING → APPROVED → PUBLISHED → ACTIVE
                               ↘ REJECTED → RETURNED_TO_DRAFT

ACTIVE → SUBSTITUTION | EMERGENCY_OVERRIDE | SUPERSEDED_BY_NEW_VERSION
```

---

## §7. Substitute + exception engine

Companion to [[Calendar & Timetable System]] §§ 4.5, 4.7. This section goes deeper on the implementation.

### 7.1 Exception taxonomy — 13 types

| Type | Typical SLA | Response path |
|---|---|---|
| `teacher_absent_sameday` | < 5 min | Substitute cascade T1-T6 |
| `teacher_absent_extended` (≥ 3 d) | < 60 min | Extended substitute mode; partial re-solve |
| `planned_leave` (advance filed) | At filing | Incorporate into next week's solve |
| `emergency_holiday` | < 15 min | Day-block reschedule proposal |
| `exam_insertion` | 24h ahead | Compact regular timetable, exam block inserted |
| `festival` | Predefined calendar | Auto-holiday + makeup day proposal |
| `inspection` | 48h ahead | "Sanitised" timetable proposal |
| `sports_day` | Weeks ahead | Day-block; makeup pool |
| `ptm` | At insertion | 4–6pm slot; last period ends 15 min early |
| `transport_disrupted` | < 10 min | Delayed start proposal |
| `room_unavailable` | On detection | Room swap cascade; principal notified if unresolvable |
| `faculty_resignation` | On notice | Re-solve subject re-allocation across remaining teachers |
| `section_reshuffle` | At authoring | Full section re-solve; notify affected students + parents |

### 7.2 Substitute cascade (formalised)

```
Trigger: teacher T unavailable for period (d, p, section s, subject sub, room r)

Tier 1 — PREFERRED SUBSTITUTE
  SELECT teacher
  WHERE qualifications ⊇ {sub for grade of s}
    AND availability[d, p] = 'available'
    AND familiarity(teacher, s) > 0   // has taught this section before
    AND weekly_load < max * 0.85       // below 85% of max
  ORDER BY familiarity DESC, current_week_load ASC
  LIMIT 1

Tier 2 — QUALIFIED + FREE
  Same as T1 but drop familiarity requirement
  ORDER BY current_week_load ASC

Tier 3 — ADJACENT-SUBJECT QUALIFIED
  WHERE qualifications ⊇ {adjacent_subject(sub)}
    // e.g. Physics <-> Math, Chem <-> Bio
  ORDER BY load ASC

Tier 4 — ANY QUALIFIED, LIGHT LOAD
  Relax availability window (pull from free-periods pool)
  Requires VP approval

Tier 5 — SECTION MERGE
  Propose merging s with sister section s' for this period
  ONLY if subject = non-critical (library, study hall)
  Requires VP approval

Tier 6 — STUDY HALL FALLBACK
  Supervised study hall. Parent-notified if > policy threshold.
  Final escalation.

If all tiers exhausted without assignment:
  Escalate to Principal with full context + recommend action
```

### 7.3 Sub-engine data contract

```sql
-- input event
{
  school_id: uuid,
  period_id: uuid,
  reason_code: 'sick' | 'emergency' | 'planned' | ...,
  reason_free_text: text,
  reported_by: uuid,
  reported_at: timestamptz
}

-- output
{
  substitution_id: uuid,
  resolution_tier: int,
  substitute_teacher_id: uuid,
  notifications_queued: [...],
  confidence: numeric,
  fallback_if_declined: substitution (next-tier candidate)
}
```

### 7.4 Notification fan-out

Fired immediately on resolution:

| Channel | Recipient | Condition |
|---|---|---|
| App push + SMS | Substitute teacher | Always |
| App push | Class teacher of section | Always |
| App push | Students | Always when > 1 period affected |
| WhatsApp + SMS | Parents | When > half-day affected; per school policy |
| App push | Principal + VP | If Tier 4+, or board-class affected |

All notifications carry: period, time, room, subject, reason (policy-configurable whether shared with parents).

---

## §8. UX system

### 8.1 The grid is the atomic surface

See [[Calendar & Timetable System]] § 5.2 for the full component spec. Additions for this engine:

### 8.2 Constraint builder

A visual + NL hybrid surface for managing the constraint library.

**Three input modes, all flow to the same `constraint_def`:**

1. **Template** — pick from a catalog of ~60 pre-built constraints ("no teacher > X periods/day", "prefer subject in morning"). Fill in parameters.
2. **Natural language** — type the rule in English / Hindi / regional language. NL Constraint Agent parses, shows formal version for confirmation.
3. **Expression editor** — advanced: JSON-schema-backed rule editor for power users.

Each constraint row shows: code, category (hard/soft), weight (if soft), source, status (active/inactive), last violation count, admin actions.

### 8.3 Conflict heatmap

A density visualisation of where conflicts cluster.

- Row: teacher / room / section
- Column: day × period
- Cell fill: conflict count (hard / soft stacked)
- Click: filter down to the specific conflict list

Usage: principal sees "Mon P1 has 4 conflicts stacked" → drills in → sees all 4.

### 8.4 Teacher load visualisation

Per-teacher bar chart: weekly periods × max load. Red / amber / green bands. Sortable by utilization, by name, by department.

### 8.5 Simulation mode ("what if")

Dedicated mode. Admin clones current week → makes changes → runs solver on the clone → compares diff side-by-side. Never affects live timetable.

Use cases:
- "What if Ms. Joshi goes on 2-week leave starting next Monday?"
- "What if we add a 5th Math teacher?"
- "What if we drop 6th-grade Sanskrit and replace with French?"

### 8.6 Principal approval dashboard

Queue of timetable-decision items grouped by urgency:

- Emergency substitution approvals (Tier 4+)
- Weekly timetable publish
- Constraint override approvals
- Exception-triggered reschedules

Each item: preview, rationale, confidence, one-click approve / review / reject / defer.

### 8.7 Explainability panel

"Why is this teacher here?" — opens a side panel with:

1. Hard constraints satisfied (checklist).
2. Soft constraints optimised (bulleted).
3. Soft constraints compromised (with cost + reason).
4. Alternatives considered + why rejected.
5. Confidence score.
6. "I disagree" button — feeds override-learning loop.

### 8.8 Interaction gestures

Full spec in [[Calendar & Timetable System]] § 5.3. Highlights for this engine:

| Gesture | Action |
|---|---|
| Click cell | Open quick-edit popover / detail |
| Double-click (desktop) | Inline-edit accelerator |
| Long-press | Multi-select mode |
| Drag | Move cell (live constraint validation, drop-rejected shake) |
| Right-click / long-press | Contextual menu (copy to all sections, assign substitute, view conflicts, lock cell) |
| ⌘/Ctrl + K | Command palette |
| ⌘/Ctrl + Z | Undo (infinite within session) |
| ⌘/Ctrl + G | Goto week |
| Shift + click | Range select |
| Arrow keys | Navigate |
| Space | Pick-up (keyboard drag accessibility) |
| Enter | Drop |
| Esc | Cancel operation |

### 8.9 Empty / error / override states

| State | Render |
|---|---|
| Empty (no timetable yet) | Hero with "Generate first timetable" CTA + "Import from Excel" link |
| Running (solver) | Progress indicator with live stats (branches, conflicts); estimated completion |
| Infeasible | IIS report with 3 suggested relaxations; single-tap re-run post-edit |
| Timeout | Best-known solution shown with "Quality: 78% of optimal" chip; re-run with longer time |
| Override-active | Banner "3 active overrides, expires in 16h" with drill-down |
| Pending approval | Banner "Pending Principal approval for publish · 4h into SLA" |
| Partially-published | Grid shows published cells solid; unpublished cells hashed; "Publish remainder" CTA |

---

## §9. Exact setup flow — Day 0 to Final Publish

This is the production flow. Not theory. Every step has a screen, a backend process, a validation checkpoint, and a failure path.

### Day 0 — Account provisioned

**Trigger:** Chain Owner (or independent school admin) signs up via [[School Onboarding Engine]].

**Backend:** school row created, `setup_stage: 'initiated'`. Default autonomy level L1 across all agents. School's Setup Agent instance spun up.

**Admin experience:** email with login link + welcome video.

### Day 1 — Conversational onboarding (the AI interview)

**Screen:** `/onboarding/interview` — chat-first UI with Setup Agent as the other participant.

**Flow:**

```
Setup Agent: "Welcome. I'll set up your timetable in 15–20 questions.
              You can answer conversationally, upload files, or pick from options.
              First: what board are you — CBSE, ICSE, IB, State, or a mix?"

Admin: "CBSE main; some ICSE sections in grades 9-12"

Setup Agent: "Got it. I'll load CBSE syllabus defaults and you can tag ICSE sections
              separately. What's your academic-year start date?"

Admin: [picks 2026-06-15]

Setup Agent: "School hours? Typical start / end?"

Admin: "8:00 AM to 2:30 PM, Mon to Sat"

Setup Agent: "Saturday is full day or half day?"

Admin: "Second and fourth Saturdays are half day, rest full"

Setup Agent: "Period structure? How many periods and how long?"

Admin: "8 periods of 45 min, with 15 min break after P3 and 30 min lunch after P5"

Setup Agent: "Any fixed blocks — assembly, library, sports?"

Admin: "Assembly Mon-Fri 7:45-8:00. Sports one period per week per class.
        Library one period per week per grade below 9."

[... continues through shifts, breaks, section count per grade,
 subject override for specific grades, teacher count, room count ...]
```

At any point, the admin can say *"skip"* and continue later — state is saved per question.

**Backend:** each answer creates structured config rows (academic_year, term, shift, period_structure, grade_structure). The Setup Agent maintains a `setup_state` object tracking completion.

**Validation checkpoint:** after Q15, Setup Agent summarises + confirms:

```
"Here's what I've got:
  - Board: CBSE primary + ICSE electives
  - Academic year: Jun 2026 – Apr 2027
  - School hours: 8:00–14:30, Mon–Sat (2nd+4th Sat half)
  - 8 periods × 45 min, break after P3, lunch after P5
  - Grades LKG–12, sections varies (you'll fill per-grade)
  - Assembly M-F 7:45–8:00
  
  Accept or adjust?"
```

**Failure path:** if admin bails before completion, Setup Agent parks state + sends a resume email next day. No data loss.

### Day 2–3 — Teacher import

**Screen:** `/onboarding/teachers` — three input channels:

1. **CSV upload** (pre-built template)
2. **Manual add** (form per teacher, good for < 20 teachers)
3. **WhatsApp invite flow** — school sends a WhatsApp to each teacher; teacher fills their own profile

**Per teacher required fields:**

- Name, phone, email
- Seniority level (auto-suggested from years of experience)
- Qualifications: subjects × grade range they can teach
- Preferred timing windows
- Blocked slots (e.g. part-time: only 8-11am Mon/Wed/Fri)
- Class teacher assignment (if any)
- Max weekly teaching periods
- Max consecutive periods

**Backend process:**

```
1. CSV parse → row validation (required fields, foreign-key resolution)
2. Phone duplicate check across school
3. Qualifications normalised against subject universe
4. Create teacher row + teacher_qualification rows + teacher_availability + workload_limit
5. Fire `teacher.imported` Activity
6. Invite email / WhatsApp with login link
```

**Validation checkpoint — Capacity sanity check:**

```
Setup Agent runs:
  For each grade g, subject sub:
    total_demand = sections_in_grade(g) × weekly_periods(sub, g)
    total_capacity = Σ qualified_teacher.max_periods_per_week × availability_fraction
    if total_demand > total_capacity:
      FLAG: "Grade 9 Physics needs 35 periods/week across 7 sections,
             but qualified teachers have combined capacity of 28.
             Suggest: (a) add a teacher, (b) increase existing loads, (c) reduce sections."
```

**Failure path:** CSV validation errors shown inline, per-row. Admin fixes + re-uploads. Partial import allowed (valid rows committed, errors retained).

### Day 3–4 — Subject & section mapping

**Screen:** `/onboarding/subjects` — grade-by-grade.

**Flow:**

```
For each grade (LKG through 12):
  - Show board-default subjects (CBSE, ICSE, etc. pre-filled).
  - Admin adjusts: add electives, remove not-offered, change weekly period count.
  - Admin assigns teacher to each (section × subject) cell.
```

**Auto-suggest per cell:**

```
Setup Agent suggests teachers based on:
  1. Qualifications match (hard filter)
  2. Seniority appropriate for grade (higher grades prefer higher seniority)
  3. Load balance (prefer less-loaded teachers)
  4. Admin preferences captured during interview (e.g. "senior teachers for grade 12")
```

**Backend:** `section_subject` rows created with `assigned_teacher_id`.

**Validation checkpoint — Eligibility coverage:**

```
For each (section, subject):
  ensure assigned_teacher has matching qualification
  ensure assigned_teacher doesn't exceed max weekly load given all assignments
```

### Day 4–5 — Constraint extraction (the long tail)

**Screen:** `/onboarding/constraints` — a conversational surface.

Setup Agent walks through a **checklist of common school policies**, asking each as a yes/no/how-much:

```
Setup Agent: "Should senior teachers avoid the last period of the day?"
Admin: "Yes"
Setup Agent: "How strongly? Hard rule (never), strong preference, or mild?"
Admin: "Strong preference"
[adds soft constraint S_custom_no_senior_last, weight 3.0]

Setup Agent: "Any subjects that shouldn't follow each other?
              Common ones: no Math after PE, no Physics after Lab."
Admin: "No Math after PE, and no Chemistry after Biology Lab"
[adds S_custom_avoid_math_after_pe + S_custom_avoid_chem_after_bio_lab]

Setup Agent: "Any principal-blocked slots? e.g. staff meeting Friday 2pm?"
Admin: "Friday P7-P8 I'm in a parent committee meeting"
[adds H_custom_principal_blocked; generates availability block]

Setup Agent: "Anything else I should know? You can describe it however you want."
Admin: "I prefer Class 10 board sections to have only our 3 senior-most math
        teachers, and those teachers should never have back-to-back periods."
[LLM parses → 2 candidate constraints proposed → admin confirms]
```

Average admin time: 20–40 minutes across 10–25 rules.

**Backend:** each confirmed rule creates a `constraint_def` row with `source: 'onboarding_nl'` and appropriate weight.

**Validation checkpoint:** Setup Agent runs a **dry-run IIS check** — do the proposed constraints admit a feasible solution?

```
If infeasible:
  Agent identifies the conflicting subset
  Explains: "Combining 'senior teachers avoid last period' with 'Class 10 must
             use only senior teachers' and 'Class 10 has 2 periods every Friday
             P7-P8' creates an impossible situation. Suggest: (a) relax the
             senior-teacher Class 10 preference, (b) move Class 10 periods
             earlier, (c) allow seniors in last period for board-class."
```

### Day 5–6 — Conflict pre-detection

**Screen:** `/onboarding/preflight` — dashboard of config health.

**Checks run:**

1. Capacity sanity (§ Day 2–3 validation, re-run).
2. Every subject has ≥ 1 qualified teacher, ≥ 1 compatible room.
3. Every fixed block has a timing.
4. Every grade has subject allocation summing to weekly period count.
5. IIS detection on all active hard constraints (dry-run CP-SAT feasibility).
6. Shared-teacher cross-branch validation (if multi-branch).

**Output:** a readiness score + top 5 issues to resolve. Admin resolves. Score re-computed live.

**Entry gate:** admin cannot proceed to solver until `readiness_score = 100%` or they explicitly acknowledge every warning.

### Day 6–7 — First solve

**Screen:** `/onboarding/solve` — the big-red-button surface.

**Flow:**

```
Admin: clicks "Generate first timetable"
System: shows "This will take 1–3 minutes. Don't close this tab."
Solver pipeline kicks off (§ 4.2)

Progress surfaced:
  [████----] Phase 1 — Pre-flight    ✓ 4s
  [████----] Phase 2 — Skeleton       ✓ 2s
  [████----] Phase 3 — Main solve     ⏳ 47s / ~90s
  [--------] Phase 4 — Polish         (pending)
  [--------] Phase 5 — Explain        (pending)

On complete:
  Summary card: objective score, hard violations (should be 0),
                soft violations grouped by constraint,
                top 5 compromises admin might care about
```

**Failure path — INFEASIBLE:**

```
System shows:
  "I couldn't find a valid timetable. Here's why:

   [IIS block]
   - Constraint set A conflicts with constraint set B when combined
     with teacher T's limited availability.

   Options:
   (1) Relax constraint X (soft-impact: ...)
   (2) Increase teacher T's availability
   (3) Revert to previous configuration

   One-click: apply option 1"
```

Admin resolves → re-solves. Typical first-solve: 1 round of IIS fix → success.

### Day 7–8 — Admin review + polish

**Screen:** `/onboarding/review` — the full grid.

Admin scrolls the grid, spots anomalies, drag-drops adjustments. Each drag triggers live validator. Manual overrides recorded as `override_record` rows with reason.

**Common polish actions:**

- Swap two cells (drag) — validator checks, accepts or rejects.
- Lock a cell that's "just right" — principal-lock, survives future re-solves.
- Bulk "regenerate this section" — re-solve only this section's grid, freezing all others.

### Day 8 — Approval chain

**Screen:** `/approval/timetable/{id}` — approval workflow UI.

**Chain:**

```
Academic Coordinator → review → approve → routes to Principal
Principal → review → approve → publishes + notifies
          ↘ reject → return to Coordinator with notes
```

**Publishing side-effects:**

- Timetable `status` → `published`.
- Prior version → `superseded`.
- Teachers receive "Your week" view refresh.
- Parents receive (per policy) a preview of their child's schedule.
- Students receive day-1 notifications.
- Calendar layer 3.A (academic) updated.
- Substitute engine armed.

### Day 9+ — Live operation

The engine is live. Ongoing responsibilities:

- Substitute cascade responds to daily disruptions (§ 7.2).
- Weekly re-solve for next week (coordinator triggered in Assisted mode; autonomous in fully-trusted schools).
- Override Learning Agent observes all manual edits.
- Monthly: solver retunes weights based on override patterns (Principal approves).

### Day 30 review — calibration outcome

Setup Agent produces a 30-day report:

- N substitutions resolved (tier breakdown)
- X manual overrides (pattern detection)
- Y constraint violations (trend)
- Solver health (time, convergence)
- Recommended autonomy upgrades

Principal reviews, approves upgrades. Autonomy ladder advances.

---

## §10. Implementation roadmap

### 10.1 MLP (Weeks 0–10, 1 school)

**Target:** a principal sets up the timetable in 4 calendar days and uses it as the sole tool.

**In scope:**

- Academic structure + teacher + subject + room models
- Manual mode grid with real-time hard-constraint validator (H_01, H_02, H_03, H_04, H_05, H_07, H_08, H_09, H_11)
- Previous-week copy-forward
- Principal approval gate
- Teacher "my week" view (read-only)
- Parent / student day-agenda
- Substitute cascade Tiers 1–3 (auto-resolve)
- Audit log
- In-app + WhatsApp notifications for substitutions

**Out of scope:** AI modes, cross-module calendar layers, advanced exceptions, constraint NL entry.

**Team:** 1 PM, 1 Design, 3 Engineering (Backend / Frontend / Mobile), 1 QA.

### 10.2 V1 (Weeks 10–26, 8 schools / 2 chains)

**Add:**

- Assisted mode (AI fills after skeleton)
- Soft constraints (S_01–S_08) with default weights
- Full substitute cascade (Tiers 1–6 with VP approval for 4+)
- Exception matrix: top 6 exception types
- Weekly Ops Board (§ 8 + [[Calendar & Timetable System]] § 5.1)
- Pacing Agent + Conflict Agent (L1 only)
- Audit viewer for Principal
- Teacher + Parent + Student mobile app (read-only schedule)

### 10.3 V2 (Weeks 26–50, 30 schools / 5 chains)

**Add:**

- AI-Generated mode (full solve)
- All 10 calendar layers integrated
- NL constraint pipeline (§ 5.2)
- Conflict heatmap + teacher load viz
- Simulation ("what if") mode
- Override Learning Agent (L1 proposals)
- All 13 exception types
- Chain Owner portfolio view
- Offline mobile writes

### 10.4 V3 — Full Autonomous (Week 50+)

**Add:**

- Autonomous mode (Friday-publish with 12h override window)
- L3 / L4 autonomy per agent per action
- Cross-chain analytics + benchmarking
- RL-based solver hint learning
- Public read-only API for 3rd-party integrations
- Regulatory export (board-specific formats)

### 10.5 Dependency map (critical paths)

```
Config data model ──┬─► Manual grid
                    ├─► Real-time validator
                    ├─► Solver (AI modes)
                    │   └─► Explainer
                    └─► Substitute engine

Activity Engine ────┬─► All writes
                    └─► Audit

Notification Engine ──► All outbound comms

Workflow Engine ────┬─► Approvals
                    └─► Exception matrix

Solver ─────────────┬─► Incremental re-solve
                    ├─► Warm start
                    └─► Explainer
```

Nothing in AI modes ships without manual grid + real-time validator. Nothing cross-module without the event bus + Notification Engine.

### 10.6 What NOT to build early

- Gantt view (low value, high UX cost — defer)
- Custom subject-colour picker (decision fatigue — use palette)
- Google / Outlook calendar 2-way sync (V2+)
- Voice-first grid editing (demo-only — not production)
- Blockchain-based audit (no.)
- Multi-tenant cross-school shared teacher marketplace (V3)

---

## §11. Failure analysis

### 11.1 The drag-drop-illusion trap

**Symptom:** the grid is pretty, placements are free-form, users can drop teachers in 2 places at once.

**Why:** constraint solvers are hard to implement. Teams ship without and call it "flexibility".

**Avoidance:** real-time hard-constraint validation is in MLP. **No waivers.** A grid that lets you violate H_01 is worse than a spreadsheet.

### 11.2 The weak constraint-engine trap

**Symptom:** solver generates "technically valid" timetables that fail in reality (e.g. PT period stuck next to difficult subjects; senior teacher on last period despite hating it).

**Why:** soft constraints not modelled or weights not tuned.

**Avoidance:**
- Ship S_01–S_08 with sane defaults.
- Expose weights in admin UI (not hidden in config files).
- Override Learning Agent continuously observes and tunes.

### 11.3 The over-complex setup trap

**Symptom:** school takes 3 weeks to set up because there are 42 policy toggles.

**Why:** serving every edge case on day one.

**Avoidance:**
- Ship with 6 board profiles pre-seeded (CBSE / ICSE / IB / State / IGCSE / Custom).
- Hide advanced policy knobs under "Customise".
- Conversational onboarding (§ 9 Day 1) limits to 15–20 questions.

### 11.4 The AI-gimmick trap

**Symptom:** a prominent "Generate with AI" button produces output that mostly works but has subtle infeasibilities. Users stop trusting it after 3 bad outputs.

**Why:** teams think LLM-only can replace the solver.

**Avoidance:**
- LLM never places cells. Solver does.
- Every AI-proposed cell shows confidence + rationale.
- Every AI output is revocable 24h.
- Autonomy ladder has to be earned.

### 11.5 The teacher-adoption-failure trap

**Symptom:** principal adopts it. Teachers don't. Attendance data stays on paper.

**Why:** designing for the buyer (principal), not the user (teacher).

**Avoidance:**
- Teacher mobile is **Day-1 dealbreaker**: today's schedule, attendance logging, parent messages — all ≤ 30 seconds.
- Teacher self-declared availability (part-time, weekly pattern) entered once.
- Teacher-visible preference knobs ("I prefer morning" → weight surfaces in solver).

### 11.6 The admin-resistance trap

**Symptom:** admin has always done this in Excel, refuses to learn a new system.

**Why:** new system's learning curve > old system's pain.

**Avoidance:**
- Import-from-Excel preserves their existing structure.
- Conversational onboarding (§ 9 Day 1) mirrors how they'd brief a human.
- First solve takes < 90 seconds — faster than their manual 2 weeks.

### 11.7 The infeasibility trap

**Symptom:** solver returns INFEASIBLE. Admin doesn't understand why. Abandons.

**Why:** raw IIS output is gibberish to non-OR-practitioners.

**Avoidance:**
- IIS → human-language explanation with concrete relaxation suggestions.
- One-click "apply this fix" for common cases.
- Fallback: manual mode is always available; don't block them.

### 11.8 The override-inflation trap

**Symptom:** admin overrides 40% of AI-placed cells. Trust collapses.

**Why:** solver weights not tuned to school's implicit preferences.

**Avoidance:**
- Override Learning Agent observes overrides in first 4 weeks.
- Proposes weight adjustments / new soft constraints.
- Admin reviews → accepts → override rate drops.

### 11.9 The trust-cliff trap

**Symptom:** autonomy upgrades happen too fast. Agent makes one visible mistake. Trust collapses. Autonomy revoked. School regresses, never re-upgrades.

**Why:** accuracy ≠ trust. Trust is earned through explainability + revocability + time.

**Avoidance:**
- Progress State Machine: no autonomy upgrade within 6 weeks.
- Every auto-action revocable 24h, no friction.
- Downgrade immediately on > 10% override rate in 2-week window.
- Every auto-action shows rationale.

### 11.10 The solver-blackbox trap

**Symptom:** a published timetable has a weird-looking placement. Principal asks "why?" — nobody can answer. System never re-gains credibility.

**Why:** no explainability layer.

**Avoidance:**
- Every cell has `placement_rationale` (§ 4.6).
- UI's "why this?" panel is first-class.
- Alternatives-considered preserved in output.

---

## §12. Integration contracts with Mintrix engines

| Engine | What TIE reads | What TIE writes |
|---|---|---|
| [[Activity Definition Engine]] | Schema for timetable-activity types | Every timetable mutation as an Activity |
| [[Event Bus Engine]] | Subscribes to teacher-availability, room-availability, exception-event topics | Publishes `timetable.published`, `substitution.resolved`, `override.created` |
| [[Context Enrichment Engine]] | School config, role hierarchy, academic year | — |
| [[Policy Engine]] | Approval policies, autonomy levels per action | Approval-required decisions |
| [[Signal Generation Engine]] | — | `timetable_conflict`, `teacher_overload`, `substitute_needed`, `parity_deviation` signals |
| [[Resolution Engine]] | Substitution + exception workflows | Full lifecycle state machines |
| [[Notification & Communication Engine]] | Delivery channels + templates | Notification payloads for substitutions, publishes, approvals |
| [[Background Job Engine]] | Scheduled re-solves, periodic health checks | Job definitions |
| [[Real-Time Engine]] | WebSocket channel subscriptions | Live grid updates, solver progress |
| [[RAG Knowledge Engine]] | School handbook, board circulars for constraint extraction | Constraint provenance (origin_doc) |
| [[AI Orchestration Engine]] | LLM calls for NL → constraint, explainer | Explainer payloads |
| [[ERP Integration Engine]] | Legacy timetable imports | Exports to ERP systems where required |

Full contracts in [[Cross-Engine Data Flow Reference]] and [[Engine Interdependency Map & Interface Contracts]].

---

## §13. Engineering standards

Per [[Engineering Standards & Testing Doctrine]]:

- All mutations via `ActivityEngine.submit()` — single write point.
- Postgres writes precede Redis cache writes.
- Policy Engine makes no network calls (deterministic only).
- RLS scoped by `school_id` on every table.
- Test coverage minimums:
  - Solver: 95% (every constraint type has property-based tests)
  - Substitute engine: 100% decision-tier paths covered
  - Approval workflows: 100% state transitions covered
  - Validator: 100% — every hard-constraint rule has a positive and negative test
- Chaos tests: solver under random config mutations; IIS detection correctness.
- Performance SLOs: median solve < 30s for schools ≤ 80 teachers; p99 < 120s; full-grid render < 200ms.

---

## §14. Closing

This document is the scheduling brain. Not a vision deck. Not a competitive comparison. The concrete, mathematical, schema-level, flow-level architecture that a CTO + solver engineer + UX lead + ops lead can implement directly.

If the solver converges within SLO on the target school sizes, the constraint coverage matches § 3.2, the substitute engine resolves Tier 1–3 within 5 seconds, the IIS explainer converts infeasibility into actionable admin guidance, and the Override Learning Agent drops override rates below 10% by week 12 — **TIE is working.**

---
Parent Document: [[MOC]]
Related: [[Calendar & Timetable System]], [[Financial Operating System]], [[Event Pipeline System]], [[School Chatbot Receptionist]], [[Non-Negotiable Rules]], [[Core Engines Overview]], [[Engineering Standards & Testing Doctrine]], [[Activity Definition Engine]], [[Policy Engine]], [[Signal Generation Engine]], [[Resolution Engine]], [[AI Orchestration Engine]], [[School Onboarding Engine]], [[Principal]], [[Academic Coordinator]], [[Teacher]], [[HOD]], [[Admin]]
Source: Deep-engineering reference for the Timetable Intelligence Engine inside Mintrix AI. Produced 2026-04-19. Companion to the strategic spec in [[Calendar & Timetable System]]; this document goes 3× deeper on solver math, constraint mechanics, onboarding flow, and trust architecture. Implementation-grade; usable by engineering and solver teams without further elaboration.
