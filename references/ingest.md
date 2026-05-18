# Ingest 运行文档

当用户要求 ingest、入库、消化、处理一个或多个原始资料时，加载本文件。

`Ingest` 的目标是：读取 raw source，提取知识，创建一对一 source note，更新相关 wiki 页面，更新 index 和 log，并归档 raw。

执行前先读取 `references/shared.md`。

## 输入

优先处理用户明确指定的资料。若用户没有指定资料，则扫描顶层 `inbox/`。

资料来源可以是：

- 已经位于顶层 `inbox/` 的文件。
- 用户提供的本地文件路径。
- 用户上传或附加的文件。
- 用户提供的网页 URL、网页视频 URL、在线文档 URL。
- 用户提供的音频、视频、图片、PDF、DOCX、PPTX 等媒体或文档。
- 用户直接粘贴的长文本、网页正文、访谈记录、邮件正文等内容。

除非资料已经在顶层 `inbox/`，否则必须先执行“外部输入归一化”，将资料保存为 `inbox/` 下的原始资料快照，再继续 ingest。

如果基础目录不存在，先加载并执行 `references/init.md`。

## 外部输入归一化

当用户从任意渠道提供需要消化的资料，而资料尚未位于顶层 `inbox/` 时，先将其物化为 `inbox/` 中的原始资料。

归一化规则：

- 本地文件路径：复制到 `inbox/`，不要改写原文件。
- 上传或附加文件：保存到 `inbox/`，保留原始格式和文件名；必要时加日期或短标题避免重名。
- 网页 URL：保存网页正文快照到 `inbox/*.md` 或 `inbox/*.html`，记录原始 URL、抓取时间、标题和作者/站点信息；远程图片可在后续标准化步骤本地化到 `Attachments`。
- 在线文档 URL：优先保存可导出的原文或快照到 `inbox/`，并记录 URL、访问时间和导出方式。
- 网页视频 URL：至少保存视频页面快照到 `inbox/`；若可获得 transcript、字幕或说明文字，也保存为辅助 raw 文件；若下载媒体文件，保存到 `inbox/` 并保留 URL。
- 音频/视频文件：保存原始媒体到 `inbox/`；转写文本只能作为辅助材料，不能替代原始媒体。
- 图片：保存原图到 `inbox/`；OCR 文本只能作为辅助材料。
- 纯文本粘贴内容：保存为 `inbox/session-YYYY-MM-DD-short-title.md`，并在文件头记录“来源：用户提供文本”“接收日期”。

归一化要求：

- 不要直接从外部输入生成 wiki 页面。
- 不要把转写、OCR、摘要或抓取正文当作唯一原始资料，除非原始渠道本身只提供文本。
- 若下载、抓取、转写或 OCR 失败，应记录失败原因，并继续基于已保存的 raw 可用内容处理。
- 归一化完成后，再从 `inbox/` 进入标准 Ingest 流程。

## 输出

一次 ingest 应同步产生或更新：

- `wiki/Sources/*.md`
- 一个或多个 `wiki/**/*.md`
- `wiki/index.md`
- `wiki/log.md`
- 必要时更新 `wiki/meta.md`
- 必要时本地化附件到 `Attachments`
- 原始资料从 `inbox/` 到对应 raw 子目录的迁移

## 步骤

### 1. 扫描 source

识别：

- 文件类型
- 标题
- 来源 URL
- 作者
- 发布时间或创建时间
- 是否重复
- 是否已有对应 source note
- 可能关联的 wiki 页面

规则：

- 同一资料已经归档或已有 source note 时，不重复 ingest；应更新已有 source note 或说明需要重新处理。
- 批量 ingest 时，每个 raw 文件生成独立 source note。
- 不把多个 raw 混成一个 source note。

### 2. 读取规范和既有知识

处理前先查看：

- `wiki/meta.md`
- 相关 `Templates`
- `wiki/index.md`
- 必要时查看 `Categories`
- 与本资料可能相关的已有 wiki 页面

目的：

- 复用既有分类、类型、标签和页面命名。
- 避免创建近义重复页面。
- 发现资料可能补充、挑战或更新的既有结论。
- 明确本次 ingest 应写入哪些页面。

### 3. 标准化 raw

允许：

- 为 Web Clipping 下载远程图片到 `Attachments`。
- 更新 Web Clipping 中的图片链接为本地链接。
- 保存网页全文 Markdown 快照。
- 从 PDF、DOCX、PPTX、图片中提取文本或 OCR。
- 记录提取失败或不完整之处。

禁止：

- 改写原始正文。
- 删除原始内容。
- 用摘要替代原始资料。
- 为了格式好看而改变原始资料的事实表达。

### 4. 直接基于 raw 提取知识

提取：

- 摘要
- 关键事实
- 关键论点
- 重要概念
- 涉及实体
- 术语定义
- 时间线
- 数据、数字、结论
- 与已有 wiki 页面的关系
- 冲突、不确定性和待澄清问题

要求：

- 区分事实、作者观点、推论和 Agent 综合判断。
- 重要数字、日期、引文、图表结论应保留定位信息。
- 资料未给出的作者、日期、出处不得猜测；写“不确定”。
- 如果资料本身是二手资料，应标记其二手性质。
- 对金融、投资、法律、医学等高风险内容，应保留来源语境，不输出未经来源支撑的确定性建议。

### 5. 生成或更新 source note

为每个 raw 文件生成一个一对一的 `wiki/Sources/*.md`。

要求：

- 使用合适的 Source 模板。
- `raw_path` 指向 ingest 后的最终 raw 路径。
- 正文中必须提供一个 Obsidian 可点击的原始资料链接，不要只依赖 frontmatter 的 `raw_path` 字符串。
- 摘要忠实于原资料。
- 明确列出可进入 wiki 的概念、实体、问题和结论。
- 链接本次创建或更新的 wiki 页面。
- 记录关键摘录或原文定位，方便回查。
- 若资料存在提取失败、缺页、乱码、图片缺失，应明确标记。

推荐正文结构：

```markdown
# {{title}}

## 原始资料

- Obsidian 链接：[[raw/...|打开原始资料]]
- 路径：`raw/...`

## 摘要

## 核心观点

## 关键事实

## 重要概念

## 涉及实体

## 可进入 wiki 的内容

## 已更新的 wiki 页面

## 关键摘录或定位

## 待澄清问题
```

### 6. 更新 wiki 页面

要求：

- 优先更新已有页面。
- 避免近义重复页面。
- 一个 wiki 页面可以综合多个 raw/source。
- 单一来源观点应标注来源，不要伪装成共识。
- 多个来源冲突时，记录冲突，不要静默覆盖。
- wiki 页面“来源”小节应链接到对应 source note。
- 更新已有页面时保留有价值的历史内容，只做必要整合。

页面选择规则：

- 稳定概念进入 `wiki/Concepts/`。
- 人物进入 `wiki/People/`。
- 公司、机构、项目组织进入 `wiki/Organizations/`。
- 论文进入 `wiki/Papers/`。
- 模型进入 `wiki/Models/`。
- 工具、软件、平台进入 `wiki/Tools/`。
- 项目、组合研究、长期任务进入 `wiki/Projects/`。
- 尚未回答或需要追踪的问题进入 `wiki/Questions/`。
- 跨资料综合结论进入 `wiki/Syntheses/`。
- 来源之间的矛盾进入 `wiki/Contradictions/`。

### 7. 归档 raw

source note 和 wiki 页面更新完成后，将原始资料从 `inbox/` 移动到对应目录：

```text
inbox/example.pdf -> raw/pdf/example.pdf
inbox/page.md -> raw/web/page.md
inbox/slides.pptx -> raw/pptx/slides.pptx
inbox/image.png -> raw/image/image.png
```

随后更新对应 source note 中的 `raw_path`。

### 8. 更新 index 和 log

更新 `wiki/index.md`：

- 增加重要新入口。
- 更新最近 ingest 的资料。
- 更新待处理问题。
- 对新增页面添加一行摘要。
- 删除或修正明显失效的入口，但不要无根据地删掉历史页面。

追加 `wiki/log.md`：

```markdown
## [2026-05-14] ingest | Example Title

- Ingest: `inbox/example.pdf`
- Archived: `raw/pdf/example.pdf`
- Source: `wiki/Sources/example.md`
- Wiki updated:
  - `wiki/Concepts/...`
  - `wiki/People/...`
- Tags/categories: reused `...`
- Notes: ...
```

## 完成检查

- raw 文件已归档到正确目录。
- source note 存在且 frontmatter 完整。
- wiki 页面已创建或更新。
- 新增分类、类型、标签已参考 `wiki/meta.md`。
- 关键事实有来源链路。
- 图片和附件本地可读，或已记录失败原因。
- 没有明显重复页面。
- `wiki/index.md` 已更新。
- `wiki/log.md` 已记录处理过程。
