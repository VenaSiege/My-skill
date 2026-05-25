# my-skill

`my-skill` 是一个面向 Codex / Agent 工作流的技能仓库，用于沉淀可复用的提示词技能与相关配置。

当前仓库包含两个技能：

- `adr-keeper`：在代码或架构变更后，帮助检查是否需要更新 Architecture Decision Record（ADR）。
- `feasibility-report-analyst`：在实现前先澄清需求，并输出简洁、可决策的可行性分析报告。

## 目录结构

```text
my-skill/
├─ adr-keeper/
│  └─ SKILL.md
└─ feasibility-report-analyst/
   ├─ SKILL.md
   └─ agents/
      └─ openai.yaml
```

## 技能说明

### adr-keeper

该技能适用于可能影响架构决策的编码任务。它的核心作用是：

- 读取项目上下文与现有 ADR
- 在完成变更后判断是否需要新增或替换 ADR
- 记录框架、模块边界、数据流、部署方式、外部依赖等重要决策

### feasibility-report-analyst

该技能适用于需求评估、技术可行性分析和方案立项前的澄清阶段。它的核心作用是：

- 在输出报告前持续澄清关键需求
- 聚焦范围、约束、依赖、风险与成功标准
- 以简洁结构给出是否可行及推荐路径

## 使用方式

将对应技能目录接入支持技能加载的代理环境后，即可在合适的任务中调用：

- 需要补充或维护架构决策记录时，使用 `adr-keeper`
- 需要先做需求澄清和可行性判断时，使用 `feasibility-report-analyst`

## 适用场景

- 持续维护项目架构决策文档
- 在编码前做需求澄清
- 生成决策导向的可行性报告
- 将常用 Agent 工作流沉淀为可复用技能
