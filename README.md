# Legal Issue Research Skill for Claude Code

A Claude Code skill that automates systematic legal issue research — from statutory framework mapping to case law benchmarking to a formatted Word report on your desktop.

## What it does

Given a legal topic (e.g., "non-compete agreements in China's internet industry"), this skill:

1. Maps the full legal framework (laws → regulations → judicial interpretations)
2. Identifies practical implementation problems with data support
3. Traces root causes to specific regulatory gaps or conflicts
4. Tracks policy evolution over time
5. Searches official case databases (China Judgments Online, SPC Case Database) for benchmarking
6. Generates a polished Word document (`.docx`) in STFangsong font, saved to your desktop

## When to use

| Scenario | Example |
|---|---|
| Research a legal topic | "Research the legal issues around university tech transfer in China" |
| Policy implementation analysis | "What problems exist in implementing the new data export rules?" |
| Legal framework overview | "What's the current legal framework for non-compete agreements?" |
| Case law comparison | "Compare how Beijing and Shanghai courts handle trade secret disputes" |
| Regulatory change tracking | "How have personal information protection rules evolved since 2020?" |

## Install

```bash
# Copy to your Claude Code skills directory
mkdir -p ~/.claude/skills/legal-issue-research
cp SKILL.md ~/.claude/skills/legal-issue-research/
```

Then restart Claude Code or use `/legal-issue-research` to invoke.

## Requirements

- Python 3 with `python-docx`:
  ```bash
  pip install python-docx
  ```
- STFangsong font (pre-installed on macOS; on Windows/Linux, install [STFangsong](https://fonts.google.com) or modify the font setting in SKILL.md)

## How it works

```
User asks a legal question
        │
        ▼
[Step 1] Define scope ─── keywords, jurisdiction, region, industry
        │
        ▼
[Step 2] Map legal framework ─── laws + regulations + judicial interpretations
        │
        ▼
[Step 3] Identify problems ─── data-backed issue discovery
        │
        ▼
[Step 4] Trace root causes ─── regulatory gap/conflict analysis
        │
        ▼
[Step 5] Track policy evolution ─── timeline + impact assessment
        │
        ▼
[Step 6] Case benchmarking ─── SPC Case DB → Judgments Online → PKULaw
        │
        ▼
[Step 7] Generate Word report ─── python-docx → STFangsong → desktop
```

## License

MIT
