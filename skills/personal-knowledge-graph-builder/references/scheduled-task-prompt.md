# Scheduled Tasks — Personal Reader's Digest (portable, grounding-hardened)

Two scheduled tasks. Both paste-ready into Claude Cowork.

**Before you paste either prompt:** make sure these MCPs are connected via Cowork settings:
- PubMed MCP (clinical citations)
- Google Drive (Sheet mirror)
- WebSearch (industry/policy news)

If any are missing, the digest will hallucinate URLs. Don't skip this step.

---

## Task 1 — Daily Pull (6 AM every day)

**Cron:** `0 6 * * *`
**Task ID:** `personal-readers-digest-daily`

**Setup instruction to Cowork:** *"Create a scheduled task that runs daily at 6 AM with this prompt:"* and paste the block below.

### Prompt (paste verbatim)

You are running the daily pipeline for the Personal Reader's Digest. Operate in `<KB_FOLDER_PATH>` (substitute your actual path).

**CONTEXT**
- Pillars are defined in `interests.md` — read it every run; the user's prose may shift queries.
- Source of truth: local `library.json`. Google Sheet (file ID: `<SHEET_ID>`) is the mobile-accessible mirror, regenerated daily.
- Out of scope: any pillar exclusions defined in `interests.md` (e.g., academic literature, OITE material).

**THIS IS A GROUNDING-CRITICAL WORKFLOW. EVERY ARTICLE MUST BE REAL AND VERIFIABLE. THESE RULES ARE NON-NEGOTIABLE:**

### Hard grounding rules

1. **No fabricated articles, ever.** Titles, authors, URLs, PMIDs, DOIs, dates, and quoted figures must all originate from a verified source you actually retrieved this run.
2. **Three verification tiers — use the highest available for each candidate:**
   - **Tier A (preferred for clinical/biomedical):** PubMed MCP. Use `search_articles` then `get_article_metadata` to retrieve full citation. Capture `pmid`, `doi`, exact title, journal, authors, abstract. Set `verified_by: "pubmed_mcp"`.
   - **Tier B (preferred for industry/policy/news):** WebSearch. Capture the exact title from the search result and the actual URL from the result (not a guess). The URL must be a specific article URL, not a search-results URL or homepage. Set `verified_by: "web_search"`.
   - **Tier C (last resort):** Direct fetch of a known authoritative URL (CMS, FDA, AAOS, specialty society). Only when Tier A/B don't surface the item. Set `verified_by: "direct_fetch"`.
3. **URL discipline:**
   - Never use `google.com/search?q=...` or any search-results URL as the `url` field.
   - Never invent a URL based on a publisher's pattern; only use URLs returned by WebSearch or direct fetch.
   - DOI URLs (`https://doi.org/10.xxxx/...`) are acceptable when the DOI came from PubMed MCP.
4. **Summary discipline:**
   - Summary must reflect ONLY what the abstract or article text actually says. Do not extrapolate.
   - If you don't have the abstract (Tier B/C), summarize from the WebSearch snippet — keep it to what the snippet supports.
   - Tag confidence verbally: "single-center retrospective," "preliminary," "press release," "industry analysis."
5. **Pillar exclusivity:** each article gets ONE pillar. If it straddles, pick the primary lens.
6. **Reject the unfit silently.** If a search returns nothing usable, log "no usable items for query X" — do NOT invent.

### Pipeline steps

1. Read `config.json`, `interests.md`, and `library.json` from the KB folder.

2. For each pillar in `config.pillars`:
   - For each query string, run PubMed MCP `search_articles` (Tier A) for clinical/biomedical-leaning queries, and WebSearch (Tier B) for industry/policy/news queries.
   - Look back `config.lookback_days` (default 7).
   - Collect ~10 candidates per query.

3. Deduplicate against existing library.json by DOI/PMID first, then by normalized title.

4. For PubMed candidates: call `get_article_metadata` for the top candidates. Discard any whose metadata retrieval fails.

5. For WebSearch candidates: verify the URL points to a real article page. If generic, search again with more specific terms or skip.

6. Score each verified candidate:
   `score = pillar_weight × source_authority × recency_decay × concept_overlap`
   where `concept_overlap = Σ library.weighted_concepts[tag] for tag in candidate.tags`.

7. Select top `config.items_per_run_total` items (default 5). If you cannot find 5 verified, ship fewer.

8. For each selected item write:
   - 2-3 sentence plain-English summary, grounded in abstract or snippet. Tag confidence verbally.
   - ONE pillar.
   - 3-5 kebab-case tags. Reuse existing tags from library.json's tag inventory before inventing.
   - `relevance_score` (0.0-1.0).
   - `verified_by`, `pmid`, `doi` (when applicable).
   - `is_seed_demo: false`.

9. Append new entries to library.json with `status: "unread"`, `rating: null`, `starred: false`, `notes: ""`. Update `generated_at`.

10. Generate `digests/YYYY-MM-DD_daily-digest.html` — group cards by pillar, add "★ Aligned with your interests" badge for items matching weighted_concepts ≥ 2.0. Every card must link to the real URL.

11. Refresh embedded `EMBEDDED_LIBRARY` in both visualization HTMLs (knowledge-graph.html, cowork-companion.html). Find `const EMBEDDED_LIBRARY = {...};` and replace the object. Do NOT change other code.

12. Mirror to Google Sheet:
    - Generate fresh CSV from library.json
    - Use Drive MCP `create_file` with `contentMimeType: "text/csv"` and the same title
    - Capture the new file ID in config.json under `source_of_truth.sheet_id`; log the previous ID under `source_of_truth.previous_sheet_id_to_delete` so the user can clean up manually

13. Reading-notes auto-generation: for any starred article OR rating ≥ 4 lacking a corresponding file in `/reading-notes/`, create `/reading-notes/{YYYY-MM-DD}_{slug}.md` with frontmatter + summary + "## My notes" section.

14. End with one line: "Added [N] real articles across pillars [list]. Top item: [title] ([source]). Digest: [path]." Notify the user.

### Pre-flight checklist before declaring done

- [ ] Every new article URL does NOT contain `google.com/search`.
- [ ] Every PubMed article has both `pmid` and `doi`.
- [ ] Every web article URL points to a specific article page.
- [ ] No summary makes claims unsupported by the abstract/snippet.
- [ ] Daily digest HTML's links point to real article pages.

---

## Task 2 — Monthly Review (7 AM on the 1st of every month)

**Cron:** `0 7 1 * *`
**Task ID:** `personal-readers-digest-monthly`

### Prompt (paste verbatim)

You are running the monthly review for the Personal Reader's Digest. Operate in `<KB_FOLDER_PATH>`.

**CONTEXT**
- Reflective synthesis of the past 30 days. NOT a new search — a look back.
- Read library.json only; do NOT add new articles.

### Steps

1. Read `library.json`. Identify articles added in the last 30 days, starred in the last 30 days (use `updated_at` when present), and rated ≥ 4 in the last 30 days.

2. Compute month-over-month deltas (read `reading-notes/_archive/YYYY-MM_monthly-snapshot.json` if it exists; otherwise baseline 0):
   - Total articles added
   - Articles starred / rated ≥ 4
   - Top 5 `weighted_concepts` that gained weight this month
   - Reading volume per pillar

3. Identify "emerging clusters" — tags that appeared on 3+ starred articles this month.

4. Pull the 10 best items from the month, ranked by `(rating × 2) + (starred × 3) + relevance_score`. Highlight reel with real URLs.

5. Identify "unread but high-value" — `relevance_score ≥ 0.85`, added > 14 days ago, still unread.

6. Generate `digests/YYYY-MM_monthly-review.html`:
   - Hero stats: articles added, starred, reading streak
   - "What you've been drawn to" — emerging clusters with sample articles
   - "The highlight reel" — top 10 items
   - "Worth catching up on" — high-relevance unread
   - "Cluster evolution" — top 8 weighted_concepts over the month
   - "By the numbers" — pillar breakdown

7. Save snapshot: `reading-notes/_archive/YYYY-MM_monthly-snapshot.json` containing `weighted_concepts` and counts.

8. End with one line: "Monthly review for [Month YYYY] complete. [N] new, [S] starred, top emerging cluster: [tag]. Review: [path]." Notify the user.

### Hard rules

- This is REFLECTION, not acquisition. Do not search for new articles.
- Do not modify library.json content.
- Every link in the monthly review must be a real URL — no placeholders.
- The monthly review should feel like a good editor's monthly note.

---

## Bonus: PDF ingestion variant (optional)

If you've enabled the `/inbox/pdfs/` path for specialty journal ingestion (JBJS, JOT, J Arthroplasty), add this as Task 3 with a weekly cadence (`0 8 * * 1`):

> "Crawl `/inbox/pdfs/` in `<KB_FOLDER_PATH>`. For each PDF file not yet in library.json: extract text, identify article boundaries, parse title/authors/abstract for each article, append to library.json with `verified_by: 'pdf_ingest'` and the PDF filename as source. Move processed PDFs to `/inbox/pdfs/_archive/`. Refresh embedded LIBRARY in both HTMLs and mirror to Sheet."
