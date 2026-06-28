# Round B Source Map Template

输出位置：

```text
extract/appendix/C-source-map.md
```

Source Map 是“结论 -> 证据”的回溯地图，不是文件清单。

## 模板

```markdown
# Source Map

## 说明

- 基准：
- 路径：
- 用法：

## <topic file>

### <机制或资产名>

写什么：一个可回溯机制或资产。

- 作用：支持正文中的哪个判断。
- 入口：`path` — 命令 / API / 组件 / 脚本 / 配置 / 调用点。
- 核心实现：`path` — `symbol/config/key/title`，职责。
- 测试/示例：`path` — 证明的行为；没有则写【未确认】。
- 资产：`path` — prompt / schema / template / protocol / checklist / config。
- 备注：行号漂移、版本限制、证据不足或与正文判断的关系。
```

## 写法要求

- 不得只写宽泛目录。
- 优先保留稳定定位点。
- 行号可选，但有行号时更好。
- 正文中的主要【事实】必须能在 source map 找到证据。
- 无法回溯的结论应在正文降级为【推断】或【未确认】。
