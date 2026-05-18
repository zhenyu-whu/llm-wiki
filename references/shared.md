# Shared 运行规则

本文件保存 `Init`、`Ingest`、`Query`、`Lint` 共用的规则。执行具体任务时，先读本文件，再读对应运行文档。

## 架构

当前 vault 采用 Karpathy `LLM Wiki` 模式的三层结构：

- `raw sources`：原始资料层，是事实依据的最终来源。
- `wiki`：LLM 维护层，保存 source notes、知识页、索引、日志和受控词表。
- `schema`：约束 Agent 行为的规则，由本 skill 的 `SKILL.md` 和 `references/*.md` 组成。

核心操作是 `Ingest`、`Query`、`Lint`。本 skill 额外增加 `Init` 作为初始化阶段。

## raw sources

`raw/` 是原始资料区，是事实依据的最终来源。

`inbox/` 是顶层待处理入口，用于暂存尚未 ingest 的外部资料快照。Ingest 完成后，资料应从 `inbox/` 移动到 `raw/` 下对应类型目录。

允许：

- 向顶层 `inbox/` 新增待处理资料。
- ingest 完成后，把资料从 `inbox/` 移动到 `raw/` 下对应类型目录。
- 对 Web Clipping 做本地化标准化：下载远程图片到 `Attachments`，并更新图片链接为本地链接。
- 为 PDF、DOCX、PPTX、图片等提取文本或 OCR 结果，作为 ingest 的辅助材料。

禁止：

- 改写原始正文。
- 删除原始内容。
- 用摘要覆盖原始资料。
- 删除已归档资料，除非用户明确要求。
- 在没有更新对应 source note 的情况下移动或重命名已归档资料。

## wiki

`wiki/` 是 LLM 维护层，保存：

- `wiki/Sources/`：一对一 source note。
- `wiki/Concepts/`、`wiki/People/`、`wiki/Organizations/` 等知识页。
- `wiki/index.md`：内容入口。
- `wiki/log.md`：时间线维护日志。
- `wiki/meta.md`：受控词表和命名规范。

Wiki 页面必须保留来源链路。发现冲突时，不要静默覆盖，应记录冲突和不确定性。

## Source Note Frontmatter

```yaml
---
title:
type: source
source_type: web | pdf | docx | pptx | image | audio | video | other
status: ingested
raw_path:
url:
author:
created:
ingested:
categories: []
topics: []
entities: []
tags: []
wiki_pages: []
---
```

## Wiki 页面 Frontmatter

```yaml
---
title:
type: concept | person | organization | paper | model | tool | project | question | synthesis | contradiction
status: active
categories: []
topics: []
tags: []
sources: []
created:
updated:
---
```

## 命名和链接

- 文件名应清晰、稳定、可读。
- 使用 Obsidian 双链连接页面：`[[LLM Wiki]]`。
- Source note 应链接到相关 wiki 页面。
- Wiki 页面应在“来源”小节链接回 source note。
- 同一实体只保留一个主页面；别名通过 frontmatter `aliases` 或正文说明处理。
- 不确定的关系放入“待澄清问题”。

推荐文件名：

```text
wiki/Sources/2026-05-14-karpathy-llm-wiki.md
wiki/Concepts/LLM Wiki.md
wiki/People/Andrej Karpathy.md
wiki/Papers/Attention Is All You Need.md
```

避免：

```text
untitled.md
summary.md
new note.md
paper1.md
```

## 冲突处理

当多个来源之间存在冲突时：

1. 不要直接覆盖旧结论。
2. 在相关 wiki 页面中标记不确定性。
3. 必要时创建或更新 `wiki/Contradictions/*.md`。
4. 记录冲突来源、不同说法、可能原因、当前判断。
5. 若无法判断优先级，保留并列说法，标记“当前无法判断”。

## 共用行为约束

- 不要编造来源、作者、日期或结论。
- 不确定时明确标记“不确定”。
- 不要把 source note 当作原始资料。
- 不要把单篇资料观点直接当作 wiki 最终结论。
- 不要在没有必要时创建新分类、新标签、新目录。
- 不要删除用户已有内容。
- 不要重写已归档的 raw 原始资料。
- 不要随意修改 `Categories` 和 `Templates`。
- 更新已有 wiki 页面时，保留有价值的历史内容，只做必要整合。
- 不要把聊天中的临时推理自动写入 wiki，除非用户要求或任务明确是写回。
- 不要用外部搜索替代 raw ingest；任意渠道提供的外部资料若要进入 wiki，必须先保存到顶层 `inbox/`。
