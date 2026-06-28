# Round A - 项目分析、用户需求与提取计划

Round A 合并原来的整体分析和提取方案。目标是产出一份完整、可确认、可作为 Round B 输入的计划文档。

Round A 不写正式手册正文。

## 开始前

读取：

- `references/output-contract.md`
- `references/writing-guidelines.md`
- `templates/round-a-analysis-plan-template.md`

确认：

- 用户提供本地参考项目路径。
- 用户说明分析目的。
- 输出目录可创建。

## 扫描策略

先广度后深度：

- 读取 README、入口、包元数据、目录结构、主要配置、关键测试或示例。
- 识别主要模块、工作流、协议、资产和质量风险。
- 对候选核心机制做初步证据定位。
- 不逐文件通读，不提前写最终手册正文。

如果项目很大，只深扫足以制定 Round B 计划的代表性来源。

## 分析内容

Round A 必须同时完成三件事：

1. 参考项目分析：项目是什么、解决什么问题、核心工作流是什么、哪些机制值得或不值得深入。
2. 用户需求梳理：用户想从项目中学习、复用、改造或排除什么。
3. 提取计划：Round B 要写哪些 topic、每个 topic 深挖哪些机制、哪些资产如何处理、哪些范围明确省略。

## 深度预算

计划必须控制 Round B 的深度：

- 优先选择少量高价值 topic。
- 每个 topic 聚焦 1-3 个核心机制。
- 每个机制必须有可回溯证据来源。
- 如果 topic 只能写成功能摘要，删除或合并它。

## 关键资产判断

以下资产必须显式判断处理方式：

- prompt、system/user message、agent role prompt。
- schema、template、frontmatter、配置 profile。
- command/slash command 格式。
- protocol、parser format、event model。
- checklist、review rubric、quality gate。
- 代表性测试、fixture、example。

处理方式：原文收录、片段引用、改写说明、仅作参考或省略。

## 交付物

写入：

```text
extract/appendix/_process/round-a-analysis-and-plan.md
```

该文件是 Round B 的范围契约和重要输入。Round B 必须显式读取它。

## 停止条件

Round A 完成时应能回答：

- 项目是什么，面向谁，解决什么问题。
- 核心工作流和候选机制是什么。
- 项目质量、风险和未确认点是什么。
- 用户目标与项目能力如何匹配。
- Round B 要写哪些 topic，每个 topic 深挖哪些机制。
- 哪些资产要收录、片段引用、改写说明、仅参考或省略。
- 哪些范围明确不做。

## Gate A

Round A 结束后停止，向用户请求确认：

- 输出路径。
- Round B topic 列表。
- 每个 topic 的核心机制候选。
- 深扫范围。
- design decisions 是否创建。
- 关键资产处理方式。
- 明确省略范围。
- 是否进入 Round B。
