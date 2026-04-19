# Role Architecture

Mintrix uses a three-layer Role-Based Access Control (RBAC) system designed to accommodate any school's vocabulary without breaking underlying permission boundaries.

## The Three Layers
1. **Layer 1: System Roles (Hardcoded):** Internal roles that define the hard permission boundaries (e.g., `SUPER_ADMIN`, `ORG_ADMIN`, `INSTITUTION_ADMIN`). These are never visible to users.
2. **Layer 2: Functional Roles (Pre-defined):** Common roles in Indian schools (e.g., `PRINCIPAL`, `ACADEMIC_COORD`, `CLASS_TEACHER`). Schools pick from this list and can rename the labels (e.g., 'Munim' for Finance Head).
3. **Layer 3: Custom Roles (School-created):** Schools can create entirely new roles and map them to a Functional Role to inherit its base permissions.

## Key System Roles
- **ORG_ADMIN:** Full access across all schools in an organization (Chain Owner).
- **INSTITUTION_ADMIN:** Full access to one specific school (Principal/Admin).
- **DEPT_ADMIN:** Manage one specific department (HOD/Coordinator).
- **STAFF_FULL:** Read/write on assigned modules (Teachers).
- **PARENT/STUDENT:** Read-only access to own/child's data.

## Permissions are Additive
A user can hold multiple roles simultaneously (e.g., a Teacher who is also an HOD). Their effective permission set is the **union** of all active roles.

---
Parent Document: [[MOC]]
Source: `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
