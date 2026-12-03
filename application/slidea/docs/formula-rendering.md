# LaTeX Formula Rendering

[简体中文](formula-rendering_CN.md)

Slidea renders display formulas as transparent PNGs on the default SVG route. The exported PPTX contains each formula as a picture. To change its math, edit the LaTeX source and render a new image.

## During Generation

When a content page calls for a formula, its image-planning step produces LaTeX. Slidea renders it with Matplotlib mathtext at 300 DPI with a black foreground and stores the PNG in `slides/images/`. Successful renders are added to the page's available assets without a vision-model scoring call. Formula images do not count against `TOP_N_IMAGE`, which defaults to 10 ordinary image candidates per page. See [image pipeline settings](configuration.md#image-pipeline).

The run records LaTeX, PNG paths, and render dimensions in `formulas.json`. To recover an existing formula's source, match the filename in the SVG `<image>` element to its `path` in that file.

## Add or Replace a Formula

From the Slidea root, set `slides_dir` to the `svg_dir` recorded in the run's `ppt.json`. The directory must already exist.

```bash
slides_dir='/absolute/path/to/run/slides'
.venv/bin/python scripts/render_formula.py '\frac{a}{b}' --out "$slides_dir"
```

- The tool prints a JSON result line on success. Use `relative_href` (for example `images/<hash>.png`) in the SVG `<image>` element. The reported `width` and `height` are natural sizes in SVG units. Use them to preserve the aspect ratio when fitting the image into the page.
- Use `preserveAspectRatio="xMidYMid meet"` to keep the entire formula visible. Pass `--color "#FFFFFF"` for white on dark backgrounds. Use `--dpi` to change the rendering resolution.
- The tool writes the PNG under `slides/images/` and records the render in the run's `formulas.json`. Update the target SVG, then follow the [PPTX re-export workflow](page-editing.md#re-export-the-pptx) when the edits are ready.

## Supported Notation

- Place formulas on their own line. Inline placement within a text sentence is unsupported.
- The renderer uses Matplotlib's mathtext subset of LaTeX. It supports fractions, sums, integrals, Greek letters, subscripts, superscripts, and roots. Split multi-line constructs such as `align` and `cases` into separate formulas.
- Keep Chinese, Japanese, and Korean explanatory text in SVG text elements. The formula renderer skips LaTeX that contains those characters.
