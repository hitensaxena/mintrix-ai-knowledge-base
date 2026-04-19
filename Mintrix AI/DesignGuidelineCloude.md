# Mintrix Design Skill

---
name: mintrix-design
description: Use this skill to generate well-branded interfaces and assets for Mintrix AI, either for production or throwaway prototypes/mocks/etc. Contains essential design guidelines, colors, type, fonts, assets, and UI kit components for prototyping Mintrix's school operating system surfaces (School Admin desktop, Teacher/Parent/Student mobile).
user-invocable: true
---

Read the `README.md` file within this skill, and explore the other available files.

If creating visual artifacts (slides, mocks, throwaway prototypes, etc), copy assets out and create static HTML files for the user to view. If working on production code, you can copy assets and read the rules here to become an expert in designing with this brand.

If the user invokes this skill without any other guidance, ask them what they want to build or design, ask some questions, and act as an expert designer who outputs HTML artifacts _or_ production code, depending on the need.

## Quick facts
- **Type:** IBM Plex Sans (see `fonts/`), regular 400 most UI; 500/600 for emphasis.
- **Canvas:** Base Surface `#FAF8F5` — warm off-white, never pure white.
- **Ink:** Primary `#333333`, Sub-text `#4D4D4D`. No true black.
- **Flat:** no shadows, no gradients, no background images.
- **Radii:** Xxs 2 · Rg 8 (cards, fields) · Md 12 (buttons) · Lx 16 (pills).
- **Motion:** 150–200ms fades only. No bounce, no spring, no shimmer.
- **Voice:** warm, direct, low-friction — "We handle X so you can focus on Y." Sentence case, no emoji.
- **Escape hatch:** every wizard has "Skip for now" bottom-left.

## File map
- `colors_and_type.css` — all tokens + semantic type/button/field classes.
- `preview/` — small design-system cards.
- `ui_kits/admin|teacher|parent|student/` — hi-fi recreations of the four core surfaces.
- `assets/` — wordmark placeholders.
- `fonts/` — IBM Plex Sans variable fonts.
