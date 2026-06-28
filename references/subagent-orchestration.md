# Subagent Orchestration

用于在大工作量提取任务中降低上下文压力。该文件只在用户明确允许 subagent、并行 agent、委托执行或跨 session handoff 时读取。

Subagent 只辅助事实扫描、机制卡片草案和资产摘录；不改变 Round gate、输出契约和主 agent 对最终产物的责任。

## 适用条件

同时满足以下条件时，才建议使用 subagent 或手工 handoff：

- 当前 Round 的 topic 多、源文件多，或上下文压力高。
- 任务能拆成互不重叠的事实扫描、机制证据收集或资产摘录。
- 主 agent 能保留机制选择、范围控制、正文整合和最终质量判断。

## 主 agent 职责

主 agent 必须亲自负责：

- 读取并解释 `SKILL.md` 和当前 Round required references。
- 控制 Round gate，不让 subagent 改变 Round 边界。
- 判断是否扩大、缩小或冻结提取范围。
- 选择哪些机制进入正式手册。
- 统一顶层模型、写作口径和用户目标适配。
- 合并 subagent 或 handoff 结果。
- 写入共享文件和最终正文。

共享文件包括：

- `README.md`
- `01-architecture.md`
- `appendix/C-source-map.md`
- `appendix/_process/*.md`

## 可委托任务

优先委托以下任务：

- Explorer：只读扫描指定路径，输出事实、来源路径、资产、风险和未确认点。
- Mechanism Scout：围绕一个候选机制收集问题场景、工作流、关键实现、失败模式和证据定位点。
- Asset Extractor：摘录 prompt、schema、template、protocol、命令格式、检查清单或配置片段，并说明来源和使用位置。

不要把整个 Round 委托给 subagent。不要让多个 subagent 同时写共享文件。不要让 subagent 决定扩大提取范围。不要把 subagent 草稿直接当作正式 topic。

## 委托输入

每个委托任务必须写清：

- 任务目标。
- 允许读取的路径或文件组。
- 是否允许修改文件；默认只读。
- 输出格式。
- 必须保留的来源路径和稳定定位点。
- 必须识别的资产类型。
- 不得执行的范围扩张。

## Subagent 输出格式

要求 subagent 使用以下结构返回：

```md
## 扫描范围

## 可确认事实

## 候选机制

### <机制名>

- 问题场景:
- 实际选择:
- 工作流 / 数据流 / 状态流:
- 关键实现证据:
- 关键资产:
- 失败模式与边界:
- 复用判断:
- 未确认事项:

## 风险和未确认点

## 来源路径
```

## Non-subagent 环境替代

当环境不支持 subagent 时，把同样的委托任务写成 handoff note，由人工在新 session 或其他 coding agent 环境中执行。

handoff note 至少包含：

- 当前 Round 和目标。
- 允许读取的路径。
- 只读限制或允许修改的文件。
- 期望输出格式。
- 回传给主 session 的文件路径或结论摘要。

主 session 仍负责机制选择、正文整合、共享文件更新和 gate 报告。
