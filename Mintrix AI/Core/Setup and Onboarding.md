# Setup and Onboarding

Setup in Mintrix is not a "wizard" or a one-time form; it is a **Hierarchical Delegation Pipeline** where authority follows the institution's real-world hierarchy. The technical orchestration of this pipeline is managed by the [[School Onboarding Engine]].

## The Core Principle: Authority Follows Hierarchy
Onboarding is distributed across the hierarchy so that each actor only configures what falls within their authority.
- **Rule 1 - Scope Bound:** A School Admin cannot touch another school; a Dept Head cannot modify the institutional calendar.
- **Rule 2 - Trigger-Based Handoff:** Completing a stage automatically triggers an invite to the next actor.
- **Rule 3 - Upward Visibility:** Higher-level actors see completion dashboards but do not participate in lower-level setup.

## The Onboarding Pipeline
The [[School Onboarding Engine]] tracks the progress through multiple phases:
1. **Chain Owner (~30 mins):** Configures the Org profile and school instances. Invites School Admins.
2. **School Admin (2–4 hours):** Defines the institutional profile, academic structure (grades/sections), and creates departments. Invites Dept Heads.
3. **Department Head (~30 mins):** Scopes the department (teachers, subjects, rooms). Invites Staff Members.
4. **Staff Member (~5 mins):** Completes a minimal profile and confirms their assigned role.

## Setup Mode Detection
The system auto-detects the complexity of the school based on three questions to route to the correct mode (Express, Guided, or Enterprise). See [[School Onboarding Engine]] for technical details on phase transitions and activation milestones.

---
Parent Document: [[MOC]]
Related: [[School Onboarding Engine]], [[Internal Setup Engine]]
Source: `mintrix_onboarding_architecture-3.pdf`
