# Debugging Checklist — When Your Reader's Digest Breaks

One-page diagnostic. When the system isn't working, run this top-to-bottom.

---

## ▢ Step 1 — Hard refresh the browser

⌘⇧R (Mac) or Ctrl+Shift+R (Windows). Standalone HTML caches aggressively. **Try this first every time** — solves about a third of "still broken" complaints.

## ▢ Step 2 — Read the status banner in the graph view

The standalone knowledge graph has a status banner at the top that tells you exactly what the 3D library load is doing. The message tells you which layer is failing:

| Banner says | What's wrong | Fix |
|---|---|---|
| ⏳ Loading 3D library… (1/3, 2/3, 3/3) | Still loading, wait a few seconds | Patience |
| ✓ Library loaded · rendering graph… | Working — the graph should appear in 1-2 seconds | If no graph appears, see Step 4 |
| ✗ All CDNs failed | Your network blocks unpkg.com AND jsdelivr.net | Switch to a different network (home WiFi → hotspot), or ask Claude to inline the library |
| ✗ Timed out after 8s | Library loaded but didn't define `ForceGraph3D` global | Version compatibility issue — ask Claude to switch CDN libraries |
| (no banner visible at all) | Page failed before script ran | See Step 3 |

## ▢ Step 3 — Open the browser dev console

Right-click anywhere → Inspect → Console tab. Look for:

- Red error messages → tells you which line failed
- `[3D graph]` log lines → tells you which CDN URL succeeded/failed
- Empty console → JavaScript may not be running; check the HTML loaded

Take a screenshot of the console output and paste it into Cowork chat.

## ▢ Step 4 — If the graph banner says "rendering" but no graph appears

The 3D library loaded but the graph isn't drawing. Most likely causes:

1. **Container has zero height** (the CSS Grid bug). Open dev tools → Elements → click `#graph` → check Computed → Layout. If width or height is 0, the parent's grid sizing is wrong. Ask Claude to "fix the graph container height — should be 100% with explicit grid-template-rows."

2. **No nodes in the data**. Open Console, run `JSON.parse(localStorage.getItem('prd_mutations_v2'))`. If your `library.json` has no articles, the graph will be empty. Re-check that the EMBEDDED_LIBRARY object in the HTML has the articles.

3. **All nodes filtered out**. Are you on a pillar filter that has no matching articles? Click "All" in the pillar bar.

## ▢ Step 5 — If the Cowork sidebar artifact buttons don't work

The "Open 3D graph" and "Copy file path" buttons depend on browser APIs that the Cowork iframe sandbox blocks. Symptoms:

- Click button, nothing happens → sandbox blocked the action
- Click button, get error dialog about "Link couldn't be opened" → using wrong protocol

The fallback is always visible: triple-click the path field, then ⌘C. The path is also shown in the dark CTA at the bottom of the Digest tab.

## ▢ Step 6 — If Sync doesn't update the Google Sheet

The Drive MCP has no in-place update endpoint. When you "Sync," a new Sheet is created with a new ID. Old Sheet stays in your Drive. Check:

1. Open `~/Desktop/Active Work/Personal Knowledge Base/config.json` — the current Sheet ID is at `source_of_truth.sheet_id`. The previous ID (the one to delete from Drive) is at `source_of_truth.previous_sheet_id_to_delete`.
2. If the artifact's "Sheet" button opens the wrong Sheet, the Sheet ID hardcoded in the HTML has drifted. Ask Claude to "update the Sheet ID references in both visualization HTMLs to the current value from config.json."

## ▢ Step 7 — If new articles aren't appearing in the daily digest

The scheduled task is your morning pull. Check:

1. Is the task still registered? Ask Cowork "list my scheduled tasks."
2. Did it run today? Each task should produce a notification when it completes.
3. Was Cowork closed when the task was scheduled to fire? Scheduled tasks run on next launch if the app was closed at firing time.
4. Are your interests in `interests.md` still aligned with what you want? If you've edited the file, the task reads new prose each run.

## ▢ Step 8 — If the compounding loop isn't compounding

Symptoms: you've starred things but tomorrow's digest doesn't seem to reflect them.

1. Did you click "Sync" after starring? The Sync button is the bridge from localStorage to the canonical `library.json` that the scheduled task reads.
2. Open `library.json` and check the `weighted_concepts` map. Are the weights you expect actually present? If not, your stars never propagated.
3. Check the scheduled task prompt — does it score candidates against `weighted_concepts`? It should be in the scoring formula.

## ▢ Step 9 — If two knowledge bases are bleeding into each other

You have a Personal RD and an Academic Ortho KB (or any two parallel systems). If academic content is showing up in your industry digest:

1. Check the pillar field of the offending article in `library.json`.
2. Check `config.json.academic_separation.rule` in the Personal RD — it should explicitly route academic content out.
3. The scheduled task prompt should refuse academic candidates.

## ▢ Step 10 — When in doubt, ask Claude in Cowork

Open Cowork chat and paste:

```
The knowledge graph in [Personal Reader's Digest | Academic Orthopedic KB] is broken. The status banner says: [paste exact text]. The browser console shows: [paste any [3D graph] log lines]. The grid filter is [all | techy-surgeon | etc]. Diagnose and fix.
```

This gives Claude enough information to diagnose without playing 20 questions.

---

_When the system is working, you should not need this checklist. When it isn't, this is the diagnostic order in which to check things — top to bottom, fastest wins first._
