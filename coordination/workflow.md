# Team Workflow

## Exploration Cycle Flow

```
Human Decision-Maker (sets direction)
    │
    ▼
┌─────────────────────────────────────────────────────┐
│ Phase 1: FACT-FINDING                                │
│                                                       │
│  Senior PM ──── Market data, competitor analysis      │
│  UX Researcher ── Developmental research, user needs  │
│  AI Prompt Engineer ── AI capability scan             │
│  Studio Ops ── Prepare output templates               │
│                                                       │
│  ⏱ Duration: 2-3 days                                │
│  🚪 Gate: Team Lead verifies all cite sources         │
├─────────────────────────────────────────────────────┤
│ Phase 2: INDEPENDENT PERSPECTIVES                     │
│                                                       │
│  Each agent writes their viewpoint independently      │
│  No cross-reading until all submissions are in        │
│                                                       │
│  ⏱ Duration: 1-2 days                                │
│  🚪 Gate: All 6 perspectives submitted               │
├─────────────────────────────────────────────────────┤
│ Phase 3: CROSS-CHALLENGE                              │
│                                                       │
│  Every agent reads ALL other perspectives             │
│  Must raise ⚠️ CONCERNS or 🔴 BLOCKING with evidence │
│  Team Lead tracks consensus / disputes                │
│                                                       │
│  ⏱ Duration: 1-2 days                                │
│  🚪 Gate: All disputes resolved or escalated          │
├─────────────────────────────────────────────────────┤
│ Phase 4: CONVERGENCE                                  │
│                                                       │
│  Team Lead synthesizes into 6 output files            │
│  Studio Ops archives and cross-references             │
│  Present summary to human decision-maker              │
│                                                       │
│  ⏱ Duration: 1 day                                   │
│  🚪 Gate: Human reviews and decides next cycle        │
└─────────────────────────────────────────────────────┘
    │
    ▼
Human Decision-Maker (decides: iterate / pivot / go deeper / stop)
```

## Agent Interaction Map

```
                    ┌───────────────┐
                    │    Human      │
                    │(Decision-Maker)│
                    └───────┬───────┘
                            │ direction + decisions
                            ▼
                      ┌───────────┐
                      │ Team Lead │
                      └─────┬─────┘
                            │ orchestrates
               ┌────────────┼────────────┐
               ▼            ▼            ▼
        ┌──────────┐ ┌───────────┐ ┌──────────────┐
        │Senior PM │ │UX Research│ │Creative Proto│
        │(market)  │ │(users)    │ │(concepts)    │
        └────┬─────┘ └─────┬─────┘ └──────┬───────┘
             │             │              │
             │    challenge each other    │
             │◄────────────┼─────────────►│
             │             │              │
        ┌────┴─────┐ ┌─────┴──────┐ ┌────┴─────────┐
        │AI Prompt │ │ Experiment │ │Studio Ops    │
        │Engineer  │ │ Tracker    │ │(全程记录)     │
        │(AI能力)  │ │(验证假设)   │ │              │
        └──────────┘ └────────────┘ └──────────────┘
```

## File Output Structure

```
docs/releases/YYYY-MM-DD-<topic>/
├── current-state-report.md    ← Facts gathered (Senior PM + UX Researcher)
├── opportunity-map.md         ← Opportunities ranked (Senior PM + Team Lead)
├── priority-roadmap.md        ← Recommended sequence (Team Lead)
├── experiment-plan.md         ← Validation designs (Experiment Tracker)
├── dependency-map.md          ← What depends on what (Team Lead + all)
└── open-questions.md          ← Unresolved items (all agents)
```

## Quality Checklist (per cycle)

- [ ] All claims cite sources or are labeled as estimates
- [ ] Every recommendation has P0/P1/P2 priority
- [ ] Every task has: goal, scope, non-goals, dependencies, acceptance criteria, risks
- [ ] All tasks tagged: ai:ok / ai:human / ai:needs-context
- [ ] Open questions captured (not fabricated answers)
- [ ] All 6 output files produced and archived
- [ ] Decision log updated by Studio Operations
- [ ] Weekly summary delivered to decision-maker
