# Mintrix AI — Screen Flow Specs
*AI-ready screen prompts for all 18 product flows. Every screen below is self-contained: copy the Prompt block into your AI tool and it will have everything it needs.*

---

## How to Use This File

1. **Each screen has a `Prompt` block** — a single dense paragraph you paste directly into Stitch, v0, Claude Artifacts, or any UI-generation tool.
2. **Layout, Components, Copy, and States** follow the Prompt block — use these to QA the output against the spec.
3. **Token values** are sourced from [[DESIGN]] § 2 — do not invent hex codes outside the Token Quick Reference below.
4. **AI Ask visibility** and **Pulse Indicator state** are noted per screen — honour both in generated output.

---

## Global Prompt Prefix

Include this context block at the top of any single-screen prompt when the AI tool needs design-system grounding:

> Design system: IBM Plex Sans throughout. Background `#FAF8F5` (warm off-white). Card/indented surface `#F2EFEC`. Text primary `#333333`. Sub-text `#4D4D4D`. Hairline border `#E5E1DC`. Success tint `#E8EFE6` / text `#3F7A4A`. Error tint `#F0E2E0` / text `#A93F3F`. Warning tint `#F2EAD8` / text `#8B6914`. Border radius: Sm 6px, Rg 8px, Md 12px, Lx 16px. No drop shadows for flat surfaces; L2 shadow `0 1px 2px rgba(28,27,31,.04), 0 4px 12px rgba(28,27,31,.06)` for modals/toasts; L3 `0 2px 4px rgba(28,27,31,.06), 0 8px 24px rgba(28,27,31,.08)` for dropdowns. Focus ring `outline: 2px solid rgba(51,51,51,0.32); outline-offset: 2px`. 8pt spacing grid. Flat-first — no decorative gradients, no illustrations, no emoji.

---

## Token Quick Reference

| Token | Value |
|:---|:---|
| Base Surface | `#FAF8F5` |
| On Surface Indented (card bg) | `#F2EFEC` |
| On Surface 2 (row alt / divider) | `#F4F4F4` |
| Primary (text / fill) | `#333333` |
| White Surface | `#FFFFFF` |
| Sub-text | `#4D4D4D` |
| Hairline | `#E5E1DC` |
| Divider | `#EDEAE5` |
| Success text/icon | `#3F7A4A` |
| Success bg | `#E8EFE6` |
| Error text/icon | `#A93F3F` |
| Error bg | `#F0E2E0` |
| Warning text/icon | `#8B6914` |
| Warning bg | `#F2EAD8` |
| Disabled fill | `#F4F4F4` |
| Disabled text | `#A6A6A6` |
| Display Large | 57px / 64px / IBM Plex Sans 400 |
| Headline | 22px / 28px / IBM Plex Sans 400 |
| Body Large | 16px / 24px |
| Body Small | 14px / 20px |

---

---

# CLUSTER 1 — Foundation

---

## Flow 0.2 — Event Card Universe

*The atomic card unit delivered into every persona's Home Feed. Variant per state.*

---

### Screen: Event Card — Inform State

**Persona:** All · **Modality:** Mobile + Desktop · **Surface:** `#FFFFFF` card on `#FAF8F5`

#### Prompt
> Design a single event card in the "Inform" state for the Mintrix AI school management app. The card sits inside a vertical feed on a warm off-white background (#FAF8F5). Card fill: white (#FFFFFF), border-radius 8px (Rg), 1px hairline border #E5E1DC. Internal padding: 16px all sides. Layout (top to bottom): (1) Icon + metadata row — 20×20 icon (neutral, monochrome) left, agent-name label Body Small #4D4D4D center, timestamp Body Small #A6A6A6 right. (2) Summary line — Body Large #333333, 1–2 lines, no bold. (3) Context chip row (optional) — pill chips Lx radius, #F2EFEC fill, #4D4D4D text, Body Small. No action buttons — this is informational only. No shadow. IBM Plex Sans throughout. Touch target entire card (min 48px height).

#### Layout
- Card: full-width mobile / 640px max desktop, 8px radius, 1px hairline
- Icon row: 48px height
- Summary: 1–2 lines Body Large
- Chip row: 32px height (optional)
- Total: ~112–140px tall

#### Components & tokens
| Element | Token/Spec |
|:---|:---|
| Card bg | White `#FFFFFF` |
| Card border | 1px Hairline `#E5E1DC` |
| Agent label | Body Small, Sub-text |
| Timestamp | Body Small, Disabled Text `#A6A6A6` |
| Summary | Body Large, Primary `#333333` |
| Context chip | Lx 16px radius, On Surface Indented fill |

#### Copy example
- Agent: "Attendance Agent"
- Timestamp: "Today 8:14 AM"
- Summary: "Riya Sharma was marked absent in 7A — Period 1. 3rd consecutive day."
- Chip: "7A · Math"

#### States
- Default (shown above)
- Read (opacity: 0.7 on icon, no other change — not greyed out)

---

### Screen: Event Card — Action Required State

**Persona:** All · **Modality:** Mobile + Desktop · **Surface:** `#FFFFFF` card

#### Prompt
> Design an "Action Required" event card for Mintrix AI. Same card anatomy as Inform but with: (1) A 2px left-side border accent in Primary #333333 to signal urgency — no color, no red, consistent with flat-first system. (2) Below the summary: a 2-button footer row — primary action button (#333333 fill, #FFFFFF label, Md 12px radius, 40px tall mobile / 36px desktop, auto-width) and a ghost "Dismiss" link (transparent, Sub-text #4D4D4D, Body Small, underline on hover). Buttons are right-aligned on desktop, full-row split on mobile. Card height extends to accommodate footer. No elevation change on hover beyond background shift from #FFFFFF → #F2EFEC.

#### Layout
- Left accent bar: 2px × full card height, Primary `#333333`
- Body: same as Inform
- Action footer: 48px height, 16px padding

#### Components & tokens
| Element | Token/Spec |
|:---|:---|
| Left accent | 2px solid `#333333` |
| Primary action | `#333333` fill, `#FFFFFF` label, Md radius, 40px |
| Dismiss ghost | transparent, Sub-text, Body Small |

#### Copy example
- Summary: "Riya Sharma missed 3 consecutive days. Parent has not been contacted."
- Primary action: "Send parent note"
- Ghost: "Dismiss"

#### States
- Default · Hover (card bg → `#F2EFEC`) · Action-loading (spinner replaces label) · Resolved (card collapses to Inform + "Sent" chip)

---

### Screen: Event Card — Escalated State

**Persona:** Admin, Principal · **Modality:** Mobile + Desktop

#### Prompt
> Design an "Escalated" event card for Mintrix AI. The card has been escalated past its normal handler and now sits in a senior actor's feed. Visual treatment: card fill #FFF0EE (or use Error bg #F0E2E0 at 40% — keep within the warm system), left accent 2px Error text #A93F3F. Header row: escalation label "Escalated from {Role}" in Body Small Error text #A93F3F, plus the original agent label muted. Summary shows the original event text. Below summary: context card (On Surface Indented #F2EFEC, radius Rg) showing the escalation reason in italic Body Small. Action footer: "Resolve" primary + "Re-assign" secondary (On Surface Indented fill) + "View trail" ghost link. IBM Plex Sans, no shadows, 8pt grid.

#### Layout
- Left accent: 2px Error `#A93F3F`
- Escalation label row: 36px
- Summary: Body Large
- Context card: 56–80px, inset 8px padding
- Action footer: 48px

#### Components & tokens
| Element | Token/Spec |
|:---|:---|
| Left accent | 2px `#A93F3F` |
| Escalation label | Body Small, Error text `#A93F3F` |
| Context card | On Surface Indented `#F2EFEC`, radius Rg |
| Resolve btn | Primary fill `#333333` |
| Re-assign btn | On Surface Indented fill |
| View trail | Ghost, Body Small |

#### States
- Default · Resolving (spinner) · Resolved (collapses, Success chip "Resolved by you")

---

### Screen: Event Card — AI Summary State

**Persona:** All · **Modality:** Mobile + Desktop

#### Prompt
> Design an "AI Summary" event card for Mintrix AI. This card surfaces a synthesized weekly or daily AI narrative. Visual treatment: card fill white, radius Rg, hairline border. Header row: small "AI" badge pill (Lx radius, On Surface Indented fill, "AI · Weekly digest" label Body Small Sub-text) on left, timestamp right. Below: summary paragraph Body Large Primary — 3–5 lines, narrative prose (not bullets). Below prose: "Why this?" expandable ghost link (Body Small, Sub-text, chevron right). When expanded: reasoning sheet slides up from below (card expands, On Surface Indented bg, body Small italic reasoning text, "Close" ghost). No action buttons — this is informational. IBM Plex Sans, no shadows.

#### Components & tokens
| Element | Token/Spec |
|:---|:---|
| AI badge | Lx 16px radius, On Surface Indented fill |
| Summary | Body Large, Primary |
| "Why this?" link | Body Small, Sub-text, underline on hover |
| Reasoning sheet | On Surface Indented `#F2EFEC` |

---

### Screen: Event Card — Resolved State

**Persona:** All · **Modality:** Mobile + Desktop

#### Prompt
> Design a "Resolved" event card for Mintrix AI. The card is a collapsed, low-contrast archive state. Card fill: On Surface 2 #F4F4F4, radius Rg, no border. Content: single row — checkmark icon 16×16 (Success text #3F7A4A) left, event summary truncated to 1 line Body Small Sub-text center, timestamp right. No action buttons. Tappable to expand to original card state for audit. Overall height: 40px collapsed. IBM Plex Sans.

---

---

## Flow 0.3 — Global App Shell & Navigation

---

### Screen: Mobile Shell — Teacher

**Persona:** Teacher · **Modality:** Mobile (iOS/Android)

#### Prompt
> Design the global mobile app shell for a Teacher in the Mintrix AI school management app. Layout (top to bottom): (1) Top App Bar — 48px height, Base Surface #FAF8F5 bg, school name text Body Small Primary #333333 centered, left: back-arrow icon (hidden on Home), right: 8px dot Pulse Indicator (Calibration state = dot #8B6914 + "Calibrating · Day 3 of 14" Body Small label) then account avatar 32×32px. (2) AI Ask pill — full-width 48px input pill below the top bar, On Surface Indented #F2EFEC fill, Rg radius, placeholder "Ask anything about your class…" Body Large Sub-text #4D4D4D, microphone icon right. (3) Main content area — scrollable, 16px horizontal gutter, Base Surface bg. (4) Bottom Tab Bar — 56px height, Base Surface bg, hairline top border #E5E1DC, 4 slots: Home (active, filled icon + Body Small Primary), Library, Inbox, Reports. Active slot icon: Primary #333333, inactive: Sub-text #4D4D4D. IBM Plex Sans throughout.

#### Layout
- Top App Bar: 48px fixed
- AI Ask pill: 48px
- Content: flex-grow, scrollable
- Bottom Tab Bar: 56px fixed

#### Tab Bar Slots
| Slot | Icon | Label |
|:---|:---|:---|
| 1 | Home | Home |
| 2 | Book | Library |
| 3 | Bell | Inbox |
| 4 | Chart | Reports |

#### Pulse Indicator states
- **Normal:** dot hidden
- **Calibration:** dot `#8B6914`, label "Calibrating · Day N of 14"
- **Exam Mode:** dot `#3F7A4A`, label "Exam Mode · {exam name}"
- **Alert:** dot `#A93F3F`, label "Alert · {brief reason}"

#### AI Ask visibility
- Visible on all 4 shell tabs
- Hidden during onboarding wizard Phase 1–5 and full-screen modal states

---

### Screen: Mobile Shell — Parent

**Persona:** Parent · **Modality:** Mobile

#### Prompt
> Design the global mobile shell for a Parent in Mintrix AI. Same shell anatomy as Teacher shell but: Top App Bar shows child name + school name instead of just school name; right side has child-selector chevron if multi-child. AI Ask pill placeholder: "Ask about {Child Name}'s week…". Bottom Tab Bar — 4 slots: Home, Communication (speech-bubble icon, this is the unified WhatsApp/SMS/in-app thread), Inbox (Approvals — consent + fees), Reports. No Library slot for standard Parent. Pulse dot behavior identical to Teacher shell (Calibration / Normal / Exam / Alert). IBM Plex Sans, Base Surface #FAF8F5 bg.

#### Tab Bar Slots
| Slot | Icon | Label |
|:---|:---|:---|
| 1 | Home | Home |
| 2 | Chat bubble | Communication |
| 3 | Bell | Inbox |
| 4 | Chart | Reports |

---

### Screen: Mobile Shell — Student

**Persona:** Student · **Modality:** Mobile

#### Prompt
> Design the global mobile shell for a Student in Mintrix AI. Top App Bar: 48px, student nickname + avatar (32×32 circular) left, streak pill ("🔥 5" — but use a simple flame icon, no emoji, with the number) right. No school name center — student's world is their own. AI Ask pill is labelled "Ask your Tutor…" and doubles as Tutor entry (same surface). Bottom Tab Bar — 4 slots: Home (Tutor — brain/sparkle icon), Library, Gap Map (custom icon: grid with 3-tone fill indicating mastered/shaky/new), Ask (microphone/chat icon, Tutor voice entry — persists even when Home is active, shown as distinct slot). All Base Surface bg #FAF8F5, IBM Plex Sans. Pulse dot: Normal or Calibration per Calibration period.

#### Tab Bar Slots
| Slot | Icon | Label |
|:---|:---|:---|
| 1 | Tutor icon | Home |
| 2 | Book | Library |
| 3 | Grid map icon | Gap Map |
| 4 | Mic/Chat | Ask |

---

### Screen: Mobile Shell — Operational Field Staff

**Persona:** Gate Keeper, Peon, Transport Manager, Fee Counter Staff, Sports Faculty · **Modality:** Mobile

#### Prompt
> Design the global mobile shell for Operational Field Staff in Mintrix AI. Designed for single-hand use, gloves, outdoor sunlight. Top App Bar: 56px height (taller for touch), role label "Gate Keeper" Body Small Sub-text center, no AI Ask pill (field staff don't use it in active tasks), account avatar right 40×40. Main content: Base Surface #FAF8F5, 16px gutter. Bottom Tab Bar — 3 slots only: Home (task queue), Task (current active task, highlighted with Primary #333333 center pill), Inbox (comms from Admin). Tab icons are larger: 28×28, labels Body Large (not Body Small). Hairline top border #E5E1DC on tab bar. No Pulse Indicator for field staff. IBM Plex Sans.

#### Tab Bar Slots
| Slot | Icon | Label |
|:---|:---|:---|
| 1 | Home | Home |
| 2 | Checklist | Task |
| 3 | Bell | Inbox |

---

### Screen: Desktop Shell — Admin / Principal / HOD

**Persona:** Admin, Principal, HOD · **Modality:** Desktop (1280px+)

#### Prompt
> Design the global desktop shell for Admin, Principal, and HOD in Mintrix AI. Layout: Fixed Left Sidebar (240px wide, Base Surface #FAF8F5 bg, hairline right border #E5E1DC) + Main Content area (remaining width, same bg). Sidebar anatomy (top to bottom): (1) Mintrix wordmark 32px with school name Body Small Sub-text below — 64px header zone. (2) Nav items — each 40px height, 12px left padding, icon 20×20 + label Body Large. Active item bg: On Surface Indented #F2EFEC, active label Primary #333333, active left accent 2px #333333. Inactive label Sub-text #4D4D4D. Nav items: Home, Library, Inbox, Reports, (divider), Settings. (3) Sidebar footer: account row — avatar 32×32 + name Body Small + role chip Body Small. Top Content Bar: 64px height across main area — breadcrumb trail Body Small Sub-text left, AI Ask bar center (640px max-width pill, On Surface Indented fill, placeholder "Ask anything…"), Pulse Indicator right (dot + label), account menu right. Content: 24px padding, max-width 1200px centered.

#### Layout
- Sidebar: 240px fixed left
- Top bar: 64px fixed
- Content: fluid, 24px padding, 1200px max

---

### Screen: Desktop Shell — Chain Owner

**Persona:** Chain Owner · **Modality:** Desktop only

#### Prompt
> Design the global desktop shell for a Chain Owner in Mintrix AI. Same anatomy as Admin Desktop Shell but with a critical difference at the top of the sidebar: replace the school-name label with an Org → School switcher (56px zone) — a dropdown-style selector showing "Org: Greenfield Trust" (Headline 22px Primary) and below it "School: All Schools" or a specific school name (Body Small Sub-text). A chevron-down icon right-aligned triggers an L3 dropdown (shadow `0 2px 4px rgba(28,27,31,.06), 0 8px 24px rgba(28,27,31,.08)`, radius Rg, On Surface Indented fill) listing all schools as selectable rows. Nav items: Portfolio (replaces Home — bar-chart icon), Library, Inbox, Reports, Chain Narrative (new item — text-file icon), Settings. AI Ask pill in top bar is present. Pulse Indicator shows the aggregate state across all schools (worst state wins — e.g. if any school is Alert, show Alert). IBM Plex Sans.

---

---

## Flow 0.4 — Proactive Home Feed

---

### Screen: Teacher Home (Running State)

**Persona:** Teacher · **Modality:** Mobile · **Shell:** Mobile Teacher

#### Prompt
> Design the Teacher Home screen in Mintrix AI's running state (post-onboarding, Calibration Day 7). The screen sits inside the Mobile Teacher shell with bottom tab bar (Home active) and AI Ask pill visible. Content (vertical scroll, 16px gutter, Base Surface #FAF8F5): (1) Morning Briefing hero card (On Surface Indented #F2EFEC, radius Rg, 24px internal padding) — greeting "Good morning, Anita." Headline 22px Primary. Below: 3 briefing items as rows (divider On Surface 2 #F4F4F4 between rows): each row = 20×20 icon + item text Body Large + right-arrow. (2) "Today's classes" horizontal strip — 3 class pills (Lx radius, On Surface Indented fill, Subject · Section · Time, Body Small). (3) Event card feed — 2–3 Action Required or Inform cards from Event Card Universe. (4) "Why these 3?" ghost link below briefing card. Pulse: Calibration dot visible in top bar. AI Ask: visible. No floating buttons.

#### Components & tokens
| Element | Token/Spec |
|:---|:---|
| Briefing hero | On Surface Indented `#F2EFEC`, radius Rg |
| Briefing row divider | On Surface 2 `#F4F4F4` |
| Class pill | Lx 16px radius, On Surface Indented |
| Event cards | Per Event Card Universe spec |

#### Copy
- Greeting: "Good morning, {First Name}."
- Item example: "Riya — 3 absences. Suggest a parent note?"
- Classes: "Math · 7A · 9:00 AM", "English · 8B · 11:00 AM"
- "Why these 3?" ghost link

#### States
- Default (above) · Empty/warming-up (pre-`ai_features_active`): "Copilot warming up. Your school is indexing textbooks — usually ready by tomorrow." · Calibration banner (Days 1–14): strip below briefing "Calibrating · Day 7 of 14 · The system is learning your school's rhythms."

---

### Screen: Parent Home (Running State)

**Persona:** Parent · **Modality:** Mobile · **Shell:** Mobile Parent

#### Prompt
> Design the Parent Home screen in Mintrix AI running state. Mobile shell with bottom tab bar (Home active), AI Ask visible. Content (vertical scroll): (1) Narrative hero card (On Surface Indented #F2EFEC, radius Rg, 24px padding) — child-focused narrative "Riya had a steady week. On track in Math, needs a gentle nudge in Science." Headline 22px Primary. Below: week-in-a-glance strip (Present 4d, Fee due: ₹3,200). (2) Today strip (Base Surface, divider rows): "Attendance: Present" + "Learning today: Fractions — Lesson 4". (3) Conversation Prompt card (On Surface Indented, Rg radius): "Ask Riya: 'Which was the trickiest part of fractions today?'" Body Large italic. Tap to copy. (4) Event cards: Consent request pending (Action Required) or Fee reminder (Action Required). Pulse: Normal or Calibration in top bar. AI Ask present.

#### Copy
- Narrative: "{Child Name} had a steady week."
- Conversation prompt: "Ask {First Name}: '{AI-generated question}'"
- Fee card: "₹3,200 due in 3 days"

---

### Screen: Student Home — Tutor Active

**Persona:** Student · **Modality:** Mobile · **Shell:** Mobile Student

#### Prompt
> Design the Student Home screen in Mintrix AI with the Tutor Agent active. Mobile shell, bottom tab bar (Home/Tutor active), AI Ask present as Tutor entry. Content (vertical scroll): (1) Tutor hero surface (On Surface Indented #F2EFEC, radius Rg, large — 200px tall): Avatar illustration slot (48×48, simple geometric icon — no face, no emoji) + greeting "Hey Aarav. What are we working on today?" Headline 22px Primary centered. Below greeting: 3 suggestion chips (Lx radius, On Surface Indented fill, Body Small Primary): "Review yesterday's class", "A quick quiz", "Something I don't get". Microphone icon button 48×48 bottom-right of hero (voice entry). (2) Gap Map strip (Base Surface, hairline border Rg): "12 mastered · 3 shaky · 5 new" in 3 colored dots (Success green, Warning ochre, Sub-text neutral) + "View map →" link. (3) Today's classes strip — 3 class pills. No Pulse Indicator in top bar for Student.

---

### Screen: Admin Home (Running State)

**Persona:** Admin · **Modality:** Desktop · **Shell:** Desktop Admin/Principal/HOD

#### Prompt
> Design the Admin Home screen in Mintrix AI desktop shell. Left Sidebar (240px) with Home active. Main content (1200px max, 24px padding): (1) Page header — "Good morning, {Name}." Display Large 57px Primary, Date Body Small Sub-text. (2) 3-column stats strip (each card: On Surface Indented #F2EFEC, Rg radius, 160px tall) — "Attendance today: 94%", "Fee collection: ₹1.2L / ₹3.4L", "Open approvals: 7". Each card: metric Headline 22px Primary + sub-label Body Small Sub-text + trend icon. (3) "Priority actions" section heading Body Large Primary — list of 3 Action Required event cards (desktop width, full-card). (4) Calibration banner (if Days 1–14): full-width strip On Surface Indented, Sub-text "Calibrating · Day {N} of 14 · Mintrix is learning from your team's actions." with "View progress →" link. AI Ask in top bar: visible. Pulse Indicator: Calibration dot.

#### Layout
- Header row: 80px
- Stats strip: 160px, 3 columns with 16px gaps
- Priority section: remaining height, scrollable

---

### Screen: Principal Home

**Persona:** Principal · **Modality:** Desktop · **Shell:** Desktop Admin/Principal/HOD

#### Prompt
> Design the Principal Home screen in Mintrix AI. Desktop shell. Content: (1) Intelligence summary card (On Surface Indented, Rg, full width, 120px) — AI prose summary "This week: Attendance held at 93%. Science dept shows consistent pacing lag in Grade 9. 2 parent complaints received, both resolved." Body Large Primary. "Why this summary?" ghost link bottom-right. (2) 4-column metric strip: Attendance health (%), Academic pacing (progress bar), Fee collection rate (%), Open escalations (count badge). Each card: On Surface Indented, 120px. (3) "Signal queue" — event cards feed: Escalated cards first (left-accent red), then Action Required (left-accent black), then Inform. (4) "Autonomy Approvals" callout card (if Calibration active): "3 proposals from Mintrix waiting for your review." primary action "Review proposals". Pulse: Calibration or Exam Mode in top bar.

---

---

# CLUSTER 2 — System Instantiation

---

## Flow 1.1 — Chain Owner Setup & Onboarding

---

### Screen: Chain Owner Home (First Run)

**Persona:** Chain Owner · **Modality:** Desktop · **Shell:** Chain Owner Desktop

#### Prompt
> Design the Chain Owner Home first-run screen in Mintrix AI. Desktop shell with Chain Owner sidebar (Portfolio active, Org→School switcher showing "Org: — / Schools: 0 added"). Main content: (1) Welcome section — "Welcome, {First Name}. Let's set up your chain." Headline 22px Primary, Body Large Sub-text "Start by telling us about your organisation, then add your schools." (2) Setup checklist card (On Surface Indented #F2EFEC, Rg, 480px wide centered) — vertical step list, 5 steps: "Set up org profile" (CTA primary button inline), "Add schools", "Invite school admins", "Monitor onboarding", "Configure autonomy preferences". Each step: numbered circle (Primary #333333, 24px) + step label Body Large + status chip Body Small ("To do" / "In progress" / "Done"). Active step has primary CTA inline. No elevation shadow. Centered in content area. AI Ask: hidden (pre-activation).

---

### Screen: Org Profile Wizard

**Persona:** Chain Owner · **Modality:** Desktop

#### Prompt
> Design the Chain Owner Org Profile Wizard screen in Mintrix AI. Desktop shell (Chain Owner sidebar). Layout: breadcrumb "Home / Org Profile" Body Small Sub-text top-left + save-state pill "Unsaved" right. 2-column body: left 280px step rail (4 steps: Identity, Brand, Contact, School Defaults — each 48px row, active = On Surface Indented fill + 2px left accent Primary; inactive = Sub-text label; completed = checkmark icon); right 760px form panel (Base Surface bg, 24px padding). Form panel top: section title "Identity" Headline 22px. Fields stacked 16px gap: text input fields (48px height, white fill, 1px Hairline border #E5E1DC, Rg radius, Body Small label above, Body Large input text). 72px footer: "Back" ghost left, "Save & continue" primary right, "Skip for now" ghost far-right. IBM Plex Sans throughout.

#### Fields (Identity step)
- Chain legal name (required)
- Display name
- Headquarters city
- Primary country

#### Copy
- Title: "Set up your chain"
- Subtitle: "This identity applies across every school you add. You can override per school later."
- Helper (School Defaults step): "New schools inherit these — change during each school's own setup."
- CTA: "Save & continue"
- Toast success: "Org profile saved."

---

### Screen: Add Schools

**Persona:** Chain Owner · **Modality:** Desktop

#### Prompt
> Design the Add Schools screen in Mintrix AI for the Chain Owner setup flow. Desktop shell. Breadcrumb "Home / Add Schools". Body: full-width table (Base Surface bg). Table header row (On Surface Indented #F2EFEC, 40px, Body Small Sub-text): "School name", "City", "Board", "Admin email", "Status". Each data row (48px, white fill, hairline bottom #E5E1DC, hover → On Surface Indented): editable inline cells with text inputs (Rg radius, hairline border) or dropdowns (Lx radius chips for Board: CBSE/ICSE/State/IB). Last column "Status" shows chip (Lx radius): "Not invited" (Disabled fill/text), "Invite sent" (Warning bg/text), "Active" (Success bg/text). Floating "+ Add school" primary button bottom-right (40px, Md radius, Primary fill). Footer: "Continue to invite admins" primary button right. AI Ask: hidden. No shadows.

---

### Screen: Portfolio View (Running State)

**Persona:** Chain Owner · **Modality:** Desktop

#### Prompt
> Design the Portfolio View screen for a Chain Owner in Mintrix AI. Desktop shell (Chain Owner sidebar, Portfolio active, Org→School switcher showing "All Schools"). Main content: (1) Page header "Portfolio" Headline 22px + date + "Monthly Chain Narrative" link right (generates AI prose briefing). (2) School cards grid — 3-column, each card On Surface Indented #F2EFEC, Rg radius, 200px height: school name Headline, city Body Small Sub-text, 4 mini metrics (Attendance %, Fee rate %, Pacing %, Open signals count), health chip (Success/Warning/Error bg depending on aggregate score). Click card → drill into school context. (3) Anomaly strip at top (Error bg #F0E2E0, Rg): if any school is in Alert state, show "Anomaly detected at {School Name}: {reason}" with "View →" link. AI Ask: visible. Pulse: aggregated state.

---

---

## Flow 1.2 — Internal Setup Engine (Phases 1–6)

---

### Screen: Admin Home — Setup Checklist (First Run)

**Persona:** Admin · **Modality:** Desktop · **Shell:** Desktop Admin

#### Prompt
> Design the Admin Home first-run screen in Mintrix AI. Desktop shell (Home active in sidebar). Content: (1) Welcome heading "Welcome, {First Name}. Let's set up {School Name}." Headline 22px. Subtext Body Large Sub-text "This takes about 2 hours across today and tomorrow. You can save and resume any step." (2) Setup checklist card (On Surface Indented #F2EFEC, Rg, 560px) — 6 steps numbered: "School profile & board" (active, primary CTA button inline "Start"), "Module activation", "Academic structure", "Import staff", "Import students", "Activate policies". Each row: 48px, numbered circle Primary + step label Body Large + status chip + estimated time Body Small Sub-text. Progress bar at top of card: 0 of 6 complete. (3) "Need help?" link Body Small Sub-text bottom of card. AI Ask: hidden (Phase 1–5). Pulse: not yet mounted.

---

### Screen: Phase 1 — School Profile & Board Config

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design Phase 1 of 6 in the Mintrix AI Admin setup wizard: School Profile & Board Config. Desktop, no sidebar (wizard fullscreen mode, Base Surface bg). Header: 64px — breadcrumb "Admin Home / Phase 1 School Profile" left, progress pill "1 of 6" center, "Save & exit" ghost link right. Body: single column 720px centered. Content: grouped section cards (On Surface Indented #F2EFEC, Rg, 24px padding, 16px gap between cards). Section "Identity": School legal name, Display name, School type (3-option radio row: Day / Boarding / Day+Boarding — each option is a selectable chip Lx radius). Section "Board & grades": Board selector (chip row: CBSE, ICSE, State, IB — single select, selected chip = Primary #333333 fill + white text), Grade range (two dropdowns: From / To), Estimated student count (text input). Section "Calendar": Academic year (dropdown), Timezone (dropdown). Helper below board chips: "We'll preload subjects, terms, and attendance defaults. You can edit anything later." Body Small Sub-text italic. 72px footer: "Back" ghost, "Save & continue" primary, "Skip for now" ghost. AI Ask: hidden.

#### Copy
- Title in page: "Tell us about {School Name}"
- Subtitle: "Phase 1 of 6 — about 5–10 minutes."
- Error (email taken): "That email is already a Mintrix account. Contact support to merge."
- Toast success: "School profile saved — loading {Board} presets."

---

### Screen: Phase 2 — Module Activation

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design Phase 2 of 6 in the Mintrix AI setup wizard: Module Activation. Desktop fullscreen wizard (no sidebar). Header: breadcrumb + "2 of 6" progress. Body: 720px centered. Heading "Activate the modules you'll use" Headline 22px. Subtitle Body Large Sub-text. 3-column module card grid: each card (On Surface Indented #F2EFEC, Rg, 160px tall, 24px padding) contains: module icon 24×24 center, module name Body Large Primary centered, module helper Body Small Sub-text centered, toggle switch bottom-center (Primary #333333 fill when on, On Surface 2 #F4F4F4 when off). First card "Academics" has "Always on" locked badge — no toggle, icon is outlined in 2px Primary. Selected card adds 2px hairline Primary border to distinguish. Warning modal on toggling Communication off: modal (L2 shadow, white fill, Md radius, 480px) with warning text + "Keep off" secondary + "Turn on" primary. Footer: "Back" ghost, "Continue to academic structure" primary (enabled once at least Academics toggled). AI Ask: hidden.

#### Module Cards
Academics (locked), Finance, HR & Staff, Admissions, Transport, Library, Labs, Events & Activities, Compliance, Communication

---

### Screen: Phase 3 — Academic Structure

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design Phase 3 of 6 in the Mintrix AI setup wizard: Academic Structure. Desktop fullscreen wizard. Header: breadcrumb + "3 of 6". Body: 720px centered. 3 grouped section cards: (1) "Grades & sections" — grade list (On Surface 2 divider rows, each row: grade name + "+ Add section" link); expandable per grade to show section chips. (2) "Subjects" — chip multiselect grid (board-preset subjects shown as pre-selected chips, Lx radius, Primary fill; unchecked = On Surface Indented fill). "Add custom subject" ghost link below. (3) "AI features" — single toggle card (On Surface Indented, Rg): "Enable AI Copilot for teachers and students" with toggle + helper "Mintrix will index your textbooks and generate lesson suggestions. You can disable per subject later." Toggle on = Primary fill, off = #F4F4F4. Footer: standard. AI Ask: appears from Phase 3 onward (Day-One Value Milestone per §11.4).

---

### Screen: Phase 4 — Staff CSV Mapper

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design the Staff CSV Mapper screen in Mintrix AI (Phase 4 of 6). Desktop fullscreen wizard. Header: "4 of 6". Body: 3-panel horizontal layout. Left panel (240px, On Surface Indented #F2EFEC, Rg, 24px padding): file upload zone (dashed 2px Hairline border #E5E1DC, Rg, 120px height, "Drop CSV or click to upload" Body Large Sub-text centered, file icon 32×32). Below: uploaded file name + row count once uploaded. Middle panel (480px): mapping table header row (On Surface Indented, 40px, "Your column" left, "→" center arrow, "Mintrix field" right). Each mapping row (48px, white fill, hairline bottom): source-column name Body Large Primary left, arrow center, dropdown right (Lx radius chip, Sub-text placeholder "Map to Mintrix field…"). Required fields have "Required" badge (Warning bg #F2EAD8, Body Small Warning text #8B6914). Right panel (480px): preview table — first 20 rows in compact rows (32px, Body Small, On Surface 2 alternating), error rows highlighted with Error bg #F0E2E0 + error glyph ⚠ left (never color-alone). Footer: "Back" ghost, "Validate" secondary, "Import {N} rows" primary (disabled until validate-clean), "Skip for now" ghost. AI Ask: visible.

#### States
- Empty · Uploaded-unmapped · Mapping · Validating (skeleton in preview) · Error rows (red row highlight + warning glyph) · Clean · Importing (progress bar across footer) · Success (toast) · Partial (warning toast + park-and-retry)

---

### Screen: Phase 5 — Student CSV Mapper

**Persona:** Admin · **Modality:** Desktop

*(Same spec as Phase 4 — Staff CSV Mapper, with these differences:)*
- Header: "5 of 6"
- Title: "Map your student file"
- Student-specific fields: student name, class, section, roll number, date of birth, parent name, parent phone
- Toast success: "{N} students imported. Parent welcome messages queued."

---

### Screen: Phase 6 — Policy Activation Wizard

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design Phase 6 of 6 in the Mintrix AI setup wizard: Policy Activation. Desktop fullscreen wizard. Header: breadcrumb + "6 of 6". Body: single column 800px centered. 4 stacked section cards (On Surface Indented #F2EFEC, Rg, 24px padding, 16px gap): Attendance, Academic, Finance, Compliance. Each section card has: section label Headline 22px + enabled rule count badge (Lx radius pill, On Surface 2 fill, Body Small Sub-text). Card is collapsed by default — click chevron to expand. Expanded state reveals rule rows (Base Surface #FAF8F5 fill, divider On Surface 2, 48px each): rule label Body Large Primary left, helper Body Small Sub-text, toggle right. "Per-rule edit" ghost link per row (opens a sub-sheet). Footer: "Back" ghost, "Activate Selected Policies" primary, "Skip for now — keep simulation mode" ghost. On activation: fullscreen progress overlay (Base Surface, centered spinner, "Activating {N} policies…") → success state. AI Ask: visible. Pulse Indicator flips to Calibration on success.

#### Copy (key)
- Title: "Activate your policies"
- Subtitle: "Phase 6 of 6 — 5 minutes. Policy Engine runs in simulation until you activate."
- Rule example: "Flag a student absent 3 days in a row" + helper "Sends a signal to the class teacher and a soft note to the parent."
- Success: "Policies live. Pulse is now in Calibration for 7–14 days."

---

---

## Flow 1.3 — Calibration Period

---

### Screen: Calibration Progress Dashboard

**Persona:** Admin, Principal · **Modality:** Desktop

#### Prompt
> Design the Calibration Period Progress State Machine screen in Mintrix AI. Desktop shell, accessed from Pulse Indicator click or Calibration banner "View progress →" link. Content (full page, 1200px max): (1) Page header "Calibration — Day {N} of 14" Headline 22px + subtitle "Mintrix is learning your school's patterns. Below: what it has seen so far." (2) Progress timeline — horizontal 14-step timeline (each step = 20×20 circle, completed = Primary fill + white check, current = Primary outline + dot, future = On Surface 2 fill). (3) 3-column card grid: "Attendance patterns" card — stat count + trend line. "Policy signal accuracy" — how many signals were confirmed correct (ratio chart). "Agent autonomy progress" — 5 autonomy levels as a vertical step progress bar, with current level highlighted. (4) "Proposals waiting" callout card (On Surface Indented, Rg): count of pending autonomy upgrade proposals + "Review" primary CTA. AI Ask: visible. Pulse: Calibration.

---

### Screen: Post-Calibration Success

**Persona:** Admin, Principal · **Modality:** Desktop

#### Prompt
> Design the Post-Calibration completion screen in Mintrix AI. Full-page centered layout (Base Surface #FAF8F5): (1) Large checkmark icon or a subtle abstract geometric confirmation mark (48×48, Success text #3F7A4A). (2) "Mintrix is calibrated." Display Large 57px Primary centered. (3) Body Large Sub-text "Your 14-day calibration is complete. The system now operates at your school's rhythm." (4) 3 summary stats cards (inline row, On Surface Indented, Rg): "Attendance model: Active", "Policy engine: Live · {N} policies", "AI Copilot: Ready". (5) "Go to your dashboard" primary CTA + "View calibration report" ghost link. Pulse Indicator flips to Normal state — show this transition visually with the Pulse dot vanishing. AI Ask: visible.

---

---

# CLUSTER 3 — Academic Core

---

## Flow 2.1 — Teacher Daily Agenda & Classroom Copilot

---

### Screen: Teacher Period View (Class Detail)

**Persona:** Teacher · **Modality:** Mobile · **Shell:** Mobile Teacher

#### Prompt
> Design the Teacher Period View screen in Mintrix AI — the detail view when a teacher taps into a class from their morning briefing. Mobile shell (no tab bar — full-screen contextual view, back arrow in top bar). Content (vertical scroll): (1) Class header card (On Surface Indented #F2EFEC, Rg, 24px padding): subject + section + time (Headline 22px), room + teacher name (Body Small Sub-text). (2) "Today's lesson" card (Base Surface, Rg hairline border): AI Copilot lesson plan — lesson title Body Large bold, 3 bullet objectives Body Small, "Open full lesson →" link. (3) "Students to watch" strip (On Surface Indented, Rg): 2–3 student risk chips (Lx radius, Warning bg #F2EAD8 + name + reason Body Small). Tap chip → student detail. (4) "Mark attendance" primary button full-width 48px Md radius at bottom. (5) "Ask Copilot" ghost link below button (routes to AI Ask with class context pre-loaded). AI Ask: visible. Pulse: Calibration or Normal.

---

### Screen: Attendance Marking

**Persona:** Teacher · **Modality:** Mobile

#### Prompt
> Design the Attendance Marking screen for a Teacher in Mintrix AI. Mobile, full-screen modal (L2 shadow header, slides up from bottom — 90% screen height). Top bar: "Attendance — 7A · Period 1" Headline 22px + close X right. Student list (scrollable, 64px per row): each row = circular avatar placeholder 40×40 (On Surface Indented, Lx radius, initials Body Small) + student name Body Large + present/absent toggle right (48×24 toggle, Primary = present, On Surface 2 = absent). Exception chips below name: "Late", "Leave" (Lx radius, Warning bg, Body Small). Bottom bar (64px, white fill, hairline top): count "32 of 35 marked" Body Small Sub-text left, "Submit" primary right (enabled when all marked), "Save draft" ghost. Exception students auto-bubble to top. AI Ask: hidden during marking.

#### States
- Default (all unmarked) · Partial · Complete (Submit enabled) · Submitted (success toast "Attendance saved. 3 absent noted.")

---

### Screen: AI Classroom Copilot (Lesson View)

**Persona:** Teacher · **Modality:** Mobile + Desktop

#### Prompt
> Design the AI Classroom Copilot lesson view in Mintrix AI. Mobile: full-screen surface from the Period View "Open full lesson →" link. Content (scroll): (1) Lesson header (On Surface Indented #F2EFEC, Rg, 24px pad): lesson title Headline 22px, subject + grade Body Small Sub-text, board-curriculum reference Body Small Sub-text italic. (2) Lesson plan body: 3 phases as expandable cards — "Warm-up (5 min)", "Core teaching (30 min)", "Wrap-up (10 min)". Each card (Base Surface, Rg hairline): phase label Body Large Primary + duration chip (Lx, On Surface Indented) + bullet steps Body Small. (3) "Textbook citations" strip (On Surface Indented, Rg): 2–3 inline citations with page/chapter reference, tappable to open RAG source in Library. (4) "Ask Copilot about this lesson" full-width button (On Surface Indented fill, #333333 text, Md radius, 48px) — opens AI Ask pre-seeded with lesson context. AI Ask: visible. No Pulse in lesson view.

---

---

## Flow 2.2 — Student Learning Agent (Tutor)

---

### Screen: Tutor Chat Conversation

**Persona:** Student · **Modality:** Mobile · **Shell:** Mobile Student

#### Prompt
> Design the Tutor chat conversation screen in Mintrix AI for the Student persona. Mobile full-screen, keyboard-aware. Top bar (48px): "Tutor" label Headline 22px centered + current topic chip right (Lx radius, On Surface Indented, Body Small Sub-text). Chat messages (scrollable, 16px gutter, Base Surface bg): Student bubbles — right-aligned, Primary #333333 fill, white text, Md radius, Body Large, max 70% width. Tutor bubbles — left-aligned, On Surface Indented #F2EFEC fill, Primary text, Rg radius (slightly different radius to distinguish), max 70% width. Tutor bubble has a small 20×20 icon top-left (the Tutor agent mark). Below Tutor answers: inline source citation (Body Small Sub-text italic, "Source: Chapter 7, pg 142" with textbook link). Suggestion chips row after Tutor response (Lx radius, On Surface Indented, Body Small Primary): "Show me an example", "Quiz me", "Explain differently". Bottom input bar (64px, Base Surface bg, hairline top): text input (On Surface Indented fill, Rg, Body Large) + send button (Primary fill, 40×40 Md radius) + voice button (On Surface Indented, 40×40). AI Ask: this IS the AI Ask surface. No tab bar shown.

#### Privacy principle
- Tutor conversation content never surfaces in teacher or parent views — no data leakage in the UI

---

### Screen: Gap Map

**Persona:** Student · **Modality:** Mobile · **Shell:** Mobile Student (Gap Map tab active)

#### Prompt
> Design the Gap Map screen in Mintrix AI for the Student persona. Mobile shell, Gap Map tab active. Content: (1) Page header "Your Gap Map" Headline 22px + subject filter chips (Lx radius, scrollable horizontal row) — "All", "Math", "Science", "English". (2) Topic grid: masonry or 2-column card grid. Each topic card (64px, Rg radius, 16px padding): topic name Body Large + chapter/unit Body Small Sub-text. Card fill and left-accent communicates mastery state: Mastered (Success bg #E8EFE6, left dot #3F7A4A), Shaky (Warning bg #F2EAD8, left dot #8B6914), New (On Surface Indented #F2EFEC, left dot #A6A6A6). Tapping any card opens a Tutor conversation pre-seeded with "Help me with {topic}". (3) Summary strip at top: "12 mastered · 3 shaky · 5 new" with 3 inline dots and count labels. No Pulse Indicator. AI Ask visible.

---

### Screen: Practice Quiz

**Persona:** Student · **Modality:** Mobile

#### Prompt
> Design a Practice Quiz screen in Mintrix AI for the Student persona. Mobile, full-screen modal. Top bar: "Quick quiz — {Subject}" + progress "Question 3 of 5" Body Small Sub-text right. Body (Base Surface): (1) Question card (On Surface Indented #F2EFEC, Rg, 24px pad, centered): question text Headline 22px Primary. Below: 4 answer option cards (white fill, Rg, 1px hairline, 56px height, Body Large Primary) — stacked full-width. Selected option: 2px Primary border. Correct: Success bg #E8EFE6 + checkmark. Wrong: Error bg #F0E2E0 + wrong-answer indicator (never just color — add an X glyph). Explanation card (On Surface Indented, Rg, italic Body Small) shown after answer. (2) "Next question" primary CTA full-width 48px. Footer on final question: "See results" primary + "Ask Tutor about this" ghost.

---

---

## Flow 2.3 — Parent Engagement Hub

---

### Screen: Parent Communication Thread

**Persona:** Parent · **Modality:** Mobile · **Shell:** Mobile Parent (Communication tab)

#### Prompt
> Design the Parent Communication tab in Mintrix AI — the unified WhatsApp/SMS/in-app message thread for a Parent. Mobile shell, Communication tab active. Content: (1) Header strip: child selector (if multi-child, dropdown Lx radius) + "Communication" Headline 22px. (2) Thread list (scrollable, 72px rows): each row = school-or-teacher avatar 40×40 (On Surface Indented, Lx) + sender name Body Large + last-message preview Body Small Sub-text truncated + timestamp right + unread count badge (Primary fill, white text, 20px Lx pill). Divider On Surface 2 between rows. Tap row → conversation detail. (3) "New message" floating primary button bottom-right (40×40 Md radius, Primary fill, "+" icon). (4) Channel filter chips at top: "All", "School notices", "Teachers", "WhatsApp". AI Ask: visible. Pulse: Normal or Calibration.

---

### Screen: Fee Payment Flow

**Persona:** Parent · **Modality:** Mobile

#### Prompt
> Design the Fee Payment flow screen for a Parent in Mintrix AI. Mobile. Entry: Inbox tab, tap a "Fee due" Action Required event card. Full-screen: (1) Header "Fee payment — {Child Name}" Headline 22px + term label Sub-text. (2) Invoice card (On Surface Indented #F2EFEC, Rg, 24px pad): fee line items (rows: Base Surface bg, divider On Surface 2) — Tuition, Transport, Lab fee. Total row: Primary fill, white text, 40px. Due date chip (Warning bg #F2EAD8, Warning text, Body Small). (3) Payment method row: 3 chip options (Lx radius, On Surface Indented): "UPI", "Net banking", "Bank transfer". Selected chip: Primary fill. (4) "Pay ₹{amount}" primary CTA full-width 56px Md radius. Below CTA: "Download invoice" ghost link. Loading state on "Pay": spinner overlay. Success: full-screen confirmation (checkmark, "Payment received — ₹3,200", date, reference ID, "Done" primary). AI Ask: hidden during payment. Pulse: Normal.

---

---

## Flow 2.4 — Textbook Indexing & Content Mapping

---

### Screen: Library Screen (Admin / HOD)

**Persona:** Admin, HOD · **Modality:** Desktop · **Shell:** Desktop Admin

#### Prompt
> Design the Library screen in Mintrix AI for Admin/HOD — the RAG Knowledge Engine management surface. Desktop shell (Library active in sidebar). Content: (1) Page header "Library" Headline 22px + "Add textbook" primary CTA button right (40px, Md). (2) Filter row: subject chips (Lx, scrollable), grade filter dropdown, status filter chips ("Indexed", "Indexing", "Not added"). (3) Textbook card grid (3-column): each card (On Surface Indented #F2EFEC, Rg, 160px tall): book cover placeholder (On Surface 2, Sm radius, 80×100px) left, right: book title Body Large Primary, subject + grade Body Small Sub-text, chapter count Body Small Sub-text, status chip (Success bg "Indexed", Warning bg "Indexing" + progress %, On Surface 2 "Not indexed"). Tap card → chapter map. AI Ask: visible.

---

### Screen: Textbook Ingestion Dashboard

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design the Textbook Ingestion Dashboard in Mintrix AI. Desktop. Upload panel: drag-and-drop zone (On Surface Indented, Rg, 200px height, dashed 2px Hairline border, "Drop PDF textbooks here" Body Large Sub-text centered, file icon 40×40). Below: ingestion queue table (Base Surface, hairline rows, 48px each): columns — Filename, Grade/Subject, Chapters detected, Status (chips: "Queued", "Indexing" + spinner, "Done" + chapter count, "Error" + retry link). Progress bar per Indexing row (full-width within the row, Success bg #E8EFE6 fill, 4px height). Error rows: Error bg #F0E2E0, error glyph left, "Retry" ghost link. AI Ask: visible. No Pulse during indexing (background task).

---

---

# CLUSTER 4 — Operations & Institutional Intelligence

---

## Flow 3.1 — Timetable Engine

---

### Screen: Timetable Grid View

**Persona:** Admin, HOD · **Modality:** Desktop

#### Prompt
> Design the Timetable Grid View in Mintrix AI. Desktop shell. Content: (1) Header: "Timetable — Term 2 · Grade 7" Headline 22px + grade/section filter chips + "Edit mode" toggle button secondary right. (2) Timetable grid: 7-column (Mon–Sun or Mon–Sat) × N-row (periods). Column headers: day names Body Small Sub-text, centered. Row headers: period times Body Small Sub-text. Cell (80px × 48px, white fill, 1px Hairline border #E5E1DC): subject name Body Small Primary + teacher initials Body Small Sub-text. Conflict cells: Error bg #F0E2E0 + ⚠ glyph (never color-alone). Empty cells: On Surface 2 fill. Hover (edit mode): cell border becomes 2px Primary, cursor pointer. (3) Conflict sidebar (320px right panel, On Surface Indented bg): list of conflicts with error chips — "Room 12 double-booked, Tue P3" with "Resolve" link per conflict. AI Ask: visible.

---

### Screen: Conflict Resolver

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design the Timetable Conflict Resolver in Mintrix AI. Desktop. Full-page: (1) Header "Resolve conflict — Tue Period 3, Room 12" Headline 22px. (2) Conflict detail card (Error bg #F0E2E0, Rg, 24px pad): "Math 7A (Teacher: A. Sharma) and Science 7B (Teacher: B. Kumar) are both assigned Room 12 at the same time." Body Large Primary. (3) Resolution options (stacked cards, On Surface Indented, Rg, 16px gap): each card shows a proposed solution with affected entities highlighted. Selected option: 2px Primary border. Options: "Move Math 7A to Room 14 (available)", "Move to Period 4 (available)", "Manual assignment". (4) "Apply resolution" primary CTA 40px + "Cancel" ghost. On apply: grid updates live and conflict clears. AI Ask: visible.

---

---

## Flow 3.2 — Fee Cycles Pipeline

---

### Screen: Fee Dashboard (Admin)

**Persona:** Admin · **Modality:** Desktop · **Shell:** Desktop Admin

#### Prompt
> Design the Fee Dashboard in Mintrix AI for Admin. Desktop shell. Content: (1) Page header "Finance — Fee Cycles" Headline 22px + current term label. (2) 3 stat cards (On Surface Indented, Rg, 120px): "Total collected: ₹12.4L" (Success text #3F7A4A, large number Display Large 57px or Headline 22px), "Outstanding: ₹4.2L" (Warning text #8B6914), "Overdue: ₹1.1L" (Error text #A93F3F). (3) "Fee status" horizontal bar (full-width, 24px height, rounded): segments proportional to collected (Success bg), outstanding (Warning bg), overdue (Error bg). Each segment labeled with amount Body Small white. (4) Student fee list (table): columns — Student, Class, Total fee, Paid, Balance, Status chip (Lx: "Paid" Success, "Pending" Warning, "Overdue" Error), Last reminder, Action. Each row 48px, hairline divider. (5) "Send reminders" primary CTA bulk-selectable. AI Ask: visible.

---

### Screen: Invoice Detail

**Persona:** Admin / Parent · **Modality:** Desktop (Admin) / Mobile (Parent)

#### Prompt
> Design an Invoice Detail screen in Mintrix AI. Desktop view for Admin. Content: (1) Breadcrumb "Finance / {Student Name} Invoice". (2) Invoice card (white fill, L2 shadow, Md radius, 800px max, centered): header — school name + invoice number + date. Student section: name, class, parent name. Line items table: description, amount columns, hairline rows. Subtotal row, discount row (if any), total row (Primary fill, white text, bold). Fee cycle / due date. Status chip top-right of card (Success "Paid" / Warning "Due in N days" / Error "Overdue by N days"). (3) Actions: "Download PDF" ghost + "Send to parent" secondary + "Mark as paid" primary (if unpaid). Reminder timeline (On Surface Indented, Rg, right column 320px): history of reminder events — date, channel (SMS/WhatsApp/Email), status (Delivered/Read/Failed). AI Ask: visible.

---

---

## Flow 3.3 — Assessment & Exam Lifecycle

---

### Screen: Exam Scheduler

**Persona:** Admin, Teacher · **Modality:** Desktop

#### Prompt
> Design the Exam Scheduler screen in Mintrix AI. Desktop. (1) Header "Exams — Schedule" Headline 22px + "+ Create exam" primary CTA right. (2) Academic calendar view: month grid (standard calendar, Base Surface bg, hairline borders). Exam events as colored chips on calendar dates (Success bg for scheduled, Warning bg for upcoming, Error bg for conflict). (3) Right panel (320px, On Surface Indented bg): "Create exam" form when CTA clicked — fields: Exam name, Subject, Grade(s), Date, Start/End time, Room(s), Invigilator. All fields as standard form inputs (Rg radius, white fill, hairline border, Body Small label above). "Schedule" primary button + "Cancel" ghost. Conflict warning strip inline if date conflicts with another exam: Warning bg, ⚠ glyph, message "Room 5 busy on this date — see alternatives". AI Ask: visible. Pulse: Exam Mode during active exam period.

---

### Screen: Marks Entry Grid

**Persona:** Teacher · **Modality:** Desktop

#### Prompt
> Design the Marks Entry Grid in Mintrix AI for a Teacher entering exam results. Desktop, full-width table view. (1) Header: "Results entry — {Subject} · {Exam Name} · Grade 9A" Headline 22px + "Submit marks" primary CTA right. (2) Table: sticky first column = student names (Body Large), remaining columns = question/section marks (editable inputs, 56px width, white fill, Rg border, centered Body Large text). Total column right (auto-calculated, Body Large Primary). Total row bottom (On Surface Indented, Body Small Sub-text). (3) Inline validation: cell turns Error bg #F0E2E0 if value exceeds max marks for that question. Error tooltip on hover. (4) Bulk fill: "Fill max marks" ghost button above table. (5) Save state: "Draft" pill top-right, auto-saves every 2 min. "Submit all" primary button enables when all cells filled. AI Ask: visible. Pulse: Exam Mode.

---

### Screen: Result Analysis View

**Persona:** Teacher, HOD, Principal · **Modality:** Desktop

#### Prompt
> Design the Result Analysis View in Mintrix AI post-exam. Desktop. (1) Header "Results — {Exam} · {Subject} · Grade 9A" + "Share with parents" secondary CTA right. (2) Class summary bar: average score (Headline 22px), highest, lowest, pass % — all in a 4-cell stat strip (On Surface Indented, Rg). (3) Distribution chart: bar chart (Base Surface bg, bars in Primary #333333, X-axis = score range buckets, Y-axis = student count, no decorative color — monochrome flat). (4) Student results table: name, total score, percentage, rank, topic-level breakdown (mini bar per topic — Success/Warning/Error bg by performance). Row hover: On Surface Indented bg. (5) AI Insight card (On Surface Indented, Rg, full width): "Students struggled with Trigonometry section (avg 42%). Recommend: review lesson and assign targeted practice." + "Assign practice" CTA + "Why this?" ghost. AI Ask: visible.

---

---

## Flow 3.4 — Principal Health Dashboard

---

### Screen: School Health Score

**Persona:** Principal · **Modality:** Desktop

#### Prompt
> Design the School Health Score card/dashboard in Mintrix AI for the Principal. Desktop. (1) Full-width hero card (On Surface Indented #F2EFEC, Rg, 24px pad): left — "School Health" label Headline 22px + AI prose summary Body Large Primary (2–3 sentences). Right — circular score dial (120px diameter, Base Surface bg inside, arc in Primary from 0–100, score number Display Large 57px in center, sub-label "out of 100" Body Small Sub-text). (2) 4 health pillars below as cards (2×2 grid, white fill, Rg, hairline border): Attendance, Academic Pacing, Fee Health, Staff Engagement — each card shows pillar name Body Large + score Headline 22px + trend arrow + mini bar chart (monochrome Primary bars). Tap pillar → drill-down. (3) Alert strip (if any pillar below threshold): Error bg #F0E2E0 full width, ⚠ glyph, description, "View" link. AI Ask: visible. Pulse: based on worst state.

---

### Screen: Comparison View (Cross-Wing / Cross-Class)

**Persona:** Principal, HOD, Chain Owner · **Modality:** Desktop

#### Prompt
> Design the Comparison View in Mintrix AI — cross-section or cross-wing benchmarking surface. Desktop. (1) Header "Comparison — Grade 9 · Math" Headline 22px + section selector chips (multiselect, Lx radius, On Surface Indented fill, selected = Primary fill). (2) Comparison table: rows = metrics (Attendance, Average marks, Pacing completion, Student at-risk count). Columns = sections (9A, 9B, 9C). Cell content: value + delta from mean (small Body Small Sub-text, positive = Success text, negative = Error text, neutral = Sub-text). Top-performing cell: subtle Success bg tint. Lagging cell: subtle Warning bg tint. Never color-alone — value shown explicitly. (3) AI insight strip (On Surface Indented, Rg, below table): "9B trails 9A by 12% on Math pacing. Root cause: 4 missed periods in Week 3." + "Suggest intervention" CTA. AI Ask: visible.

---

### Screen: Signal Resolution Inbox

**Persona:** Admin, Principal · **Modality:** Desktop

#### Prompt
> Design the Signal Resolution Inbox in Mintrix AI. Desktop shell, Inbox active. (1) Header "Inbox — Signals & Approvals" Headline 22px + filter row (chips: "All", "Approvals", "Escalations", "FYI"). (2) 2-column layout: left 640px — signal list (rows 72px, hairline divider): each row = signal-type icon 24×24 + signal summary Body Large (2 lines) + timestamp + status chip + source entity chip. Left-accent 2px for Escalated (Error), Action Required (Primary), Inform (none). Tap row → right pane. Right 560px panel (On Surface Indented bg, Rg): selected signal detail — full description Headline, evidence Body Large, reasoning trail (ordered list, Body Small Sub-text), action buttons (Approve / Decline / Re-assign / Escalate up). Empty right pane: "Select a signal to review." Sub-text centered. AI Ask: visible. Pulse: Alert if escalated signals present.

---

---

# CLUSTER 5 — Support & Governance

---

## Flow 4.1 — Operational Staff Task Management

---

### Screen: Field Staff Home — Gate Keeper

**Persona:** Gate Keeper · **Modality:** Mobile · **Shell:** Mobile Operational Field (3-slot)

#### Prompt
> Design the Gate Keeper Home screen in Mintrix AI. Mobile shell (3-slot bottom tab bar: Home, Task, Inbox — Home active). Designed for outdoor glove-friendly single-hand use. Top App Bar: 56px, "Gate Keeper" Body Small Sub-text center, no AI Ask pill. Content (Base Surface #FAF8F5, 16px gutter): (1) Status banner (Success bg #E8EFE6, Rg, 24px pad): "Gate: Open · School day active" Body Large Success text #3F7A4A. (2) "Check-in count" card (On Surface Indented #F2EFEC, Rg, 120px tall): "Students checked in today: 312 / 430" — count large Headline 22px, fraction Body Small Sub-text. (3) "Flagged entries" list (Base Surface, hairline rows, 64px each): rows for late/unverified students — name Body Large Primary + reason chip (Warning bg, Body Small) + time. Tap → mark action. (4) "Scan QR" primary CTA full-width 56px Md radius center of screen — largest element. No AI Ask. No Pulse Indicator.

---

### Screen: Tap-to-Complete Task List

**Persona:** Operational Field Staff (all sub-roles) · **Modality:** Mobile

#### Prompt
> Design the Task List screen (Task tab) for Operational Field Staff in Mintrix AI. Mobile shell, Task tab active. Content (vertical list, 16px gutter): (1) Tab header "Tasks — Today" Body Large Primary + date. (2) Task cards (full-width, white fill, Rg, 1px Hairline, 72px): left = checkbox (40×40 Rg border, Primary fill when tapped, checkmark icon) + task label Body Large Primary (strikethrough when complete) + due time Body Small Sub-text + source label "Assigned by Admin" Body Small Sub-text. Right = priority chip (Lx: Warning bg for urgent, On Surface Indented for normal). Completed tasks auto-move to bottom with On Surface 2 bg + strikethrough text. Tap checkbox: immediate state change (no modal, no confirm), success haptic. (3) "Add task" ghost link bottom (for self-assigned tasks). Completed count "3 of 8 done" strip below header. No AI Ask. No Pulse.

---

### Screen: Librarian Desktop Home

**Persona:** Librarian · **Modality:** Desktop · **Shell:** Desktop Admin/Office

#### Prompt
> Design the Librarian Home screen in Mintrix AI. Desktop shell (sidebar with Home active, same pattern as Admin desktop). Content: (1) "Library Overview" Headline 22px. (2) 4 stat cards (On Surface Indented, Rg, 120px): "Books issued today: 24", "Overdue returns: 7", "Books available: 1,204", "Pending requests: 3". (3) "Overdue returns" table (urgent — Error bg strip at top "7 books overdue"): student name + book title + issue date + days overdue (Error text if >7 days, Warning text if 3–7 days) + "Send reminder" ghost link per row. (4) "Today's issues" table (Base Surface, hairline rows): student name + book + issued at. (5) "+ Issue book" primary CTA top right. AI Ask: visible. Pulse: Normal.

---

### Screen: Transport Manager — Route View

**Persona:** Transport Manager · **Modality:** Mobile · **Shell:** Mobile Operational Field

#### Prompt
> Design the Transport Manager Route View in Mintrix AI. Mobile, full-screen from Home task row tap. Content: (1) Header "Route 3 — Koramangala North" Headline 22px + vehicle # Body Small Sub-text. (2) Route status strip: "Departed 7:42 AM · ETA: 8:10 AM" (Success bg if on time, Warning bg if delayed). (3) Student stops list (scrollable, 56px rows, Base Surface bg, hairline dividers): stop number + stop name Body Large + students at stop Body Small Sub-text. Each row: swipe right → "Mark departed". Departed rows shift to On Surface 2 bg + Sub-text text. (4) "Alert parent" primary ghost link per row (sends WhatsApp "Bus 3 minutes away"). (5) SOS button — 56px Md radius, Error bg, "SOS Emergency" white label, bottom right. No AI Ask. No Pulse.

---

---

## Flow 4.2 — Escalation Chains

---

### Screen: Escalation Queue & Detail (Admin/Principal)

**Persona:** Admin, Principal · **Modality:** Desktop

#### Prompt
> Design the Escalation Queue and Detail screen in Mintrix AI. Desktop. 2-column layout (same anatomy as Signal Resolution Inbox but focused on escalation). Left 640px list: escalation rows (72px, hairline divider, left accent 2px Error #A93F3F for all). Row content: original event summary Body Large (2 lines, truncated) + escalation hop count chip ("Escalated ×2" Warning bg) + original actor Body Small Sub-text + timestamp. Right 560px detail pane (On Surface Indented bg): full escalation chain trail — ordered list, each hop (64px row, white fill, Rg, hairline, 8px gap): actor → actor with reason and timestamp. Below trail: evidence section. Action row: "Resolve now" primary + "Escalate further" secondary + "Re-assign to" dropdown (L3 shadow dropdown, Lx rows). Audit trail always visible below actions — every action logged with timestamp and actor. AI Ask: visible. Pulse: Alert if active unresolved escalations.

---

---

## Flow 4.3 — Short-Term Event Management

---

### Screen: Event Creation Form

**Persona:** Admin, Teacher · **Modality:** Desktop

#### Prompt
> Design the Short-Term Event Creation form in Mintrix AI. Desktop, slide-out right panel (480px, L3 shadow, Base Surface bg, top bar "New Event" Headline 22px + X close). Form (scrollable, 24px padding): (1) Event type chips (Lx radius, On Surface Indented, single select): "Trip", "Tournament", "Closure", "Guest lecture", "Other". (2) Fields stacked 16px gap: Event name (text input, Rg, 48px), Affected grades (multiselect chip dropdown, Lx), Start date + End date (date pickers, Rg), Description (textarea, 96px height, Rg), Consent required (toggle, Primary on). (3) If "Consent required" on: consent deadline date field + consent copy preview (On Surface Indented card, italic Body Small). (4) "Create event" primary 40px Md + "Cancel" ghost. On create: event appears on school calendar + consent requests sent to parents of affected grades. AI Ask: visible.

---

### Screen: Trip Consent — Parent View

**Persona:** Parent · **Modality:** Mobile

#### Prompt
> Design the Trip Consent screen in Mintrix AI for a Parent. Mobile, full-screen from Inbox → Action Required event card tap. Content: (1) Header "Permission slip — {Event Name}" Headline 22px. (2) Event details card (On Surface Indented #F2EFEC, Rg, 24px pad): destination + date + cost + organizer Body Large rows with dividers. (3) "What to know" expandable card (Base Surface, Rg hairline): safety details, emergency contacts, chaperones. (4) Consent toggle section: 3 items — "Permission to attend" (required), "Medical info sharing" (optional), "Photo sharing consent" (optional). Each toggle row (64px, hairline divider, Body Large label + Body Small Sub-text helper + toggle right). Required item: "Required to confirm participation" sub-label. (5) Payment row (if applicable): fee amount + "Pay now" primary or "Pay at school" ghost. (6) "Confirm permission" primary full-width 56px Md — enabled when required toggles on. Below: "Decline" secondary. AI Ask: hidden. Pulse: Normal.

---

### Screen: Closure Management (Admin)

**Persona:** Admin · **Modality:** Desktop

#### Prompt
> Design the Closure Management screen in Mintrix AI for an Admin. Desktop. Triggered when a school closure needs to be declared (strike, weather, emergency). Full-page, Base Surface bg. (1) Header "Declare closure" Headline 22px + Warning bg strip "This will notify all parents, teachers, and staff immediately." ⚠ glyph + Warning text Body Large. (2) Form (720px centered): Closure type chips (Lx: "Weather", "Strike", "Emergency", "Holiday", "Other"). Date range (start + end, date pickers). Affected groups (chips: All, Students, Staff, Parents — multiselect). Message field (textarea, 96px, Rg): "Parents will receive: 'School closed {dates} due to {reason}.' Preview →" ghost link. Notification channels chips: SMS, WhatsApp, In-app (all on by default). (3) "Confirm & send" primary CTA 40px Md + "Cancel" ghost. Confirmation modal (L2 shadow, white, Md): summary of who will be notified + count + "Send" primary + "Go back" ghost. AI Ask: hidden during confirmation modal. Pulse: Alert state during active closure.

---

---

## HOD Department Screens

---

### Screen: HOD Department Scoping

**Persona:** HOD · **Modality:** Desktop · **Shell:** Desktop Admin/HOD

#### Prompt
> Design the HOD Department Scoping screen in Mintrix AI. Desktop. Accessed from HOD Home first-run card "Scope your department." (1) Header "Scope the Science department" Headline 22px + breadcrumb "HOD Home / Science / Scope". If CSV pre-mapped: info banner (On Surface Indented, Rg): "We pre-filled this from your school's staff file. Review, add, or remove." (2) 3-column body (each column 320px, 24px gap): column headers "Teachers", "Subjects", "Rooms" — Body Large Primary. Each column: searchable input (Rg, 40px, On Surface Indented fill, placeholder "Search {category}…") + scrollable list (Base Surface bg, 48px rows, hairline divider, name Body Large + add button right). Below list: selected chips row (Lx radius, On Surface Indented fill, Primary text, × remove icon). Remove button = icon-only, aria-label "Remove {name}". Empty column placeholder: "No {category} assigned yet." Sub-text centered. Footer: "Back" ghost, "Save scope" primary, "Skip for now" ghost. AI Ask: visible. Pulse: Calibration.

---

### Screen: HOD Academic Overview

**Persona:** HOD · **Modality:** Desktop

#### Prompt
> Design the HOD Academic Overview screen in Mintrix AI. Desktop. (1) Header "Science Department — Academic Overview" Headline 22px + term selector chip right. (2) "Syllabus coverage" table: rows = sections (9A, 9B, 9C, 10A…), columns = subject units. Each cell: completion % as a horizontal mini-bar (Primary #333333 fill on On Surface 2 track, 4px height) + % label Body Small. Lagging cells (< 70%): Warning bg. Ahead cells: Success bg subtle tint. (3) "Teacher support flags" strip (On Surface Indented, Rg, below table): list of teachers flagged by system — name + flag reason + "Schedule check-in" ghost link. (4) AI insight card (On Surface Indented, Rg): "9B is 3 chapters behind 9A in Chemistry. Root cause: 2 teacher substitutions in Week 4." + "Suggest catch-up plan" CTA. AI Ask: visible.

---

---

## Onboarding — Remaining Persona Screens

---

### Screen: Principal Autonomy Approvals

**Persona:** Principal · **Modality:** Desktop

*(See existing spec in [[Onboarding Screen Specs]] §14 — this duplicates that spec for completeness in the AI-ready prompt format.)*

#### Prompt
> Design the Principal Autonomy Approvals surface in Mintrix AI (Calibration Phase). Desktop shell. (1) Header "Autonomy approvals — Calibration Day {N} of 14" Headline 22px + Pulse Indicator prominent in top bar (Calibration state). (2) 2-column layout: left 720px queue list (72px rows, hairline divider, white fill, hover → On Surface Indented): each row = proposal summary Body Large (2 lines) + agent label Body Small Sub-text + approval count chip (On Surface Indented, "14 approvals observed") + status chip. Tap row → right panel. Right 480px detail pane (On Surface Indented bg, Rg, 24px pad): (a) Proposal tab: current vs proposed autonomy level described in plain language. (b) Evidence tab: usage stats, time-to-approve avg, Body Large. (c) Boundary tab: what the agent will/won't do at new level. Action row: "Approve upgrade" primary + "Approve with limit" secondary + "Keep at L1" ghost link. Empty state: "No proposals right now. Mintrix is learning from your team." Sub-text centered. AI Ask: visible. Pulse: Calibration.

---

### Screen: Student Privacy Card (First Run)

**Persona:** Student · **Modality:** Mobile

#### Prompt
> Design the Student Privacy Card first-run screen in Mintrix AI. Mobile, no tab bar (entry gate). Content: full-screen, Base Surface #FAF8F5 bg, 24px gutter. (1) Centered illustration slot top (80×80, On Surface Indented fill, Rg, abstract icon — no emoji, no face). (2) "Before you start — here's the deal" Headline 22px Primary centered. Subtitle "Mintrix is yours. Here's exactly what gets shared." Body Large Sub-text centered. (3) 3 bullet rows (each 56px, On Surface Indented bg, Rg, 24px pad, 8px gap between): "Teachers see: quiz results and topics — not your Tutor chats." / "Parents see: attendance and overall progress — not your questions." / "Stays with you: everything you ask the Tutor, what you practice." Each row: bullet icon 20×20 (monochrome) left + Body Large Primary text. (4) "Read the full privacy note" ghost link centered. (5) "I understand, let's start" primary CTA full-width 56px Md radius sticky footer. No AI Ask until post-card. No Pulse.

---

---

## Chain Owner Chain Narrative

---

### Screen: Chain Narrative (Monthly Briefing)

**Persona:** Chain Owner · **Modality:** Desktop · **Shell:** Chain Owner Desktop

#### Prompt
> Design the Chain Narrative screen in Mintrix AI — the monthly AI-generated prose briefing for the Chain Owner. Desktop shell, Chain Narrative active in sidebar. Content: (1) Header "Chain Narrative — {Month Year}" Headline 22px + "Regenerate" ghost link right + "Export PDF" ghost. (2) AI prose document (white fill, L2 shadow, Md radius, 800px max, centered, 32px padding): formatted like an executive brief. Sections as H2 headings (Headline 22px) with body paragraphs (Body Large Primary). Sections: "Performance summary", "Anomalies & risks", "Staff highlights", "Financial health", "Recommended decisions". Each section body is 2–4 sentences prose. (3) Decision cards at end (stacked, On Surface Indented, Rg, 24px pad): each proposed decision = short heading + reasoning + "Take action" primary CTA + "Dismiss" ghost. (4) "Why this narrative?" ghost link bottom of document. AI Ask: visible. Pulse: aggregate state.

---

---

## Cross-Flow Overlays & Global Components

---

### Screen: Pulse Indicator Popover

**Persona:** All (desktop + mobile top bar) · **Modality:** L3 floating popover

#### Prompt
> Design the Pulse Indicator popover in Mintrix AI — opens when the user clicks/taps the 8px status dot in the top bar. L3 elevation (shadow `0 2px 4px rgba(28,27,31,.06), 0 8px 24px rgba(28,27,31,.08)`), white fill, Md radius 12px, 320px wide, anchored to the Pulse dot. Content: (1) Status header row — large dot 12×12 in state color + state label Headline 22px. (2) State detail Body Large Primary (2–3 sentences): for Calibration "Day {N} of 14. The system is learning from your school's patterns. {N} approvals observed so far." For Alert: "Active alert: {reason}." (3) "Go to {governing surface}" primary link or CTA — e.g. "View calibration progress" for Calibration, "View alert details" for Alert. (4) Close X top-right. Dismiss: click outside. Focus trap when open. Keyboard: Escape closes. Z-index: highest.

---

### Screen: AI Ask — Expanded / Active Query

**Persona:** All (desktop + mobile) · **Modality:** Overlay on current surface

#### Prompt
> Design the AI Ask bar in its expanded / active query state in Mintrix AI. On mobile: tapping the AI Ask pill expands to a full-screen overlay (Base Surface bg, slides up from the pill position, 16px gutter). On desktop: the pill expands inline to a centered card (640px, L2 shadow, white fill, Md radius). Content: (1) Input row: text input full-width (On Surface Indented fill, Rg, Body Large, 56px height, placeholder cleared) + send icon right + voice icon right (both 40×40). (2) "Suggested questions" chips row below input (Lx radius, On Surface Indented fill, Body Small Primary): 3 context-aware suggestions. (3) Response area (scrollable): AI response rendered in Body Large Primary. Source citations (Body Small Sub-text italic, "Source: {document} · {page}") inline after relevant sentences. Confidence/reasoning "Why this?" ghost link below response. (4) Follow-up input at bottom. Loading state: skeleton lines in response area (On Surface Indented, animated shimmer-free pulse). IBM Plex Sans.

---

---

*End of Screen Flow Specs.*

---

Parent Document: [[MOC]]
Related: [[DESIGN]], [[Onboarding Screen Specs]], [[Onboarding User Flows]], [[DesignFlows]], [[Design Plan]]
Source: Derived from DESIGN.md, Onboarding Screen Specs.md, Onboarding User Flows.md, DesignFlows.md, and all Persona documents. Token values sourced from DESIGN.md §2 only.
