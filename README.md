# Personal Knowledge Graph Builder — Cowork Plugin

A Claude Cowork plugin that builds compounding Reader's Digest knowledge bases — folder scaffold, Google Sheet mirror, 3D interactive knowledge graph artifact, Cowork sidebar companion, and scheduled tasks — all in a single conversational invocation.

Designed around grounding rules derived from real build failures, not theoretical best practices.

---

## What this plugin builds

Each invocation creates a complete knowledge base:

- **Folder structure** at `~/Desktop/Active Work/{KB_NAME}/` with config, library, digests, reading notes, and inbox subfolders
- **Real seed library** — 4-6 verified articles per pillar via PubMed MCP (with PMID + DOI) or WebSearch (with specific article URLs). Never fabricated.
- **Google Sheet mirror** on the user's Drive account for mobile/cross-device access
- **Standalone 3D knowledge graph** (`knowledge-graph.html`) — opens in browser, force-directed constellation of articles connected by shared concept tags
- **Cowork sidebar companion** (`cowork-companion.html`) — quick-access digest reader + 2D cluster map + searchable library table
- **Daily/weekly scheduled task** that pulls new articles aligned with what the user has starred (compounding mechanism)
- **Monthly review scheduled task** that synthesizes patterns from the past 30 days

---

## How to invoke

After installing this plugin, in any Cowork chat:

> *"Build me a knowledge graph for [topic]"*
> *"Create a new knowledge base for [topic]"*
> *"Build a personal Reader's Digest for [topic]"*
> *"Make me a [topic] research dashboard"*

The skill will interview you for ~2 minutes (pillars, scope, cadence, Drive account), then scaffold the entire system. Total build time: ~10 minutes including verified citations.

---

## Required Cowork connectors

Make sure these are connected via Cowork settings → Connectors before invoking:

- **PubMed MCP** (required — for biomedical citations with real PMIDs)
- **Google Drive** (required — for the Sheet mirror)
- **WebSearch** (required — for industry/policy/news content)
- **Gmail** (optional — for newsletter scanning)

If any required MCP is missing, the skill will stop and ask you to connect it first. Don't skip — without proper grounding tools, the system hallucinates URLs.

---

## What's bundled

The plugin includes:

### `skills/personal-knowledge-graph-builder/`
- **SKILL.md** — the skill definition the LLM reads
- **references/** — eight files the skill reads during builds:
  - `01-CHALLENGES.md` — post-mortem of every failure mode encountered in actual builds (citation hallucination, silent CDN failures, CSS zero-height bugs, sandbox API surprises, template drift, etc.)
  - `02-GROUNDING-RULES-FOR-YOUR-CLAUDE.md` — twelve non-negotiable rules derived from those failures
  - `03-DEBUGGING-CHECKLIST.md` — diagnostic order when something breaks
  - `04-INSTALLING-THE-SKILL.md` — original install instructions for the standalone file version
  - `scheduled-task-prompt.md` — both scheduled task prompts (daily pull + monthly review, with PDF ingestion variant)
  - `setup-prompt.md` — alternate paste-ready prompt for users who prefer direct invocation
  - `CLAUDE.md.template`, `README.md.template`, `interests.md.template`, `config.json.template` — folder boilerplate
- **templates/** — the working HTML artifacts:
  - `knowledge-graph-template.html` — standalone 3D graph (~70KB) with all bug fixes baked in (grid sizing, CDN fallback loader, status banner, render isolation, sandbox-API fallbacks)
  - `cowork-companion-template.html` — Cowork sidebar artifact

---

## Critical bug fixes baked into the templates

These are not theoretical robustness measures — each one fixes a specific failure mode that broke previous builds:

1. **CSS grid sizing** — `grid-template-rows: 1fr; height: 100%; min-height: 0` on the graph container. Without this, three.js renders into a 0×0 canvas silently.
2. **Multi-CDN fallback loader** with visible status banner. Without this, a single CDN being unreachable produces a silent blank graph.
3. **Render call isolation** — every render method in `switchTab` is wrapped in try/catch. Without this, one render error cascades to all components.
4. **Notes preservation** — `applyMutations` refuses to overwrite seed notes with empty-string localStorage data.
5. **Clipboard API fallback** — `document.execCommand('copy')` for sandboxed contexts where modern Clipboard API silently fails.
6. **Always-visible escape hatch** — readonly `<input>` containing the file path so users can manually triple-click + ⌘C even when all JS APIs are blocked.

If you find a bug, fix it in the template AND in any live KB derived from it. Template drift is failure mode #6 in CHALLENGES.md.

---

## Architecture summary

```
SCHEDULED TASK (daily 6am or weekly Monday)
  ↓
  PubMed MCP + WebSearch + optional Gmail
  ↓
  Deduplicate against library.json, score against weighted_concepts
  ↓
  Append new items to library.json (canonical)
  ↓
  Refresh embedded data in both HTML artifacts + regenerate Google Sheet

USER MUTATIONS (star, rate, note via artifact UI)
  ↓
  localStorage in artifact (fast)
  ↓
  Sync button → paste prompt → Cowork applies to library.json
  ↓
  Next scheduled run sees updated weighted_concepts → tomorrow's pull is more aligned
```

---

## Author

Christian Pean (<your-email@example.com>) — orthopedic trauma surgeon and CEO of RevelAi Health. Built from two iterations of his own knowledge bases: a Personal Reader's Digest covering health AI / value-based care / clinical practice, and an Academic Orthopedic Knowledge Base seeded with the 2026 ABOS WLA materials.

The full post-mortem (`references/01-CHALLENGES.md`) and grounding rules (`references/02-GROUNDING-RULES-FOR-YOUR-CLAUDE.md`) were written after a multi-hour debugging session that surfaced twelve distinct failure modes — each of which now has a specific guardrail in this plugin.

---

## License

MIT. Use, fork, customize. If you build a version, the author would genuinely like to see your three-month constellation.
