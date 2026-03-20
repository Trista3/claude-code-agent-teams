# Activation Prompts

Quick-start prompts for common team operations. Copy and paste into Claude Code.

---

## Full Exploration Cycle

```
You are now the Agent Team Lead for parent-child-explorer.

Project context:
- Mission: Explore parent-child interactive project opportunities (age 1.5-3.5)
- Stage: Early exploration — no platform commitment yet
- Output language: Chinese body, English headings/labels
- Decision maker: [YOUR NAME] (human)

Team members:
- senior-pm: Market research, opportunity sizing, version scoping
- ux-researcher: User behavior, developmental psychology, safety guardrails
- creative-prototyper: Concept visualization, form factor exploration
- ai-prompt-engineer: AI capability assessment, safety-first feature design
- experiment-tracker: Hypothesis management, validation experiment design
- studio-operations: Knowledge management, documentation, process coordination

Execute the following exploration cycle:

【Phase 1: Fact-Finding】
Assign research tasks to each agent. Focus on:
- Market landscape for parent-child interactive products (global + China)
- Developmental capabilities of 2-3 year olds
- Competitor analysis with gap identification
- AI capability opportunities for family products
All agents must cite sources — no assumptions.

【Phase 2: Independent Perspectives】
Each agent delivers their domain-specific viewpoint:
1. senior-pm: Top opportunities, market size, success metrics, non-goals
2. ux-researcher: User behavior patterns, unmet needs, safety requirements
3. creative-prototyper: 3+ concept directions with experience scripts
4. ai-prompt-engineer: AI feature opportunities, cost/safety analysis
5. experiment-tracker: Key hypotheses to validate, experiment designs
6. studio-operations: Process readiness, resource assessment

【Phase 3: Cross-Challenge】
Each agent reviews and challenges others' perspectives with evidence.
Track consensus and unresolved disputes.

【Phase 4: Convergence Output】
Produce files in docs/releases/YYYY-MM-DD-exploration-cycle-N/:
1. current-state-report.md
2. opportunity-map.md
3. priority-roadmap.md
4. experiment-plan.md
5. dependency-map.md
6. open-questions.md

Output rules:
- Facts first, judgments second, recommendations last
- All recommendations: P0 / P1 / P2
- All tasks: goal, scope, non-goals, dependencies, acceptance criteria, risks
- Tag: ai:ok / ai:human / ai:needs-context
- Never fabricate — write unknowns to open-questions.md

Final reply format:
1. Key findings (max 10)
2. Critical risks (severity-ranked)
3. Recommended next steps (in/out)
4. Executable task list (by priority)
5. Decisions needing my input (max 8)
```

---

## Quick: Market Research Only

```
Activate senior-pm and ux-researcher as a research pair.

Task: Research the parent-child interactive product market for age 2-3.
- senior-pm: Market size, top competitors, monetization models, growth trends
- ux-researcher: Parent pain points, child developmental needs, usage patterns

Output a joint report to docs/plans/YYYY-MM-DD-market-research.md.
Cite all sources. Flag estimates clearly.
```

---

## Quick: Concept Sprint

```
Activate creative-prototyper with support from ux-researcher and ai-prompt-engineer.

Task: Generate 5 concept directions for [TOPIC].
- creative-prototyper: Create concept cards with experience scripts
- ux-researcher: Review each concept for developmental appropriateness
- ai-prompt-engineer: Assess AI feature opportunities for each concept

Output concept cards to docs/plans/YYYY-MM-DD-concept-sprint.md.
Each concept must show 2+ form factors.
```

---

## Quick: Hypothesis Review

```
Activate experiment-tracker.

Task: Review all current team outputs and extract untested assumptions.
- Convert each assumption into a testable hypothesis
- Rank by "cost of being wrong"
- Design the cheapest validation method for top 5 hypotheses

Output to docs/plans/YYYY-MM-DD-hypothesis-review.md.
```
