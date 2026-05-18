# Installing Your Personal Knowledge Graph Builder Skill

The `SKILL.md` in this folder is your personalized version. Once installed in your Cowork skills directory, you can invoke it with simple triggers like *"build me a knowledge graph for [topic]"* and your Claude will follow the validated workflow with your defaults baked in.

There are two install paths — choose based on how formal you want it to be.

---

## Path 1 (simplest, recommended) — Personal skill file

**One-time setup:**

1. Find your Cowork personal-skills directory. On macOS this is typically:
   ```
   ~/Library/Application Support/Claude/skills/
   ```
   If that doesn't exist, create it. (Some installations put it under `/var/folders/.../claude-hostloop-plugins/.../skills/` — search for the existing `anthropic-skills:` files to find your local skills root.)

2. Create a subfolder for this skill:
   ```bash
   mkdir -p ~/Library/Application\ Support/Claude/skills/personal-knowledge-graph-builder
   ```

3. Copy this folder's SKILL.md into it:
   ```bash
   cp ~/Desktop/Active\ Work/Personal\ Knowledge\ Graphs/SKILL.md \
      ~/Library/Application\ Support/Claude/skills/personal-knowledge-graph-builder/SKILL.md
   ```

4. Restart Cowork. The skill should appear in the skills list.

**Test it:** open a fresh Cowork chat and say *"build me a knowledge graph for [some topic]"*. Claude should invoke the skill, ask the interview questions, and follow the validated workflow.

---

## Path 2 (most robust) — Build it as a proper Cowork plugin

If you want it versioned, shareable, and updatable through a marketplace, install it as a plugin. Cowork has a built-in skill that walks through plugin creation.

In a fresh Cowork chat, paste:

```
Use the cowork-plugin-management:create-cowork-plugin skill to create a new plugin called "personal-knowledge-graph-builder" containing the SKILL.md and accompanying files from <workspace-root>/Personal Knowledge Graphs/. Include:

- SKILL.md (the personalized skill)
- 01-CHALLENGES.md (post-mortem reference)
- 02-GROUNDING-RULES-FOR-YOUR-CLAUDE.md (the grounding rules)
- 03-DEBUGGING-CHECKLIST.md (diagnostic checklist)
- Templates from /Active Work/Techy Surgeon/Claude output/2026-05-17_1730_personal-readers-digest-package/:
  - knowledge-graph-template.html
  - cowork-companion-template.html
  - scheduled-task-prompt.md
  - setup-prompt.md
  - CLAUDE.md.template, README.md.template, interests.md.template, config.json.template
```

The create-cowork-plugin skill will bundle these into a `.plugin` file that you can install or share.

---

## What invoking the skill looks like in practice

Once installed, future you can say things like:

- *"Build me a knowledge graph for cardiothoracic surgery literature"* — Claude asks for pillars, scaffolds CT KB, seeds with verified citations, ships
- *"Create a personal Reader's Digest for health policy and CMS innovation"* — Claude knows your defaults, asks the right questions, ships
- *"Build a JBJS knowledge base with monthly PDF ingestion"* — Claude scaffolds with PDF inbox path enabled, registers the weekly ingest task
- *"Make a knowledge graph for the Feagin Leadership materials"* — Claude scaffolds for a teaching context, no PubMed bias, drag-drop PDF ready

The skill is also self-correcting because it pre-loads the grounding rules. No more citation hallucinations, no more silent CDN failures, no more sandbox-API surprises.

---

## Updating the skill over time

Every time you build a new KB and hit a new failure mode, add it to `01-CHALLENGES.md` and a corresponding rule to `02-GROUNDING-RULES-FOR-YOUR-CLAUDE.md`. The skill keeps getting smarter.

If you've gone the plugin route (Path 2), bump the version number in the plugin manifest and reinstall.

---

## Worth knowing

The skill assumes the template files at `/Active Work/Techy Surgeon/Claude output/2026-05-17_1730_personal-readers-digest-package/` are present and current. If you ever move or delete that folder, update SKILL.md's template references. If you fix a bug in a live KB file, also fix the template — template drift is the #6 failure mode in CHALLENGES.md.

The skill ID `personal-knowledge-graph-builder` is yours to rename. If you build a more specific variant later (e.g., `subspecialty-journal-kb-builder`), copy the SKILL.md and customize.
