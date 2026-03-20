# Parent-Child Explorer

## Project Overview
Personal project exploring parent-child interactive product opportunities for the 1.5-3.5 age group. Currently in early exploration phase — no platform or product commitment yet.

## Owner
Product person, not a developer. Communicate in Chinese, technical terms in English.

## Team
This project uses an AI Agent Team with 10 roles defined in `.claude/agents/`. See `coordination/team-charter.md` for full team charter.

- 7 base roles: Team Lead, Senior PM, UX Researcher, Creative Prototyper, AI Prompt Engineer, Experiment Tracker, Studio Operations
- 3 domain experts: Language Neuroscientist, Family Bilingual Advisor, Input & Acquisition Specialist

## Working Rules
- Output language: Chinese body, English headings/labels/technical terms
- All recommendations carry priority: P0 / P1 / P2
- All tasks carry tags: `ai:ok` / `ai:human` / `ai:needs-context`
- Never fabricate data — use `open-questions.md` for unknowns
- Facts first, judgments second, recommendations last
- Exploration outputs go to `docs/releases/YYYY-MM-DD-<topic>/`
- Plans and ad-hoc research go to `docs/plans/`

## Key Directories
```
.claude/agents/     → Agent role definitions
coordination/       → Team charter, workflow, activation prompts
docs/plans/         → Ad-hoc research and plans
docs/releases/      → Formal exploration cycle outputs
```
