# Quickstart

[简体中文](quickstart_CN.md)

This guide explains the fastest way to start using Slidea, with the recommended skill-based path first and direct source execution second.

## Feature Overview

Beyond the core "request → deck" flow, the current Slidea supports:

- **Document-driven generation**: hand Slidea a pile of files or URLs and it first consolidates them into a single structured document, then builds the deck from it. Extracted document images can be reused as slide illustrations. See [Document Processor](core/document-processor.md).
- **Style cloning**: point Slidea at a reference PPTX and it imitates that deck's visual style (colors, typography, layout grammar, decorations) instead of a built-in template. See [Style Pack Workflow](cli.md#3-style-pack-workflow).
- **Built-in templates**: seven ready-made visual themes, auto-selected per topic — General Light, General Dark, Political Red, Academic Blue, Cute Colorful, Chinese Art, English Art. See [SVG Route](svg-route.md#built-in-templates).
- **Math formulas**: display LaTeX formulas on slides, rendered as transparent PNGs and embedded like images. See [LaTeX Formula Rendering](formula-rendering.md).
- **Page-level editing after generation**: reword text, swap images, adjust layout, or redraw a page as a diagram by editing the generated SVG source — no full re-run needed. See [Editing Generated Decks](page-editing.md).
- **Standalone deep research**: run the recursive research engine by itself (CLI or installable skill) when you want the report without the slides. See [Deep Research CLI](cli.md#4-scriptsrun_deep_researchpy).
- **Flexible image sourcing**: web image search, AI image generation (remote API or a local ComfyUI), and document images, scored and distributed per page. See [Configuration Reference](configuration.md#image-pipeline).

## Recommended Path: Install Slidea as a Skill

Slidea is primarily designed to run as an installed skill inside an agent environment.

If your agent supports local skills, use that platform's skill installation workflow first. For the skill-installation steps, see [skill/slidea/INSTALL.md](../skill/slidea/INSTALL.md).

After the skill has been installed:

1. configure the required `.env` values inside the installed Slidea skill directory;
2. restart the agent so it can reload the new skill;
3. invoke Slidea through the host agent's skill entry syntax.

Example in a slash-style environment:

```text
/slidea create a PPT about AI agents for product, engineering, and business leaders
```

The exact command syntax depends on the host agent. The important part is the workflow: the agent loads Slidea, asks for any missing information when necessary, and runs the slide-generation pipeline through to final artifacts.

## Develop or Run from Source

If you are contributing to Slidea itself or debugging the repository locally, run it directly from this checkout.

## Prerequisites

- Python 3.11+
- Git
- a configured default LLM API

Optional but commonly useful:

- Tavily API keys for search
- embedding model settings, or `DISABLE_EMBEDDING=true`
- VLM settings for image scoring, document-image filtering, and the opt-in visual review pass
- an image generation backend (remote API or local ComfyUI) for AI-illustrated pages

See [Configuration Reference](configuration.md) for environment variables and defaults.

## Bootstrap the Local Runtime

From the project root:

```bash
python3 scripts/install/install.py
```

The installer creates `.venv`, installs Python dependencies for the default SVG render route, creates `.env` when needed, and writes the setup marker. Any alternative render route is opt-in and documented in the repository README; it is not part of the default install.

## Configure Environment

Fill at least these fields in `.env`:

```env
DEFAULT_LLM_MODEL=...
DEFAULT_LLM_API_KEY=...
DEFAULT_LLM_API_BASE_URL=...
```

`DEFAULT_LLM` is required for the pipeline to start and is sufficient for normal use.

Recommended models:

- `DEFAULT_LLM_MODEL`: `kimi-k3` (preferred), `google/gemini-3.1-pro-preview`, `GLM-5.2`, or `deepseek-v4-pro`
- `DEFAULT_VLM_MODEL`: `kimi-k3` (preferred), `kimi-2.5`, or `kimi-2.6`

Recommended minimum for a local setup:

```env
DISABLE_EMBEDDING=true
USE_CACHE=true
```

AI image generation stays off until you configure one of the image generation backends; see [Configuration Reference](configuration.md#image-pipeline).

## Dry Run First

Before invoking the real pipeline, validate runtime prerequisites:

```bash
.venv/bin/python scripts/run_ppt_pipeline.py --text "test request" --dry-run
```

Expected behavior:

- the CLI returns a JSON payload,
- top-level `stage` is `completed`,
- the payload includes `preflight`,
- missing optional capabilities are reported as warnings rather than hard failures.

## Run the Full Pipeline

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --text "Create a Chinese PPT about AI agent opportunities for product and engineering leaders" \
  --session-id local-demo
```

The default `--stages all` path runs:

1. request parsing and clarification
2. reference gathering and optional research
3. writing-thought generation
4. outline generation
5. SVG rendering
6. SVG quality check and finalize
7. native PPTX export

## Resume After User Input

If the full pipeline pauses with `stage: "input_required"`, ask the user the requested question.

Then continue with:

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --resume "<user response>" \
  --session-id local-demo
```

Use the same `session-id` from the interrupted run. The original `run_id` is recovered automatically.

Resume payload mapping:

- `question` -> `answer`
- `select` -> `selection`
- `edit_text` -> `text`

For simple CLI usage, passing the user response as `--resume "<text>"` is sufficient for question and edit-text flows.

## Continue After Timeout or Process Termination

If the process stopped without returning `input_required`, do not submit `--text` again. Continue the existing checkpoint with:

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --continue \
  --session-id local-demo
```

This reuses the original request, runtime settings, completed page tasks, and style-pack snapshot. If the CLI returns `resume_unavailable`, use `scripts/patch_render_missing.py --session-id local-demo` to regenerate missing pages from the cached outline.

## Run by Stage

When iterating on a cached run, staged execution is faster:

```bash
.venv/bin/python scripts/run_ppt_pipeline.py --text "..." --stages outline --session-id <id>
.venv/bin/python scripts/run_ppt_pipeline.py --text "..." --stages render --session-id <id>
```

Supported stages:

- `parse`
- `research`
- `outline`
- `render`
- `all`

Current limitation: `--resume` is supported by the full-graph `all` path. Staged execution is still cache-based and does not directly resume LangGraph interrupts.

## Output Layout

Each run creates `<output_root>/<run_id>/` for cached state, metadata, and rendered artifacts. `<output_root>` is `<slidea_install_dir>/output/` by default, or the directory configured via `OUTPUT_DIR` in `.env`.

Typical contents:

- `run.json`: original request and runtime flags
- `references/parsed_requirements.json`: structured parse result
- `references/references.txt`: URL and file content fetched from user inputs
- `references/references_all.txt`: aggregated reference text reused by later thought/outline stages
- `research/research.json`: simple Tavily search output
- `research/deep_report.md`: deep research report when deep mode is used
- `thought/thought.md`: generated PPT writing thought
- `outline/outline.json`: normalized outline cache
- `ppt.json`: render result metadata
- `<topic>.pptx`: final PPTX deliverable at the cache root
- `slides/`: editable SVG source pages
- `slides/prompts/`: per-page LLM input audit trail
- `slides/images/`: downloaded image assets (web search, AI generation, document images, and formulas all land here)
- `formulas.json`: registry of every rendered formula (LaTeX source, PNG path, size) when a page used formulas

Additional directories appear only when the corresponding feature is used:

- `style_pack/`, `slides/style_references/`, `slides/images/style-pack/`: reference-PPTX style mode (`--style-pack`)
- `<output_root>/documents/<task_id>/`: document-processing artifacts (`structured.md`, scored `doc_images.json`) when generation starts from user documents

## Common Local Modes

For a local content-only run, set `DISABLE_EMBEDDING=true` and leave the image generation backend unconfigured. Pass both flags below to skip research and web image search. The CLI defaults to `--image-search on`, which overrides `USE_WEB_IMG_SEARCH` in `.env`.

```bash
.venv/bin/python scripts/run_ppt_pipeline.py \
  --text "<request>" --session-id local-content-demo \
  --research-mode skip --image-search off
```

Search-assisted setup:

```env
TAVILY_API_KEYS='["key1","key2"]'
```

Deep-research capable setup:

```env
TAVILY_API_KEYS='["key1","key2"]'
DISABLE_EMBEDDING=false
EMBEDDING_MODEL=...
EMBEDDING_API_KEY=...
EMBEDDING_API_BASE_URL=...
```

## Troubleshooting

If `preflight_failed` is returned:

- check the three default LLM settings first,
- make sure the local runtime has been bootstrapped with `scripts/install/install.py`.

If search silently skips:

- confirm `TAVILY_API_KEYS` is configured,
- otherwise the code intentionally falls back to `skip`.

If embedding work fails:

- either configure embedding settings fully,
- or set `DISABLE_EMBEDDING=true`.
