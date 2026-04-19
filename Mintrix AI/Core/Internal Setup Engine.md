# Internal Setup Engine

The Internal Setup Engine is a production tool used by the Mintrix internal team to provision and configure schools before handing over login credentials.

## Setup vs. Onboarding
- **Internal Setup:** Mintrix team spends 25-55 minutes performing manual/automated schema initialization.
- **Onboarding:** The school admin logs into a pre-configured system and completes a simplified, guided view.

## The Step-by-Step Process
1. **Minimal Input Start (5 min):** Legal name, board type, school type, tier.
2. **Auto-Structure Generation (Instant):** The `board_preset_loader` creates grades, subjects, grading scales, and the calendar skeleton.
3. **Grade/Section Configuration (10 min):** Setting section counts and names.
4. **Department Activation (15 min):** Toggling standard departments and creating custom ones.
5. **Staff/Student Import:** assisted bulk CSV uploads.

## Performance Target
The goal is for any school to be fully operational in **under 60 minutes** by one trained team member.

---
Parent Document: [[Setup and Onboarding]]
Source: `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
