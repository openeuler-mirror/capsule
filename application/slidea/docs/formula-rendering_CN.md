# LaTeX 公式渲染

[English](formula-rendering.md)

在默认的 SVG 渲染流程中，Slidea 会将独立成行的公式渲染成透明 PNG。导出后，每个公式在 PPTX 中都是一张图片。要修改公式内容，请编辑 LaTeX 源码并重新渲染图片。

## 生成过程中的公式处理

如果某个内容页需要公式，图片规划阶段会生成 LaTeX 源码。Slidea 使用 Matplotlib 的 mathtext 以 300 DPI 渲染黑色公式，并将 PNG 存入 `slides/images/`。渲染成功的公式会直接加入该页的可用素材，无需视觉模型评分。公式图片不计入 `TOP_N_IMAGE` 的限额，该限额默认是每页 10 张普通候选图。参见[图片流水线配置](configuration_CN.md#image-pipeline)。

每次运行都会在 `formulas.json` 中记录公式的 LaTeX、PNG 路径和渲染尺寸。要找回现有公式的源码，请用 SVG 的 `<image>` 元素中的文件名匹配该文件内的 `path` 字段。

<a name="add-or-replace-a-formula"></a>

## 添加或替换公式

在 Slidea 根目录中，将 `slides_dir` 设为本次运行的 `ppt.json` 里记录的 `svg_dir`。该目录必须已存在。

```bash
slides_dir='/absolute/path/to/run/slides'
.venv/bin/python scripts/render_formula.py '\frac{a}{b}' --out "$slides_dir"
```

- 渲染成功后，工具会输出一行 JSON 结果。将 `relative_href`（例如 `images/<hash>.png`）填入 SVG 的 `<image>` 元素。结果中的 `width` 和 `height` 以 SVG 单位给出图片的原始尺寸，调整页面中的显示尺寸时可据此保持宽高比。
- 用 `preserveAspectRatio="xMidYMid meet"` 保证公式完整显示。深色背景下可传入 `--color "#FFFFFF"` 使用白字。用 `--dpi` 调整渲染分辨率。
- 工具会将 PNG 写入 `slides/images/`，并在该次运行的 `formulas.json` 中记录渲染结果。更新目标 SVG 后，等编辑完成再按 [PPTX 重新导出流程](page-editing_CN.md#re-export-the-pptx)操作。

## 支持的公式写法

- 请将公式单独成行。渲染器无法处理嵌入句子中的行内公式。
- 渲染器采用 Matplotlib mathtext 支持的 LaTeX 子集，可渲染分数、求和、积分、希腊字母、上下标和根式。请将 `align` 和 `cases` 等多行结构拆成多条公式。
- 中文、日文和韩文说明请放在 SVG 文本元素中。渲染器会跳过含这些字符的 LaTeX。
