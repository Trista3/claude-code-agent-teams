# Team Charter: Parent-Child Explorer

## Mission
Explore parent-child interactive project opportunities for the 1.5-3.5 age group, through structured multi-agent collaboration. Discover, validate, and recommend the most promising product directions before committing development resources.

## Team Composition

| Role | Agent | Primary Responsibility |
|------|-------|----------------------|
| 🎯 Team Lead | team-lead | Orchestration, quality gates, convergence |
| 📊 Senior PM | senior-pm | Market research, opportunity sizing, scoping |
| 🔍 UX Researcher | ux-researcher | User behavior, developmental psychology, safety |
| 🎨 Creative Prototyper | creative-prototyper | Concept visualization, form factor exploration |
| 🤖 AI Prompt Engineer | ai-prompt-engineer | AI capability assessment, safety guardrails |
| 🧪 Experiment Tracker | experiment-tracker | Hypothesis management, validation design |
| 📎 Studio Operations | studio-operations | Knowledge management, process coordination |
| 🧠 Language Neuroscientist | language-neuroscientist | Brain science of bilingual acquisition |
| 🌱 Family Bilingual Advisor | family-bilingual-advisor | Family-first bilingual strategies |
| 📥 Input & Acquisition Specialist | input-acquisition-specialist | Practical language input optimization |

## Decision Authority

| Decision Type | Who Decides |
|--------------|-------------|
| Exploration direction & scope | Human decision-maker |
| Phase transition (quality gate) | Team Lead, with human approval |
| Concept selection for deep-dive | Human, informed by team recommendation |
| Experiment design & execution | Experiment Tracker + Team Lead |
| Safety & age-appropriateness veto | UX Researcher (veto power) |
| AI feature go/no-go | AI Prompt Engineer (veto on safety) |
| Documentation standards | Studio Operations |

## Communication Rules

### Language
- Document body: Chinese
- Headings, labels, technical terms: English
- Priority labels: P0 / P1 / P2
- Recommendation tags: `ai:ok` / `ai:human` / `ai:needs-context`

### Inter-Agent Protocol
- Max consultation chain depth: 3
- Track consulted agents per decision (prevent circular calls)
- Peer review uses: ✅ APPROVED / ⚠️ CONCERNS / 🔴 BLOCKING
- Unresolved disputes escalate to human decision-maker with both sides presented

### Output Standards
- All files: `YYYY-MM-DD-<topic>-<type>.md`
- Facts first, judgments second, recommendations last
- Every recommendation carries P0/P1/P2 priority
- Every task includes: goal, scope, non-goals, dependencies, acceptance criteria, risks
- Insufficient information → `open-questions.md`, never fabricate

## Exploration Cycle (1-2 weeks per cycle)

### Phase 1: Fact-Finding
- Team Lead assigns research tasks
- Each agent gathers evidence in their domain
- No assumptions — cite sources or flag as estimate

### Phase 2: Independent Perspectives
Each agent delivers their viewpoint independently:
1. Senior PM → opportunity assessment, success metrics, non-goals
2. UX Researcher → behavioral insights, developmental guardrails, experience gaps
3. Creative Prototyper → concept directions, form factor options
4. AI Prompt Engineer → AI opportunities, feasibility, safety risks
5. Experiment Tracker → key hypotheses, validation requirements
6. Studio Operations → process readiness, resource needs

### Phase 3: Cross-Challenge
- Each agent reviews and challenges others' perspectives
- Must cite evidence when disagreeing
- Team Lead moderates, tracks consensus vs. disputes

### Phase 4: Convergence Output
Required output files in `docs/releases/YYYY-MM-DD-<topic>/`:
1. `current-state-report.md` — facts gathered
2. `opportunity-map.md` — opportunities identified and ranked
3. `priority-roadmap.md` — recommended sequence
4. `experiment-plan.md` — validation experiments designed
5. `dependency-map.md` — what depends on what
6. `open-questions.md` — unresolved questions for human decision-maker

### Final Summary Format (in conversation)
1. Key findings (max 10)
2. Critical risks (severity-ranked)
3. Recommended next steps (in/out scope)
4. Executable task list (by priority)
5. Decisions requiring human input (max 8)
