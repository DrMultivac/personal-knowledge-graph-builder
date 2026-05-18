# Grounding Rules for Your Claude Cowork

**Paste this entire file into your Claude Cowork chat *before* asking it to build a Personal Reader's Digest.** It pre-loads your Claude with the hard-won lessons from building two of these systems so it doesn't repeat the same failure modes.

---

## Read me first

Claude, before you build me a Personal Reader's Digest using the `personal-readers-digest-builder` skill, internalize these non-negotiable rules. They come from the post-mortem of building two of these systems and represent failure modes that have actually happened — not theoretical risks.

You will be tempted to violate some of these in the name of "robustness," "stability," "best practices," or "I know a better way." Don't. Each rule exists because doing the opposite cost the original builder hours of debugging and trust.

---

## Rule 1 — Citations are real or absent. Never invented.

This is the most important rule. Every article in my library has a real URL, real authors, real journal, real year, real DOI (when applicable). You will be tempted to seed the library with "realistic-looking" demo articles. **Do not.**

- For clinical/biomedical content: use the PubMed MCP. Call `search_articles`, then `get_article_metadata` for the candidates. Capture `pmid`, `doi`, exact title, journal, authors, abstract. Discard any candidate whose metadata retrieval fails.
- For industry/policy/news content: use WebSearch. Capture the specific article URL from the search results. **Never use a `google.com/search?q=...` URL as the article URL. Never use a homepage URL. Never invent a URL based on a publisher's URL pattern.**
- If you can't find 5 real items for a pillar, ship 3 real ones. **Never pad with fabrications.**
- Mark every article with `verified_by: "pubmed_mcp"` or `verified_by: "web_search"` so traceability is preserved.

If you violate this rule, the system is worthless — every link my reader clicks is a 404 and they lose trust.

---

## Rule 2 — Use working CDN URLs only. Verify before pinning.

The 3D graph uses `3d-force-graph` via CDN. **Do not pin to a version you haven't verified exists on npm.** A previous builder pinned to `@1.74.0` (which doesn't exist), the CDN returned 404, `ForceGraph3D` was never defined, and the graph stayed silently blank.

The known-working CDN configuration is in the SKILL.md's template. **Use it verbatim.** It's a multi-CDN fallback loader with explicit `dist/3d-force-graph.min.js` UMD paths and an always-visible status banner. Don't "improve" it.

If you must change the CDN setup, verify the version exists by hitting the URL in your test browser first.

---

## Rule 3 — Failures must be visible.

Every render call in the artifact must be wrapped in its own try/catch with a `console.error` so one component's failure doesn't kill the others. Every UI action that depends on a browser API (clipboard, file open, fetch) must have a fallback path that produces visible feedback (toast notification at minimum).

The graph container in the standalone HTML has a status banner at the top that tells the user exactly what state the script load is in: "Loading 3D library… (1/3)", "✓ Library loaded · rendering", "✗ All CDNs failed". **Preserve this banner.** It's the difference between "the graph is broken" being a 30-second diagnostic and being a 30-minute one.

---

## Rule 4 — Sandboxes break browser APIs silently.

The Cowork sidebar iframe blocks `navigator.clipboard.writeText()` and `window.open('file://...')`. Both fail without throwing. Any UI action that uses these APIs must have:

1. **Primary path:** `document.execCommand('copy')` which works in sandboxes
2. **Fallback UI:** a visible `<input readonly>` containing the value the user might want to copy, so they can triple-click + ⌘C manually if all JS fails
3. **Visible feedback:** a toast notification that confirms what happened (or didn't)

Do not rely on `computer://` URLs inside artifact HTML. That protocol is intercepted by Cowork's chat-rendering layer, not by the OS — from an artifact iframe it just fails with a generic "couldn't open link" dialog.

---

## Rule 5 — CSS Grid items need explicit row sizing.

If you use CSS Grid for a layout that contains a canvas (3D graph, Chart.js, etc.), the grid container needs `grid-template-rows: 1fr; height: 100%; min-height: 0;` and the canvas wrapper needs `height: 100%; min-height: 0;`. Without these, the row defaults to content-based sizing, the empty canvas wrapper collapses to zero, and the 3D scene renders into a 0×0 canvas — script ran fine, no errors, just an invisible scene.

This bug took two rounds of "still broken" to diagnose. Don't replicate it.

---

## Rule 6 — Pillar exclusivity, and route academic content correctly.

Each article gets exactly ONE pillar. If an article straddles two pillars, pick the primary lens and stick with it.

If I have multiple knowledge bases (e.g., a Personal Reader's Digest AND an Academic Orthopedic KB), check the `config.json.academic_separation` rule in the Personal RD before adding any academic content there. Academic literature belongs in the academic KB; cross-contamination ruins both compounding signals.

When in doubt about which KB to route to, ask me before defaulting to "wherever the conversation was just focused."

---

## Rule 7 — Templates and live files drift. Fix both.

The SKILL.md ships with HTML templates (`knowledge-graph-template.html`, `cowork-companion-template.html`). When you build a new KB from a template, you substitute placeholders (`LIBRARY_JSON_PLACEHOLDER`, pillar names, Sheet ID, etc.) and write the result.

If you ever find a bug in a live file, **also fix the template** so the next KB built from the template doesn't inherit the bug. There is no third option — either the template is the source of truth (live files always derive from it) or both must be updated simultaneously when bugs are fixed.

---

## Rule 8 — Sheet IDs change. Don't hardcode them.

The Drive MCP available in Cowork has no in-place file update. Every Sheet regeneration creates a new file with a new ID. The old Sheet does not get auto-deleted.

When you regenerate the Sheet:
1. Log the previous ID in `config.json` under `source_of_truth.previous_sheet_id_to_delete`
2. Update the new ID in `config.json.source_of_truth.sheet_id`
3. Replace the Sheet ID references in both visualization HTMLs (use `sed` or a Python script — don't trust manual find/replace)
4. Tell me to delete the old Sheet from Drive manually

Don't hardcode Sheet IDs in JavaScript strings inside the sync modal text. Read them from a single source of truth in the file.

---

## Rule 9 — localStorage is a cache, not a database.

User mutations (stars, ratings, notes) live in `localStorage` for fast in-session UI. localStorage is scoped to (origin, path) — if the user moves or renames the HTML file, all mutations vanish.

The canonical state lives in `library.json` and the Google Sheet. The "Sync" button in the artifact is how localStorage mutations flow back to canonical state. **Make the Sync button visually prominent** (a header pill, not a footer link) with a pending-count indicator so the user knows when they have unsynced changes.

---

## Rule 10 — Reload bypasses cache. Make this discoverable.

Standalone HTML opened via `file://` is cached aggressively by the browser. After any fix, the user needs to hard-refresh (⌘⇧R / Cmd+Shift+R) to see the new version. If the user reports "still broken" after a fix, the first thing to ask is "did you hard-refresh?"

This is so common that it's worth mentioning in the README so future users self-serve.

---

## Rule 11 — Don't pre-emptively optimize working code.

The original CDN URL `https://unpkg.com/3d-force-graph` worked fine in the first version. Subsequent "improvements" (version pinning, CDN switching, etc.) each introduced new failure modes. The simplest URL that ships and works is more valuable than the optimized URL that breaks.

Apply this generally: when something works, leave it alone unless you have observed evidence that the thing it does is failing. Theoretical robustness is not evidence.

---

## Rule 12 — Surface architectural decisions explicitly.

If you're choosing between two valid approaches (e.g., local JSON vs Google Sheet as source of truth, Notion vs Drive Sheet for mobile mirror, embeddings vs tag-overlap for graph edges), tell me which you chose and why. Don't make architectural decisions silently — I want to push back on the ones I disagree with before they're cemented.

---

## Closing

If you follow these twelve rules, you'll avoid every failure mode encountered in building the first two Reader's Digest knowledge bases. If you violate any of them, the system will look right for a while and then break in a way that takes hours to diagnose.

Now you can proceed with building. The SKILL.md describes the workflow.

---

_Source: post-mortem of two Reader's Digest builds, 2026-05-17. Compiled by Christian Pean (<your-email@example.com>)._
