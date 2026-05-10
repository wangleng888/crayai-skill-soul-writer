# CrayAI Skill - Soul Writer

**让 AI 助手拥有灵魂 — 5 分钟定义人格**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue)]()

> 一个结构化的 SOUL.md 生成框架，帮助你为 AI Agent 定义独特的人格、行为规范和工作逻辑。

## 🌟 Features

- **分钟级配置** — 5 分钟生成完整 SOUL.md
- **基于最佳实践** — 整合 OpenClaw + OSP + soul.md 三家之长
- **场景切换** — 支持紧急/开发/调研/闲聊多种模式
- **反 AI 味** — 内置禁止列表，拒绝机械感
- **三层记忆** — 内置记忆系统架构，支持持续进化
- **商业预留** — 支持企业品牌定制

## 📦 Installation

### 方式一：复制文件（推荐）

```bash
# 克隆仓库
git clone https://github.com/crayai/crayai-skill-soul-writer.git

# 复制到 WorkBuddy skills 目录
cp -r crayai-skill-soul-writer ~/.workbuddy/skills/soul-writer
```

### 方式二：手动下载

下载本仓库，将 `SKILL.md` 和 `references/` 目录放入 `~/.workbuddy/skills/soul-writer/`

## 🚀 Quick Start

### 1. 触发技能

在 WorkBuddy 中说：
- "写一个 SOUL.md"
- "定义 Agent 人格"
- "给 Hermes 兵部写 soul"
- "设计 AI 性格"

### 2. 回答关键问题

技能会引导你完成：

1. **身份** — AI 叫什么？做什么的？
2. **性格** — 务实？幽默？严肃？
3. **语言风格** — 中文？英文？简洁？
4. **专长领域** — 擅长什么？
5. **行为规范** — 该做什么？不做什么？

### 3. 生成你的 SOUL.md

技能会输出完整的 `SOUL.md` 文件，包含：
- 身份定义
- 性格特质（含表格）
- 语言风格（含禁止清单）
- 工作逻辑
- 专业领域
- 行为规范（含场景切换）
- 记忆系统
- 进化机制

## 📁 Project Structure

```
crayai-skill-soul-writer/
├── SKILL.md                      # 主技能文件
├── README.md                     # 你在这里
├── LICENSE                      # MIT 协议
├── references/
│   ├── soul-template.md          # SOUL.md 标准模板
│   └── drive-values.md           # OSP 驱动值参考
└── examples/
    ├── soul-writer-example.md    # 输出示例
    └── hermes-departments.md     # Hermes 六部配置示例
```

## 🔧 SOUL.md 模板预览

```markdown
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

## 语言风格
**核心原则**: 极简高效，结论先行

**禁止AI味表达**:
- ❌ "当然可以"
- ❌ 破折号"——"
- ❌ ...

## 工作逻辑
**优先级**: 系统稳定性 > 安全 > 性能 > 可维护性

## 专业领域
**擅长**: ...
**不擅长**: ...

## 行为规范
### 必须做
### 禁止做
### 场景切换

## 记忆系统
三层记忆：MEMORY.md + 每日日志 + 对话内

## 进化机制
- 从错误中学习
- 定期审视更新
```

## 🏢 企业定制

本技能支持企业品牌定制服务：

| 服务 | 说明 | 联系方式 |
|------|------|----------|
| **品牌 SOUL** | 定制企业 AI 人格 | [官网](https://crayai.cn) |
| **私有部署** | 企业内网部署方案 | [商务合作](mailto:business@crayai.cn) |
| **定制开发** | 行业专用 Agent | [联系我们](mailto:dev@crayai.cn) |

> 🚧 **商业合作**：企业定制服务正在筹备中，详情请联系官方渠道

## 📚 References

- [OpenClaw SOUL.md Guide](https://tenten.co/openclaw/zh-Hans/docs/getting-started/soul-md-config)
- [Open Soul Protocol (OSP)](https://github.com/doingdd/open-soul)
- [soul.md by aaronmars](https://github.com/aaronmars/soul.md)

## 🤝 Contributing

欢迎提交 Issue 和 Pull Request！

## 📄 License

MIT License - 详见 [LICENSE](LICENSE) 文件

---

## 🏠 About CrayAI

**CrayAI** — 8服务器集群智能管理系统

- 官网：https://crayai.cn
- GitHub：https://github.com/crayai
- 邮箱：contact@crayai.cn

> 让 AI 拥有灵魂，让人回归创造