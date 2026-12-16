# 快速入门

[English](quickstart.md)

本指南介绍开始使用 Slidea 的最快方法。推荐先安装并使用技能，也可以直接从源码运行。

## 功能概览

除了根据需求生成演示文稿，Slidea 目前还支持以下功能。

- **基于文档生成**。提供一批文件或 URL 后，Slidea 会先将它们汇总成一份结构化文档，再据此生成演示文稿。从文档中提取的图片可以用作幻灯片插图。参见[文档预处理](core/document-processor.md)。
- **复刻视觉风格**。提供参考 PPTX 后，Slidea 会沿用参考文稿的色彩、字体排版、布局规则和装饰元素，替代内置模板。参见[样式包工作流](cli.md#3-style-pack-workflow)。
- **内置模板**。根据主题自动选择七种现成风格之一，包括浅色通用、深色通用、红色政治、蓝色学术、幼小科普、中文艺术和英文艺术。参见 [SVG 渲染流程](svg-route.md#built-in-templates)。
- **数学公式**。将独立成行的 LaTeX 公式渲染为透明 PNG，再作为图片嵌入幻灯片。参见 [LaTeX 公式渲染](formula-rendering_CN.md)。
- **生成后逐页编辑**。直接编辑生成的 SVG，即可修改文案、替换图片、调整布局，或把某页重绘为示意图，无需重新运行整条流水线。参见[编辑已生成的演示文稿](page-editing_CN.md)。
- **独立运行深度研究**。只需要研究报告时，可以通过命令行或已安装的技能单独运行递归研究引擎。参见[深度研究命令行](cli.md#4-scriptsrun_deep_researchpy)。
- **多种图片来源**。支持网页图片搜索、AI 生成图片（远程 API 或本地 ComfyUI）及文档图片，并按页评分和分配。参见[配置参考](configuration_CN.md#image-pipeline)。

## 推荐方式：将 Slidea 安装为技能

Slidea 主要面向智能体环境，设计为安装后以技能的形式运行。

如果宿主智能体支持本地技能，先按该平台的流程安装。Slidea 的安装步骤见 [skill/slidea/INSTALL.md](../skill/slidea/INSTALL.md)。

技能安装完成后，按以下步骤操作。

1. 在已安装的 Slidea 技能目录中填写 `.env` 的必需配置。
2. 重启智能体，让它重新加载技能。
3. 按宿主智能体支持的技能调用语法调用 Slidea。

在支持斜杠命令的环境中，可以这样调用。

```text
/slidea create a PPT about AI agents for product, engineering, and business leaders
```

具体命令语法取决于宿主智能体。智能体会加载 Slidea，在需要时询问缺失的信息，然后运行演示文稿生成流水线，直到产出最终文件。

## 从源码开发或运行

如果你要参与 Slidea 开发或在本地调试，直接从当前源码目录运行。

## 前置条件

- Python 3.11 或更高版本
- Git
- 已配置的默认 LLM API

以下配置可按需启用。

- 用于搜索的 Tavily API 密钥
- 嵌入模型配置，或设置 `DISABLE_EMBEDDING=true`
- 用于图片评分、文档图片筛选及可选视觉审查的 VLM 配置
- 为幻灯片生成 AI 插图的图片生成后端（远程 API 或本地 ComfyUI）

环境变量及默认值见[配置参考](configuration_CN.md)。

## 初始化本地运行环境

在项目根目录执行以下命令。

```bash
python3 scripts/install/install.py
```

安装程序会创建 `.venv`，安装默认 SVG 渲染流程所需的 Python 依赖，按需创建 `.env`，并写入安装完成标记。其他渲染流程为可选功能，需要单独启用，详见仓库 README。

## 配置环境

至少在 `.env` 中填写以下字段。

```env
DEFAULT_LLM_MODEL=...
DEFAULT_LLM_API_KEY=...
DEFAULT_LLM_API_BASE_URL=...
```

启动流水线必须配置 `DEFAULT_LLM`，常规使用也只需这组配置。

推荐模型如下。

- `DEFAULT_LLM_MODEL` 可使用 `kimi-k3`（首选）、`google/gemini-3.1-pro-preview`、`GLM-5.2` 或 `deepseek-v4-pro`。
- `DEFAULT_VLM_MODEL` 可使用 `kimi-k3`（首选）、`kimi-2.5` 或 `kimi-2.6`。

本地运行建议采用以下最小配置。

```env
DISABLE_EMBEDDING=true
USE_CACHE=true
```

配置任一图片生成后端后，AI 图片生成才会启用。参见[配置参考](configuration_CN.md#image-pipeline)。

## 先试运行

启动完整流水线前，先检查运行环境是否满足要求。

```bash
.venv/bin/python scripts/run_ppt_pipeline.py --text "test request" --dry-run
```

预期结果如下。

- 命令行返回 JSON。
- 顶层 `stage` 为 `completed`。
- 返回数据包含 `preflight`。
- 缺少可选功能时会发出警告，试运行仍可完成。

## 运行完整流水线

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --text "Create a Chinese PPT about AI agent opportunities for product and engineering leaders" \
  --session-id local-demo
```

默认的 `--stages all` 会依次执行以下步骤。

1. 解析并澄清需求
2. 收集参考资料并按需开展研究
3. 生成 PPT 创作思路
4. 生成大纲
5. 渲染 SVG
6. 检查 SVG 质量并定稿
7. 导出原生 PPTX

## 收到用户输入后恢复运行

如果完整流水线以 `stage: "input_required"` 暂停，先向用户提出返回结果中的问题。

收到答复后，使用以下命令继续。

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --resume "<user response>" \
  --session-id local-demo
```

请沿用中断前的 `session-id`。原有的 `run_id` 会自动恢复。

恢复时，输入类型与载荷字段的对应关系如下。

- `question` -> `answer`
- `select` -> `selection`
- `edit_text` -> `text`

通过命令行简单调用时，问答和文本编辑流程均可直接用 `--resume "<text>"` 传入用户答复。

## 超时或进程终止后继续运行

如果进程在返回 `input_required` 前停止，请从现有检查点继续，避免再次传入 `--text`。

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --continue \
  --session-id local-demo
```

这会复用原始需求、运行配置、已完成的页面任务和样式包快照。如果命令行返回 `resume_unavailable`，可以用 `scripts/patch_render_missing.py --session-id local-demo` 根据缓存的大纲重新生成缺失页面。

## 分阶段运行

基于已有运行缓存迭代时，按阶段执行更快。

```bash
.venv/bin/python scripts/run_ppt_pipeline.py --text "..." --stages outline --session-id <id>
.venv/bin/python scripts/run_ppt_pipeline.py --text "..." --stages render --session-id <id>
```

支持以下阶段。

- `parse`
- `research`
- `outline`
- `render`
- `all`

目前，`--resume` 由执行完整图的 `all` 路径支持。分阶段执行仍基于缓存，无法直接恢复 LangGraph 中断。

## 输出目录结构

每次运行都会创建 `<output_root>/<run_id>/`，用来存放缓存状态、元数据和渲染产物。默认的 `<output_root>` 是 `<slidea_install_dir>/output/`，也可以通过 `.env` 中的 `OUTPUT_DIR` 配置。

运行目录通常包含以下内容。

- `run.json` 保存原始需求和运行选项。
- `references/parsed_requirements.json` 保存结构化解析结果。
- `references/references.txt` 保存从用户提供的 URL 和文件中获取的内容。
- `references/references_all.txt` 汇总参考资料文本，供后续生成思路和大纲时复用。
- `research/research.json` 保存普通 Tavily 搜索结果。
- `research/deep_report.md` 保存深度模式生成的研究报告。
- `thought/thought.md` 保存 PPT 的生成思路。
- `outline/outline.json` 保存规范化的大纲缓存。
- `ppt.json` 保存渲染结果的元数据。
- `<topic>.pptx` 是放在缓存根目录的最终 PPTX 文件。
- `slides/` 存放可编辑的 SVG 页面源文件。
- `slides/prompts/` 存放逐页记录的 LLM 输入，便于追溯。
- `slides/images/` 存放下载或生成的图片，包括网页图片、AI 生成图、文档图片和公式图片。
- `formulas.json` 在使用公式时记录每个已渲染公式的 LaTeX 源码、PNG 路径和尺寸。

使用对应功能时，还会出现以下目录。

- `style_pack/`、`slides/style_references/`、`slides/images/style-pack/` 存放参考 PPTX 样式模式（`--style-pack`）的产物。
- `<output_root>/documents/<task_id>/` 存放以用户文档为输入时的预处理产物，包括 `structured.md` 和带评分的 `doc_images.json`。

## 常用本地运行模式

本地仅生成内容时，设置 `DISABLE_EMBEDDING=true`，并将图片生成后端留空。传入以下两个选项，跳过研究和网页图片搜索。主命令行默认使用 `--image-search on`，会覆盖 `.env` 中的 `USE_WEB_IMG_SEARCH`。

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --text "<request>" --session-id local-content-demo \
  --research-mode skip --image-search off
```

需要搜索辅助时，使用以下配置。

```env
TAVILY_API_KEYS='["key1","key2"]'
```

需要支持深度研究时，使用以下配置。

```env
TAVILY_API_KEYS='["key1","key2"]'
DISABLE_EMBEDDING=false
EMBEDDING_MODEL=...
EMBEDDING_API_KEY=...
EMBEDDING_API_BASE_URL=...
```

## 故障排查

如果返回 `preflight_failed`，按以下步骤检查。

- 先检查三项默认 LLM 配置。
- 确认已使用 `scripts/install/install.py` 初始化本地运行环境。

如果搜索被静默跳过，检查 Tavily 配置。

- 确认已配置 `TAVILY_API_KEYS`。
- 未配置时，流水线会自动采用 `skip` 模式。

如果嵌入处理失败，可以选择以下两种处理方式。

- 补齐嵌入模型配置。
- 设置 `DISABLE_EMBEDDING=true`。
