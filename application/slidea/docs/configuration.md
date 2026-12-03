# Configuration Reference

[简体中文](configuration_CN.md)

The pipeline reads `.env` from the Slidea root (the installed skill or the `application/slidea` source directory). It can read settings from the environment, and values in `.env` take precedence over matching environment variables. See [`.env.example`](../.env.example) for the annotated template.

Only the three `DEFAULT_LLM_*` values are required. Everything else is optional, and missing optional capabilities degrade gracefully instead of failing the run (see [Architecture — Reliability](architecture.md#reliability-and-degradation-strategy)).

## Required

| Setting | Default | Description |
| --- | --- | --- |
| `DEFAULT_LLM_MODEL` | — | Text model for the whole pipeline. Only OpenAI-compatible APIs are currently supported. Recommended: `kimi-k3` (preferred), `google/gemini-3.1-pro-preview`, `GLM-5.2`, or `deepseek-v4-pro`. |
| `DEFAULT_LLM_API_KEY` | — | API key for the default text model. |
| `DEFAULT_LLM_API_BASE_URL` | — | Base URL for the default text model. |

## Vision Model (VLM)

Used for image scoring/distribution, page screenshot review, and document-image filtering.

| Setting | Default | Description |
| --- | --- | --- |
| `DEFAULT_VLM_MODEL` | — | Vision model. Recommended: `kimi-k3` (preferred), `kimi-2.5`, or `kimi-2.6`. |
| `DEFAULT_VLM_API_KEY` | — | API key for the VLM. |
| `DEFAULT_VLM_API_BASE_URL` | — | Base URL for the VLM. |
| `VLM_IMAGE_INPUT_MODE` | `data_url` | How images are sent to the VLM: `data_url` or `raw_base64`. |
| `ENABLE_VLM_VISUAL_REVIEW` | `false` | Opt-in VLM screenshot review/fix pass after per-page generation (see [SVG Route](svg-route.md#quality-gates)). When `false` (the default), generation skips visual review entirely. |

Without VLM settings, the pipeline skips visual review and gives eligible page images a default score. The document processor skips image extraction and filtering.

## Search

| Setting | Default | Description |
| --- | --- | --- |
| `TAVILY_API_KEYS` | `[]` | JSON array of Tavily keys. In `.env`, use `TAVILY_API_KEYS='["tvly-xxx","tvly-yyy"]'`. Leave it unset or use `'[]'` to disable Tavily search. Multiple keys are rotated. |

Without Tavily, research routing falls back to `skip` or document-only modes.

## Embeddings (deep research ranking)

| Setting | Default | Description |
| --- | --- | --- |
| `EMBEDDING_MODEL` | — | Embedding model for retrieval ranking in deep research. |
| `EMBEDDING_API_KEY` | — | API key for the embedding model. |
| `EMBEDDING_API_BASE_URL` | — | Base URL for the embedding model. |
| `DISABLE_EMBEDDING` | `false` | Set `true` to disable embedding-based ranking entirely (deep research falls back to non-embedding retrieval). |

## Image Pipeline

Slidea assembles per-page image pools from up to three sources: web image search, AI image generation, and document images extracted by the [document processor](core/document-processor.md).

| Setting | Default | Description |
| --- | --- | --- |
| `USE_WEB_IMG_SEARCH` | `true` | Enables web image search for page illustrations. The main CLI overrides it with `--image-search`, which defaults to `on`. Pass `--image-search off` to disable it for a run. |
| `USE_IMG_GEN` | — | **Removed.** AI image generation is now enabled automatically whenever the `IMG_GEN_*` or `COMFYUI_*` settings below are complete. Leave it unset. |
| `IMAGE_GEN_PROVIDER` | `api` | AI image generation backend: `api` (remote HTTP API) or `comfyui_local` (local ComfyUI workflow). |
| `IMG_GEN_MODEL` | — | Image generation model (provider `api`). |
| `IMG_GEN_API_KEY` | — | API key for image generation (provider `api`). |
| `IMG_GEN_API_BASE_URL` | — | Base URL for image generation (provider `api`). The API contract is project-specific: payload `{prompt,width,height}`, response `files[0].url`. |
| `COMFYUI_URL` | — | Local ComfyUI server URL (provider `comfyui_local`). |
| `COMFYUI_WORKFLOW` | — | ComfyUI workflow file for image generation. |
| `COMFYUI_PROMPT_UTILS_PATH` | — | Helper path used by the ComfyUI workflow. |
| `COMFYUI_CLI_PATH` | — | ComfyUI CLI path. |
| `COMFYUI_PYTHON_BIN` | — | Python interpreter used to run the ComfyUI helper. |
| `TOP_N_IMAGE` | `10` | Maximum number of ordinary image candidates kept in each page's material list. [Formula images](formula-rendering.md) have a separate path and do not count toward this cap. |

When no image generation backend is configured, only web search and document images are used.

## Pipeline Toggles

| Setting | Default | Description |
| --- | --- | --- |
| `USE_CACHE` | `true` | Enables run caching. The main CLI overrides it with `--use-cache`, which defaults to `true`. |
| `RESEARCH_MODE_FORCE` | — | Force research routing: `skip`, `simple`, or `deep`. Empty lets the pipeline route automatically. `--research-mode` overrides per invocation. |
| `OUTPUT_DIR` | — | Output root. An empty value uses `<slidea_root>/output`. Relative paths resolve against `<slidea_root>`. The output root contains runs, document-processing workspaces, and `logs/`. |

## Installer-Managed

| Setting | Default | Description |
| --- | --- | --- |
| `SETUP_COMPLETED` | `false` | Written by `scripts/install/install.py`. If `.env` exists and the marker is missing or false, preflight emits a warning. A missing `.env` is a preflight error. |

## Minimal Setups

Fastest local content-only setup:

```env
DEFAULT_LLM_MODEL=...
DEFAULT_LLM_API_KEY=...
DEFAULT_LLM_API_BASE_URL=...
DISABLE_EMBEDDING=true
```

For a content-only run, use `--research-mode skip --image-search off`. For a search-assisted run, set `TAVILY_API_KEYS='["tvly-xxx"]'`.

AI-illustrated setup: additionally complete one image generation backend (`IMG_GEN_*` for `api`, or the five `COMFYUI_*` values for `comfyui_local`).
