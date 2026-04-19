# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not a codebase** — it is an **Obsidian vault** (`.obsidian/` at the root) that serves as the "Architecture Bible" for **Mintrix AI**, a School Operating System. Every file is Markdown. There are no build, lint, or test commands; changes are authored and linked, not compiled.

The vault is the source of truth for product, architecture, and engineering design. Code will be written elsewhere against these specifications; edits here shape that future code.

## Navigating the vault

- **`MOC.md` (Map of Content)** is the canonical index. Start here to orient before searching broadly — it lists the ~80 key documents grouped into 8 sections (Foundations, Intelligence Topology, Agents, Academic Engine, Personas, Design, Governance, Core Engines).
- **Wikilinks** (`[[Document Name]]`) are the primary navigation. The link target matches the file's base name exactly (case and spaces), so renaming a file breaks inbound links across the vault — use Obsidian's rename (or update all occurrences) rather than plain `mv`.
- **`Core/Engines/`** holds the deep engineering reference. **`Core/Engines/Core Engines Overview.md`** is the required reading guide and **`Engineering Standards & Testing Doctrine.md`** defines per-engine test coverage minimums and invariants.
- Files in root-level folders (`Agents/`, `Concepts/`, `Personas/`, etc.) are domain documents. `Personas/Operational/` and `Core/Engines/` are the only nested subfolders.

## Authoritative sources

Two PDFs in the parent directory (`/Users/hitensaxena/`) are the locked design source:
- `Mintrix_Design_Locked_Blueprint_v3-1.pdf`
- `Mintrix_System_Design_Document_v2-3.pdf`

Most documents cite one of these (or an older predecessor) in their `Source:` footer. When a vault document conflicts with these PDFs, the PDFs win — flag the divergence rather than silently "correcting" the doc.

## Document conventions

Every document ends with a footer block separated by `---`:

```
---
Parent Document: [[MOC]]
Related: [[Other Doc]], [[Another Doc]]
Source: `Some_PDF_Name.pdf`
```

Preserve this footer when editing. When creating a new document, include it — at minimum `Parent Document:` and `Source:`. The `MOC.md` index should be updated to reference genuinely new concept pages; don't add index entries for scratch notes.

## Load-bearing constraints

These are invariants that constrain what any new engineering or product content can say. If you're asked to add or change anything that touches the backend or data pipeline, check these first:

- **`Core/Non-Negotiable Rules.md`** — the short list (single write point via `ActivityEngine.submit()`, every entity scoped by `school_id` with RLS, AI agents have zero write access, soft-delete only, AI outputs must be labeled).
- **`Core/Engines/Engineering Standards & Testing Doctrine.md`** — the engine-level invariants (PostgreSQL write ordering before Redis, Policy Engine makes no network calls, notification dispatch logged before retry, queue drain priority, etc.) and minimum test-coverage targets per engine.

The canonical data pipeline is: **Actor → Activity → Event Bus → Context Enrichment → Policy Engine → Signal → Resolution**. New documents describing system behavior should fit this spine rather than introducing parallel flows.

The three cooperating intelligence engines are **Knowledge Graph**, **Temporal**, and **Behavioral** — see `Core/Intelligence Topology.md`. Agent documents live in `Agents/` and coordinate via the **Orchestrator Agent**; they do not talk to each other directly.

## Tone and style

The existing documents are terse, declarative, and structured (H2 sections, tables for contracts, bulleted invariants). Match that register — no marketing voice, no hedging, no restating the vision unless the document is specifically about vision. Pseudo-TypeScript is acceptable for engine specs; real code is not the goal of this vault.
