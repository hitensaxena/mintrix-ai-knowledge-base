# DESIGN.md — Mintrix Design System

## 1. Purpose

Foundational design system for Mintrix AI. Newsprint-calm aesthetic: warm off-white base, near-black ink, flat edges, IBM Plex Sans. Single source of truth for all colour, type, spacing, shape, elevation, motion, iconography, component geometry, pattern composition, shell topology, and interaction state decisions. Token and spec values here supersede any provisional values in earlier documents. All prototype HTML in `Mintrix Design System/prototype/` is built directly against this spec.

## 2. Design Tokens

### 2.1 Colour Palette (Neutral & Flat)

- **Base Surface:** `#FAF8F5` (Light) / `#1C1B1F` (Dark)
- **Primary:** `#333333` (Text) / `#FFFFFF` (Surface)
- **Neutral Accents:**
    - On Surface Indented: `#F2EFEC`
    - On Surface 2: `#F4F4F4`
    - Sub-text: `#4D4D4D`
- **Semantic (muted to harmonize with the warm base — never screaming):**
    - Success (text / icon): `#3F7A4A` · Success (bg fill): `#E8EFE6` · Success (border): `#BAD3B8`
    - Error (text / icon): `#A93F3F` · Error (bg fill): `#F0E2E0` · Error (border): `#D49F9F`
    - Warning (text / icon): `#8B6914` · Warning (bg fill): `#F2EAD8` · Warning (border): `#D4B87A`
- **Hairlines & Dividers:**
    - Hairline (1px borders, default): `#E5E1DC`
    - Divider (subtle sectioning within a surface): `#EDEAE5`
- **Disabled:**
    - Disabled Fill: `#F4F4F4` (reuses On Surface 2)
    - Disabled Text / Icon: `#A6A6A6`
    - Disabled opacity modifier: 40% (for icons / illustrations layered on any surface)

### 2.2 Typography (IBM Plex Sans)

Variable-weight, variable-width. Single family covers every role from display to form input. Plex Mono only for timestamps, metadata, shortcut hints — never body copy.

| Role | Size | Weight | Letter-spacing | Use |
| :--- | :--- | :--- | :--- | :--- |
| Display | 32px | 400 | -0.8px | Editorial hero headlines (mobile) |
| H1 | 26px | 400 | -0.01em | Success / milestone titles |
| H2 | 22px | 400 | -0.01em | Screen titles |
| H3 | 18px | 500 | -0.005em | Section titles within a screen |
| Lead | 15px | 400 | 0 | Subtitle / intro paragraph |
| Body | 14px | 400 | 0 | Default body + form inputs |
| Sub | 13px | 400 | 0 | Secondary copy, card bodies |
| Small | 12px | 400 | 0 | Hints, timestamps, metadata |
| Eyebrow | 11px | 600 | 0.07em · uppercase | Section labels, phase meta |
| Micro | 10px | 600 | 0.08em · uppercase | Sub-nav group labels |
| Mono | 12px | 400 | 0.02em | Token values, keyboard shortcuts |

Line-height: 1.25 (display / H1–H3), 1.5 (body / sub / lead), 1.4 (small / eyebrow). Never manually adjust below 1.2 except on single-line utility labels.

### 2.3 Spacing (8pt Grid)

Locked to 8pt increments for structural alignment. 4pt half-steps permitted for icon / glyph alignment inside a component only.

| Step | px | Use |
| :--- | :--- | :--- |
| 0.5 | 4 | Icon–label gap, chip inner padding |
| 1 | 8 | Inline gap, card gutter |
| 1.5 | 12 | Card padding inner, small stack |
| 2 | 16 | Card padding default, form field gap |
| 3 | 24 | Section padding, page gutter (mobile) |
| 4 | 32 | Desktop content padding |
| 5 | 40 | Major section break |
| 6 | 48 | Shell gutter (desktop) |
| 8 | 64 | Section margin-bottom (component sheet) |
| 10 | 80 | Artboard gap (design canvas) |

### 2.4 Shape (Flat / Minimal Roundness)

| Token | px | Use |
| :--- | :--- | :--- |
| Xxs | 2 | Mono chips, tight badges |
| Xs | 4 | Chips, pills, small tags |
| Sm | 6 | Small inputs, micro controls |
| Rg | 8 | Default — cards, inputs, list rows, buttons-sm |
| Md | 12 | Buttons-default, modals, composer |
| Lx | 16 | Bottom sheets, phone frame, large modals |
| Pill | 50% | Avatars, pulse dot, tag (10px radius shortcut for height-20 pills) |

### 2.5 Elevation (Flat-First)

Prefer fills and hairlines over shadows. Max tier is L3 — nothing floats higher than a dropdown.

| Tier | Use | Spec |
| :--- | :--- | :--- |
| L0 | Flat cards, list rows | No shadow. Distinguish via On Surface Indented fill (#F2EFEC) or 1px Hairline. |
| L1 | Hover grouping, inset panels, kanban cards | `0 1px 0 rgba(0,0,0,0.02)` or 1px Hairline. |
| L2 | Modals, toasts, persistent popovers, raised cards | `0 1px 2px rgba(28,27,31,0.04), 0 4px 12px rgba(28,27,31,0.06)` |
| L3 | Dropdowns, floating menus, drawers, command palette | `0 2px 4px rgba(28,27,31,0.06), 0 8px 24px rgba(28,27,31,0.08)` |
| Drawer side | Right-side drawer specifically | `-8px 0 24px rgba(0,0,0,0.1)` |

### 2.6 Focus & Interaction States

- **Focus ring:** `box-shadow: 0 0 0 3px rgba(51,51,51,0.32)` — radius matches the element's own radius token. Visible on keyboard focus only (`:focus-visible`), never on mouse click. Never animated.
- **Hover (default):** Background tint shifts by one step (Base → On Surface Indented, or Indented → On Surface 2). No colour pivot, no scale.
- **Hover (buttons):** `opacity: 0.88`. No background change (the fill is already the primary chrome).
- **Active / Pressed:** Background = On Surface 2 (`#F4F4F4`). No translate, no scale.
- **Disabled:** Fill = Disabled Fill. Text / icon = Disabled Text. No hover or active affordance. `cursor: not-allowed`. Distinguishable from loading state (loading keeps primary colour + spinner).

### 2.7 Iconography

- **Library:** [Lucide](https://lucide.dev) — outline stroke family only. No filled, duotone, or coloured variants.
- **Stroke:** 1.6px, round linecap + linejoin.
- **Default size:** 16px. Scale: 12 (chip / tag / eyebrow), 14 (inline body / list meta), 16 (default action), 18 (primary action / sheet), 22 (tab bar / empty-state hero).
- **Colour:** `currentColor` — inherit from parent text token. Hard-code a colour only for semantic icons inside a semantic banner (Warning icon inside warning-bg banner, etc.).
- **Kit alignment:** Prototype files load Lucide via CDN `https://unpkg.com/lucide@latest/dist/umd/lucide.min.js`. Call `lucide.createIcons()` after every DOM render.

### 2.8 Motion

Restrained. Motion serves confirmation and continuity, never decoration.

| Role | Duration | Easing | Applied to |
| :--- | :--- | :--- | :--- |
| Micro | 100–150ms | linear / ease-out | Opacity, colour transitions, hover |
| Small enter/exit | 200–250ms | ease-out | Toasts, chips, tabs |
| Panel slide | 300–400ms | ease-in-out | Drawers, sheets, sidebar |
| Indicator pulse | 1400ms | ease-in-out infinite | Pulse Alert state (opacity 1 ↔ 0.4) |
| Typing dots | 1000ms | ease-in-out infinite | AI "thinking" indicator, 150ms stagger |
| Skeleton shimmer | 1600ms | linear infinite | Skeleton loading gradient sweep |
| Caret blink | 1000ms | steps(1) infinite | Text-cursor in command / slash overlays |

**Rules:** never scale or translate interactive elements on hover. No spring physics. No parallax. Reduced-motion users get durations clamped to 0 via `@media (prefers-reduced-motion: reduce)`.

## 3. Token Acceptance Criteria

All items confirmed against DESIGN.md §2 as of 2026-04-18.

- [x] Token Map reflects warm off-white base palette (Base Surface #FAF8F5 — Perplexity-adjacent, not M3).
- [x] Typography scale uses IBM Plex Sans, confirmed variable font loaded from `Mintrix Design System/fonts/IBMPlexSans-VariableFont_wdth_wght.ttf`.
- [x] Border radius capped at Lx 16px. Scale: Xxs 2 / Xs 4 / Sm 6 / Rg 8 / Md 12 / Lx 16.
- [x] WCAG AA compliance: all semantic pairs (text/icon + bg fill) pass on Base Surface #FAF8F5.
- [x] Semantic colours — Success #3F7A4A / #E8EFE6 / #BAD3B8, Error #A93F3F / #F0E2E0 / #D49F9F, Warning #8B6914 / #F2EAD8 / #D4B87A — strong + subtle + border triples confirmed.
- [x] Hairline #E5E1DC and Divider #EDEAE5 tokens in place; no shadows at L0–L1.
- [x] Elevation max L3 — L2 `0 1px 2px rgba(28,27,31,.04), 0 4px 12px rgba(28,27,31,.06)` · L3 `0 2px 4px rgba(28,27,31,.06), 0 8px 24px rgba(28,27,31,.08)`.
- [x] Focus ring confirmed `:focus-visible` only — `box-shadow: 0 0 0 3px rgba(51,51,51,0.32)`.
- [x] Disabled Fill #F4F4F4 · Disabled Text/Icon #A6A6A6 · opacity modifier 40% for layered icons — distinguishable from default and loading without colour alone.
- [x] Iconography locked to Lucide outline family, 1.6 stroke, round caps. Size scale 12 / 14 / 16 / 18 / 22.
- [x] Motion spec formalised: micro 150ms · panel 400ms · pulse 1400ms · shimmer 1600ms. Reduced-motion users clamped to 0.

## 4. Components

Sixteen primitives. Every Mintrix surface composes from this set; no one-off components without promoting them here first. Demo sheet: `prototype/components.html` §5–18.

### 4.1 Buttons

**Variants.** Primary (Ink fill, Base text) · Secondary (Indent fill, Ink text) · Ghost (transparent, Sub text) · Danger (Error fill, white text) · Small (30–36px, Hairline border, White fill).

**Sizes.** Default 40px · Large 44px · Small 30–36px. Radius Md for default/large, Rg for small.

**Anatomy.** `height · padding 0 20 (large: 0 28) · icon 14–16px · icon-label gap 8px · font 14/500 (large: 15/500)`.

**States.** Hover `opacity: 0.88` (never background change). Focus — 3px focus ring. Disabled 40% opacity + `cursor: not-allowed`.

**Rules.**
- Max one primary per view. Secondary and ghost are unlimited.
- Icon always precedes the label in LTR.
- Danger is gated behind a confirmation dialog (§ 5.10). Never standalone.
- Destructive CTA always on the right; cancel always on the left.

### 4.2 Form Inputs

**Geometry.** Height 40px · padding `0 12` · border `1px #E5E1DC` · radius Rg · background White · font Body (14) Ink.

**Textarea.** Min-height 80px, `resize: none`, padding `10 12`.

**Select.** Same geometry as input. Native styling permitted only within the warm palette (browsers render the caret acceptably on #FFFFFF against Hairline border).

**Field wrapper.** Label 13/500 above, hint 12/Sub below, 6px label-to-input gap, 4px hint-to-input gap, 16–20px field-to-field gap.

**States.**
- Focus: border `#333333` + 3px focus ring.
- Readonly: fill = Indent (#F2EFEC), text = Sub (#4D4D4D).
- Error: border = Error (#A93F3F). Inline error message = 12/Error with `alert-circle` icon, 4px gap under input.
- Disabled: fill = Disabled Fill, text = Disabled Text.

### 4.3 Toggles & Selection

**Toggle.** 36 × 20 track · 14 × 14 thumb · 1.5px Hairline border. Off: S2 fill, Hairline border, thumb at left. On: Ink fill + border, thumb at right. Transition 150ms `background`, 150ms `left`.

**Radio card.** 1px Hairline, Rg radius, 14 × 16–18 padding. Selected: Ink border + White fill + solid radio inner. Disabled: 55% opacity + `pointer-events: none`; append a 11/Disabled "Requires ${actor} approval" note below the body.

**Checkbox.** 18 × 18 box · 4px radius · 1.5px Hairline. Checked: Ink fill + Ink border + white `check` icon (12px).

### 4.4 Cards

**Feature card.** White fill, 1px Hairline, Rg radius, 16–18 padding. Header = 36 × 36 Indent icon + 14/500 title (gap 12, margin-bottom 10). Body = 13/Sub, line-height 1.45. L0.

**Stat card.** White fill, 1px Hairline, Rg radius, 16 padding, `text-align: center`. Value = 24–26/500, `letter-spacing: -0.02em`, line-height 1. Label = 12/Sub, margin-top 4.

Stat cards are always presented in a grid of 3 or 4 (never 2, never 5). Gap between cards: 12px.

### 4.5 Info Notes & Banners

**Inline info note.** Indent bg, Rg radius, 12–16 padding, 13/Sub. Icon (14px) on left, 8px gap. One line or two lines max.

**Semantic variants.** Add the semantic bg + 1px semantic border.
- Success: `#E8EFE6` + `#BAD3B8`
- Warning: `#F2EAD8` + `#D4B87A`
- Error: `#F0E2E0` + `#D49F9F`

**Attention banner.** Same tokens as info note, but with a title (13/500/semantic-text) + 12/Sub description. Dismissable variants add a `x` icon top-right, 14px, Dis colour.

### 4.6 Tags & Status Indicators

**Tag (pill).** 11/500 font · 2 × 8 padding · 10px border-radius.
- Neutral: Indent bg + Sub text
- Success: Success-bg + Success text
- Warning: Warning-bg + Warning text
- Error: Error-bg + Error text

**Inline status badge.** 12/semantic text · icon 13px · 4px gap. Used in row trailing slots. Never has a background — the colour alone carries meaning.

### 4.7 Pulse Indicator

The Mintrix brand signal. Always lives in the right side of the top bar. See § 5.5.1 for the full spec.

### 4.8 Progress & Calibration Bars

**Progress bar.** 4px height · 2px radius. Track = Divider (#EDEAE5). Fill = Ink by default; swap to semantic (Success for live, Warning for calibration, Error for failed) when state carries meaning. Optional trailing label (12/Sub, min-width 80, `white-space: nowrap`).

**Calibration bar.** 6px height · 3px radius. Fill = Warning. Marker = 14 × 14 warning dot with 2px Base border, positioned at current day. Below the track: 14 evenly-distributed 4px dots (completed days filled Warning, upcoming days Hairline). Labels above: left `Day N`, right `Day 14`.

### 4.9 Empty State

White card, 1px Hairline, Rg radius, 40–48 padding, centred text. Icon = 44 × 44 Indent circle with 22px Dis icon, 14px margin-bottom. Title = 14/500. Description = 13/Sub.

**Copy rule.** Mintrix voice — the system acknowledges what's expected and when. Example: *"No approvals waiting. I'll surface them here when they need you."* Never *"You have no items."*

### 4.10 Avatars

Circle · Indent bg · Sub text initials. Sizes: 28 (sm, 11/600) · 36 (default, 12/600) · 52 (lg, 14/600).

**Photo fallback.** Linear gradient 135° from `#8B9DC3` to `#C38BAF`, white text. Used when a real photo is unavailable but initials would collide (rare).

### 4.11 List Rows

**Card row.** White fill · 1px Hairline · Rg radius · 12 × 16 padding. Avatar/icon left (36px) · body middle (h4 13/500 + p 12/Sub) · meta right (12/semantic or Sub). 12px gaps.

**Dense row (table-like).** No card — hairline bottom rule, 10–14 padding, same 3-column layout. Used inside sidebars and drawers.

### 4.12 Tables

**Container.** 1px Hairline · Rg radius · `overflow: hidden`.

**Header.** Indent bg · 11/600 uppercase · `letter-spacing: 0.06em` · colour Sub · padding 10 × 16.

**Row.** 1px Divider top (never on the first row) · padding 12 × 16 · font Body (13) Ink. Last row has no trailing border (container's border-bottom handles it).

**Columns.** CSS grid with declarative widths, not `<table>`. Adapts to content density without hydration.

### 4.13 Sidebar Nav Items

Four states — structural rhythm is the same across all four.

| State | Fill | Text | Circle | Accent |
| :--- | :--- | :--- | :--- | :--- |
| Default | transparent | Sub | Hairline border, Sub number | — |
| Active | Indent | Ink 500 | Ink fill, Base number | 2px Ink left border (inside padding) |
| Done | transparent | Success | Success-bg + Success border, ✓ glyph | — |
| Locked | transparent | Sub @ 45% opacity | Hairline border, Sub number | `pointer-events: none` |

**Geometry.** 8 × 20 padding · 13/Sub text · 22 × 22 circle · 10px gap.

### 4.14 OTP Input

6-box numeric entry. 44 × 52 boxes · 8px gap · Rg radius · 20px font centred · colour Ink. Default border = Hairline; filled border = Ink. Used in Parent onboarding (and any other OTP challenge).

### 4.15 Chat Primitives (mobile)

**Composer.** Indent fill · Md radius · 12 padding. Column layout:
1. Subject chips (optional, top row)
2. Text input / placeholder (14/Muted when empty, 14/Ink when filled)
3. Action row: left = paperclip / camera / @ / mic (32 icon-buttons, 4px gap); right = voice (36, White fill, Hairline border) + send (36, Ink fill, Base icon)

**User bubble.** `userBubble` token fill (= Indent in light, S2 in dark) · Ink text · Md radius · 10 × 14 padding · max-width 82% · right-aligned.

**AI bubble — plain.** No bubble. Left-aligned 0 × 16 inset. "MINTRIX" eyebrow (11/Mono, with 6px Ink dot prefix) precedes content. Blocks composed from: text paragraph, example callout (Indent bg, 6px radius, eyebrow label), source chips row (ghost tag with `book` icon).

**AI bubble — card.** Same content as plain, wrapped in a White card with 1px Hairline, Md radius, 14 padding, margin `0 16 16`. Used in variants where density matters.

**Action row (below AI).** `copy` · `rotate-ccw` (regenerate) · `share` — 28 × 28 icon buttons, Dis colour, 4px gap.

**Typing dots.** Three 6 × 6 Dis dots · bounce animation 1s ease-in-out infinite · 150ms stagger.

### 4.16 Chip

**Geometry.** Height 24 (sm) / 28 (md) · padding 4 × 8 (sm) / 6 × 10 (md) · 11–12/500 · radius Xs (4).

**Variants.**
- Default: White fill + Hairline border + Ink text.
- Accent: Ink fill + Base text + Ink border.
- Ghost: transparent + Hairline border + Sub text.

Optional leading icon (12px, inherits `currentColor`). Optional trailing `x` (12px, `opacity: 0.7`) for dismissable filter chips.

## 5. Shells & Navigation

### 5.1 Navigation Modalities

- **Mobile (Teacher / Parent / Student):**
    - Bottom Tab Bar (3–4 slots — see § 5.6 for per-persona slot maps).
    - Top App Bar for contextual actions and "AI Ask" entry.
- **Desktop (Admin / Principal / HOD):**
    - Fixed Left Sidebar for high-density institutional management.
    - Breadcrumbs for deep nested hierarchy (Org → Institution → Wing).
- **Desktop (Chain Owner):**
    - Fixed Left Sidebar with an **Org → School switcher** mounted at the top.
    - Portfolio View and Chain Narrative are desk-bound, monthly-rhythm surfaces — mobile is not a first-class modality for this persona.
- **Operational Staff (split by role):**
    - **Field-facing → Mobile** (Gate Keeper, Peon, Transport Manager, Fee Counter Staff, Sports Faculty): 3-slot Bottom Tab Bar.
    - **Office-bound → Desktop** (School Clerk, Librarian, Inventory Manager): Fixed Left Sidebar, same pattern as Admin.
    - Routing decided by an `ops_modality: field | office` flag on the role record.

### 5.2 Shell Library

Ten reference shells. Every surface in the product maps to one of these — new shells require promoting them here first. Demo sheet: `prototype/components.html` §19–28.

#### 5.2.1 Onboarding Wizard (desktop)

48px topbar · 240px phase sidebar · main content (max 640) · 56px sticky footer. Canonical first-run shell — used by Admin, HOD, Principal, Chain Owner.

**Topbar.** Back-to-hub · wordmark · breadcrumb · Pulse indicator right.

**Sidebar.** User card at top (name + role) · section label ("First-run") · phase items with done / active / locked / default states (§ 4.13).

**Content.** Eyebrow (`Step N of M`) · H2 title · lead subtitle · form / card content. Max-width 640 to keep line length readable.

**Footer.** Ghost left (`Skip for now` when applicable) · secondary + primary right (`Back` · `Save & continue`). On final step the primary becomes the completion CTA; footer hides on post-completion shells.

**Reference files.** `prototype/admin.html`, `prototype/hod.html`, `prototype/principal.html`, `prototype/chain-owner.html`.

#### 5.2.2 App Home (desktop)

Post-onboarding day-to-day surface. 56px icon rail · 160–200px section sidebar · main content · optional 220px right rail.

**Icon rail.** 36 × 36 icon buttons, Active = Indent fill + Ink icon. 6px gap. Divider at the mid-break.

**Section sidebar.** Grouped by domain (Home / Approvals / Departments). Each group has a 10/600 uppercase label (Dis) + 6px gap nav items. Count pills on items with pending state (e.g. `Pending  3`).

**Right rail (optional).** Shown only when a contextual sidecar adds value — calibration bar, pending counts, live status. Width 220.

#### 5.2.3 Split View (desktop)

Three-pane inbox pattern — icon rail · list pane (220px) · detail pane (flex).

**List pane.** Header with title + count pill · list rows (§ 4.11 dense variant) · active row = Indent bg + 2px Ink left border.

**Detail pane.** Agent attribution eyebrow · title · sub · quoted content (Indent bg panel) · action row (approve / review / delegate).

Used for: Approval Queue, Signals Triage, Student Browser.

#### 5.2.4 Dashboard Shell (desktop)

Analytics/overview surface for Chain Owner and Principal. Icon rail · main content with:
1. Metric cards row (§ 6.4) — 3 or 4 cards
2. Chart placeholder or real visualisation (height 90–160)
3. Optional secondary grid below

Topbar right shows a range selector (`Last 7 days ▾`, `This month ▾`).

#### 5.2.5 Mobile App Shell

390 × 844 phone frame. 44px status bar · 44–56px top bar · content (flex, scrolls) · 64px bottom tab bar · 22px home indicator.

**Top bar.** Left menu / back · centred title or Pulse · right notifications + avatar.

**Bottom tab bar.** 4 slots max (§ 5.6). 22px icons · 10/500 labels · active = Ink text + Ink icon, inactive = Muted.

**Reference file.** `prototype/mobile-wireframes.html` → Empty / Chat variants with `Bottom tabs: With`.

#### 5.2.6 Mobile Wizard

Phone frame with outer navigation affordances — chevron-left / counter / chevron-right above the frame. No bottom tabs. Inside the frame: eyebrow (`Step N of M`) · H2 title · content · bottom sticky primary CTA.

**Reference file.** `prototype/teacher.html`, `prototype/parent.html`, `prototype/student.html`, `prototype/ops.html`.

#### 5.2.7 Modal / Dialog

Centred card at L3 elevation over a 32% `#1C1B1F` backdrop. Max-width 400 (default) or 420 (with leading icon).

**Anatomy.** Optional leading semantic icon (36 × 36 circle) · H3 title · 13/Sub description · form/content (optional) · action row right-aligned.

**Rules.** Cancel left, primary right. Never more than two buttons. Escape closes. Backdrop click closes non-destructive dialogs; destructive dialogs require an explicit Cancel.

#### 5.2.8 Drawer / Side Sheet

Right-aligned slide-out panel over dimmed main content. Width 320 default. L3 with side-specific shadow (`-8px 0 24px rgba(0,0,0,0.1)`).

**Anatomy.** Close chip (top-right, 22 × 22 Indent square) · eyebrow · title · body · action row at bottom (buttons grow to fill width).

**Use cases.** Preview an approval, view a student record, drill into a signal without losing list context. Slide in 300–400ms ease-in-out.

#### 5.2.9 Stepper Wizard

Alternative wizard — horizontal stepper header instead of sidebar. Used for short linear flows (<6 steps) that don't justify a persistent phase tracker.

**Anatomy.** Topbar with close X · stepper (6px step-num circles + dash lines, done / active / default states) · content padding 24 · footer (ghost save-draft left, secondary back + primary continue right).

**Reference.** `components.html` §27.

#### 5.2.10 Settings Shell

200px sub-nav (grouped, § 4.13-like but lighter — no numbers, icon + label, 6px radius) · flex content with page header (§ 6.1) · two-column form body.

Groups: Personal / School / Agents / … — each group has a 10/600 uppercase label.

### 5.3 Global Components on Every Shell

- **Global Search / Ask (Perplexity-inspired):** Centered at top, neutral indented style (#F2EFEC). Mounting behaviour specified in § 5.4.
- **Pulse Indicator:** Subtle system status integrated into the top bar. Full spec in § 5.5.1.
- **Navigation slots (default vocabulary, desktop):**
    1. Home (Feed) — proactive event-driven centre
    2. Library (Knowledge) — RAG-indexed textbooks and curriculum
    3. Inbox (Approvals) — human-in-the-loop queue
    4. Reports (Intelligence) — high-level dashboards

### 5.4 AI Ask — Mounting Rule

- **Mounted (default):** Home / Library / Inbox / Reports on every persona's shell — always present.
- **Mounted (collapsed to icon):** Any post-onboarding screen narrow enough to need collapse, once the Day-One Value Milestone is reached (per [[School Onboarding Engine]] § 11.4).
- **Hidden:** During Phases 1–5 of the School Onboarding Engine wizard flow; during full-screen modal states (Policy Activation Wizard fullscreen edit; CSV Mapper ingest progress). The bar must not compete with task-focused flows.
- **Remount:** Immediately on exit back to any shell surface. Never requires a reload.

### 5.5 Pulse Indicator — Visual Spec

#### 5.5.1 States

- **Position:** Right side of top bar, immediately before the account menu.
- **Anatomy:** 8px dot · 8px gap · Body Small (14px) label.
- **States:**
    - **Normal:** Dot hidden (or rendered as Hairline #E5E1DC if a persistent placeholder is required). No label.
    - **Calibration:** Dot `#8B6914` (Warning). Label: "Calibrating · Day N of 14".
    - **Exam Mode:** Dot `#3F7A4A` (Success). Label: "Exam Mode · {exam name}".
    - **Alert:** Dot `#A93F3F` (Error), pulses 1400ms ease-in-out infinite. Label: "Alert · {brief reason}".
- **Interaction:** Click opens an L3 popover with state detail and a deep link to the governing surface (e.g. Progress State Machine UI for Calibration).

### 5.6 Mobile Tab Bar — Per-Persona Slots

| Persona | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
| :--- | :--- | :--- | :--- | :--- |
| Teacher | Home | Library | Inbox | Reports |
| Parent | Home | Communication | Inbox | Reports |
| Student | Home (Tutor) | Library | Gap Map | Ask |
| Operational (field) | Home | Task | Inbox | — |

- "Communication" for Parent = unified WhatsApp / SMS / in-app message thread (persona-critical per [[Parent]] Decision DNA).
- Student's "Ask" slot is the Tutor voice/text entry; it persists even when Home (Tutor) is the active slot.
- Operational (field) uses 3 slots to stay scannable under gloves / sunlight / single-hand use.
- Max slot count: 4. Never 5.

## 6. Patterns

Eleven composed patterns built from § 4 primitives. Every complex screen composition maps to one or more of these. Demo sheet: `prototype/components.html` §29–39.

### 6.1 Page Header

Breadcrumbs (12/Sub, chevrons in Dis) · H2 title · 12/Sub meta line · trailing action buttons (secondary + primary). Separated from content by a 1px Divider rule. 18–20 padding-bottom.

### 6.2 Tabs & Segmented Control

**Tabs.** Underline — 22px gap between items · 10 × 0 padding · 13/Sub default, 13/500/Ink active · 2px Ink bottom-border on active · 1px Hairline bottom on the container. Count pills (§ 4.6 neutral / accent-on-active) sit inline.

**Segmented control.** Indent bg · 3px inner padding · 6px inner radius · 6×14 padding per button · 12/500 · Active = White fill + Ink text + L1 shadow. Used for view-mode toggles (Table / Board / Timeline) and scope toggles (Day / Week / Month).

### 6.3 Filter Bar

Search input (32px height, `search` icon inside at 11px from left, 10px padding-left on text) plus chip row (§ 4.16). Active filter chips use the accent variant and show a trailing `x`. Inactive chips use ghost. Terminal "More" chip opens an advanced filter popover.

### 6.4 Metric Cards

Named metric grid. 3 or 4 columns, 12px gap. Each card:
- Eyebrow label (11/600/Sub uppercase)
- Value (24–26/500, `letter-spacing: -0.02em`)
- Trend indicator (12, with `trending-up` Success or `trending-down` Error icon; `+1.4 pts` / `−2` copy)
- Optional sparkline — 24px tall bar row, each bar 15%-opacity Ink except the last which is 100%

### 6.5 Kanban Board

3 or 4 columns at equal width. Column = Indent fill, Rg radius, 12 padding, min-height 300.

**Column head.** 10/600 uppercase label + count pill (White fill, Hairline border).

**Column card.** White fill · Hairline border · Rg radius · 10–12 padding · L1 elevation. Title (12/500) + meta row (tag + timestamp).

### 6.6 Activity Feed

Chronological rows · 1px Divider between. Each row: 28 × 28 avatar-or-agent-icon · body column (11/Dis meta row with agent attribution + L1/Signal tag · 13/Ink text with `<strong>` for key spans). Used for audit logs, signal timelines, calibration history.

### 6.7 Toasts

Transient confirmation messages. Stacked bottom-right (or wherever the overlay root mounts). Max-width 380.

**Anatomy.** Semantic icon (16) · title (13/500/Ink) + description (12/Sub) · dismiss `x` top-right. 3px left border in the semantic colour (Success / Error / Ink for info). L2 elevation.

**Behaviour.** Enter 250ms ease-out (fade + 8px translateY). Auto-dismiss after 4s unless hovered. Manual dismiss via `x` or swipe-right.

### 6.8 Command Palette

⌘K spotlight. Max-width 520. L3 elevation. Search input top (no border, 14/Ink, with `search` icon and `⌘K` shortcut pill). Grouped results below — 10/600 uppercase group label ("Jump to" / "Actions" / "Signals") + result items (icon + title + trailing keyboard shortcut).

**Interaction.** ↑↓ navigate, ↵ run, Esc close. Active item highlight = Indent bg.

### 6.9 Skeleton Loading

Shimmer placeholders for first-load. Linear gradient sweep `#F2EFEC → #F4F4F4 → #F2EFEC`, `background-size: 200% 100%`, 1600ms linear infinite.

**Shapes.** `.sk-line` (height 12, radius 4). `.sk-card` (full card placeholder with avatar circle + lines). Always mirror the real content's shape within ~20% to avoid layout shift on swap.

**Don't** use skeletons on subsequent loads — prefer optimistic UI.

### 6.10 Confirmation Dialog

Destructive actions require a second confirmation. Modal (§ 5.2.7) with a leading Error-bg circle icon (36 × 36) containing `alert-triangle` in Error colour. Title + description. Footer has Cancel (left) + Danger CTA (right) with explicit verb ("Yes, remove school" not "OK").

### 6.11 Two-Column Form

Dense settings and CSV-mapping layout. Left column (~220px) explains the section; right column is the form. Sections separated by 1px Divider + 24px top/bottom padding.

Used in: Settings shell, School Profile phase, Policy Activation Wizard.

## 7. Shell Acceptance Criteria

All items confirmed against DESIGN.md §5 as of 2026-04-18.

- [x] Mobile Tab Bar defined per persona: Teacher (Home/Library/Inbox/Reports), Parent (Home/Communication/Inbox/Reports), Student (Home/Library/Gap Map/Ask), Operational field (Home/Task/Inbox).
- [x] Desktop Sidebar: fixed 240px left panel for Admin / Principal / HOD / Chain Owner / office-bound Ops Staff. Supports 3-level hierarchy.
- [x] AI Ask bar: mounted on all shell surfaces post-`ai_features_active`; hidden during Phases 1–5 wizard and Policy Activation Wizard fullscreen; remounts on shell exit. Confirmed § 5.4.
- [x] Pulse Indicator: 4 states confirmed — Normal (dot hidden), Calibration #8B6914, Exam Mode #3F7A4A, Alert #A93F3F (pulses 1400ms). Popover anchors to dot at L3. Confirmed § 5.5.1.
- [x] Chain Owner shell: desktop sidebar with Org → School switcher at top. Confirmed § 5.1.
- [x] Operational Staff modality: field-facing → Mobile (Gate Keeper, Peon, Transport Manager, Fee Counter Staff, Sports Faculty); office-bound → Desktop (School Clerk, Librarian, Inventory Manager). Routed by `ops_modality: field | office` flag. Confirmed § 5.1.
- [x] Shell library locked to 10 canonical shells (§ 5.2). Component library locked to 16 primitives (§ 4). Pattern library locked to 11 compositions (§ 6). New entries require promoting via PR.

## 8. Implementation Reference

Prototype HTML files in `Mintrix Design System/prototype/` are the authoritative implementation reference until an engineering codebase exists. All files are token-accurate against §2, and every component / shell / pattern in a prototype maps 1:1 to an entry in this document.

### 8.1 Canonical Reference Sheets

- `prototype/index.html` — Hub page listing all 8 personas with status badges; entry points for component sheet and mobile wireframes.
- `prototype/components.html` — **Canonical component + shell + pattern library** (39 demo sections). This is the source that § 4–6 document.
- `prototype/mobile-wireframes.html` — Mobile AI-chat wireframes (5 screens × 4 variants × 3 personas), with theme / persona / bottom-tabs toggles.

### 8.2 Persona Onboarding Flows

- `prototype/admin.html` — Desktop School Admin, 8 phases (Welcome → Setup Complete).
- `prototype/chain-owner.html` — Desktop Chain Owner, 4 screens ending on Portfolio View.
- `prototype/hod.html` — Desktop HOD first-run, 5 screens ending on Department Home.
- `prototype/principal.html` — Desktop Principal first-run, 5 screens ending on Principal Home.
- `prototype/teacher.html` — Mobile Teacher first-run, 4 screens.
- `prototype/parent.html` — Mobile Parent first-run, 4 screens.
- `prototype/student.html` — Mobile Student first-run, 3 screens.
- `prototype/ops.html` — Mobile Transport Manager first-run (representative Operational Staff flow), 4 screens.

### 8.3 Token Source

`Mintrix Design System/colors_and_type.css` — CSS custom properties mirror of §2.1 / §2.2. Import directly into any engineering codebase; do not re-derive from this document.

---
Parent Document: [[MOC]]
Related: [[Onboarding Screen Specs]], [[Screen Flow Specs]], [[DesignFlows]], [[Onboarding Flows Index]]
Source: Flow 0.1 design system foundation, expanded 2026-04-18 to include full Component · Pattern · Shell libraries (16 components · 11 patterns · 10 shells) validated against `prototype/components.html`. Supersedes all prior token sheets.
