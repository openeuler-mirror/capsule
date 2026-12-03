# 配置参考

[English](configuration.md)

流水线从 Slidea 根目录读取 `.env`。这个目录可以是已安装的技能目录，也可以是 `application/slidea` 源码目录。流水线也可以读取环境变量，同名配置以 `.env` 中的值为准。带注释的模板见 [`.env.example`](../.env.example)。

只有三项 `DEFAULT_LLM_*` 为必填。其余功能可按需配置，缺少相应配置时，流水线会自动降级并继续运行。参见[架构概览中的可靠性说明](architecture.md#reliability-and-degradation-strategy)。

## 必需配置

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `DEFAULT_LLM_MODEL` | — | 整条流水线使用的文本模型。目前仅支持兼容 OpenAI 的 API。推荐 `kimi-k3`（首选）、`google/gemini-3.1-pro-preview`、`GLM-5.2` 或 `deepseek-v4-pro`。 |
| `DEFAULT_LLM_API_KEY` | — | 默认文本模型的 API 密钥。 |
| `DEFAULT_LLM_API_BASE_URL` | — | 默认文本模型的 API 基础 URL。 |

## 视觉模型（VLM）

用于图片评分和分配、页面截图审查以及文档图片筛选。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `DEFAULT_VLM_MODEL` | — | 视觉模型。推荐 `kimi-k3`（首选）、`kimi-2.5` 或 `kimi-2.6`。 |
| `DEFAULT_VLM_API_KEY` | — | 视觉模型的 API 密钥。 |
| `DEFAULT_VLM_API_BASE_URL` | — | 视觉模型的 API 基础 URL。 |
| `VLM_IMAGE_INPUT_MODE` | `data_url` | 发送图片给视觉模型的格式，可选 `data_url` 或 `raw_base64`。 |
| `ENABLE_VLM_VISUAL_REVIEW` | `false` | 设为 `true` 时，在逐页生成后使用视觉模型审查截图并修正问题。默认值 `false` 会跳过视觉审查。参见 [SVG 渲染流程](svg-route.md#quality-gates)。 |

未配置视觉模型时，流水线会跳过视觉审查，并对符合条件的页面图片使用默认评分。文档预处理会跳过图片提取和筛选。

## 搜索

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `TAVILY_API_KEYS` | `[]` | Tavily 密钥的 JSON 数组。在 `.env` 中使用 `TAVILY_API_KEYS='["tvly-xxx","tvly-yyy"]'`。留空或使用 `'[]'` 可禁用 Tavily 搜索。配置多个密钥时会轮换使用。 |

未配置 Tavily 时，研究流程会回退到 `skip` 或仅使用文档的模式。

## 嵌入模型（深度研究排序）

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `EMBEDDING_MODEL` | — | 深度研究中用于检索排序的嵌入模型。 |
| `EMBEDDING_API_KEY` | — | 嵌入模型的 API 密钥。 |
| `EMBEDDING_API_BASE_URL` | — | 嵌入模型的 API 基础 URL。 |
| `DISABLE_EMBEDDING` | `false` | 设为 `true` 时完全关闭基于嵌入的排序，深度研究会回退到无需嵌入的检索方式。 |

<a name="image-pipeline"></a>

## 图片流水线

Slidea 为每页汇集最多三类候选图片，包括网页图片搜索结果、AI 生成图片和由[文档预处理](core/document-processor.md)提取的图片。

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `USE_WEB_IMG_SEARCH` | `true` | 启用网页图片搜索以获取页面插图。主命令行的 `--image-search` 会覆盖该配置，命令行默认值为 `on`。单次运行可传入 `--image-search off` 关闭。 |
| `USE_IMG_GEN` | — | **已移除。** 下方的 `IMG_GEN_*` 或 `COMFYUI_*` 配置齐备时，AI 图片生成会自动启用。请留空。 |
| `IMAGE_GEN_PROVIDER` | `api` | AI 图片生成后端，可选 `api`（远程 HTTP API）或 `comfyui_local`（本地 ComfyUI 工作流）。 |
| `IMG_GEN_MODEL` | — | 图片生成模型，用于 `api` 后端。 |
| `IMG_GEN_API_KEY` | — | 图片生成 API 的密钥，用于 `api` 后端。 |
| `IMG_GEN_API_BASE_URL` | — | 图片生成 API 的基础 URL，用于 `api` 后端。接口遵循本项目约定，请求体为 `{prompt,width,height}`，响应中的图片地址位于 `files[0].url`。 |
| `COMFYUI_URL` | — | 本地 ComfyUI 服务的 URL，用于 `comfyui_local` 后端。 |
| `COMFYUI_WORKFLOW` | — | ComfyUI 工作流文件，用于 `comfyui_local` 后端。 |
| `COMFYUI_PROMPT_UTILS_PATH` | — | ComfyUI 工作流使用的辅助工具路径。 |
| `COMFYUI_CLI_PATH` | — | ComfyUI 命令行工具的路径。 |
| `COMFYUI_PYTHON_BIN` | — | 运行 ComfyUI 辅助工具使用的 Python 解释器。 |
| `TOP_N_IMAGE` | `10` | 每页素材列表保留的普通候选图上限。[公式图片](formula-rendering_CN.md)走独立流程，不计入此上限。 |

未配置图片生成后端时，图片仅来自网页搜索和文档。

## 流水线开关

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `USE_CACHE` | `true` | 启用运行缓存。主命令行的 `--use-cache` 会覆盖该配置，命令行默认值为 `true`。 |
| `RESEARCH_MODE_FORCE` | — | 强制指定研究模式，可选 `skip`、`simple` 或 `deep`。留空时由流水线自动选择。单次调用可以用 `--research-mode` 覆盖。 |
| `OUTPUT_DIR` | — | 输出根目录。留空时使用 `<slidea_root>/output`，相对路径以 `<slidea_root>` 为基准。输出根目录包含各次运行的目录、文档预处理工作目录和 `logs/`。 |

## 由安装程序管理

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `SETUP_COMPLETED` | `false` | 由 `scripts/install/install.py` 写入。如果 `.env` 存在但此标记缺失或为假，预检会发出警告。如果 `.env` 缺失，预检会报错。 |

## 最小配置

本地仅生成内容的最快配置如下。

```env
DEFAULT_LLM_MODEL=...
DEFAULT_LLM_API_KEY=...
DEFAULT_LLM_API_BASE_URL=...
DISABLE_EMBEDDING=true
```

仅生成内容时，传入 `--research-mode skip --image-search off`。需要搜索辅助时，设置 `TAVILY_API_KEYS='["tvly-xxx"]'`。

需要 AI 插图时，再配置一种图片生成后端。使用 `api` 时填齐 `IMG_GEN_*`，使用 `comfyui_local` 时填齐五项 `COMFYUI_*`。
