# Core 包概览

`core/` 目录包含本仓库的业务逻辑：两个 LangGraph 应用以及共享基础设施。

## 应用

- [`deep_research`](deep-research_ZH.md)：针对复杂研究请求生成结构化的 Markdown 报告，既可独立运行，也可作为 PPT 生成流程中的深度模式运行。
- [`ppt_generator`](ppt-generator_ZH.md)：将幻灯片生成请求转化为创作思路、大纲、SVG 幻灯片和原生可编辑的 PPTX。

## 共享基础设施

- [`document_parser`](document-processor_ZH.md)：将用户提供的文档集合解析为一份整合后的 `structured.md`，以及一份带评分的图片列表，供 `ppt_generator` 使用。
- `utils/`：提供各工作流图和 CLI 共享的配置、缓存、LLM/VLM 调用、网页抓取、搜索、日志、中断及其他运行时服务。

## 包结构

```text
core/
├── deep_research/
├── ppt_generator/
├── utils/
│   └── document_parser/
└── __init__.py
```

## 模块之间如何协作

`ppt_generator` 是产品的顶层工作流图。在常规运行中，它负责完整的 PPT 工作流。

当用户提供文档时，`document_parser` 会在 `ppt_generator` 之前运行，并将整合后的内容来源及可选的图片池传递给后者。

当请求需要更深入的研究和写作时，`ppt_generator.ppt_thought` 会调用 `deep_research`；后者也以独立技能和 CLI 的形式提供，支持仅生成报告的用法。

## 共同的架构模式

这些基于工作流图的应用采用相同的总体结构：

- `graph.py`：构建 LangGraph 工作流。
- `node.py`：包含节点实现。
- `state.py`：声明 TypedDict/Pydantic 状态契约。

这种结构便于分别查看图的连接关系、业务逻辑和状态模式。

## 阅读顺序

如果你刚开始了解这个代码库，建议按以下顺序阅读：

1. [`ppt-generator_ZH.md`](ppt-generator_ZH.md)
2. [`deep-research_ZH.md`](deep-research_ZH.md)
3. [`document-processor_ZH.md`](document-processor_ZH.md)

这一顺序与常规运行时自顶向下的依赖路径一致。
