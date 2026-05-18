# Setup Prompt — One-Shot Reader's Digest Build

Paste this into a fresh Claude Cowork chat. **Before pasting, make sure these MCPs are connected in Cowork settings → Connectors:**

- **PubMed** (required) — for clinical/biomedical citations with real PMIDs and DOIs
- **Google Drive** (required) — for the Sheet mirror
- **WebSearch** (required) — for industry/policy/news
- **Gmail** (optional but valuable) — for scanning newsletters in your inbox

---

## Prompt (paste verbatim)

Build me a Personal Reader's Digest in Claude Cowork using the `personal-readers-digest-builder` skill.

**Step 1 — Verify connectors.** Before starting anything, confirm these MCPs are connected:
- PubMed MCP
- Google Drive
- WebSearch
- Gmail (optional)

If any required MCP is missing, stop and tell me to connect them in Cowork settings.

**Step 2 — Interview me.** Ask me one question at a time:

1. What three to four reading pillars do I care about? (Give me examples to anchor my thinking. Each pillar will get its own slice of every daily digest.)
2. What's explicitly out of scope? (E.g., I might want academic literature in a separate knowledge base.)
3. What cadence do I want? (Default: daily 6 AM + monthly 1st-of-month review.)
4. Which Google account should host the Drive Sheet mirror?
5. Do I want Gmail newsletter scanning? If yes, which sender domains or newsletter names should you scan (e.g., "Healthcare Brew, STAT Health Tech, Politico Pulse")?
6. Do I want manual PDF ingestion for specialty journals?

**Step 3 — Build the system using the skill's templates.** Once I've answered, follow the SKILL.md workflow exactly. Specifically:

- Create the folder structure under my Active Work directory
- Seed `library.json` with 4-6 verified articles per pillar — use PubMed MCP for clinical (with real PMID + DOI), WebSearch for industry/policy (with specific article URLs, NEVER search-results URLs)
- Pre-star 2-3 articles per pillar to activate the compounding mechanism immediately
- Create the Google Sheet on my specified Drive account
- Build `knowledge-graph.html` and `cowork-companion.html` BY READING THE SKILL'S TEMPLATE FILES (knowledge-graph-template.html and cowork-companion-template.html) and substituting `LIBRARY_JSON_PLACEHOLDER` with my seed library. Do NOT improvise these HTMLs — the templates have specific bug fixes.
- Register the Cowork Live Artifact
- Register both scheduled tasks (daily 6 AM, monthly 1st)
- If Gmail is connected, add newsletter-scanning instructions to the daily scheduled task prompt

**Step 4 — Pre-flight checklist (must pass before declaring done).** Verify and report:
- [ ] All required MCPs connected
- [ ] The standalone 3D knowledge graph renders in a browser (open it and confirm nodes are visible)
- [ ] No URL in library.json contains "google.com/search"
- [ ] Every PubMed-sourced article has both pmid and doi
- [ ] Both scheduled tasks registered
- [ ] The Cowork Live Artifact registered

**Grounding rules — non-negotiable:**
- No fabricated citations, ever
- No `google.com/search` URLs as article URLs
- Summaries reflect only what the abstract or snippet supports
- Ship 3 real items rather than 5 with one fabrication

**Final report.** When done, give me:
- A link to the standalone knowledge-graph.html
- A link to the Google Sheet
- Confirmation that both scheduled tasks are registered
- The pre-flight checklist with each item confirmed or flagged
- Any open issues to address

---

## After setup — conversational customization

Once the system is built, iterate by chatting with Cowork:

- *"Add a fourth pillar for [topic]"*
- *"Make the knowledge graph darker with warmer colors and a slate background"*
- *"Change daily cadence to weekly Sundays"*
- *"Also pull from these RSS feeds: [URLs]"*
- *"Scan my Gmail inbox for newsletters from STAT, Healthcare Brew, and Politico Pulse"*
- *"Build a parallel JBJS knowledge base in a separate folder with monthly PDF ingestion"*

All conversational. No code edits.
