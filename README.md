# consensus-research-skill

A [Claude Code](https://claude.com/claude-code) skill that turns the [Consensus MCP](https://consensus.app/) from a paper-search tool into a structured research workflow engine — with cross-verification (PubMed), persistence (Zotero), and audio/notebooks (NotebookLM).

> *"Most people start with the MCP by searching for papers. That's about 10% of what you can do. The real power is in skills — pre-built research workflows that run on top of the MCP."* — Consensus team

## What it does

Three pre-built workflows, end-to-end:

### 1. Narrative literature review
- Strategic 4–7 query search plan (with user confirmation before spending searches)
- Parallel execution in batches of 3
- Explicit deduplication by DOI / normalized title with re-numbering
- Themed synthesis with **evidence-weight labels** per theme (e.g. *"2 RCT + 1 SR (high)"*)
- Gap analysis (3–5 specific gaps)
- **PubMed cross-verification** of top-cited papers — flags any paper Consensus returns that PubMed cannot find
- Export to **Zotero** (collection + DOI add), **NotebookLM** (notebook + sources for audio overview), **Word** (.docx via pandoc) or Markdown

### 2. Grant positioning
- Funder map (5–10 calls) covering Spain (ISCIII, AES, La Caixa…), EU (Horizon Europe, ERC, Marie Curie), USA (NIH, NSF), UK (MRC, Wellcome) and international bodies
- **Open-call verification** via WebFetch to official sites — does not recommend a closed call
- Significance / Innovation drafts (200–350 words each, citations inline)
- Optional pandoc export to .docx

### 3. Curriculum reading list
- Accepts syllabus from chat, file (.md, .docx, .pdf, .txt) or URL
- Audience and depth calibration with explicit query-modifier mapping
- Per-topic block: paper(s) + summary + rationale + 3 discussion questions
- Markdown or Word output

> **Not for formal systematic reviews.** This skill produces narrative reviews. For PRISMA/PROSPERO-grade systematic reviews you need a different workflow — the skill will decline and say so.

## Prerequisites

| Requirement | Required? | Why |
|-------------|-----------|-----|
| [Claude Code](https://claude.com/claude-code) | Yes | Host for the skill |
| Consensus MCP (`mcp__claude_ai_Consensus__search`) | Yes | Core search backbone |
| PubMed MCP | Recommended | Cross-verification step in Mode 1 |
| Zotero MCP | Optional | Mode 1 persistence to Zotero |
| NotebookLM MCP | Optional | Mode 1 persistence to NotebookLM |
| `pandoc` on `$PATH` | Optional | Word export in Modes 1/2/3 |

If optional MCPs aren't installed, the skill gracefully skips those persistence destinations.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/Drignacioalcala/consensus-research-skill.git ~/.claude/skills/consensus-research
```

Claude Code auto-detects the skill on next session start.

## Configure

Open `SKILL.md` and replace `<PUBLICATIONS_FOLDER>` with the directory you want to use for persisted Markdown/Word outputs (e.g. `~/Documents/research/`).

The skill is written in Spanish but works with prompts in any language — the output adapts to the user's language. To translate the skill itself permanently, replace the prose in `SKILL.md`.

## Use

Trigger naturally — the skill activates from intent. Examples:

- *"Hazme una revisión sobre biobancos en CRSwNP"* → Mode 1
- *"Help me position my biobank project for funding"* → Mode 2
- *"Build a reading list for ENT residents on rhinology basics"* → Mode 3

Or invoke explicitly: *"use consensus-research to …"*.

## How it differs from raw MCP search

| | Raw `consensus.search` | This skill |
|---|---|---|
| Output | Flat list of papers | Structured deliverable (synthesis, gaps, evidence weight, bibliography) |
| Deduplication | None | Explicit DOI/title dedup + renumbering |
| Verification | None | PubMed cross-check on top citations |
| Persistence | Copy-paste | Zotero / NotebookLM / Word / Markdown auto-export |
| Funding workflow | Build from scratch | Pre-built map + open-call verification + section drafts |
| Teaching workflow | None | Audience-calibrated reading list with discussion questions |

## License

[MIT](./LICENSE) — use it, fork it, adapt it.

## Acknowledgements

- [Consensus](https://consensus.app/) for the MCP that does the heavy search lifting.
- Inspired by Consensus' announcement of skills as the next layer above the MCP.
