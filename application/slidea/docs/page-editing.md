# Editing Generated Decks (Phase 3)

[简体中文](page-editing_CN.md)

After the pipeline produces a PPTX, the Slidea skill can reword a title, swap an image, adjust a layout, add a formula, or redraw a page as a diagram without re-running generation. You can also edit and export the generated SVG files by hand.

## Edit the Generated SVG

Find the run's editable pages using `svg_dir` in `ppt.json`. The default path is `output/<run_id>/slides/`. When `OUTPUT_DIR` is set, use the path recorded for that run.

- **Edit in place.** Modify the SVG files under `output/<run_id>/slides/` directly. Never copy the run directory or export to a different location: the user opens the PPTX path recorded in `ppt.json`, and a copy would leave them looking at an unchanged file.
- **Re-export only on explicit request.** The PPTX is *not* rebuilt after each edit. Edits accumulate in the SVG files; the PPTX is regenerated once, when the user signals completion (e.g. "export", "done", "可以导出了").
- **No pipeline re-run.** Editing never invokes `run_ppt_pipeline.py` again; generation state (research, outline, prompts) is untouched.

## What Can Be Edited

- Text: titles, body copy, labels — plain SVG text elements.
- Images: replace `<image>` references; assets live under `slides/images/`.
- Layout: geometry, grouping, spacing on the 1280×720 canvas.
- Formulas: add or replace [display formulas](formula-rendering.md#add-or-replace-a-formula).
- Diagrams: redraw a page as an architecture, flowchart, sequence, or structural diagram.

## Replace an Image

If you supply a URL or a local file, the agent can use it directly. If you describe the replacement, the agent searches with an available image search tool and can fall back to the built-in Tavily search when configured. When the search returns multiple results, the agent shows labeled previews and waits for you to choose by label or URL. If search is unavailable, supply a URL or a local file.

After selection, save the image under `slides/images/` and update the target `<image>` element's `href` to `images/<filename>`. Check that the image opens and fits the intended area. The SVG edit follows the same explicit export step as text and layout changes.

## Re-export the PPTX

### `scripts/svg_to_pptx.py`

Run the exporter from the Slidea root once the edits are ready. Substitute `svg_dir` and `topic` from `ppt.json` and use the parent directory of `pptx_path` as the output directory.

```bash
.venv/bin/python scripts/svg_to_pptx.py "<svg_dir>" -o "<run_id_dir>" -n "<topic>"
```

- Accepts a slides directory or individual SVG files.
- `-n` accepts the original topic. The CLI applies the same filename rules as the generation pipeline.
- `-o` sends the export to the run directory so it updates the original PPTX. With a slides directory input, omitting `-o` writes the PPTX inside `slides/`.
- Images referenced by the SVGs are inlined at export time; on-disk SVGs stay small and editable.

### Diagram Redrawing

The skill ships [diagram foundations](../skill/slidea/references/diagram-basics.md) and [layout guides](../skill/slidea/references/diagram-layouts/) for architecture, flowchart, sequence, and structural diagrams. Its [editing workflow](../skill/slidea/references/agent-edit.md) covers SVG constraints and protecting template elements.

## Boundaries

- Editing assumes the default SVG route. HTML-route runs keep per-page HTML/PDF artifacts and are not covered by this model.
- Per-page prompt audit trails remain under `slides/prompts/` for reference; editing does not regenerate them.
- To regenerate a page from the outline, use [patch rendering](cli.md#2-scriptspatch_render_missingpy). This rebuilds the PPTX and replaces the SVG for each selected page.
