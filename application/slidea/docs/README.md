# Slidea Documentation

This directory contains public-facing documentation for the Slidea skill. The codebase is organized around a LangGraph-driven pipeline that turns a slide request into research material, a writing thought process, a PPT outline, and finally native editable PPTX outputs.

## Documentation Map

- [Quickstart](quickstart.md): environment setup, required configuration, the shortest path to a successful local run, and an overview of everything Slidea can currently do
- [Configuration Reference](configuration.md): `.env` settings and defaults for the pipeline and optional services
- [CLI Reference](cli.md): command entrypoints, stage model, arguments, and output contracts
- [Architecture Overview](architecture.md): end-to-end system design, runtime flow, cache model, and major modules
- [SVG Render Route](svg-route.md): default SVG-to-native-PPTX backend, built-in templates, quality gates, and patch render
- [Editing Generated Decks](page-editing.md): page-level edits on the generated SVG source — text, images, layout, formulas, diagrams — and PPTX re-export
- [LaTeX Formula Rendering](formula-rendering.md) covers automatic display formulas and how to add or replace one in an existing deck.
- [App Overview](core/README.md): index of the `core/` package and how its subgraphs fit together
- [Deep Research App](core/deep-research.md): recursive research/writing graph, standalone CLI, and the installable Deep Research skill
- [PPT Generator App](core/ppt-generator.md): thought generation, outline generation, and page rendering internals
- [Document Processor](core/document-processor.md): consolidating user-provided documents into a structured source plus reusable images

## Intended Audience

These docs are written for three use cases:

1. New contributors who need to run the project locally.
2. Integrators who only need the CLI contract and output model.
3. Maintainers who need to understand the graph architecture under `core/`.

## Repository Areas

- `scripts/`: public CLIs plus installer/runtime support modules
- `core/`: LangGraph apps, package-local render helpers, and shared core utilities
- `skill/`: installable skill packages and their agent-facing reference docs
- `web/`: the independent product websites (not part of the runtime)
- `tests/`: regression coverage for CLI contract and portability behavior

## Design Summary

The project is built around one primary workflow:

1. Optionally consolidate user-provided documents into a single structured markdown first; the result becomes the content source for the run.
2. Parse the user request and optionally ask follow-up questions.
   If the graph interrupts for clarification, the caller replies with `--resume` and the original `session-id`. If the process itself stops, `--continue` restores its checkpoint using that session id; callers do not need the internal `run_id`.
3. Collect references from user-provided URLs and optional search/deep research.
4. Generate a PPT writing thought process.
5. Convert that thought plus source material into a slide outline, choosing per-page style references when a style pack is supplied.
6. Render each slide as SVG by default — assembling image pools, rendering formulas, and imitating the chosen template or style pack — then synthesize final artifacts.
7. Keep the SVG source editable afterwards for page-level edits and re-export without a full re-run.

The docs below mirror that runtime model, so reading them in order is the fastest way to understand the system.
