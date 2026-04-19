# Onboarding Screen Specs

Stitch-ready specs for the 15 critical-path onboarding screens identified in [[Onboarding User Flows]]. Audience: the designer prototyping in Stitch. Every token below is sourced from [[DESIGN]] § 2; every "Flow source" cites [[Onboarding User Flows]]. Vault-named screens preserved verbatim; `(proposed)` screens derived from flow steps. Copy blocks are verbatim — paste directly. Gaps in the token system are consolidated in "Cross-screen gaps" at the end; do not invent hex codes mid-spec.

---

## Shared Patterns

### Global shell (per [[DESIGN]] § 5.2, § 5.3)
- **Mobile (Teacher, Parent, Student):** Top App Bar (48px, centered AI Ask pill in `On Surface Indented #F2EFEC`) + Pulse Indicator dot (Calibration / Normal / Exam Mode) + Bottom Tab Bar 4 slots (Home, Library, Inbox, Reports).
- **Desktop (Admin, Principal, HOD, Chain Owner `[INFERRED]`):** Fixed Left Sidebar (240px, Base Surface `#FAF8F5`, indented active item `#F2EFEC`) + Top AI Ask bar + breadcrumbs. Chain Owner and Operational Staff modality is **undeclared** — flagged.
- **AI Ask bar:** hidden during wizard steps prior to Day-One Value Milestone (§11.4); appears once `ai_features_active`. Note per screen below.
- **Pulse Indicator:** reads **Calibration** during days 1–14 post go-live; **Normal** thereafter; **Exam Mode** during term exams.

### Token reference (used across screens)
| Element | Token | Value |
|---|---|---|
| Base Surface | Base Surface | #FAF8F5 |
| Indented surface / card | On Surface Indented | #F2EFEC |
| Divider / row-alt | On Surface 2 | #F4F4F4 |
| Text primary | Primary | #333333 |
| Text secondary / helper | Sub-text | #4D4D4D |
| Surface-on-primary | Primary Surface | #FFFFFF |
| Heading | Headline | 22 / 28 IBM Plex Sans 400 |
| Body | Body Large | 16 / 24 |
| Helper / label | Body Small | 14 / 20 |
| Card radius | Rg | 8px |
| Button / CTA radius | Md | 12px |
| Pill / chip radius | Lx | 16px |
| Hairline | Xxs | 2px |

### Standard components
- **Primary button:** `Primary #333333` fill, `#FFFFFF` label, Body Large, radius Md (12), 48px mobile / 40px desktop, full-width on mobile, auto on desktop.
- **Secondary button:** `On Surface Indented #F2EFEC` fill, `#333333` label, same sizing.
- **Ghost / skip link:** transparent, `Sub-text #4D4D4D` label, Body Small, underline on hover.
- **Form field:** Body Small label above; input 48px mobile / 40px desktop, `#FFFFFF` fill, hairline `Sub-text #4D4D4D @ 12%` border (semantic — flagged), radius Rg. Helper row Body Small `Sub-text`. Error hex is unspecified in DESIGN.md — flagged.
- **Escape hatch (§11.4):** "Skip for now" ghost link, bottom-left of every wizard footer. Persists as dismissible checklist row on Admin Home.
- **Loading skeleton:** `On Surface Indented #F2EFEC` blocks at exact field dimensions, no shimmer.
- **Toast:** bottom-center mobile / top-right desktop, 56px height, `On Surface Indented` fill, auto-dismiss 4s.

---

## 1. Invite Email Template (Phase 1 / 4 / 5 variants)

**Flow source:** [[Onboarding User Flows]] § Cross-Cutting Patterns / Invite-email anatomy · **Modality:** Email (responsive) · **(proposed)**

### Purpose
Deliver the activation handshake. Role-specific subject/CTA; 7-day token; re-invite path from inviter's dashboard.

### Layout zones (8pt grid)
- Header: 64px — Mintrix wordmark left (Primary `#333333`), no nav.
- Body: single column, 560px max desktop / full-width mobile, 24px side padding.
- CTA: centered primary button, 40px vertical margin above/below.
- Footer: 32px — support link + unsubscribe, Body Small, `Sub-text`.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Email background | Base Surface | #FAF8F5 |
| Card / content block | On Surface Indented | #F2EFEC |
| Heading | Headline | 22 / 28 |
| Body | Body Large | 16 / 24 |
| CTA | Primary button | Md radius, 40px tall |
| Footer link | Body Small | 14 / 20 Sub-text |

### Copy (verbatim)

**Phase 1 — School Admin / Super Admin:**
- Subject: "Activate Mintrix for {School Name}"
- Preheader: "Your school's workspace is ready — 6 quick steps to go live."
- Heading: "Welcome, {First Name}."
- Body: "Mintrix will handle your attendance, fees, and parent replies so your team can focus on teaching. We've set aside roughly 2 hours across today and tomorrow — start when you have a clear stretch. You can save and resume any step."
- CTA primary: "Start setup"
- Deep link: `mintrix://activate?t={token}&r=admin`
- Secondary link: "Read the onboarding guide"

**Phase 4 — Staff (role-appropriate, Teacher example):**
- Subject: "Activate your Mintrix account — {School Name}"
- Preheader: "Principal {Inviter} has set you up to teach {Subject}, Sections {Sections}."
- Heading: "Welcome, {First Name}."
- Body: "Mintrix handles attendance, parent replies, and your morning briefing so you can focus on the class. Your account is ready — activate to see tomorrow's plan."
- CTA primary: "Activate Mintrix"
- Deep link: `mintrix://activate?t={token}&r=teacher`

**Phase 5 — Parent welcome:**
- Subject: "{Student Name}'s school account is ready"
- Preheader: "See attendance, fees, and how {First Name} is doing — in your language."
- Heading: "Welcome to {School Name} on Mintrix."
- Body: "This is how {Student Name}'s school will reach you from now on — for fees, events, and how your child is doing. Tap to verify your number and link your child. It takes a minute."
- CTA primary: "Verify & link {First Name}"
- Deep link: `mintrix://parent/verify?t={token}` + WhatsApp fallback link

### States
- **Default** — all fields tokenized; `{First Name}` fallback is "there".
- **Expired token (post-tap):** in-app screen — "This link has expired. Ask {Inviter} to re-send."

### Interactions & transitions
- Entry: inbox / SMS preview.
- Exit: deep link → Mobile App Shell or Desktop login.
- Escape hatch: none (email is the hatch).
- AI Ask availability: n/a.
- Pulse Indicator: n/a.

### Accessibility notes
- Contrast AA on all pairs (Primary on Base Surface passes).
- Plain-text fallback mandatory for Phase 5 SMS path.

### Open questions
- WhatsApp template copy for Phase 5 (Open Q #13 — blocked).
- Student credential delivery — no email variant authored (Open Q #14 — blocked).

---

## 2. Chain Owner Org Profile Wizard (proposed)

**Flow source:** [[Onboarding User Flows]] § Chain Owner step 3 · **Modality:** Desktop `[INFERRED]` · **(proposed)**

### Purpose
Capture the chain-level org identity once before adding school instances, so that downstream Phase 1 screens can (optionally) pre-seed brand and board defaults.

### Layout zones
- Header: 64px — breadcrumb `Home / Org Profile`, save-state pill right.
- Body: 2-column — left 320px step rail (4 steps: Identity, Brand, Contact, Defaults); right 720px form panel.
- Footer: 72px — Back (ghost), Save & Continue (primary), Skip for now (ghost).
- Sidebar: 240px Left Sidebar shell.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Surface | Base Surface | #FAF8F5 |
| Step rail bg | On Surface Indented | #F2EFEC |
| Active step | Primary | #333333 text, #FFFFFF dot |
| Field label | Body Small | 14 / 20 |
| Heading | Headline | 22 / 28 |
| Help text | Body Small | Sub-text |

### Copy (verbatim)
- Title: "Set up your chain"
- Subtitle: "This identity applies across every school you add. You can override per school later."
- Step labels: "Identity", "Brand", "Contact", "School defaults"
- Field labels: "Chain legal name", "Display name", "Headquarters city", "Primary country", "Logo", "Primary board (defaults for new schools)", "Academic year start month"
- Placeholder: "e.g. Greenfield Education Trust"
- Helper (defaults step): "New schools will inherit these — you can change them during each school's setup."
- CTA primary: "Save & continue"
- CTA secondary: "Back"
- Skip: "Skip for now"
- Success toast: "Org profile saved."
- Error — missing required: "Add a chain legal name to continue."

### States
- Default, Loading (skeletons per field), Error (inline below field), Success (toast + advance).

### Interactions
- Entry: Chain Owner Home "Set up your chain" card.
- Exit: Add Schools screen.
- Escape hatch: "Skip for now" persists as Chain Owner Home checklist row.
- AI Ask: hidden (pre-activation).
- Pulse Indicator: n/a (chain-level, not yet school-scoped).

### Accessibility
- Tab order: step rail → form top-to-bottom → footer left-to-right.
- All pairs AA; focus ring token unspecified — flagged.

### Open questions
- Does the "School defaults" step actually auto-seed Phase 1 (Open Q #7)? If not, collapse this step.
- Chain Owner nav modality is `[INFERRED]` desktop — confirm.

---

## 3. School Admin · Phase 1 School Profile & Board Config (proposed)

**Flow source:** [[Onboarding User Flows]] § School Admin step 3; [[Onboarding UX Research]] § 11.2 Phase 1 · **Modality:** Desktop · **(proposed)**

### Purpose
Capture the school's identity, board, grades, academic year, and primary admin so downstream phases and the board-preset loader can run.

### Layout zones
- Header: 64px — breadcrumb `Admin Home / Phase 1 School Profile`, progress pill "1 of 6".
- Body: single column 720px — grouped cards (Identity, Academic scope, Calendar, Primary admin).
- Footer: 72px — Back, Save & continue, Skip for now.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Card | On Surface Indented | #F2EFEC, radius Rg |
| Chip (board selector) | Lx | 16px radius |
| Divider between cards | On Surface 2 | #F4F4F4 |

### Copy
- Title: "Tell us about {School Name}"
- Subtitle: "Phase 1 of 6 — about 5 to 10 minutes. We use this to load your board's presets."
- Section: "Identity" — fields: "School legal name", "Display name", "School type" (radio: Day / Boarding / Day+Boarding)
- Section: "Board & grades" — "Board" (chip select: CBSE, ICSE, State, IB), "Grade range" (from / to), "Estimated student count"
- Section: "Calendar" — "Academic year", "Timezone"
- Section: "Primary admin" — "Full name", "Email", "Phone"
- Helper (board chip): "We'll preload subjects, terms, and attendance defaults. You can edit anything later."
- CTA: "Save & continue"
- Skip: "Skip for now"
- Error — email taken: "That email is already a Mintrix account. Use a different email or ask support to merge."
- Success: "School profile saved — loading {Board} presets."

### States
- Default · Loading (post-submit, "Loading CBSE presets…") · Error (inline) · Success (toast + advance to Phase 2).

### Interactions
- Entry: Admin Home checklist row 1.
- Exit: Phase 2 Module Activation.
- Escape hatch: Skip for now — Phase 1 is a **soft** skip (Phase 2+ unlocked but warning persists).
- AI Ask: hidden.
- Pulse Indicator: not yet mounted.

### Accessibility
- Desktop tab path: card → card → footer. Focus ring unspecified — flagged.

### Open questions
- Does Chain Owner Org Profile seed these fields (Open Q #7)?
- Super Admin personal profile schema — separate from this screen? (Open Q #1 in flow doc.)

---

## 4. School Admin · Phase 2 Module Activation (proposed)

**Flow source:** [[Onboarding User Flows]] § School Admin step 4; § 11.2 Phase 2 · **Modality:** Desktop · **(proposed)**

### Purpose
Toggle the 10 departmental modules (academics mandatory + 9 optional). Toggling `communication` off must warn about downstream Phase 5 parent messaging gate.

### Layout zones
- Header: 64px — breadcrumb + progress "2 of 6".
- Body: 3-column grid of module cards (academics pinned top-left, locked on).
- Footer: 72px — Back, Continue (primary, enabled once academics toggled), Skip for now.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Module card | On Surface Indented | #F2EFEC, radius Rg, 160px tall |
| Active card outline | Primary | #333333 hairline (2px Xxs) |
| Toggle | Primary | #333333 on, #F4F4F4 off |
| Locked badge | Body Small | Sub-text |

### Copy
- Title: "Activate the modules you'll use"
- Subtitle: "Academics is always on. Turn on the others you want now — you can activate the rest anytime."
- Module labels: "Academics" (locked), "Finance", "HR & Staff", "Admissions", "Transport", "Library", "Labs", "Events & Activities", "Compliance", "Communication"
- Module helper example (Communication): "Sends parent SMS, email, and WhatsApp. Needed for Phase 5 welcome messages."
- Warning modal on toggling Communication off: "Parents won't receive a welcome message in Phase 5 if Communication is off. You can still import parents — they just won't be notified until you turn this on."
- CTA: "Continue to academic structure"
- Skip: "Skip for now"
- Success toast: "{N} modules activated."

### States
- Default (academics on, others off) · Toggled · Warning modal (Communication off-path) · Success.

### Interactions
- Entry: Phase 1 completion.
- Exit: Phase 3 Academic Structure.
- Escape hatch: Skip for now — **hard gate:** no HOD invites fire until Phase 2 completes. Warning shown at skip.
- AI Ask: hidden.

### Accessibility
- Each card is a single tab stop; toggle within card is focusable subordinate.
- Module labels pass AA on card bg.

### Open questions
- HOD invite trigger — does toggling a non-academics module fire HOD invite here, or wait for Phase 4 (Open Q #4 — blocked)?

---

## 5. Staff/Student CSV Mapper

**Flow source:** [[Onboarding User Flows]] § School Admin steps 6–7; Design Plan § Cluster 2 Day 9 · **Modality:** Desktop · **Vault-named**

### Purpose
Upload a CSV, map source columns to Mintrix fields, preview rows, fix row-level errors inline without re-upload.

### Layout zones
- Header: 64px — breadcrumb, phase progress ("4 of 6" for staff / "5 of 6" for students).
- Body: 3-panel — left 240px upload/source list, middle 480px mapping table (Source column → Mintrix field dropdown), right 480px live preview (first 20 rows, error rows highlighted).
- Footer: 72px — Back, Validate, Import (primary, enabled post-validate-clean), Skip for now.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Panels | Base Surface / On Surface Indented | #FAF8F5 / #F2EFEC |
| Error row highlight | (semantic red — unspecified) | **Flagged** |
| Mapping dropdown | Form field | Md radius |

### Copy
- Title: "Map your {staff|student} file"
- Subtitle: "Drop a CSV. Match your columns to Mintrix fields. Fix any red rows inline — no re-upload needed."
- Upload CTA: "Drop CSV or click to upload"
- Mapping label example: "Map to Mintrix field…"
- Required-field badge: "Required"
- Row error example: "Row 14 — `role` must be one of: principal, vice_principal, coordinator, teacher, admin, finance_admin, transport_admin, librarian."
- Primary CTA: "Import {N} rows"
- Skip: "Skip for now"
- Loading: "Validating {N} rows…"
- Success toast: "{N} staff imported. Activation emails queued."
- Partial-success: "{N} imported, {M} rows parked. Review and retry."

### States
- Empty · Uploaded-unmapped · Mapping-in-progress · Validating (skeleton on preview) · Row errors · Clean · Importing (progress bar) · Success · Partial.

### Interactions
- Entry: Phase 4 or 5 card on Admin Home.
- Exit: Next phase.
- Inline fix: click red cell → edit in place → re-validate row only.
- Escape hatch: Skip for now — hard gate (no staff → no teacher/principal onboarding).
- AI Ask: hidden.

### Accessibility
- Row errors must not rely on color alone — prepend warning glyph.
- Table keyboard nav (arrow keys within preview grid).

### Open questions
- Error color token (flagged in Cross-screen gaps).
- Custom Role mapping path for Operational Staff sub-roles missing enum values (Open Q #6).

---

## 6. Policy Activation Wizard

**Flow source:** [[Onboarding User Flows]] § School Admin step 8; § 11.2 Phase 6 · **Modality:** Desktop · **Vault-named**

### Purpose
One-shot activation of Attendance / Academic / Finance / Compliance policy bundles. The vault specifies this in detail — match faithfully.

### Layout zones
- Header: 64px — breadcrumb, progress "6 of 6".
- Body: single column 800px — 4 stacked section cards (Attendance, Academic, Finance, Compliance); each expandable, shows default rules and per-rule toggle + edit.
- Footer: 72px — Back, Activate Selected Policies (primary), Skip for now.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Section card | On Surface Indented | #F2EFEC, radius Rg |
| Rule row | Base Surface | #FAF8F5, divider On Surface 2 |
| Count badge | Lx pill | 16 radius, Sub-text |

### Copy
- Title: "Activate your policies"
- Subtitle: "Phase 6 of 6 — 5 minutes. Mintrix will run these policies starting tomorrow. Policy Engine is in simulation mode until you activate."
- Section headers: "Attendance", "Academic", "Finance", "Compliance"
- Per-rule label example (Attendance): "Flag a student absent 3 days in a row"
- Per-rule helper: "Sends a signal to the class teacher and a soft note to the parent."
- CTA primary: "Activate Selected Policies"
- Skip: "Skip for now — keep simulation mode"
- Success: "Policies live. Pulse is now in Calibration for 7 to 14 days."
- Loading: "Activating {N} policies…"

### States
- Default (all on) · Custom (some off) · Expanded-editing · Activating · Success (triggers Calibration; Pulse becomes visible).

### Interactions
- Entry: Phase 5 completion.
- Exit: Admin Home with Calibration banner + Day 1 of 14 counter.
- Escape hatch: Skip — simulation mode continues; non-blocking, low-severity signal on Admin Home.
- AI Ask: now available post-activation (Day-One Value Milestone reached at Phase 3; AI Ask bar has been mounting since then).
- Pulse Indicator: flips to **Calibration** state on activation.

### Accessibility
- Expandable sections: `aria-expanded` state; keyboard toggle.
- AA on all rule-row pairs.

### Open questions
- None — this screen is vault-detailed.

---

## 7. HOD Department Scoping (proposed)

**Flow source:** [[Onboarding User Flows]] § HOD step 4 (Hierarchical Delegation UI, Stage 3) · **Modality:** Desktop · **(proposed)**

### Purpose
HOD assigns teachers, subjects, and rooms to their department. If Phase 4 CSV pre-mapped, screen loads in **review** state, not blank.

### Layout zones
- Header: 64px — breadcrumb `HOD Home / {Dept Name} / Scope`.
- Body: 3-column — Teachers (left 320), Subjects (middle 320), Rooms (right 320). Each column = searchable list + selected chips below.
- Footer: 72px — Back, Save scope (primary), Skip for now.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Column card | On Surface Indented | #F2EFEC, radius Rg |
| Assigned chip | Lx pill | 16 radius |
| Pre-mapped banner | Base Surface | callout at top |

### Copy
- Title: "Scope the {Department} department"
- Subtitle (review state): "We pre-filled this from your school's staff file. Review, add, or remove — then save."
- Subtitle (blank state): "Choose the teachers, subjects, and rooms that belong to {Department}."
- Column headers: "Teachers", "Subjects", "Rooms"
- Empty-column placeholder: "No {teachers|subjects|rooms} assigned yet."
- Search placeholder: "Search {teachers|subjects|rooms}…"
- CTA: "Save scope"
- Skip: "Skip for now"
- Success toast: "{Department} scope saved. Invite teachers next?"

### States
- **Blank** (Path B, no pre-map) · **Review** (Path A, CSV pre-mapped — shown with banner) · Saving · Success → prompts Invite Staff.

### Interactions
- Entry: HOD Home card.
- Exit: Invite Staff screen.
- Escape hatch: Skip — low-severity signal on HOD Home.
- AI Ask: available (post-calibration onset).
- Pulse Indicator: Calibration.

### Accessibility
- Each column independently navigable.
- Chip remove = button with `aria-label="Remove {name}"`.

### Open questions
- Exact field list for rooms and subjects (flow doc Open decision 3).
- Review-vs-blank divergence resolution (Open Q #17 — blocked).

---

## 8. Teacher · Profile Confirm + Role Confirm (bundle)

**Flow source:** [[Onboarding User Flows]] § Teacher steps 3–4 · **Modality:** Mobile · **(proposed)**

### Purpose
In ~2 screens (or stacked scroll), Teacher confirms minimal profile (photo, phone, language) and reviews assigned role ("You teach Math to Sections 7A, 7B"). Single flow, minimal friction.

### Layout zones
- Header: 48px — back arrow, step "1 of 2" / "2 of 2", no AI Ask during this flow.
- Body: single column, full-width, 16px gutter.
  - **Profile step:** avatar upload (circular 96px), phone field, language selector (segmented: English / Hindi / Hinglish).
  - **Role step:** card listing assigned subjects and sections, with a "Not my sections?" inline link.
- Footer: sticky 72px — Continue (primary, full-width 48px tall).

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Avatar placeholder | On Surface Indented | #F2EFEC |
| Role card | On Surface Indented | radius Rg |
| Segmented control | Md radius |
| Primary CTA | Primary | #333333, Md radius |

### Copy
- Screen 1 title: "A few quick things"
- Subtitle: "This helps your class recognize you and keeps your account secure."
- Field labels: "Photo (optional)", "Phone", "Language you prefer"
- Helper — photo: "Your class sees this. Skip if you prefer."
- CTA: "Continue"

- Screen 2 title: "You'll teach…"
- Subtitle: "{Principal Name} set this up. Let us know if anything looks wrong."
- Card row: "Math · Section 7A, 7B"
- Correction link: "Not my sections — flag this"
- CTA: "Looks right, continue"
- Secondary: "Flag to HOD"
- Success toast: "All set. Let's look at tomorrow."

### States
- Default · Uploading photo (spinner in avatar) · Error (phone format) · Flagged (toast + queued to HOD).

### Interactions
- Entry: deep link from Phase 4 email.
- Exit: Teacher Home.
- Escape hatch: photo skippable; role flag routes to HOD inbox, does not block entry.
- AI Ask: hidden during these two steps.
- Pulse Indicator: Calibration.

### Accessibility
- Touch targets 44×44 minimum — CTA 48px tall passes; segmented chips must be ≥44 tall.
- Language segmented control announces selection.

### Open questions
- Exact "minimal profile" field list (Open Q #2 — blocked).
- Role-correction routing — HOD inbox vs Admin (flow doc Open decision).

---

## 9. Teacher Home (first-run)

**Flow source:** [[Onboarding User Flows]] § Teacher step 5 · **Modality:** Mobile · **Vault-named**

### Purpose
Land the Teacher in the Morning Briefing with "3 essential items" framing. Empty-state must cover the case where Phase 3 AI features or textbook indexing haven't completed — show "Copilot warming up" rather than a broken Tutor surface.

### Layout zones
- Header: 48px — school name center, Pulse dot (Calibration), AI Ask pill below header (48px).
- Body: vertical scroll.
  - Morning Briefing card (hero, On Surface Indented, radius Rg): greeting + top 3 items.
  - Today's classes card: timetable strip, 3 rows max.
  - Copilot status card (empty-state only): "Copilot warming up."
- Bottom Tab Bar: Home, Library, Inbox, Reports.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Briefing hero | On Surface Indented | #F2EFEC, radius Rg |
| Timetable row | Base Surface | divider On Surface 2 |
| Empty-state card | On Surface Indented | Sub-text body |

### Copy
- Briefing greeting (first-run): "Good morning, {First Name}. Here's tomorrow at a glance."
- Briefing item format: "{Section} · {Subject} · {Time}"
- Empty-state Copilot card (when `ai_features_active=false`): "Copilot is warming up. Your school is still indexing textbooks — your AI assist for Math and English will appear here usually within a day."
- Why-this affordance: "Why these 3?" (opens reasoning sheet — Trust Arc Stage 1).
- First-run tooltip on AI Ask: "Ask anything about your class — attendance, a student's week, your next lesson."
- Empty inbox: "No approvals waiting. I'll surface them here when they need you."

### States
- Default (post-Day-One Value) · Empty / warming-up (pre-`ai_features_active`) · Calibration banner (Days 1–14).

### Interactions
- Entry: post Profile+Role Confirm.
- Exit: tap into a class, Inbox, or AI Ask.
- Escape hatch: first-run tooltip dismissible.
- AI Ask: present and primary.
- Pulse Indicator: Calibration.

### Accessibility
- Touch targets 44×44 on tab bar and card CTAs.
- Reasoning sheet reachable via "Why these 3?" — mandatory per Skeptical Observer Stage 1.

### Open questions
- Mobile Tab Bar slots for Teacher variant — confirm Home/Library/Inbox/Reports vs persona-specific slots (flow doc Open decision 1).

---

## 10. Parent · OTP Verify + Consent Capture (bundle)

**Flow source:** [[Onboarding User Flows]] § Parent steps 3–4 · **Modality:** Mobile (or WhatsApp-embedded) · **(proposed)**

### Purpose
Verify Parent via OTP and capture the three consent opt-ins (data processing, photo use, comms channel). Blocking on data-processing consent; others soft.

### Layout zones
- Header: 48px — back, step "1 of 2" / "2 of 2".
- Body: single column.
  - **OTP step:** phone display, 6-digit OTP field (or segmented 1-char boxes), resend link.
  - **Consent step:** 3 stacked opt-in cards with toggle + "What does this mean?" expand.
- Footer: 72px sticky — Continue / Finish (primary).

### Components & tokens
| Element | Token | Value |
|---|---|---|
| OTP box | On Surface Indented | #F2EFEC, radius Rg |
| Consent card | On Surface Indented | radius Rg |
| Toggle | Primary | #333333 |

### Copy
- Step 1 title: "Verify your number"
- Subtitle: "We sent a 6-digit code to {phone}."
- Field: "Enter code"
- Resend link: "Resend in 0:30" / "Resend code"
- Error: "That code didn't match. Try again or resend."
- CTA: "Verify"

- Step 2 title: "A few permissions"
- Subtitle: "You can change these anytime in Settings."
- Consent 1 — Data (required): "Let {School Name} use your child's academic data to help teachers teach them better. Required to use Mintrix."
- Consent 2 — Photos (optional): "Let the school include {Child Name} in class photos and event posts."
- Consent 3 — Messages (optional): "Receive important updates on WhatsApp in addition to SMS."
- CTA: "Finish"
- Success toast: "You're in. Linking {Child Name} now…"

### States
- OTP default · OTP error · OTP expired (resend shown) · Consent default · Consent-required-off (CTA disabled, inline helper: "Data consent is required to continue").

### Interactions
- Entry: email/SMS deep link.
- Exit: Child Link screen (not in this spec's 15) → Parent Home.
- Escape hatch: none — this is the trust contract.
- AI Ask: hidden until consent accepted.
- Pulse Indicator: hidden (not yet scoped to Parent).

### Accessibility
- OTP boxes 44×44 min; auto-advance on type, back-arrow-retreat.
- Consent text readable at Body Large (regulatory).

### Open questions
- Exact consent copy / regulatory scope (Open Q #20 — blocked; COPPA-India equivalent).
- WhatsApp-embedded variant for low-literacy path (Open Q #13).

---

## 11. Parent Home (first-run)

**Flow source:** [[Onboarding User Flows]] § Parent step 6 · **Modality:** Mobile · **Vault-named**

### Purpose
Narrative-forward first-run landing — not a dashboard. Answers "is my child okay?" in a sentence, then offers drill-downs.

### Layout zones
- Header: 48px — child selector (if multi-child), Pulse dot.
- Body: vertical scroll.
  - Narrative hero (On Surface Indented, radius Rg): one-sentence summary + week context.
  - Today strip: attendance, one-line of what they're learning.
  - Events / Consents card: upcoming consent requests (empty at first-run).
  - Conversation Prompt card: "Ask {Child Name} about…" (per `Personas/Parent.md`).
- Bottom Tab Bar: Home, Library (curricular access — optional per role), Inbox (approvals — fee / consent), Reports.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Narrative hero | On Surface Indented | #F2EFEC, Headline |
| Today strip | Base Surface | Body Large |
| Empty event card | On Surface Indented | Sub-text |

### Copy
- Narrative (first-run, no data yet): "{Child Name}'s account is set up. Your school will start sharing attendance, fees, and academic notes here as term begins."
- Narrative (post-term-start example): "{Child Name} had a steady week. On track in Math, needs a gentle nudge in Science."
- Today strip: "Present today · Learning: Fractions"
- Conversation prompt example: "Ask {First Name}: 'Which was the trickiest part of fractions today?'"
- Empty events: "No permission slips or fees due. You'll see them here first."

### States
- First-run empty (pre-term data) · Default · Consent request pending · Fee due.

### Interactions
- Entry: post OTP + Consent + Child Link.
- Exit: drill into child / inbox / AI Ask.
- Escape hatch: n/a.
- AI Ask: present, scoped to parent questions.
- Pulse Indicator: Calibration (Days 1–14) then Normal.

### Accessibility
- Touch targets 44×44.
- Language switch visible in Settings — auto-honor Parent language from OTP step.

### Open questions
- Parent Home rendering when student has no data (flow Open decision 4).
- Multi-child multi-school layout of header selector.

---

## 12. Student Privacy Card (first-run, proposed)

**Flow source:** [[Onboarding User Flows]] § Student step 3 · **Modality:** Mobile · **(proposed)**

### Purpose
The single most load-bearing trust moment for Student. States plainly what Mintrix shares with teachers and parents — and what stays private. Privacy is binary for Students (per research § Trust Arc mismatch).

### Layout zones
- Header: 48px — no back (entry-gate screen), no Pulse.
- Body: single column, full-bleed hero.
  - Illustration slot (48×48 icon or small graphic — no emoji).
  - Heading (Headline).
  - 3 short bullets ("What teachers see", "What parents see", "What stays with you").
  - Expand link: "Full privacy note".
- Footer: sticky 72px — "I understand, let's start" (primary, full-width).

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Hero surface | On Surface Indented | #F2EFEC, radius Rg |
| Heading | Headline | 22 / 28 |
| Bullet | Body Large | 16 / 24 |
| Icon slot | Lx | 16 radius container |

### Copy
- Title: "Before you start — here's the deal"
- Subtitle: "Mintrix is yours. Here's exactly what gets shared."
- Bullet 1 — Teachers: "Teachers see: your quiz results and which topics you're working on. Not your chats with the Tutor."
- Bullet 2 — Parents: "Your parents see: attendance and overall progress. Not your questions to the Tutor."
- Bullet 3 — You: "Stays with you: anything you ask the Tutor, what you look up, which topics you practice."
- Expand: "Read the full privacy note"
- CTA primary: "I understand, let's start"
- Success toast: (none — transitions directly to Avatar step).

### States
- Default · Expanded (privacy note sheet overlays) · Accepted (advance to avatar).

### Interactions
- Entry: first login.
- Exit: Avatar + nickname (not in 15) → Student Home.
- Escape hatch: none — this is the trust contract. But bullets stay reachable from Settings.
- AI Ask: hidden until post-card.
- Pulse Indicator: hidden.

### Accessibility
- Touch targets 44×44.
- Language switcher exposed here too — Student may differ from parent.
- Text only; no emoji; icon alt text required.

### Open questions
- Age threshold for independent accept vs parent-gated accept (Open Q #15 — blocked).
- Voice-first default on/off at first run (flow Open decision 4).

---

## 13. Student Home (first-run)

**Flow source:** [[Onboarding User Flows]] § Student step 5 · **Modality:** Mobile · **Vault-named**

### Purpose
Face of the Tutor Agent. "What am I learning?" stream. Must gracefully degrade to "Copilot warming up" when Tutor RAG (Phase 3 + textbook indexing) isn't ready.

### Layout zones
- Header: 48px — nickname/avatar left, streak/today pill right.
- Body: vertical scroll.
  - Tutor surface (hero card, On Surface Indented, radius Rg): avatar face + "What are we working on today?" prompt + 3 suggestion chips.
  - Gap Map strip (link in, `Mastered · Shaky · New`).
  - Today's classes strip.
- Bottom Tab Bar: Home (Tutor), Library, Inbox, Reports.

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Tutor hero | On Surface Indented | #F2EFEC, radius Rg |
| Suggestion chip | Lx pill | 16 radius |
| Gap Map strip | Base Surface | divider On Surface 2 |

### Copy
- Tutor greeting (default): "Hey {Nickname}. What are we working on today?"
- Suggestion chips: "Review yesterday's class", "A quick quiz", "Something I don't get"
- Tutor greeting (warming up): "Copilot warming up. Your textbooks are being indexed — I'll be ready to help usually within a day. You can still explore your classes below."
- Gap Map strip: "12 mastered · 3 shaky · 5 new"
- Empty Gap Map (first-run): "No quizzes yet. Your map fills as you practice."

### States
- **Tutor active** (default post-`ai_features_active`) · **Warming up** (pre-`ai_features_active`) · Gap Map empty · Gap Map populated.

### Interactions
- Entry: post Privacy + Avatar.
- Exit: open Tutor chat, open a class, open Gap Map.
- Escape hatch: n/a.
- AI Ask: present as Tutor chat entry (top pill == Tutor, not generic AI Ask; labeling divergence — flagged).
- Pulse Indicator: Calibration then Normal.

### Accessibility
- Touch targets 44×44.
- Voice input button 48×48 on Tutor hero (Hindi / English / Hinglish).
- Suggestion chips announce as buttons.

### Open questions
- Tutor chat vs global AI Ask — are these the same surface on Student Home or parallel? (Labeling decision.)
- Voice-first default (flow Open decision 4).

---

## 14. Principal · Autonomy Approval Surface (proposed)

**Flow source:** [[Onboarding User Flows]] § Principal step 5 (Approval Boundaries); Calibration Period governance · **Modality:** Desktop · **(proposed)**

### Purpose
Where the Principal reviews and approves autonomy upgrades proposed by the Behavioral Model during the 7–14 day Calibration Period. Load-bearing for the Skeptical Observer → Selective Delegator transition.

### Layout zones
- Header: 64px — breadcrumb `Principal Home / Approvals`, Pulse (Calibration Day X of 14), filter pills.
- Body: 2-column — left 720px queue list (proposed upgrades, newest top); right 480px detail pane (reasoning trail, evidence, approve/adjust/decline).
- Footer: n/a (actions in detail pane).

### Components & tokens
| Element | Token | Value |
|---|---|---|
| Queue row | Base Surface | divider On Surface 2 |
| Selected row | On Surface Indented | #F2EFEC |
| Detail pane | On Surface Indented | radius Rg |
| Approve button | Primary | #333333 |
| Decline button | Secondary | #F2EFEC |

### Copy
- Title: "Autonomy approvals"
- Subtitle: "Day {X} of 14 · Calibration. Mintrix proposes autonomy upgrades based on how your team has been approving suggestions. You decide."
- Queue row example: "Propose: Let Communication Agent auto-send fee reminders at L2 Prepared Action · 14 approvals observed"
- Detail tabs: "Proposal", "Evidence", "Boundary"
- Proposal copy: "Move 'Fee reminder draft' from L1 Suggestion to L2 Prepared Action. Agent will draft and queue, you (or Admin) approve the send."
- Evidence copy: "Over 10 days, 14 of 14 drafts were approved without edit. Average time-to-approve: 2m 10s."
- CTA approve: "Approve upgrade"
- CTA adjust: "Approve with limit"
- CTA decline: "Keep at L1"
- Success toast: "Upgrade approved. Agent now at L2 for fee reminders."
- Empty queue: "No proposals right now. Mintrix is learning from your team's approvals. Check back tomorrow."

### States
- Queue populated · Empty · Selected · Approving (spinner on button) · Success.

### Interactions
- Entry: Principal Home "Approvals" tab or notification.
- Exit: remains in queue after action; queue empty → empty state.
- Escape hatch: "Keep at L1" is the no-op — never auto-upgrades.
- AI Ask: available.
- Pulse Indicator: **Calibration** (explicit day counter visible here).

### Accessibility
- Keyboard: list arrow-nav, Enter opens detail, Tab through detail actions.
- "Why this proposal?" link must be visually distinct — per Trust Arc Stage 1 "reasoning must be explicit."

### Open questions
- What approvals hit the Principal on Day 1 vs autonomy-upgrades only (flow Open decision 2).
- Principal structural role (Open Q #21 — blocked).

---

## 15. Operational Staff · Domain Setup + Gate Keeper Device Pair (bundle, proposed)

**Flow source:** [[Onboarding User Flows]] § Operational Staff steps 3–4 · **Modality:** Mobile (field sub-roles) / Desktop (office sub-roles) — `[INFERRED]`, **flagged** · **(proposed)**

### Purpose
Collect domain-specific data not in Phase 4 CSV (route, library section, store location, device) and, for Gate Keeper specifically, pair a physical scanning device.

### Layout zones
- Header: 48px mobile / 64px desktop — sub-role title ("Transport Manager setup").
- Body: adaptive per sub-role.
  - **Transport Manager:** routes list + add-route form (route name, vehicle, driver, stops).
  - **Librarian:** library sections list + add-section.
  - **Inventory Manager:** store locations list.
  - **Gate Keeper (device pair):** Step 1 pair method selector (QR / OTP / biometric), Step 2 pair confirmation with live status dot.
- Footer: sticky — Save & finish (primary), Skip for now (ghost).

### Components & tokens
| Element | Token | Value |
|---|---|---|
| List row | Base Surface | divider On Surface 2 |
| Add-row form | On Surface Indented | radius Rg |
| Pair-status dot | Primary (paired) / Sub-text (waiting) | — |

### Copy (Transport Manager example)
- Title: "Set up your routes"
- Subtitle: "Add each route you run. You can edit anytime."
- Field labels: "Route name", "Vehicle number", "Driver", "Number of stops"
- CTA: "Save & finish"

### Copy (Gate Keeper example)
- Title: "Pair your gate device"
- Subtitle: "Pick how you want to pair. You can re-pair anytime if the device changes."
- Options: "Scan QR on device", "Enter 6-digit OTP from device", "Biometric enroll"
- Pairing state copy: "Waiting for device…"
- Paired confirmation: "Device paired as {Gate Name}."
- Error: "Couldn't pair. Check the device is on and try again."
- Re-pair ghost: "Re-pair a different device"
- Skip: "Skip for now — pair later"

### States
- Default · Adding row · Row saved · (Gate Keeper) Waiting · Paired · Error · Skipped.

### Interactions
- Entry: Phase 4 activation email → minimal profile → this screen.
- Exit: Operational Home (not in 15).
- Escape hatch: Skip — **device pair is re-doable anytime** from Settings.
- AI Ask: hidden (role doesn't need it in flow).
- Pulse Indicator: Calibration.

### Accessibility
- Mobile: touch 44×44 for list rows and pair options.
- Biometric enroll must expose text-alternative for low-vision.
- Peon sub-role: email path is mismatched — this screen is Admin-assisted (flag on the row).

### Open questions
- Phase 4 enum extension vs Custom Role for missing sub-roles (Open Q #6 — blocked).
- Gate Keeper device pairing exact spec — QR/OTP/biometric vendor (Open Q #18 — blocked).
- Navigation modality per sub-role (flow Open decision 3).

---

## Cross-Screen Resolution Log

All token gaps identified during original spec work are now confirmed in [[DESIGN]] §2–5 (reconciled 2026-04-18). Screen prototyping is unblocked.

| Gap | Resolution | Confirmed in |
|:---|:---|:---|
| Semantic colors — error / warning / success | Error #A93F3F / #F0E2E0 · Warning #8B6914 / #F2EAD8 · Success #3F7A4A / #E8EFE6. All pass WCAG AA on Base Surface. | [[DESIGN]] §2.1 |
| Disabled-state fill | Disabled Fill #F4F4F4 · Disabled Text/Icon #A6A6A6 · opacity 40% modifier for layered icons. | [[DESIGN]] §2.6 |
| Focus ring | `outline: 2px solid rgba(51,51,51,0.32); outline-offset: 2px` · `:focus-visible` only (never on mouse click) · radius matches element's own token. | [[DESIGN]] §2.6 |
| Hairline / border color | Hairline #E5E1DC (1px borders, default) · Divider #EDEAE5 (subtle sectioning). Replaces "Sub-text @ 12%" placeholder. | [[DESIGN]] §2.1 |
| Elevation / shadows | Flat-first confirmed. L0 no shadow (fill only) · L1 hairline only · L2 `0 1px 2px rgba(28,27,31,.04), 0 4px 12px rgba(28,27,31,.06)` (modals/toasts) · L3 `0 2px 4px rgba(28,27,31,.06), 0 8px 24px rgba(28,27,31,.08)` (dropdowns). | [[DESIGN]] §2.5 |
| Chain Owner nav modality | Desktop Fixed Left Sidebar with Org → School switcher at top. | [[DESIGN]] §5.2 |
| Operational Staff nav modality | Field-facing → Mobile 3-slot tab bar. Office-bound → Desktop sidebar. Routed by `ops_modality` flag. | [[DESIGN]] §5.2 |
| Pulse Indicator visual spec | 8px dot · 8px gap · Body Small (14px) label. Normal = dot hidden. Calibration #8B6914 · Exam Mode #3F7A4A · Alert #A93F3F. Popover at L3 on click. | [[DESIGN]] §5.3.1 |
| AI Ask bar gating | Hidden during Phases 1–5 wizard and Policy Activation Wizard fullscreen. Mounted on all shell surfaces post `ai_features_active`. Remounts immediately on exit to shell. | [[DESIGN]] §5.3.2 |
| Mobile Tab Bar per-persona slots | Teacher: Home/Library/Inbox/Reports · Parent: Home/Communication/Inbox/Reports · Student: Home/Library/Gap Map/Ask · Ops field: Home/Task/Inbox. Max 4 slots. | [[DESIGN]] §5.3.3 |

**Remaining open questions** are product decisions, not token gaps — tracked in [[Onboarding Flows Index]] § Open Questions Tracker.

---

Parent Document: [[MOC]]
Related: [[Onboarding User Flows]], [[Onboarding UX Research]], [[DESIGN]], [[Setup and Onboarding]], [[School Onboarding Engine]]
Source: Stitch-ready screen specs applying DESIGN.md § 2 tokens to the 15 critical-path onboarding screens identified in [[Onboarding User Flows]]. Vault-named screens preserved; (proposed) screens derived from flow steps.
