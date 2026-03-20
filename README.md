# Claude Code Agent Teams — 实战模板

> 用 Claude Code 的 [Agent Teams](https://docs.anthropic.com/en/docs/claude-code/teams) 功能，组建一个多角色 AI 协作团队，完成复杂的产品探索任务。
>
> 这不是 demo，是一个真实项目跑通过的配置。

## 这个项目是什么？

这是一套 **10 个 AI Agent 协作** 的完整配置，用于探索 1.5-3.5 岁亲子互动产品机会。

核心思路：**像组建一个班级**，每个 Agent 有自己的角色和专长，按照结构化流程协作，最终产出可执行的产品探索报告。

### 实际产出

用这套配置，我完成了：
- 3 个产品原型方向的探索和评估
- 基于 3 位语言学家研究的产品设计
- 完整的假设验证和实验计划
- 从市场分析到原型设计的全流程

## Quick Start

### 前提条件

- 已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)
- 有 Anthropic API 访问权限

### 使用方法

**1. Clone 项目**
```bash
git clone https://github.com/Trista3/claude-code-agent-teams.git
cd claude-code-agent-teams
```

**2. 启动 Claude Code**
```bash
claude
```

**3. 粘贴激活 prompt**

从 `coordination/activation-prompts.md` 复制 "Full Exploration Cycle" prompt 到 Claude Code 中。

Claude Code 会自动读取 `.claude/agents/` 目录下的角色定义，启动多 Agent 协作。

### 快速任务（不需要完整探索循环）

| 任务 | 说明 | Prompt 来源 |
|------|------|-------------|
| 市场调研 | Senior PM + UX Researcher 双人协作 | `activation-prompts.md` → Quick: Market Research |
| 概念冲刺 | 3 个 Agent 快速出概念 | `activation-prompts.md` → Quick: Concept Sprint |
| 假设审查 | 检查哪些假设还没验证 | `activation-prompts.md` → Quick: Hypothesis Review |
| 语言专家圆桌 | 3 位领域专家会诊 | `language-expert-activation.md` → Full Expert Panel |

## 项目结构

```
claude-code-agent-teams/
├── .claude/
│   ├── CLAUDE.md                    # 项目级指令（Claude Code 自动加载）
│   └── agents/                      # Agent 角色定义（每个 .md = 一个角色）
│       ├── team-lead.md             # 🎯 团队负责人 — 流程编排、质量把关
│       ├── senior-pm.md             # 📊 产品经理 — 市场分析、机会评估
│       ├── ux-researcher.md         # 🔍 UX 研究员 — 用户行为、发展心理学
│       ├── creative-prototyper.md   # 🎨 创意原型师 — 概念可视化、多形态探索
│       ├── ai-prompt-engineer.md    # 🤖 AI 工程师 — AI 能力评估、安全设计
│       ├── experiment-tracker.md    # 🧪 实验追踪员 — 假设验证、实验设计
│       ├── studio-operations.md     # 📎 工作室运营 — 知识管理、流程协调
│       ├── language-neuroscientist.md   # 🧠 语言神经科学家（领域专家）
│       ├── family-bilingual-advisor.md  # 🌱 家庭双语顾问（领域专家）
│       └── input-acquisition-specialist.md # 📥 输入习得专家（领域专家）
├── coordination/
│   ├── team-charter.md              # 团队章程 — 角色、决策权、沟通规则
│   ├── workflow.md                  # 工作流程 — 4 阶段循环 + 交互图
│   ├── activation-prompts.md        # 激活 Prompt — 即粘即用
│   └── language-expert-activation.md # 领域专家激活 Prompt
└── docs/
    ├── plans/                       # 研究输出和临时计划
    └── releases/                    # 正式探索周期交付物
```

## 团队架构

### 3 个 Teams，同一套底盘

```
┌─────────────────────────────────────────────┐
│           7 个基础角色（通用底盘）              │
│                                             │
│  🎯 Team Lead      📊 Senior PM            │
│  🔍 UX Researcher  🎨 Creative Prototyper   │
│  🤖 AI Engineer    🧪 Experiment Tracker    │
│  📎 Studio Ops                              │
├─────────────┬──────────────┬────────────────┤
│ Team 1      │ Team 2       │ Team 3         │
│ 🧠 Kuhl    │ 🌱 De Houwer│ 📥 Krashen    │
│ 神经科学    │ 家庭双语     │ 输入习得       │
│ → 亲说      │ → 语伴星球   │ → 语境之家     │
└─────────────┴──────────────┴────────────────┘
```

**7 个基础角色** 负责通用的产品探索流程（市场分析 → 用户研究 → 概念设计 → 假设验证）。

**3 个领域专家** 各自聚焦一个语言学家的理论，指导不同产品方向的设计。

## 工作流程

### 4 阶段探索循环

```
Phase 1: 各自查资料
  ↓ 每个 Agent 独立研究自己的领域
Phase 2: 独立发言
  ↓ 各写各的观点，不互相看
Phase 3: 互相 Challenge
  ↓ 读别人的观点，用证据反驳或支持
Phase 4: 收敛输出
  ↓ Team Lead 综合所有观点，产出 6 份文件
```

每个循环产出：
1. `current-state-report.md` — 事实梳理
2. `opportunity-map.md` — 机会排序
3. `priority-roadmap.md` — 优先级路线图
4. `experiment-plan.md` — 验证实验计划
5. `dependency-map.md` — 依赖关系图
6. `open-questions.md` — 待决问题

## 如何复用这套模板

### Step 1: Fork 这个项目

### Step 2: 修改 CLAUDE.md

把 `.claude/CLAUDE.md` 中的项目描述改成你自己的：

```markdown
## Project Overview
[你的项目描述]

## Owner
[你的角色] — [你的背景]
```

### Step 3: 保留或替换 Agent 角色

**7 个基础角色可以直接复用**，它们是通用的产品探索框架。

**3 个领域专家需要替换成你的领域**。比如：
- 做电商产品？→ 换成「供应链专家」「用户增长专家」「内容运营专家」
- 做 SaaS？→ 换成「企业客户研究员」「定价策略师」「技术架构师」
- 做游戏？→ 换成「游戏设计师」「叙事设计师」「变现策略师」

### Step 4: 修改 activation-prompts.md

把激活 prompt 中的项目背景和研究方向改成你的。

### Step 5: 运行

```bash
claude
```
粘贴你修改后的 activation prompt，开始探索。

## Agent 定义文件格式

每个 Agent 的 `.md` 文件遵循以下结构：

```markdown
---
name: Agent Name
description: 一句话描述
color: "#HEX"
emoji: 🎯
vibe: 一句话性格
---

# Agent Personality

## Identity & Memory
## Core Mission
## Critical Rules
## Deliverable Templates
## Workflow Process
## Communication Style
## Success Metrics
```

关键设计原则：
- **每个 Agent 有自己的性格和沟通风格**，不是冷冰冰的工具
- **明确定义 Critical Rules**，防止 Agent 越界
- **内置交付模板**，确保输出质量一致
- **Success Metrics** 让 Agent 知道什么算「做好了」

## 工作规则

| 规则 | 说明 |
|------|------|
| 输出语言 | 中文正文，英文标题/标签/技术术语 |
| 优先级标签 | P0（必须做）/ P1（应该做）/ P2（可以做）|
| 任务标签 | `ai:ok` / `ai:human` / `ai:needs-context` |
| 数据原则 | 不编造数据，不确定的写入 `open-questions.md` |
| 输出顺序 | 事实 → 判断 → 建议 |
| 质量门禁 | 每个 Phase 转换需要 Team Lead 签核 |

## 背景故事

这套配置来自一个真实的产品探索项目。我是一个产品人（不是开发），用 Claude Code 的 Agent Teams 功能探索儿童英语启蒙产品方向。

一路走来经历了三个版本：
1. **v1**: 纯方法论 + Subagents → 产出太学术，不接地气
2. **v2**: 看到 GitHub 上别人的 Agent Teams 用法 → 开始搭建自己的团队
3. **v3**: Agent Teams + 质量红线 → 终于跑通了

最大的教训：**AI 团队也需要「质量红线」**。不是越多 Agent 越好，关键是每个 Agent 有清晰的边界和评判标准。

## Token 使用建议

- **Opus** 用于创意内容、文化适配、学术理论评估
- **Sonnet** 用于结构性检查、代码开发、简单搜索
- 批量任务前先估算 token 消耗
- 质量优先，但要有成本意识

## License

MIT License — 自由使用和修改。

## 致谢

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) by Anthropic
- Patricia Kuhl (I-LABS, University of Washington)
- Annick De Houwer (HaBilNet)
- Stephen Krashen (Input Hypothesis)
