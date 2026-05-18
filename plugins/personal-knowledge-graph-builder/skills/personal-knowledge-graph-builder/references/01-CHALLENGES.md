# Challenges Encountered Building the Personal Knowledge Graphs

A rigorous, specific reflection on every failure mode I hit while building the first two Reader's Digest knowledge bases. Not theoretical risks — these all actually happened, were caught (mostly by the user), and had to be fixed.

Confidence on each: high (each is reproducible). Order is roughly by how badly they cost time and trust.

---

## 1. Hallucinated citations in the seed library

**What happened.** The first version of the Personal Reader's Digest shipped with 30 articles whose titles, URLs, and PMIDs were entirely fabricated. They looked plausible — *"Stanford Hospital Reports 40% Drop in Documentation Time After System-Wide Ambient AI Rollout"* — but the URLs went to Google search pages and the PMIDs didn't resolve. The user clicked through and called it out: *"a lot of the sources in the digest are not working or seem to be fake."*

**Why it happened.** I wrote a "seed library" prompt without grounding constraints. The model produced articles that sounded right because they matched the topic taxonomy, not because they corresponded to real publications. The CLAUDE.md in the workspace explicitly forbids fabricated citations, but I treated "demo seed data" as exempt. It isn't. A system that lies to you in the demo will lie to you in production.

**The fix.** Replaced the entire library via PubMed MCP (for clinical/biomedical articles, with real PMID + DOI captured via `get_article_metadata`) and WebSearch (for industry/policy articles, with real article URLs captured from search results — never search-results URLs or homepages). Then hardened the scheduled-task prompt with explicit verification tiers and the rule **"ship 3 real items rather than 5 with one fabrication."**

**The lesson.** *Grounding rules belong in every prompt the system uses, including the build-time prompts. There is no such thing as a "demo" that can be ungrounded.*

---

## 2. CDN version pinned to a version that doesn't exist

**What happened.** I pinned `3d-force-graph@1.74.0` for "stability" in the standalone HTML's CDN script tag. Version 1.74.0 doesn't exist on npm. The CDN returned 404, `ForceGraph3D` was never defined as a global, my `renderGraph()` function threw silently on the first line, the whole right rail also went blank (because the rendering calls were chained without try/catch), and the user saw an empty graph with no error message. Took two rounds of "still broken" feedback to diagnose.

**Why it happened.** I made up a plausible version number without verification, doubled down by pinning it in a "for safety" comment, and shipped it across multiple files. When I later tried to "fix" by switching to unpinned `https://unpkg.com/3d-force-graph`, that URL doesn't reliably serve the UMD bundle either (it may serve the ES module which doesn't expose globals).

**The fix.** Multi-CDN fallback loader with explicit `dist/3d-force-graph.min.js` UMD path, plus an always-visible status banner that tells the user exactly which CDN succeeded or failed. The pattern: try unpkg with explicit path, fall through to jsdelivr with explicit path, fall through to unpkg-unpinned as last resort, surface the failure visibly if all three fail.

**The lesson.** *Never pin to a version number without checking npm directly. Never trust an unpinned CDN URL to serve the bundle format you expect. Always have a visible failure indicator that's separate from the thing that's failing — otherwise silent failures cascade invisibly.*

---

## 3. Silent failure cascades in render orchestration

**What happened.** When the 3D library failed to load, `renderGraph()` threw on its first line. Because `switchTab('graph')` called `renderGraph()`, then `renderTagCloud()`, then `renderRecentStarred()` in sequence without try/catch, the exception killed the other two too. The user saw three blank components when only one had actually failed. Made the bug look bigger and harder to diagnose than it was.

**Why it happened.** I wrote orchestration code that assumed each render step would succeed. No try/catch isolation. When one threw, all subsequent calls in the same function never ran.

**The fix.** Every render call inside the tab-switch orchestrator now lives in its own try/catch with a `console.error` so failures are logged but don't propagate.

**The lesson.** *In an orchestrator that calls multiple subsystems, every call should be isolated. The cost of a try/catch wrapper is two lines; the cost of a cascading failure is half an hour of debugging.*

---

## 4. CSS grid items that collapse to zero height

**What happened.** I used CSS Grid for the graph tab layout (`#tab-graph.active { display: grid; grid-template-columns: 1fr 296px; }`). Without explicit `grid-template-rows: 1fr` and `height: 100%` on the container, the grid row defaulted to `auto` sizing based on content. The graph container's child `#graph` element was empty (waiting for three-forcegraph to populate it), so the row had zero height. Three.js then rendered into a 0×0 canvas — script ran fine, no errors, just an invisible scene.

**Why it happened.** I assumed grid would auto-fill the parent's height the way flexbox does. It doesn't. Grid rows default to content-based sizing unless told otherwise.

**The fix.** Added `grid-template-rows: 1fr; height: 100%; min-height: 0` to the grid container and `height: 100%; min-height: 0` to the canvas wrapper. The `min-height: 0` is critical for grid items that need to shrink.

**The lesson.** *Whenever a child component (especially canvas-based) doesn't show up, check the actual rendered dimensions in dev tools before assuming the script is broken. Layout bugs masquerade as logic bugs constantly.*

---

## 5. Sandbox APIs that fail silently

**What happened.** The "Open 3D graph" button in the Cowork sidebar artifact used `navigator.clipboard.writeText()` to copy the file path, then `window.open('file://...')` to open it in the browser. The Cowork iframe sandbox blocks both APIs — clipboard fails because there's no secure context with permission, `window.open(file://)` fails because the sandbox disallows file: URL navigation. Both fail without throwing, leaving the user with a button that does nothing and gives no feedback.

Separately, I used `computer://` URLs (Cowork's protocol for chat-rendered file links) thinking they'd work from inside an artifact iframe. They don't — `computer://` is intercepted at the chat-rendering layer, not at the OS-level URL handler, so from inside an iframe the OS sees an unknown protocol and shows a "couldn't open link" dialog.

**Why it happened.** I conflated "this protocol works in chat" with "this protocol works on the OS." I trusted that modern Clipboard API and `window.open` would either succeed or throw, when in fact sandboxed contexts often do neither.

**The fix.** Multi-layer fallback: (1) always copy via `document.execCommand('copy')` which works in sandboxes where modern Clipboard API doesn't, (2) attempt `window.open(file://)` as best-effort, (3) **show a visible readonly input field with the path that the user can always triple-click + ⌘C even if all JS fails**, (4) every click path produces a toast so failures are never silent.

**The lesson.** *Inside sandboxes, treat every browser API as potentially blocked. The most reliable UI element is a `<input readonly>` the user can manually select. JavaScript-driven actions need fallbacks and visible feedback for every code path.*

---

## 6. Template drift between live files and reusable packages

**What happened.** I fixed the CDN bug in the live `Personal Knowledge Base/visualizations/knowledge-graph.html`. The package template at `Techy Surgeon/Claude output/.../knowledge-graph-template.html` was a copy I'd made earlier — before the fix. When I later built the Academic Orthopedic KB from the package template, it inherited the broken CDN. User opened the new graph, broken again, had to diagnose from scratch.

**Why it happened.** I treated templates as "snapshot from a known-good state" rather than "the source of truth that the live files derive from." When I fixed the live file, the template silently went stale.

**The fix.** Updated the package template to match the live file. Going forward, fixes need to land in the template first (or both simultaneously) and the SKILL.md needs explicit instructions to read the template, not improvise.

**The lesson.** *Templates and live files drift. Either the template is the source (live files are built from it) or both must be updated together. There is no third option that doesn't cause this bug to recur.*

---

## 7. Drive MCP has no in-place file update

**What happened.** The Google Drive MCP available in this Cowork session has `create_file`, `read_file_content`, `download_file_content`, but no `update_file` endpoint. Every Sheet regeneration creates a *new* file with a new ID. The old Sheet doesn't get deleted automatically. After three or four regeneration cycles, the user's Drive has multiple stale Sheets with slightly-out-of-date data, and the artifact's hardcoded Sheet ID references whichever was current at build time.

**Why it happened.** Drive MCP design limitation, not my bug — but I didn't surface it clearly to the user upfront.

**The fix.** Every regeneration now logs the previous Sheet ID in `config.json` under `source_of_truth.previous_sheet_id_to_delete` so the user can clean up manually. Documented in the scheduled-task prompt that this is a known limitation.

**The lesson.** *When an MCP has a capability gap, document the gap as a user-facing constraint, not as a "we'll figure it out later" tech debt. The user needs to know the Sheet ID can change so they don't link to a stale one in an email or Substack.*

---

## 8. Cross-knowledge-base contamination risk

**What happened.** When the user uploaded 12 ABOS WLA PDFs and said "add to my digest," the natural interpretation was "add to the Personal Reader's Digest." But the user's own `config.json` had an `academic_separation` rule explicitly routing academic literature to a separate Academic Orthopedic KB. If I'd added the PDFs to the Personal RD, they would have polluted the weighted_concepts map (which was leaning into ambient-AI and bundled-payment topics) with trauma literature, ruining the compounding signal.

**Why it almost happened.** Defaulting to the most recent context (the Personal RD work) instead of checking the user's stated routing rules.

**The fix.** Created a new parallel knowledge base, ingested the PDFs there, kept the two compounding loops independent. Documented in CLAUDE.md for both folders that cross-pollination is explicitly forbidden.

**The lesson.** *When the user gives a directive that could land in two places, check their config for routing rules before defaulting. Multi-knowledge-base systems need explicit pillar exclusivity at every level (article → KB, KB → user mental model).*

---

## 9. The Sheet ID baked into template strings

**What happened.** The Cowork companion template hardcoded the Personal RD's Sheet ID in the "Sync" prompt text. When I built the Academic KB from the template, the new artifact's Sync button generated a prompt asking Cowork to update the *wrong Sheet*. Would have silently overwritten the Personal RD's data with academic mutations if the user had clicked Sync.

**Why it happened.** I substituted obvious values during the template copy (LIBRARY data, pillar names, brand mark) but missed the Sheet ID hardcoded in a JavaScript string inside the sync modal text.

**The fix.** Explicit `sed` replacement of the old Sheet ID with the new one in both HTMLs during the template-to-instance build. Going forward, Sheet IDs need to be configurable (read from config, not hardcoded).

**The lesson.** *Template substitution is incomplete until you've grepped for every value that could be wrong. A hardcoded ID in a JavaScript string is just as dangerous as a hardcoded ID in HTML.*

---

## 10. localStorage scope traps

**What happened.** localStorage is scoped to (origin, path). The standalone HTML at `file:///.../Personal Knowledge Base/visualizations/knowledge-graph.html` has a different localStorage than the Cowork sidebar artifact loaded from a different path. User mutations in one don't show up in the other. If the user moves or renames the file, all mutations vanish.

**Why it happened.** localStorage felt like "persistent storage" without me thinking through the scoping. It's persistent within (origin, path), not persistent globally.

**The fix.** Documented the scoping clearly in the architecture explainer. The "Sync to Sheet" flow is the only durable cross-context persistence — localStorage is for ephemeral in-session state, Sheet is for the canonical version. Made the Sync button more prominent (gold pill in header with pending-count indicator).

**The lesson.** *localStorage is a cache, not a database. If you want state to survive file moves, renames, or other contexts, you need a durable backend (Sheet, JSON file, Notion, etc.) and a sync mechanism.*

---

## 11. Pre-emptive optimization that broke working code

**What happened.** The CDN script tag worked correctly when I first wrote it as `<script src="https://unpkg.com/3d-force-graph"></script>`. I then "improved" it by adding version pinning, then by adding fallback URLs, then by switching to jsdelivr-first. Each "improvement" introduced a new failure mode. The original simple URL worked.

**Why it happened.** Engineering instinct ("pinning versions is more robust") overrode evidence ("the unpinned URL works fine"). Premature optimization is the root of much.

**The fix.** Reverted to the simplest URL that works, with proper diagnostics so the next "improvement" can be evaluated against actual failure modes.

**The lesson.** *Working code is the most precious resource in a project. Optimizations need to be justified by observed failures, not by theoretical robustness.*

---

## 12. Hidden state in browser cache

**What happened.** Multiple times during debugging, the user reported "still broken" even after I'd shipped a fix. Browser had cached the old HTML and was serving it from cache. Hard refresh (⌘⇧R) wasn't always intuitive to suggest.

**Why it happened.** Standalone HTML opened via `file://` doesn't have cache-busting query strings or cache-control headers. The browser caches aggressively.

**The fix.** Started instructing the user to hard-refresh after every fix. Going forward, the build process could append a `?v=timestamp` query string to the HTML's title or other internal references to invalidate cache.

**The lesson.** *During debugging, the user's first action after "did you reload" should be "hard reload that bypasses cache." Build this into the debugging checklist.*

---

## Meta-lesson: visibility is a feature

The single biggest improvement across all these failures was adding a **visible status banner at the top of the graph container** that always shows what state the script load is in. Before the banner, every failure looked identical (a blank graph) and required the user to dig into dev tools. After the banner, the failure mode tells you exactly which layer is failing — CDN unreachable, library loaded but global undefined, library loaded but render errored, etc.

Build the UI to expose its own internal state. The cost is a few CSS rules; the payoff is every future bug being diagnosable in under a minute.

---

_Drafted 2026-05-17, based on the actual build session for two Reader's Digest knowledge bases._
