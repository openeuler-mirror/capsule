# Document Processor

The document processor turns a user-provided document corpus — local files, URLs, or whole directories — into a single consolidated `structured.md` that the PPT pipeline can generate a deck from. It is the first phase of the Slidea skill workflow: when the user hands over material instead of just a topic, this module digests it before any slide planning happens.

## When It Runs

In the Slidea skill, provide the source files or URLs along with the audience and goal. Ask to reuse the source images if you want them available as illustrations. For a source checkout, start with the [document-processing workflow](../../skill/slidea/references/doc_processor/process-doc.md) before invoking the PPT CLI. A topic-only skill request goes straight to generation.

## What It Does

At a functional level the processor:

1. Collects local files or downloads the supplied URLs, then parses their text.
2. Writes the parsed text directly to `structured.md` when the combined text is below the current threshold of 65,536 characters and either image processing is disabled or parsing found no images. This skips chunking, summarization, and chapter drafting.
3. For other inputs, chunks and summarizes the text. The skill uses those summaries to draft, assemble, and review the chapters in `structured.md`.
4. When image reuse is enabled, extracts and filters embedded images and ranks the remaining candidates for use as slide illustrations.

Supported inputs include Office documents (`.docx`, `.pptx`), markdown, HTML, plain text, images, and PDF (through multiple parser engines, with an optional VLM-assisted engine for image-heavy pages).

Both paths produce `structured.md`. The short-input path preserves the parsed text under a topic heading. The full path organizes it into chapters.

## Inputs

| Input | Description |
| --- | --- |
| `docs` | A local file, an HTTP(S) URL, a directory, or a list of inputs. Directory collection includes supported files directly inside the directory and one level of subdirectories. |
| `topic` | The "understood PPT request": audience, goal, topic, and style. It shapes which content is treated as relevant during summarization, so a richer topic produces a better-targeted result. It must carry intent only — never document summaries or outlines. |
| `task_id` | Identifies the document-processing workspace under `<output_root>/documents/`. |
| `enable_vlm` | Defaults to `false`. The skill enables it when the user requests illustrations from the source documents. If the vision model is unconfigured, preprocessing continues with text only. |

## Outputs

All artifacts live under `<output_root>/documents/<task_id>/` (the same output root as PPT runs, overridable via `OUTPUT_DIR`).

| Output | Description |
| --- | --- |
| `structured.md` | The final consolidated markdown. This is the primary product. |
| `doc_images.json` | Optional list of up to 30 ranked image candidates, each with `path`, `description`, and `score`. The scoring step writes it only if it returns candidates. |
| Intermediate files | Full-flow workspaces can contain `chunks/`, `chunks/summaries.json`, `images/`, and `meta.json`. The skill removes temporary chapter files after assembly. |

`preprocess()` returns `short_circuit=true` and the final `structured_md_path` on the short-input path. On the full path it returns `short_circuit=false` and `structured_md_path=None`. The skill then assembles the markdown. The optional candidate list comes from the subsequent image-scoring step.

## Hand-off to the PPT Pipeline

From the Slidea root, run the PPT pipeline with the request and the absolute path to the finished markdown. Use `--research-mode skip` to build from the prepared material without additional web research. Add `--image-json` when an image list was written.

```bash
request=$(printf '%s\n' \
  'Create a quarterly review for the engineering team.' \
  '参考文档: /absolute/path/to/structured.md')
.venv/bin/python scripts/run_ppt_pipeline.py \
  --text "$request" --session-id "quarterly-review-$(date +%s)-$$" \
  --research-mode skip --image-json /absolute/path/to/doc_images.json
```

Pass only `structured.md` as the content source in `--text`. Omit `--image-json` for a text-only hand-off. The pipeline copies the JSON into the PPT run and uses it as a shared pool from which individual content pages can pick relevant illustrations. Keep the image files referenced by the JSON accessible during generation. Selected document images share the regular per-page illustration quota with web and AI-generated images. See the [image pipeline settings](../configuration.md#image-pipeline).

## Where It Lives

- Format readers and PDF parsing live in [`core/utils/document_parser/`](../../core/utils/document_parser/).
- The skill orchestrates chapter assembly around its [preprocessing and image-scoring helpers](../../skill/slidea/references/doc_processor/utils/). The command above starts PPT generation after that workflow finishes.

## Maintenance Focus

Keep image extraction opt-in and write processing artifacts under the shared `OUTPUT_DIR`. The hand-off consists of `structured.md` in `--text` and an optional image list in `--image-json`.
