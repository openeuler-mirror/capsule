# 编辑已生成的演示文稿（阶段 3）

[English](page-editing.md)

流水线生成 PPTX 后，Slidea 技能可以修改标题、替换图片、调整布局、添加公式，或将某一页重绘为示意图，无需重新运行生成流程。你也可以手动编辑 SVG 源文件并导出 PPTX。

## 编辑生成的 SVG

可编辑页面的位置记录在该次运行的 `ppt.json` 中，字段名为 `svg_dir`。默认路径是 `output/<run_id>/slides/`。如果设置了 `OUTPUT_DIR`，以该次运行记录的路径为准。

- **原地修改。** 直接修改 `output/<run_id>/slides/` 下的 SVG 文件。请勿复制整个运行目录或导出到其他位置，因为用户打开的是 `ppt.json` 中记录的 PPTX 路径，另存副本会使用户仍然看到修改前的文件。
- **收到明确请求后再导出。** 修改会累积在 SVG 文件中。等用户发出完成指令（如 “export”、“done” 或“可以导出了”）后，再统一重新生成 PPTX。
- **无需重新运行流水线。** 编辑时无需再次调用 `run_ppt_pipeline.py`，已有的研究结果、大纲、提示词等生成状态会保留。

## 可编辑的内容

- 文本。用普通 SVG 文本元素编辑标题、正文和标签。
- 图片。替换 `<image>` 的引用，图片资源位于 `slides/images/`。
- 布局。在 1280×720 的画布上调整元素的几何属性、分组和间距。
- 公式。添加或替换[独立成行的公式](formula-rendering_CN.md#add-or-replace-a-formula)。
- 示意图。将某一页重绘为架构图、流程图、时序图或结构图。

## 替换图片

如果你提供 URL 或本地文件，智能体可以直接使用。如果你描述了想要的图片，智能体会用可用的图片搜索工具查找，必要时可回退到已配置的内置 Tavily 搜索。搜索返回多张候选图时，智能体会展示带标签的预览，等待你用标签或 URL 选择。搜索不可用时，请直接提供 URL 或本地文件。

选定后，将图片保存到 `slides/images/`，并把目标 `<image>` 元素的 `href` 更新为 `images/<filename>`。检查图片能否打开，以及它是否适合放入预定区域。和编辑文本或布局一样，修改 SVG 后须明确请求才会重新导出。

<a name="re-export-the-pptx"></a>

## 重新导出 PPTX

### `scripts/svg_to_pptx.py`

编辑完成后，从 Slidea 根目录运行导出工具。使用 `ppt.json` 中的 `svg_dir` 和 `topic`，并将 `pptx_path` 所在的目录设为输出目录。

```bash
.venv/bin/python scripts/svg_to_pptx.py "<svg_dir>" -o "<run_id_dir>" -n "<topic>"
```

- 可以传入包含幻灯片的目录，也可以直接传入单个 SVG 文件。
- `-n` 接收原始主题。命令行工具会按生成流水线的规则确定文件名。
- `-o` 将产物导出到运行目录，从而更新原始 PPTX。若输入为幻灯片目录，省略 `-o` 时会把 PPTX 写到 `slides/` 中。
- SVG 引用的图片在导出时内嵌，磁盘上的 SVG 文件仍然小巧且可编辑。

### 重绘示意图

技能附带[制图基础](../skill/slidea/references/diagram-basics.md)和[布局指南](../skill/slidea/references/diagram-layouts/)，涵盖架构图、流程图、时序图和结构图。[编辑工作流](../skill/slidea/references/agent-edit.md)说明了 SVG 的限制以及如何保护模板元素。

## 适用范围

- 逐页编辑基于默认的 SVG 渲染流程。采用 HTML 渲染流程的任务会保留逐页的 HTML 和 PDF 产物，不适用此编辑方法。
- `slides/prompts/` 中的逐页提示词记录可供参考，编辑过程无需重新生成这些记录。
- 若要从大纲重新生成某一页，使用[补丁渲染](cli.md#2-scriptspatch_render_missingpy)。它会重新生成 PPTX，并替换所选页面的 SVG。
