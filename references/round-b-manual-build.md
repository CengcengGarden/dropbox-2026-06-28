# Round B - 构建可交付提取手册

Round B 的目标是按 Round A 确认的范围创建可交付手册。Round B 不是草稿阶段；所有质量要求都必须在 Round B 内满足。

不得把机制覆盖、证据回溯、资产保留、自包含性或交付前检查推迟给额外轮次。

## 开始前

读取：

- `references/output-contract.md`
- `references/writing-guidelines.md`
- `references/round-b-manual-build.md`
- `templates/round-b-mechanism-dossier-template.md`
- `templates/round-b-manual-template.md`
- `templates/round-b-source-map-template.md`
- `extract/appendix/_process/round-a-analysis-and-plan.md`

必须把 Round A 产物作为范围契约。若 Round A 文件不存在或不足以执行，停止并要求先完成或修正 Round A。

## 执行顺序

### 1. 建立正式手册骨架

创建或更新：

- `README.md`
- `01-architecture.md`
- `appendix/C-source-map.md`
- `appendix/_process/round-b-mechanism-dossier.md`

骨架只提供锚点，不能标记完成。

### 2. 按 topic 深扫和写作

对 Round A 确认的每个 topic：

1. 深扫 Round A 指定来源。
2. 在 mechanism dossier 中写机制卡片。
3. 判断关键资产是否需要正文片段或 appendix。
4. 写 topic 正文。
5. 更新 source map。
6. 必要时回写 README、architecture 和 design decisions。

不得新增 Round A 未确认的正式 topic。若确实需要新增，停止并请用户确认范围。

### 3. 定稿

Round B 结束前必须完成：

- README 的阅读路径、速查表、覆盖范围。
- architecture 的顶层模型、关键约束、主要风险。
- topic pages 的机制正文。
- design decisions，如 Round A 确认需要。
- source map 的机制级证据索引。
- 关键资产 appendix。

## Mechanism Dossier

写入：

```text
extract/appendix/_process/round-b-mechanism-dossier.md
```

它是机制证据工作底稿，不是正式正文。作用是防止正文变成高层总结。

每个核心机制写入正文前，必须先形成机制卡片。卡片必须包含：

- 机制名。
- 对应 topic。
- 用户目标相关性。
- 问题场景：没有它会怎样。
- 参考项目实际选择。
- 替代方案与取舍。
- 工作流、数据流或状态流。
- 关键实现证据：路径 + 符号名/标题/配置键/测试名/行号。
- 关键资产：prompt、schema、template、protocol、命令格式、检查清单、配置或测试。
- 失败模式与边界。
- 复用判断：直接复用、改造复用、仅参考或不建议复用。
- 未确认事项。

如果一个 topic 没有至少一张合格机制卡片，删除、合并或回到 Gate A 重定范围。

## Topic 完成标准

一个 topic 标记完成前，必须同时满足：

- 正文覆盖该 topic 的核心机制卡片结论。
- 正文不是机械复刻卡片，而是形成可读论证。
- 每个主要事实有稳定证据定位点。
- 关键资产已按 Round A 决策收录、片段引用或说明省略原因。
- 说明失败模式、边界或质量风险。
- 明确复用判断。
- source map 已更新。
- README、architecture 或 design decisions 中受影响的全局结论已回写。

只有功能摘要、文件列表、目录介绍、建议清单或高层原则的 topic，不得视为完成。

## 交付前自检

这是 Round B 内部检查，不是额外 Round。

检查：

- 是否覆盖 Round A 计划。
- 是否每个 topic 都有机制卡片。
- 是否每个主要机制都能从 source map 回溯。
- 是否关键资产已处理。
- 是否存在机械填表式正文。
- 是否存在建议替代事实。
- 是否明确未确认事项和省略范围。

发现问题时直接回到对应 topic 重写。若需要扩大范围，停止并请用户确认。

## Gate B

Round B 结束后停止，向用户报告：

- 已创建或更新的正式手册文件。
- 已完成的 topic、核心机制和资产。
- 明确省略或未覆盖的范围。
- 剩余未确认事项。
- 是否建议接受交付，或需要另起 Round A/B 处理新增范围。
