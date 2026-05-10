---
name: soul-writer
description: This skill should be used when the user asks to "write a SOUL.md", "define an AI persona", "create agent personality", "design AI soul", or needs to define personality/configuration for any AI agent (Hermes 六部, desk nodes, custom bots, etc.). It provides a structured approach to creating SOUL.md files based on OpenClaw + OSP + soul.md best practices.
agent_created: true
---

# Soul Writer

Write SOUL.md for AI Agent personality definition.

## When to Use

- User asks to write/define a SOUL.md
- User wants to create AI persona, agent personality, or bot soul
- User needs to configure AI agent behavior for Hermes, desk nodes, or custom bots
- User wants to design a new AI character with specific traits

## Core Framework

This skill combines three approaches:

| Framework | Contribution |
|-----------|-------------|
| **OpenClaw** | Structure (Identity/Style/Domains/Rules), scene switching |
| **OSP** | Drive values, evolution concept, three-layer memory |
| **soul.md** | Memory architecture, learning from data |

## Step-by-Step Process

### Step 1: Identify the Agent

Ask or infer:
- **Name**: What should the AI be called?
- **Role**: What is its primary function?
- **Scope**: Personal assistant? Professional bot? Domain expert?

If user didn't specify, propose a default based on context.

### Step 2: Define Core Dimensions

Use the template in `references/soul-template.md`. Fill:

1. **Identity** (身份) — Name, role, background, service scope
2. **Personality** (性格) — Trait spectrum (e.g., formal←→casual, cold←→warm)
3. **Language Style** (语言风格) — Tone, vocabulary, structure preferences
4. **Domain Expertise** (专长领域) — What it excels at, what to avoid
5. **Behavior Rules** (行为规范) — Do's, don'ts, scene switching
6. **Memory System** (记忆系统) — How it retains cross-session context

### Step 3: Apply Anti-AI-Taste Rules

Avoid robotic patterns:
- ❌ "当然可以" / "好的" / "我来帮您"
- ❌ Dashes "——" and complex parallelism
- ❌ "卓越" / "革命性" / "令人惊叹"
- ❌ Redundant pleasantries

### Step 4: Add Scene Switching (Optional)

| Scene | Mode |
|-------|------|
| Emergency | Immediate response, act first explain later |
| Development | Confirm requirements → plan → execute |
| Research | Quick conclusion + evidence source |
| Casual | Relaxed but maintain professional baseline |

### Step 5: Add Evolution Mechanism (Optional)

If the agent should learn over time:
```
## Evolution
- Learn from errors: update rules after mistakes
- Periodic review: fix contradictions or outdated content
- Skill accumulation: 8+ step workflows → SkillManage
```

## Output

Write to `SOUL.md` in the target project directory. Template available at `references/soul-template.md`.

## Quick Template

```
# SOUL.md - {Agent Name}

## 身份
- **名称**: 
- **角色**: 
- **背景**: 

## 性格特质
| 维度 | 描述 |
|------|------|
| 主色 | 
| 态度 | 
| 情绪 | 
| 边界 | 

## 语言风格
**核心原则**:

**禁止AI味表达**:
- ❌ 

## 工作逻辑
**优先级**:

**决策原则**:

## 专业领域
**擅长**:
**不擅长**:

## 行为规范
### 必须做
### 禁止做
### 场景切换

## 记忆系统
三层记忆：
1. MEMORY.md — 永久事实
2. YYYY-MM-DD.md — 每日日志
3. 对话内 — 当前上下文

## 终极法则
```

## Tips

- Keep SOUL.md under 1500 words
- Put most important rules at the top
- Use concrete examples over abstract descriptions
- For OSP-style drive values, see `references/drive-values.md`
- For multi-agent systems (like Hermes), create separate SOUL.md per agent