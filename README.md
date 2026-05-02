# 技能蒸馏器 (Skill Distiller)

> 把任意领域知识一键蒸馏为 AI 可执行的技能文件 —— 遵循 Agent Skills 开放标准

[English](#english-version) | 中文

---

## 这是什么？

**技能蒸馏器** 是一个基于 [Agent Skills 开放标准](https://agentskills.io/specification) 的智能体，能将任何非结构化知识——文档、教程、工作流笔记、代码片段、甚至口头描述——自动转化为结构化的 `SKILL.md` 文件。

生成的技能文件可直接被 **Trae**、**Claude Code**、**Cursor**、**Windsurf** 等主流 AI 编程工具加载和执行。

## 核心特性

| 特性 | 说明 |
|------|------|
| 6 阶段蒸馏流水线 | 解析 → 结构化 → 触发词 → 填充 → 校验 → 输出 |
| 中英双语支持 | 输入输出均支持中英文，触发词自动中英混合 |
| 自举设计 | 技能蒸馏器本身也是一个 Skill，可自我迭代 |
| 模板加速 | 内置 3 个高频场景预制模板（组件脚手架/Docker 部署/测试生成） |
| 自动质检 | 输出前 14 项自动校验，确保即插即用 |
| 三种蒸馏模式 | 单次蒸馏 / 批量蒸馏 / 链式精炼 |

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/Minksgo/AgentSkill.git
```

### 2. 部署到你的项目

将 `.trae/` 目录复制到你的目标项目根目录：

```bash
cp -r .trae/ /path/to/your-project/.trae/
```

### 3. 在 Trae 中使用

在 Trae 对话中输入：

```
@技能蒸馏器 把下面这段知识蒸馏成 Skill：

[粘贴你的文档/教程/工作流笔记]
```

Agent 会输出一份完整的 `SKILL.md`，保存到 `.trae/skills/<skill-name>/SKILL.md` 即可。

## 项目结构

```
AgentSkill/
└── .trae/
    ├── agents/
    │   └── skill-distiller.yaml          # Agent 配置（@技能蒸馏器）
    └── skills/
        └── skill-distiller/
            ├── SKILL.md                   # 核心技能文件（6 阶段流水线）
            └── references/
                ├── validation-checklist.md # 14 项质检清单
                └── templates/
                    ├── component-scaffold.template.md  # 组件脚手架模板（70%）
                    ├── docker-deploy.template.md       # Docker 部署模板（55%）
                    └── test-generator.template.md      # 测试生成模板（65%）
```

## 蒸馏模式

### 单次蒸馏 (Single)

```
@技能蒸馏器 将这段知识蒸馏成 Skill：
<粘贴原始知识>
```

### 批量蒸馏 (Batch)

```
@技能蒸馏器 把下面 3 段知识分别蒸馏成 Skill：
1. Git 分支管理规范
2. Code Review 流程
3. 部署检查清单
```

### 链式精炼 (Refine)

```
@技能蒸馏器 给 react-component-scaffold 这个 skill 加上 Storybook 支持
```

## 兼容平台

| 平台 | 技能路径 | 状态 |
|------|----------|------|
| Trae | `.trae/skills/<name>/SKILL.md` | ✅ 主要支持 |
| Claude Code | `.claude/skills/<name>/SKILL.md` | ✅ 兼容 |
| Cursor | `.cursor/skills/<name>/SKILL.md` | ✅ 兼容 |
| Windsurf | `.windsurf/skills/<name>/SKILL.md` | ✅ 兼容 |

## 参考资料

- [Agent Skills 规范](https://agentskills.io/specification)
- [Agent Skills GitHub 仓库](https://github.com/agentskills/agentskills)
- [Claude Code 技能文档](https://docs.anthropic.com/en/docs/claude-code/custom-commands)
- [Cursor Skills 文档](https://docs.cursor.com/advanced/skills)
- [Windsurf Cascade Skills](https://docs.windsurf.com/cascade/skills)

---

## English Version

# Skill Distiller

> Distill any domain knowledge into AI-executable skill files — compliant with the Agent Skills open standard

**Skill Distiller** is an agent based on the [Agent Skills specification](https://agentskills.io/specification) that converts unstructured knowledge — documentation, tutorials, workflow notes, code snippets, or verbal descriptions — into structured `SKILL.md` files.

### Key Features

- **6-Phase Pipeline**: Parse → Structure → Triggers → Fill → Validate → Output
- **Bilingual Support**: Chinese + English input/output with bilingual triggers
- **Self-Bootstrapping**: The Skill Distiller is itself a Skill, enabling self-improvement
- **Template Acceleration**: 3 pre-built templates for common scenarios
- **Auto Validation**: 14-point quality checklist before every output
- **Three Modes**: Single distillation / Batch distillation / Chained refinement

### Quick Start

```bash
git clone https://github.com/Minksgo/AgentSkill.git
cp -r .trae/ /path/to/your-project/.trae/
```

Then in Trae:

```
@技能蒸馏器 Distill this knowledge into a Skill:
<paste your documentation>
```

### Compatibility

| Platform | Skill Path | Status |
|----------|-----------|--------|
| Trae | `.trae/skills/<name>/SKILL.md` | ✅ Primary |
| Claude Code | `.claude/skills/<name>/SKILL.md` | ✅ Compatible |
| Cursor | `.cursor/skills/<name>/SKILL.md` | ✅ Compatible |
| Windsurf | `.windsurf/skills/<name>/SKILL.md` | ✅ Compatible |

### References

- [Agent Skills Specification](https://agentskills.io/specification)
- [Agent Skills GitHub](https://github.com/agentskills/agentskills)
- [Fetch API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
