# **11\. School Onboarding Engine**

The School Onboarding Engine orchestrates the complete process of bringing a new school onto the Mintrix platform — from the first account creation through to full operational activation. It is not a single form or wizard; it is a multi-phase, stateful process that spans hours to days depending on school complexity and integration requirements.

Poor onboarding is the single largest predictor of churn in school software. If the school does not see value in the first 30 minutes, a switch to 'just use the old system' becomes politically easy for resistant staff. The Onboarding Engine must be engineered to deliver visible institutional value as fast as possible, even before full configuration is complete.

## **11.1 Onboarding State Machine**

```typescript
type OnboardingPhase =
  | 'account_created'
  | 'school_profile_complete'
  | 'departments_configured'
  | 'academic_config_complete'
  | 'staff_imported'
  | 'students_imported'
  | 'erp_integration_configured'     // optional
  | 'policy_engine_activated'
  | 'ai_features_initializing'       // background: textbook indexing running
  | 'ai_features_active'
  | 'fully_operational'

// Phase dependencies (cannot proceed without completing prerequisite phases)
const phaseGraph = {
  departments_configured:       ['school_profile_complete'],
  academic_config_complete:      ['departments_configured'],
  staff_imported:                ['school_profile_complete'],
  students_imported:             ['staff_imported'],
  policy_engine_activated:       ['academic_config_complete', 'students_imported'],
  ai_features_initializing:      ['academic_config_complete'],
  ai_features_active:            ['ai_features_initializing'],  // auto-transitions when indexing completes
  fully_operational:             ['policy_engine_activated', 'students_imported'],
};
```

// Schools can reach 'fully_operational' without 'ai_features_active'
// Operational governance works independently of AI features

## **11.2 Phase-by-Phase Onboarding Detail**

### **Phase 1: School Profile & Board Configuration (5–10 minutes)**

The foundation of all subsequent configuration. Getting this right determines which presets are loaded.

| Field / Decision | Implementation Detail |
| :---- | :---- |
| School legal name, display name | Stored in schools table. Display name used across UI and notifications. |
| Board type (CBSE / ICSE / State / IB) | Triggers board preset loader: loads default policies, curriculum structure, compliance document types, holiday calendar template. |
| School type (Day / Boarding / Day+Boarding) | Affects which modules are recommended (boarding schools need transport + hostel). |
| Grades offered (e.g. Nursery to Class 12) | Creates grade records; seeds section templates (e.g. Sections A–D per grade). |
| Estimated student count | Used for capacity planning in database provisioning tier. |
| Academic year start/end month | Seeds academic year record; used for all date-relative calculations. |
| School timezone | All timestamps stored in UTC; displayed in school timezone. |
| Primary admin account | Creates Super Admin user; sends activation email with onboarding guide. |

### **Phase 2: Department & Module Activation (10–15 minutes)**

Schools choose which operational systems are active. Inactive systems' modules, policies, and UI elements are hidden from all users.

```typescript
// Departments available for activation
type Department =
  | 'academics'          // MANDATORY — always active
  | 'finance'            // highly recommended
  | 'hr_staff'           // required for substitution policies
  | 'admissions'         // if school manages admissions via Mintrix
  | 'transport'          // if school has buses
  | 'library'            // if school has a library
  | 'labs'               // if school has science/computer labs
  | 'events_activities'  // for trips, Olympiads, cultural events
  | 'compliance'         // strongly recommended for formal schools
  | 'communication';     // parent communication features
```

// When a department is activated, the Onboarding Engine:
// 1. Creates department record with default head role
// 2. Loads department-specific activity definitions into school registry
// 3. Loads department-specific policy templates
// 4. Creates department-specific UI sections in admin dashboard
// 5. Adds relevant onboarding sub-steps for that department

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
// Required: full_name, email, role
// Optional: employee_id, phone, subjects[], sections_assigned[], department

// Roles available during import:
// 'principal' | 'vice_principal' | 'coordinator' | 'teacher'
// | 'admin' | 'finance_admin' | 'transport_admin' | 'librarian'

// After import, system:
// 1. Creates user accounts for each staff member
// 2. Sends activation emails with role-appropriate onboarding guide
// 3. Creates teacher-subject-section mappings from import data
// 4. For teachers with assigned sections: timetable scaffold is created

### **Phase 5: Student Import (15–20 minutes)**

// Student import CSV columns:
// Required: full_name, grade, section
// Highly recommended: roll_number, dob, admission_number
// Optional: parent_name, parent_phone, parent_email, address
//           erp_student_id (critical if ERP integration follows)

// After import, system:
// 1. Creates student records with enrollment for current academic year
// 2. Creates parent accounts if parent contact info provided
// 3. Sends welcome SMS/email to parents if communication module active
// 4. Initializes student risk metrics (all at default/null — will build over time)
// 5. If ERP integration is configured, begins identity mapping

### **Phase 6: Policy Engine Activation (5 minutes)**

The Policy Activation wizard presents the admin with the recommended policy set for their board type, pre-loaded with sensible defaults. The admin reviews and adjusts thresholds.

// Policy Activation Wizard — Admin sees this screen:
Recommended Policies for CBSE Schools:
  ATTENDANCE POLICIES
  ✓ [ON]  Consecutive Absence Alert       Threshold: [3] days
  ✓ [ON]  Attendance Rate Warning          Threshold: [75]%
  ✓ [ON]  Exam Period Absence              (auto-calibrates to exam dates)

  ACADEMIC POLICIES
  ✓ [ON]  Assignment Non-Submission Alert  Threshold: [3] consecutive
  ✓ [ON]  Syllabus Behind Schedule         Threshold: [75]% at term-30d
  ○ [OFF] Teacher Absent No Substitution   (requires hr_staff module)

  FINANCE POLICIES
  ✓ [ON]  Fee Overdue (First Notice)       Threshold: [7] days
  ✓ [ON]  Fee Overdue (Escalated)          Threshold: [30] days

  COMPLIANCE POLICIES
  ✓ [ON]  Document Expiry Warning          Threshold: [30] days before expiry
  ✓ [ON]  Inspection Readiness Alert       Threshold: Score < [80]%

[Activate Selected Policies]

// On activation: policies written to school_policy_configs table.
// Policy Engine is now LIVE for this school.

## **11.3 Onboarding Progress Tracking**

```sql
-- Onboarding progress table — persists state across sessions
CREATE TABLE school_onboarding_state (
  school_id        UUID PRIMARY KEY REFERENCES schools(id),
  current_phase    VARCHAR(50) NOT NULL DEFAULT 'account_created',
  completed_phases TEXT[]      NOT NULL DEFAULT '{}',
  phase_data       JSONB       NOT NULL DEFAULT '{}',
  started_at       TIMESTAMPTZ DEFAULT now(),
  last_activity    TIMESTAMPTZ DEFAULT now(),
  completed_at     TIMESTAMPTZ,
  onboarding_admin UUID REFERENCES users(id),
  completion_score INTEGER,    -- 0-100: how complete the setup is
  blockers         TEXT[]      -- things preventing 'fully_operational'
);
```

// Completion score calculation:
// 100% = all phases complete + at least 1 textbook indexed
// 80%  = policy engine active + students imported (minimum viable)
// 50%  = departments configured + staff imported (basic operational)
// 25%  = school profile complete only

## **11.4 Onboarding Escape Hatches**

A critical design principle: the onboarding process must never be a blocker. Administrators with competing priorities will abandon a rigid wizard. Every phase must have an escape hatch — skip for now — that allows them to proceed to the next phase and return later. The system tracks which phases are incomplete and surfaces reminders as low-severity signals in the admin dashboard.

| ✔ Day-One Value Milestone The system is designed so that after completing only Phases 1–3 (School Profile + Departments + Academic Config) — approximately 30 minutes — the admin can see a live operational dashboard with their school's structure visible, the Teacher AI Copilot active for English and Math (using pre-indexed NCERT textbooks for their grade range), and the policy engine in 'simulation mode' showing what signals would fire once students are imported. This is the day-one value moment. |
| :---- |

---
Parent Document: [[Core Engines Overview]]
Related: [[Academic Engine]], [[ERP Integration Engine]], [[Policy Engine]]
