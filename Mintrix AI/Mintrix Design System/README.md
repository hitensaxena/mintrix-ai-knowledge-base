# Mintrix Design System

A design system for **Mintrix AI** — an AI-native school operating system for K-12 schools (primarily India). Mintrix handles attendance, fees, parent communication, academic reporting, and classroom copilots behind a single, calm, human-scale UI.

## Products & personas

Mintrix is one product with many faces. Each persona gets a purpose-built surface:

- **School Admin** (desktop) — 6-phase setup wizard, module activation, imports, policy engine.
- **Chain Owner** (desktop, inferred) — multi-school org profile, chain-level defaults.
- **Principal** (desktop) — oversight, autonomy approvals, Calibration governance.
- **HOD / Head of Department** (desktop) — scope teachers/subjects/rooms, invite staff.
- **Teacher** (mobile) — Morning Briefing, class timetable, AI Ask, Copilot.
- **Parent** (mobile / WhatsApp-embedded) — narrative-forward home, OTP + consent, fees, attendance.
- **Student** (mobile) — Tutor Agent surface, Gap Map, privacy-first onboarding.
- **Operational Staff** (mobile or desktop, varies) — routes, library, gate-keeper device pairing, etc.

## Core concepts

- **Pulse Indicator** — a small dot in chrome signaling the system's operating mode: **Calibration** (days 1–14 post-go-live), **Normal**, or **Exam Mode**.
- **Autonomy Ladder** — agent actions escalate from L1 Suggestion → L2 Prepared Action → higher, only on explicit Principal approval.
- **Escape hatch** — every wizard step has "Skip for now"; skipping is soft where possible and surfaces as a dismissible checklist row.
- **AI Ask bar** — a global pill surface, mounted only once `ai_features_active`.
- **Day-One Value Milestone** — the moment a persona sees useful output; onboarding screens route toward this.

## Sources

- `uploads/Onboarding Screen Specs.md` — 15 critical-path onboarding screens.
- `DESIGN.md` (vault: `Planning & Roadmap/DESIGN.md`) — the authoritative token source. All tokens in this design system are now reconciled against it as of 2026-04-18.
- Related: `[[Onboarding User Flows]]`, `[[Onboarding UX Research]]`, `[[Screen Flow Specs]]`, `[[Setup and Onboarding]]`, `[[School Onboarding Engine]]`, `[[Personas/*]]`.

## Index

- `README.md` — this file.
- `SKILL.md` — skill entry point for agents (readable as an Agent Skill).
- `colors_and_type.css` — design tokens as CSS variables + semantic type classes.
- `fonts/` — webfont files (IBM Plex Sans).
- `assets/` — logos, icons, brand imagery.
- `preview/` — small HTML cards used by the Design System tab.
- `ui_kits/` — per-surface hi-fi recreations.
  - `ui_kits/admin/` — desktop Admin (wizard + home).
  - `ui_kits/teacher/` — mobile Teacher.
  - `ui_kits/parent/` — mobile Parent.
  - `ui_kits/student/` — mobile Student.

---

## CONTENT FUNDAMENTALS

**Vibe.** Warm, direct, anti-jargon. "We handle X so you can focus on Y." The product talks like a competent colleague who respects your time. Never breathless, never startup-cheerful, never emoji-forward.

**Voice.**
- **First person plural for the product**: "We'll preload subjects" / "We use this to load your board's presets." Mintrix is a team, not a brand.
- **Second person for the user**: "You can edit anything later" / "You decide."
- Occasional **first-person singular** from the agent: "I'll surface them here when they need you." Used sparingly for the AI's perspective, never for marketing.

**Casing.** Sentence case everywhere — headings, buttons, nav, toasts. No Title Case on CTAs. Exceptions: proper nouns (Mintrix, CBSE, Math, Section 7A) and the word "Mintrix" itself.

**Tone examples (verbatim from spec):**
- Title: *"Tell us about {School Name}"*
- Subtitle: *"Phase 1 of 6 — about 5 to 10 minutes. We use this to load your board's presets."*
- CTA: *"Save & continue"*
- Skip: *"Skip for now"*
- Empty state: *"No approvals waiting. I'll surface them here when they need you."*
- Parent narrative: *"{Child} had a steady week. On track in Math, needs a gentle nudge in Science."*
- Warming-up state: *"Copilot is warming up. Your school is still indexing textbooks — your AI assist for Math and English will appear here usually within a day."*

**Copy rules.**
- Tell the user **how long** a task will take: "about 5 to 10 minutes", "It takes a minute."
- Offer a **way out** in every flow: "Skip for now", "You can change these anytime in Settings."
- Name what's **required vs optional** inline, not with asterisks: "Required to use Mintrix."
- **Ranges over specifics** for trust-sensitive timing: "usually within a day" not "in 24 hours."
- **Consequence copy** when toggling off: "Parents won't receive a welcome message in Phase 5 if Communication is off."
- Error messages are **actionable**: "That email is already a Mintrix account. Use a different email or ask support to merge." Not "Invalid email."
- Numbers written as numerals in UI (`3 essential items`, `14 of 14 drafts`). Spelled out only in long-form narrative where it reads more natural.
- Em-dashes are used liberally for pacing, like a spoken pause.

**Emoji.** Not used. Icons are small, functional SVGs — never decorative emoji.

**Multilingual.** English, Hindi, Hinglish are first-class; surface a language selector at account-creation for Teacher, Parent, Student. Never treat English as the default that "others" translate from.

**Framing privacy as a contract.** The Student Privacy Card is the template: *"Before you start — here's the deal."* Three concrete bullets (teachers see / parents see / stays with you). Privacy copy uses plain language — "stays with you" not "end-to-end encrypted."

---

## VISUAL FOUNDATIONS

**The overall feel.** Newsprint-calm. Warm off-white paper, nearly-black ink, no color unless it means something. The design system sits between Perplexity (minimal, text-first, muted warmth) and a government portal (stable, serious, never flashy). A school runs on trust — the UI looks the part.

**Surfaces.**
- **Base Surface** `#FAF8F5` — the canvas. Warm off-white with a whisper of cream.
- **On Surface Indented** `#F2EFEC` — cards, wizard panels, hero blocks. Darker than base by a hair; the indentation is visual, not shadow-based.
- **On Surface 2** `#F4F4F4` — dividers, row alternation, disabled fill.
- **Primary Surface** `#FFFFFF` — form-field fills only. Pure white is reserved for data-entry, not cards.

**Ink.**
- **Primary text** `#333333` — near-black, warm-leaning. Not `#000`.
- **Sub-text** `#4D4D4D` — helpers, secondary labels, footer links.
- **Disabled text / icon** `#A6A6A6` — disabled states only. Distinguishable from Sub-text without relying on colour alone.

**Hairlines & Dividers.**
- **Hairline** `#E5E1DC` — 1px borders, default. Used for field borders, card outlines, tab bar borders.
- **Divider** `#EDEAE5` — subtle sectioning within a surface (slightly lighter than Hairline).

**Semantic color — confirmed DESIGN.md §2.1.** Each semantic has a **strong** (text/icon) and a **subtle** (bg fill) pair. Muted, harmonized with the warm base — never screaming.
- Success (text/icon) `#3F7A4A` · Success (bg fill) `#E8EFE6`
- Error (text/icon) `#A93F3F` · Error (bg fill) `#F0E2E0`
- Warning (text/icon) `#8B6914` · Warning (bg fill) `#F2EAD8`

All semantic pairs pass WCAG AA on Base Surface `#FAF8F5` for both text and icon usage.

**Type — confirmed DESIGN.md §2.2.**
- Single family: **IBM Plex Sans**. Weight 400 for most UI; 500/600 available for emphasis.
- Scale:
  - Display Large 57 / 64 (metric numbers, landing moments)
  - Headline 22 / 28 (wizard titles, card heroes)
  - Body Large 16 / 24 (default body, CTA labels)
  - Body Small 14 / 20 (helpers, labels, footer)
- No serif. No monospace in product UI.
- Numbers are **tabular** where alignment matters (fee tables, timetables).

**Radii — confirmed DESIGN.md §2.4.**
- Xxs 2px — hairline accents.
- Xs 4px — (available).
- Sm 6px — (available).
- Rg 8px — cards, panels, form fields, hero surfaces.
- Md 12px — buttons, CTAs.
- Lx 16px — pills, chips, AI Ask bar, language segmented controls.
- Max 16px for large components (no token above Lx).

**Spacing.** 8-pt grid. Mobile gutter 16px. Desktop body max-width ~720–800px for wizards; 3-column panels use 320/480 pairings.

**Backgrounds.** Never an image. Never a gradient. Never a repeating pattern. The background is always one of the three surface tokens, flat. Full-bleed is reserved for email templates and the Student Privacy Card hero.

**Shadows / elevation — confirmed DESIGN.md §2.5.** Flat-first. Max tier L3 — nothing floats higher than a dropdown.
- **L0** Flat cards, list rows — no shadow. Distinguish via On Surface Indented fill.
- **L1** Hover grouping, inset panels — 1px Hairline #E5E1DC. No shadow.
- **L2** Modals, toasts, persistent popovers — `0 1px 2px rgba(28,27,31,.04), 0 4px 12px rgba(28,27,31,.06)`.
- **L3** Dropdowns, floating menus — `0 2px 4px rgba(28,27,31,.06), 0 8px 24px rgba(28,27,31,.08)`.

**Borders.** 2px hairline (Xxs radius). Active state on a card = 2px Primary (`#333333`) outline. Disabled or empty = no border, just a lighter surface.

**Hover states (desktop).**
- Ghost/skip links: underline on hover, no color change.
- Primary buttons: no color shift; subtle 92% opacity.
- Cards: background shifts from Base → On Surface Indented.
- **No glow, no lift, no scale on hover.**

**Press states.** Opacity 85% on tap/click. No scale, no bounce. Buttons feel like paper, not rubber.

**Focus — confirmed DESIGN.md §2.6.** Keyboard-only (`:focus-visible` — never on mouse click). `outline: 2px solid rgba(51,51,51,0.32); outline-offset: 2px;` Radius matches the element's own radius token.

**Transparency & blur.** Not used. The product is flat and opaque. One exception candidate: disabled-state icons at 40% alpha.

**Animation.**
- **Fades only, 150–200ms, ease-out.** No bounce, no spring, no parallax.
- Skeleton loaders are solid `On Surface Indented` blocks **with no shimmer** (explicit in spec).
- Toasts slide-fade in over 150ms; auto-dismiss 4s.
- Page transitions: instant or 150ms crossfade. Never a slide.

**Layout rules.**
- **Fixed chrome**: mobile top app bar (48px), bottom tab bar, desktop left sidebar (240px).
- **Sticky footers** on wizard steps carry the primary CTA; primary right-aligned on desktop, full-width on mobile.
- **Breadcrumbs** on desktop wizards; progress pill shows "{N} of 6".
- **Escape hatch** ("Skip for now") is **always** bottom-left of a footer.

**Imagery.** There's almost none. When imagery appears, it's:
- A Mintrix wordmark in email headers.
- A small illustrative icon on the Student Privacy Card (no emoji, no stock photo).
- A parent's child avatar (user-supplied).
- Teacher profile photo (user-supplied, optional).
Generic stock or hero imagery is **off-brand**.

**Cards.**
- Radius Rg (8px).
- Fill On Surface Indented.
- No shadow.
- No border at rest; 2px Primary outline when selected.
- Divider between rows: 1px On Surface 2.

**Pulse Indicator — confirmed DESIGN.md §5.3.1.** 8px dot · 8px gap · Body Small label. Four states:
- **Normal** — dot hidden (display:none). No label. Steady state.
- **Calibration** — dot `#8B6914` (Warning text). Label: "Calibrating · Day N of 14".
- **Exam Mode** — dot `#3F7A4A` (Success text). Label: "Exam Mode · {exam name}".
- **Alert** — dot `#A93F3F` (Error text). Label: "Alert · {brief reason}".

Click/tap opens an L3 popover with state detail and a deep link to the governing surface.

---

## ICONOGRAPHY

Mintrix's codebase was not attached, so no first-party icon font or SVG set is available. Per the specs, iconography appears sparingly:
- **Small functional icons** on the Student Privacy Card, toast badges, and row-error warnings.
- **No emoji**. Explicit in spec: *"Text only; no emoji; icon alt text required."*
- **No unicode characters** used as icons (no ★ ✓ ✗ in UI).

**Substitution — flagged.** This system uses **Lucide** (https://lucide.dev) from CDN as a stand-in. Lucide matches the Mintrix aesthetic (thin stroke, geometric, functional, 24×24 grid, 1.5px stroke). If Mintrix has a proprietary icon set, please attach the SVGs so we can replace Lucide.

Usage rules:
- Stroke only — no filled glyphs except where state demands (e.g. selected radio).
- `currentColor` for stroke so icons adopt text color automatically.
- 20px in mobile rows, 16px inline with body text, 24px in hero slots.
- Alt text required: `aria-label` or visually-hidden text.

Logos and wordmark placeholders are in `assets/` (see files). Until a real logo is supplied, the wordmark is typeset in IBM Plex Sans 500, `#333333`, letter-spacing `-0.01em`.

---

## OPEN ITEMS

- **Icon set.** No first-party SVG set exists yet. Lucide (CDN) is the stand-in — swap when a brand icon set is produced.
- **Logo / wordmark.** Typeset placeholder in `assets/`. Real SVG asset needed.
- **Codebase.** No React/Flutter codebase attached — UI kits are static HTML. When an engineering repo exists, import `colors_and_type.css` as the design token source of truth.
- **Accent colour.** No brand accent (e.g. teal) has been introduced — this is a deliberate brand decision, not a gap. The system is intentionally near-monochrome. Confirm before adding.
