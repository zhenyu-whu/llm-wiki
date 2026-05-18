---
name: llm-wiki
description: "Use this skill for LLM wiki or Markdown knowledge vault work: initializing a vault, ingesting or digesting raw materials into traceable Markdown notes, querying existing wiki knowledge with citations, or running wiki maintenance such as lint, duplicate checks, broken-link checks, and conflict checks. Also use when the user explicitly asks to use an LLM wiki skill, process sources into a wiki, query a vault, or maintain wiki content."
---

# LLM Wiki

本 skill 服务于通用 LLM wiki / Markdown knowledge vault 工作。目标是把原始资料消化为可追溯、可维护、可交叉链接的 Markdown 知识库。

## 语言

始终使用中文输出，除非原文术语、代码、标题或专有名词必须保留原语言。

## 启动流程

收到任务后，先判断任务类型，再读取对应运行文档。除非任务只是修改路由本身，否则先读取 `references/shared.md`，再读取具体运行文档。

| 任务类型 | 运行文档 |
|---|---|
| 初始化 vault、创建目录、第一次配置、补齐基础结构 | `references/init.md` |
| ingest、入库、消化、处理一个或多个原始资料 | `references/ingest.md` |
| 基于 wiki 回答问题、检索已有知识、生成可引用答案 | `references/query.md` |
| 健康检查、lint、查重、找断链、找冲突、维护 wiki | `references/lint.md` |

## 加载规则

- 只加载当前任务必要的运行文档。
- 任务跨阶段时按顺序加载。例如：初始化后 ingest，先读 `shared.md` 和 `init.md`，再读 `ingest.md`。
- 顶层运行阶段只包括 `Init`、`Ingest`、`Query`、`Lint`；不要把 `Ingest` 内部步骤拆成新的顶层阶段。
- 如果用户要求修改 schema、模板或运行文档，直接修改本 `SKILL.md` 或 `references/*.md`，并保持本路由表同步。

## 全局红线

- 不要改写、摘要覆盖或删除 `raw` 原始资料。
- 不要编造来源、作者、日期或结论。
- 不要删除用户已有内容，除非用户明确要求。
- 不要把 `wiki/Sources` 的 source note 当作原始资料。
- 不要把单篇资料观点直接写成 wiki 最终结论，除非明确标注来源。
- 任意渠道提供的外部资料若要进入 wiki，必须先保存到顶层 `inbox/`，再按 `Ingest` 处理。
