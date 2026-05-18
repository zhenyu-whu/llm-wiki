# Init 运行文档

当用户要求初始化、建目录、第一次设置，或执行其他操作前发现基础结构缺失时，加载本文件。

`Init` 是本 skill 在 Karpathy `LLM Wiki` 三个核心操作之外额外增加的启动阶段。它只负责建立工作台，不产生事实性知识结论。

执行前先读取 `references/shared.md`。

## 目标

- 创建 LLM wiki 的最小可用目录结构。
- 创建 `wiki/index.md`、`wiki/log.md`、`wiki/meta.md` 的初始文件。
- 在模板不存在时创建最小可用模板。
- 为后续 `Ingest`、`Query`、`Lint` 提供稳定入口。

## 推荐目录结构

```text
inbox/

raw/
  web/
  pdf/
  docx/
  pptx/
  image/
  audio/
  video/
  other/

wiki/
  index.md
  log.md
  meta.md

  Sources/
  Concepts/
  People/
  Organizations/
  Papers/
  Models/
  Tools/
  Projects/
  Questions/
  Syntheses/
  Contradictions/

Categories/
Templates/
Attachments/
README.md
```

## 执行步骤

1. 扫描当前目录，确认是否已有 `inbox/`、`raw/`、`wiki/`、`Templates/`、`Categories/`、`Attachments/`。
2. 只创建缺失目录，不移动或删除用户已有文件。
3. 创建或补齐以下目录：
   - `inbox`
   - `raw/web`
   - `raw/pdf`
   - `raw/docx`
   - `raw/pptx`
   - `raw/image`
   - `raw/audio`
   - `raw/video`
   - `raw/other`
   - `wiki/Sources`
   - `wiki/Concepts`
   - `wiki/People`
   - `wiki/Organizations`
   - `wiki/Papers`
   - `wiki/Models`
   - `wiki/Tools`
   - `wiki/Projects`
   - `wiki/Questions`
   - `wiki/Syntheses`
   - `wiki/Contradictions`
   - `Categories`
   - `Templates`
   - `Attachments`
4. 若 `wiki/meta.md` 不存在，创建受控词表初版。
5. 若 `wiki/index.md` 不存在，创建主入口，并保留“最近 ingest”“重要知识页”“待处理问题”占位。
6. 若 `wiki/log.md` 不存在，创建维护日志，并记录初始化操作。
7. 若 `Templates/` 为空，可以创建最小模板；已有模板不得覆盖。
8. 若 `Categories/` 为空，可以创建少量稳定入口页；已有分类页不得重构。
9. 完成后检查目录和链接是否可被 Obsidian 正常识别。

## `wiki/meta.md` 初始词表

至少包含：

```yaml
source_type:
  - web
  - pdf
  - docx
  - pptx
  - image
  - audio
  - video
  - other

type:
  - source
  - concept
  - person
  - organization
  - paper
  - model
  - tool
  - project
  - question
  - synthesis
  - contradiction

status:
  - draft
  - active
  - ingested
  - needs-review
  - archived
  - superseded
```

## 最小模板

只在模板不存在时创建。推荐：

- `Templates/Source Note Template.md`
- `Templates/Concept Template.md`
- `Templates/Question Template.md`
- `Templates/Contradiction Template.md`

模板应简洁，不要替人类预设复杂分类。

## 日志格式

初始化后追加或创建：

```markdown
## [2026-05-14] init | Vault structure

- Created directories: ...
- Created files: ...
- Notes: ...
```

## 禁止事项

- 不读取外部资料来生成知识页。
- 不把 README、skill 文档或运行规则文档当成 source note。
- 不创建没有来源支撑的概念结论页。
- 不覆盖已有 `wiki/meta.md`、模板或分类页。
- 不删除或移动用户已有文件。

## 完成检查

- 推荐目录结构存在。
- `wiki/index.md` 存在。
- `wiki/log.md` 存在。
- `wiki/meta.md` 存在。
- 只创建缺失内容，没有覆盖用户已有内容。
