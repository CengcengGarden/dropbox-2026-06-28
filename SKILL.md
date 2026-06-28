---
name: github-extractor
description: Use when the user provides a cloned local GitHub/open-source reference project path and wants a high-signal extraction manual focused on reusable mechanisms, evidence, assets, and adaptation decisions.
---

# Github Extractor

## 目标

将一个已经克隆到本地的参考项目，提炼成面向用户目标的中文参考手册。

手册回答：

- 这个项目真正解决了什么问题。
- 哪些机制、协议、资产和设计取舍值得学习。
- 这些结论由哪些源码、文档、测试、配置或资产支持。
- 哪些内容可以直接复用、改造复用、仅作参考或不建议复用。

手册不是安装教程、源码目录摘要、API 文档，也不是把模板标题机械填满。

## 前置条件

开始前必须具备：

- 用户提供本地参考项目路径。
- 用户说明为什么要分析该项目，哪怕只是粗略目的。

如果缺少本地路径，停止并只问一个问题：请提供已经克隆到本地的参考项目路径。不要执行 clone、下载或仓库搜索。

默认只读参考项目。不要修改参考项目文件，不要把产物写进参考项目内部。

## 输出位置

默认在参考项目目录的同级创建固定名称 `extract/`，作为产出物根目录。若参考项目路径是 `projectname/repo`，输出目录必须是 `projectname/extract`。

正式手册文件描述当前结论，不描述执行历史。过程文件只放入 `appendix/_process/`。

## 核心原则

- 先识别机制，再写正文。
- 先保留证据，再给建议。
- 先解释参考项目实际选择，再讨论用户项目如何改造。
- 宁可少写 topic，也不要写浅 topic。
- 关键 prompt、schema、template、protocol、命令格式、检查清单和配置片段默认是候选资产，不能被高层改写吞掉。
- 发现参考项目质量差时，说明风险和不建议复用的原因，不包装成最佳实践。

每个核心机制必须能回答：问题场景、实际选择、替代方案、工作流或数据流、关键实现证据、失败模式、复用判断。

## Round 控制

本技能只有 Round A 和 Round B。

```text
Round A  项目分析 + 用户需求梳理 + 提取计划
   |
   v
Gate A   用户确认 Round B 的范围、topic、机制、资产处理方式
   |
   v
Round B  构建可交付提取手册
   |
   v
Gate B   用户接受交付，或确认新增范围后另起 Round A/B
```

Round A 的最终产物是：

```text
extract/appendix/_process/round-a-analysis-and-plan.md
```

Round B 必须显式读取该文件，并把它作为范围契约。Round B 不能重新发明 topic，也不能静默扩大范围。若 Round B 发现 Round A 计划不足，应停在 Gate B 或回到 Gate A 重新确认。

## Reference 与 Template 加载

`references/` 是方法、步骤和判断标准。`templates/` 是可实例化模板。

执行对应 Round 前读取：

- Shared: `references/output-contract.md`、`references/writing-guidelines.md`
- Round A: `references/round-a-analysis-plan.md`、`templates/round-a-analysis-plan-template.md`
- Round B: `references/round-b-manual-build.md`、`templates/round-b-mechanism-dossier-template.md`、`templates/round-b-manual-template.md`、`templates/round-b-source-map-template.md`

当用户明确允许 subagent、并行 agent、委托执行或跨 session handoff 时，读取 `references/subagent-orchestration.md`。

## 写作原则

- 用中文书写手册；通用技术术语可保留英文。
- 围绕用户目标和可复用机制组织内容，不复刻源码目录。
- 正文必须解释“为什么这样设计”和“什么情况下会失败”，不能只列功能点。
- 区分【事实】【推断】【建议】【未确认】；不要用【建议】替代参考项目事实。
- 重要事实保留可回溯来源：路径、符号名、标题、配置键、测试名或行号。
- 小段关键片段可以进正文；完整或较长资产放 appendix。
- 最终手册必须包含 `01-architecture.md`，但 architecture 也要服从机制和证据要求。

## 工作量控制

Round A 必须设置深度预算：优先选择少量高价值 topic，每个 topic 深挖 1-3 个核心机制。项目过大时，建议分批或多个 session 完成。

如果发现新方向超出已确认范围，把它记录为额外发现或待确认事项，不静默扩大提取范围。

## Subagent / Handoff 辅助

默认不使用 subagent。

主 agent 始终负责机制选择、证据判断、范围控制、正文整合和最终质量。
