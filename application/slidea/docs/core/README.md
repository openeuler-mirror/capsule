# Core Package Overview

The `core/` directory contains the business logic of this repository: two LangGraph applications plus shared infrastructure.

## Applications

- [`deep_research`](deep-research.md): produces a structured markdown report for complex research requests — standalone, or as the deep mode inside a PPT run
- [`ppt_generator`](ppt-generator.md): turns a slide request into thought, outline, SVG slides, and native editable PPTX

## Shared Infrastructure

- [`document_parser`](document-processor.md): parses user-provided document corpora into a consolidated `structured.md` plus a scored image list that `ppt_generator` consumes
- `utils/`: configuration, caching, LLM/VLM invocation, crawling, search, logging, interrupts, and other runtime services shared by the graphs and the CLI

## Package Layout

```text
core/
├── deep_research/
├── ppt_generator/
├── utils/
│   └── document_parser/
└── __init__.py
```

## How They Interact

`ppt_generator` is the top-level product graph. In normal runs it owns the complete PPT workflow.

`document_parser` runs before `ppt_generator` when the user provides documents, and hands it a consolidated content source plus an optional image pool.

`deep_research` is invoked by `ppt_generator.ppt_thought` when the request needs deeper research and writing; it is also exposed standalone as a skill and CLI for report-only use.

## Shared Architectural Pattern

The graph apps follow the same broad structure:

- `graph.py`: builds the LangGraph workflow
- `node.py`: contains node implementations
- `state.py`: declares TypedDict/Pydantic state contracts

This makes graph wiring, business logic, and state schema easy to inspect independently.

## Reading Order

If you are new to the codebase, read in this order:

1. [`ppt-generator.md`](ppt-generator.md)
2. [`deep-research.md`](deep-research.md)
3. [`document-processor.md`](document-processor.md)

That matches the normal top-down runtime dependency path.
