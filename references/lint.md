# Lint 运行文档

当用户要求健康检查、lint、查重、找断链、找冲突、整理 wiki，或 wiki 规模增长后需要维护时，加载本文件。

`Lint` 的目标是：检查 wiki 的结构健康、来源链路、重复页面、过期结论、冲突和维护日志，并进行低风险修复。

执行前先读取 `references/shared.md`。

## 输入

- `wiki/index.md`
- `wiki/log.md`
- `wiki/meta.md`
- `wiki/Sources/`
- 所有 wiki 知识页
- 必要时检查 `raw/`

如果 wiki 基础结构不存在，先加载并执行 `references/init.md`。

## 检查范围

- 页面是否缺少 frontmatter。
- `wiki/Sources` 是否一对一对应 raw。
- source note 的 `raw_path` 是否存在。
- wiki 页面是否缺少“来源”小节。
- 是否有孤立页、断链、重复页。
- 是否有重要概念被多次提及但没有独立页面。
- 是否有旧结论被新来源挑战但未标记。
- 是否有同一实体的多个命名。
- `wiki/index.md` 是否漏掉重要页面。
- `wiki/log.md` 是否缺少最近操作。
- `wiki/meta.md` 是否出现近义重复标签或类型。
- `Categories` 和 `Templates` 是否被不必要地扩张。

## 允许的维护动作

- 小范围修正断链、frontmatter、index、log。
- 对缺来源的结论标记“待核验”。
- 对明显过期的页面标记 `status: needs-review` 或在正文中说明。
- 对冲突信息创建或更新 `wiki/Contradictions/`。
- 对重复页面提出合并方案；若风险低且来源清楚，可以执行合并。

## 谨慎动作

以下操作除非用户明确要求，否则只提出方案，不直接执行：

- 删除页面。
- 大规模重命名页面。
- 合并来源复杂的页面。
- 重构 `Templates/`。
- 重构 `Categories/`。
- 改写大量既有结论。

## 冲突检查

当多个来源之间存在冲突：

1. 不直接覆盖旧结论。
2. 在相关 wiki 页面中标记不确定性。
3. 必要时创建或更新 `wiki/Contradictions/*.md`。
4. 记录冲突来源、不同说法、可能原因、当前判断。
5. 若无法判断优先级，保留并列说法，标记“当前无法判断”。

## 输出格式

Lint 输出应包含：

- 检查范围。
- 发现的问题。
- 已修复的问题。
- 未修复但建议处理的问题。
- 涉及的文件列表。

完成维护后，应追加 `wiki/log.md`：

```markdown
## [2026-05-14] lint | Scope

- Checked: ...
- Fixed: ...
- Needs review: ...
- Notes: ...
```

## 完成检查

- 明确检查范围。
- 明确已修复和未修复问题。
- 对风险较高的合并、删除、重命名不擅自执行。
- 已更新 `wiki/index.md`、`wiki/log.md`，或说明为什么无需更新。
