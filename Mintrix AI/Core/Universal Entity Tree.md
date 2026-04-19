# Universal Entity Tree

Mintrix uses a flexible entity tree with configurable depth to adapt to any school size, from a sole-owner micro school to a 50-school franchise network.

## The Hierarchy
1. **Organization (Org):** The top-level owner (Chain, Trust, or Sole Owner). 1 per tenant.
2. **Chain Office Department:** Centralized departments serving all schools (Finance HQ, HR, etc.). Belongs to Org.
3. **Institution (School):** A single school or campus. Must belong to exactly 1 Org.
4. **Wing:** Sub-division within a school (e.g., Primary, Secondary). Parent: Institution. Child: Dept.
5. **Department:** Functional or academic grouping within a school or wing. Optional.
6. **Section / Sub-dept:** Subset within a department (rare).
7. **Role:** Named function assigned to a user, mapped to a System Role.
8. **User:** A person in the system, belongs to ≥ 1 Institution.
9. **Student / Parent:** Specific persona models linked to the institution.

## Adaptive Structure
The tree hides inactive layers based on school type:
- **Micro School:** Org → Institution → User (Wings/Depts hidden).
- **Medium Day School:** Org → Institution → Dept → User.
- **Large Residential:** Org → Institution → Wing → Dept → Section → User (All active).

---
Parent Document: [[MOC]]
Source: `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
