# Output Contract

本文件定义 github-extract2 最终产物的目录、命名、证据和写作契约。Round A 用它制定计划，Round B 用它完成交付。

核心目标：最终手册必须能让用户理解并改造参考项目中的高价值机制，而不是只获得结构完整的摘要。

## 目录结构

默认在参考项目目录的同级创建固定名称 `extract/`：

```text
extract/
├── README.md
├── 01-architecture.md
├── 02-<topic>.md
├── 03-<topic>.md
├── NN-design-decisions.md        # 如需要
└── appendix/
    ├── _process/
    │   ├── round-a-analysis-and-plan.md
    │   └── round-b-mechanism-dossier.md
    ├── A-<asset>.md
    ├── B-<asset>.md
    └── C-source-map.md
```

约定：

- `README.md` 和 topic pages 是正式手册。
- `01-architecture.md` 必须存在，是 architecture topic。
- `NN-design-decisions.md` 只收跨两个以上 topic 的横切决策。
- `appendix/_process/round-a-analysis-and-plan.md` 是 Round B 的范围契约。
- `appendix/_process/round-b-mechanism-dossier.md` 是 Round B 的机制证据工作底稿。
- `appendix/C-source-map.md` 是机制级证据索引，不是文件清单。
- 关键 prompt、schema、template、protocol、命令格式、检查清单、配置或长代码片段放入 appendix。

不创建单独恢复日志。若任务中断，后续执行者从 Round A 计划、机制 dossier、已完成正文和 source map 恢复。

## 正式手册边界

正式手册描述当前结论，不描述执行历史：

- 不写批次、进度、恢复点或施工状态。
- 不用“本轮扫描发现”替代内容判断。
- 不把 source map 或过程文件当作正文的替代品。
- 不把用户项目建议写成参考项目事实。

文档更新时重写为当前正确状态；不要追加历史说明。历史只属于 changelog、ADR、decision log 或 `_process/`。

## Round A 产物

Round A 只产出一份过程文档：

```text
extract/appendix/_process/round-a-analysis-and-plan.md
```

该文档必须完整包含：

- 参考项目分析。
- 用户需求梳理。
- 需求匹配与差异。
- 候选 topic 和核心机制。
- 深扫范围。
- 关键资产处理计划。
- 明确省略范围。
- Round B 执行计划。

Round A 结束后必须停在 Gate A，等待用户确认。

## Round B 产物

Round B 至少创建或更新：

- `README.md`
- `01-architecture.md`
- topic pages
- `NN-design-decisions.md`，如 Round A 确认需要
- `appendix/C-source-map.md`
- `appendix/_process/round-b-mechanism-dossier.md`
- 必要资产 appendix

Round B 结束时正式手册必须可交付。没有额外 Round 负责补全质量缺口。

## README 必含内容

README 是导航中枢，至少包含：

- 定位：本手册是什么、不是什么、服务什么用户目标。
- 基准：commit、版本、扫描日期或其他可验证锚点。
- 阅读路径：最低阅读集、完整阅读集、速查模式。
- 速查表：以“我想知道 X -> 去哪篇”组织。
- 写作约定：结论标识、引用和资产规则。
- 与原项目的关系：是否修改原项目、自包含程度、覆盖边界。
- 覆盖范围：已覆盖、未覆盖、省略原因和后续重开条件。

## Architecture Topic 必含内容

`01-architecture.md` 解释项目的顶层模型，但不能停在模块图。

必须包含：

- 项目解决的问题。
- 顶层组成、边界和职责。
- 主要工作流、数据流或状态流。
- 核心理解模型：数据模型、协议、角色模型或生命周期。
- 关键架构约束及违反后果。
- 代表性证据来源。
- 对用户项目的复用或改造判断。
- 覆盖边界和未确认事项。

## Topic Page 完成标准

每篇 topic 只处理一个相对独立的机制、模块或设计主题。结构可以灵活，但必须覆盖该 topic 的核心机制。

一个 topic 只有功能摘要、文件列表、路径介绍、术语解释或建议清单时，不合格。

每个核心机制必须包含：

- 问题场景：没有该机制会出现什么失败、复杂度或维护问题。
- 实际选择：参考项目采用了什么方案。
- 替代方案与取舍：项目显式否决或可从实现推断放弃了什么。
- 工作流或数据流：输入、处理、状态变化、输出。
- 关键实现证据：路径 + 符号名/标题/配置键/测试名/行号或其他稳定定位点。
- 失败模式与边界：异常路径、并发、缓存、解析、权限、规模或维护风险。
- 复用判断：直接复用、改造复用、仅参考或不建议复用。

## Design Decisions Topic 触发条件

当两个以上 topic 共享同一约束、协议、数据模型、状态模型、错误处理策略、缓存策略、并发模型、扩展机制或关键权衡时，创建 `NN-design-decisions.md`。

每条决策至少说明：

- 它解决的问题。
- 参考项目的实际选择。
- 替代方案与取舍。
- 影响的 topic 或机制。
- 实现证据。
- 对用户项目的复用判断。

## Source Map 必含内容

`appendix/C-source-map.md` 按 topic 分组，再按机制或资产分组。它是“结论 -> 证据”的回溯地图。

每个机制至少记录：

- 作用：支持正文中的哪个判断。
- 入口：用户入口、命令、API、组件、脚本、配置或调用点。
- 核心实现：函数、类、常量、数据结构、协议、prompt、schema、template 或配置键。
- 测试/示例：能证明行为的测试、fixture、示例、文档或运行入口；没有则写【未确认】。
- 资产：影响机制的 prompt、schema、template、config、command format、checklist 或静态资源；没有可省略。
- 备注：行号漂移、版本限制、证据不足、运行行为未验证或与正文判断的关系。

不得只写宽泛目录，例如只写 `skills/`、`src/`、`docs/`。必须保留稳定定位点。

## 资产规则

以下内容是默认候选资产：

- prompt
- schema
- template
- protocol
- command format
- checklist
- config profile
- hook/event model
- test fixture
- representative code snippet

处理方式必须在 Round A 确认，并在 Round B 执行：

- 原文收录：资产本身可直接复用，且长度可控。
- 片段引用：资产较长，但关键约束或协议需要保留原貌。
- 改写说明：资产不宜复制，但其结构和意图有参考价值。
- 仅作参考：资产对用户目标弱相关或质量不足。
- 省略：与用户目标无关，并写明原因。

不能用“改写说明”吞掉关键细节。若资产是机制运行所需协议，应至少保留关键片段或字段结构。

## 结论标识

使用四类标识：

- 【事实】可由参考项目支持。
- 【推断】基于事实作出的解释、归纳或设计原因判断。
- 【建议】面向用户项目提出的新方案。
- 【未确认】当前证据不足。

设计原因除非项目明确说明，否则写成【推断】。
