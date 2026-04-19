# Mintrix AI — Knowledge Base

This repo is the public knowledge base for **Mintrix AI**, a School Operating System. It is the source of truth for product, architecture, and engineering design — a living set of documents, not a codebase.

## What's in here

- **`Mintrix AI/`** — the Obsidian vault. This is the primary content: the "Architecture Bible." Start at [`MOC.md`](./Mintrix%20AI/MOC.md) (the Map of Content), which indexes the ~80 key documents across Foundations, Intelligence Topology, Agents, Academic Engine, Personas, Design, Governance, and Core Engines. Documents cross-reference each other with Obsidian wikilinks (`[[Document Name]]`), and every document ends with a `Parent Document: / Related: / Source:` footer.
- **`Design Documents/`** — product and UX design documents that accompany the vault.
- **`Design Assets/`** — visual assets referenced by the design docs.

## Opening as an Obsidian vault

To get the full linked-navigation, graph view, and backlink experience:

1. Install [Obsidian](https://obsidian.md/).
2. Open Obsidian → *Open folder as vault* → select the `Mintrix AI/` subfolder of this repo.
3. The vault's `.obsidian/` config is checked in, so core plugins (global search, graph, backlinks) and the enabled community plugin list are preloaded. Per-machine UI state (open tabs, window layout) is intentionally *not* committed.

You don't need Obsidian to read the vault — every file is plain Markdown and renders fine on GitHub.

## Reading order

If you're new to the system, read in this order:

1. `Mintrix AI/MOC.md` — the map of content.
2. `Mintrix AI/Core/Non-Negotiable Rules.md` — the invariants that constrain everything else.
3. `Mintrix AI/Core/Engines/Core Engines Overview.md` — the deep engineering reference guide.
4. `Mintrix AI/Core/Intelligence Topology.md` — how the Knowledge Graph, Temporal, and Behavioral engines cooperate.

## Conventions

- Wikilink targets match file base names exactly (case and spaces matter). Renaming a file breaks inbound links across the vault — use Obsidian's rename rather than plain `mv`.
- The canonical data pipeline is: **Actor → Activity → Event Bus → Context Enrichment → Policy Engine → Signal → Resolution**. New documents describing system behavior should fit this spine.
- Existing documents are terse, declarative, and structured (H2 sections, tables for contracts, bulleted invariants). New additions should match that register.
