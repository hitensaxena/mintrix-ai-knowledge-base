# Custom Departments

Custom Departments allow Mintrix to serve schools with specialized programs (Robotics Labs, Coding Academies, Sports Academies) as first-class citizens.

## Unified Logic
Custom departments are not restricted modules; they have the same depth as standard departments:
- Their own activities and ActivityDefinitions.
- Their own [[Workflows]] and pipelines.
- Their own roles and permissions.
- Their own signals and dashboard sections.

## Creation Engine
Departments are created using a structured template:
- **Base Type:** Lab, Sports, Arts, Vocational, Skill, or Academic Extension.
- **Membership Model:** All Students, Enrolled Only, Optional, or Grade Restricted.
- **Activity Template:** Lab-based, Project-based, Schedule-based, or Event-based.

## Connection Points
When a custom department is created, the system automatically:
1. Creates the necessary **ActivityDefinitions** (e.g., `robotics.project.submitted`).
2. Generates **PolicyTemplates** for signals (e.g., `ROBOTICS_PROJECT_OVERDUE`).
3. Creates a **Department Role** (e.g., 'Robotics Coordinator').
4. Scopes a **Dashboard section** for that department.

---
Parent Document: [[MOC]]
Source: `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
