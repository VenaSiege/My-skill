# my-skill

`my-skill` 是一个面向 Codex / Agent 工作流的技能仓库，用于集中管理可复用的技能说明与相关配置。

当前仓库包含以下技能：

- `adr-keeper`：在代码变更后辅助判断是否需要新增或更新架构决策记录（ADR）。
- `feasibility-report-analyst`：在实现前持续澄清需求，并输出面向决策的可行性分析报告。
- `generate-project-context`：扫描仓库结构并生成或刷新项目级 `CONTEXT.md`，帮助后续任务快速建立上下文。

## 目录结构

```text
my-skill/
├─ adr-keeper/
│  └─ SKILL.md
├─ feasibility-report-analyst/
│  ├─ SKILL.md
│  └─ agents/
├─ generate-project-context/
│  ├─ SKILL.md
│  ├─ agents/
│  └─ references/
└─ README.md
```

## 使用方式

将对应技能目录接入支持技能加载的代理环境后，即可在合适的任务场景中调用：

- 需要维护架构决策记录时，使用 `adr-keeper`。
- 需要在编码前先完成需求澄清和可行性评估时，使用 `feasibility-report-analyst`。
- 需要为陌生仓库建立结构化上下文时，使用 `generate-project-context`。

## 适用场景

- 持续维护项目架构文档与 ADR。
- 在编码前进行需求澄清和方案评估。
- 为现有仓库生成统一的项目上下文说明。
