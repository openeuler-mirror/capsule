# 文档处理器

文档处理器将用户提供的文档集合（本地文件、URL 或整个目录）转化为一份整合后的 `structured.md`，供 PPT 流水线据此生成演示文稿。它是 Slidea 技能工作流的第一阶段：当用户提供的是材料而不只是主题时，该模块会在幻灯片规划开始前先消化这些材料。

## 运行时机

使用 Slidea 技能时，应同时提供源文件或 URL、受众和目标。如果希望将源文档中的图片用作插图，请提出复用源图片的要求。对于源码检出环境，应先完成[文档处理工作流](../../skill/slidea/references/doc_processor/process-doc.md)，再调用 PPT CLI。仅提供主题的技能请求会直接进入生成流程。

## 处理流程

从功能上看，处理器会执行以下操作：

1. 收集本地文件或下载所提供 URL 的内容，然后解析其中的文本。
2. 当合并后的文本少于当前阈值 65,536 个字符，且图片处理已禁用或解析未发现图片时，将解析后的文本直接写入 `structured.md`，跳过分块、摘要和章节草拟。
3. 对其他输入，将文本分块并生成摘要。技能随后使用这些摘要草拟、组装和审查 `structured.md` 中的章节。
4. 启用图片复用时，提取并过滤内嵌图片，再对剩余候选图片进行排序，以便用作幻灯片插图。

支持的输入包括 Office 文档（`.docx`、`.pptx`）、Markdown、HTML、纯文本、图片和 PDF。PDF 可通过多种解析引擎处理，也可选择使用 VLM 辅助引擎处理以图片为主的页面。

两条路径都会生成 `structured.md`。短输入路径会在主题标题下保留解析后的文本，完整路径则将其组织为章节。

## 输入

| 输入 | 说明 |
| --- | --- |
| `docs` | 本地文件、HTTP(S) URL、目录或输入列表。收集目录时，会包含目录直属的受支持文件，以及其下一层子目录中的受支持文件。 |
| `topic` | “理解后的 PPT 请求”，包含受众、目标、主题和风格。它影响摘要阶段对内容相关性的判断，因此主题描述越充分，结果就越有针对性。该字段必须只包含意图，绝不能包含文档摘要或大纲。 |
| `task_id` | 标识 `<output_root>/documents/` 下的文档处理工作区。 |
| `enable_vlm` | 默认为 `false`。当用户要求使用源文档中的插图时，技能会启用此选项。若未配置视觉模型，预处理会继续进行，但只处理文本。 |

## 输出

所有产物都位于 `<output_root>/documents/<task_id>/` 下，与 PPT 运行使用同一个输出根目录，可通过 `OUTPUT_DIR` 覆盖。

| 输出 | 说明 |
| --- | --- |
| `structured.md` | 最终整合的 Markdown，是主要产物。 |
| `doc_images.json` | 可选的候选图片排序列表，最多包含 30 项，每项包含 `path`、`description` 和 `score`。仅当评分步骤返回候选项时，才会写入该文件。 |
| 中间文件 | 完整流程的工作区可能包含 `chunks/`、`chunks/summaries.json`、`images/` 和 `meta.json`。技能会在组装完成后删除临时章节文件。 |

在短输入路径中，`preprocess()` 返回 `short_circuit=true` 和最终的 `structured_md_path`。在完整路径中，它返回 `short_circuit=false` 和 `structured_md_path=None`，随后由技能组装 Markdown。可选的候选图片列表来自后续的图片评分步骤。

## 交接至 PPT 流水线

在 Slidea 根目录下，使用请求文本和已完成 Markdown 文件的绝对路径运行 PPT 流水线。使用 `--research-mode skip` 可直接基于准备好的材料生成，而不额外进行网络研究。如果已生成图片列表，则添加 `--image-json`。

```bash
request=$(printf '%s\n' \
  'Create a quarterly review for the engineering team.' \
  '参考文档: /absolute/path/to/structured.md')
.venv/bin/python scripts/run_ppt_pipeline.py \
  --text "$request" --session-id "quarterly-review-$(date +%s)-$$" \
  --research-mode skip --image-json /absolute/path/to/doc_images.json
```

在 `--text` 中仅将 `structured.md` 作为内容来源。只交接文本时，省略 `--image-json`。流水线会将 JSON 复制到 PPT 运行目录中，并将其作为共享图片池，供各内容页挑选相关插图。生成期间，应确保 JSON 引用的图片文件始终可访问。选中的文档图片与网络图片、AI 生成图片共用每页的常规插图配额。参见[图片流水线设置](../configuration.md#image-pipeline)。

## 代码位置

- 格式读取器和 PDF 解析代码位于 [`core/utils/document_parser/`](../../core/utils/document_parser/)。
- 技能围绕其[预处理与图片评分辅助工具](../../skill/slidea/references/doc_processor/utils/)编排章节组装。上述命令会在该工作流完成后启动 PPT 生成。

## 维护重点

图片提取应始终由用户主动选择启用，处理产物应写入共享的 `OUTPUT_DIR`。交接内容包括 `--text` 中的 `structured.md`，以及可选的 `--image-json` 图片列表。
