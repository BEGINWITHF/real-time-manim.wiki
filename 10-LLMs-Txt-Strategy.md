> **English** | [中文](ZH-10-LLMs-Txt-Strategy)

# 10 The llms.txt Strategy

`llms.txt` is 37 lines, 3 KB and 20 links. It is the one document in the repository written for a model rather than a person, and the first file an agent is meant to read.

## Why a third entry point

RTM has three audiences and, deliberately, three doors:

| Audience | Entry point | Size | Job |
| --- | --- | --- | --- |
| A person meeting the project | [`README.md`](https://github.com/Team-Axioviva/real-time-manim/blob/main/README.md) | one page + badges + translations | convince, then quick start |
| A person learning the API | `RTM-Wiki/<locale>/` (145 files) | full manual, 351 clips | teach, page by page |
| An agent | `llms.txt` → `RTM-Wiki/agent/` (17 files) | 3 KB → condensed reference | route, then answer from the right file |

Pointing a model at the README wastes context on badges, install prose and eight translations; pointing it at the manual wastes it on 145 pages when the question concerns one method. `llms.txt` is neither: it is a **map with a short orientation note**, sized so that it and the agent reference fit comfortably in a context window alongside the code the agent is editing.

The format follows [llmstxt.org](https://llmstxt.org): an H1, a blockquote summary, then H2 sections whose entries are links with a one-line description.

## What is in it

- **H1 + blockquote** — the whole project in one paragraph: Vulkan backend driving ManimCE's own `Mobject`/`Animation` model, live 1920×1080@60, 1.9–2.8× faster recording, O(1) frame seeking, `MathTex` through an in-process Typst backend. It also states the facts that break first: it is a library (no `manim` CLI), `import real_time_manim` must come before `import manim`, and `ffmpeg` is required to record.
- **A routing paragraph** — which of the three doors to open next, and the precedence rule: on a documentation conflict, the source tree wins, then `RTM-Wiki/zh_CN/`, then the translations.
- **Documentation** (8 links) — the agent reference and its domain files, the style spec, the gotchas catalogue, both human manuals, and this GitHub wiki.
- **Getting Started** (5 links) — installation, quickstart, the three recording methods, and the ManimCE/ManimGL porting guides.
- **Building Videos** (4 links) — the canonical scene shape, recipes, scene grammar, and the recorder APIs.
- **Reporting Issues** (2 links) — the issue templates and the agent guidance for reproductions.

## The rules it is written by

1. **The summary carries the traps, not the feature list.** The blockquote exists to prevent the three failures that cost the most time — importing `manim` first, expecting a CLI, recording without `ffmpeg`.
2. **Every path must resolve.** An index with a dead link is worse than no index: the agent silently falls back to guessing. Adding or renaming a doc page means editing one line here in the same commit.
3. **The index does not explain.** No API signatures, no parameter tables, no code. Those live in `RTM-Wiki/agent/runtime.md` and friends; duplicating them here creates a second source of truth that drifts.
4. **Order is read order.** Documents are listed in the order an agent should open them, not alphabetically.
5. **Stable targets.** Entries point at files that rarely move (the agent reference, the manuals) rather than at individual manual pages, which are renamed by translation.
6. **Three kilobytes is the budget.** If the file needs a table to explain itself, the content belongs in a wiki page — like this one.

## What it deliberately leaves out

- **Generated API dumps.** The bundled ManimCE surface is 60k lines; a dump would be stale on the next release and unreadable in a context window.
- **Per-page summaries of the 145-page manual.** That is the manual's own table of contents.
- **Changelog and marketing.** An agent does not need the release narrative to render a scene.
- **Translated text.** Agent-facing documents are English only, by convention, so there is exactly one wording to keep correct.

## How it is maintained

It is hand-edited, not generated. The loop is short:

1. add or rename a documentation page;
2. add or fix one line in `llms.txt` (title, path, six-to-ten-word description);
3. if the platform matrix, entry points or hard constraints changed, update the blockquote — it is the most-read paragraph in the repository;
4. commit both together, so the index never points at something that does not exist yet.

Every README (all eleven) links to it, and the PyPI page carries the same pointer, so the raw URL is the natural thing to hand to a model:

```text
https://raw.githubusercontent.com/Team-Axioviva/real-time-manim/main/llms.txt
```

There is no generator and no CI check for it today. The failure mode is therefore **drift, not breakage**: a stale sentence survives because nothing compares it to the source. When the Linux backend landed, the blockquote still said "Windows 10+/macOS" until someone read it — that is exactly the class of bug rule 3 above is meant to prevent.

## How to use it

1. Fetch `llms.txt` and read the blockquote first; it tells you whether this project can do the job at all.
2. Open `RTM-Wiki/agent/README.md` for the constraints, entry points, file map and read order.
3. Open the one domain file that matches the task (`runtime.md` for recorders, `scene-camera.md` for play/camera, `patterns.md` for a starting shape).
4. Only then read code. The source tree is the final authority; the agent files are a condensed index into it.

## Limits

- It is an index, not a specification: if `llms.txt` and `real_time_manim/` disagree, the code is right.
- It targets agents that follow links. A model that cannot fetch will get only the blockquote.
- It is optimised for this repository's shape (one package, one manual, one condensed reference); a project with a different documentation structure should not copy the section names, only the idea of a small, curated map.

> The condensed reference it points at is described in [02 Runtime Model](02-Runtime-Model); the recording paths it routes to are in [06 Recording & Parallelism](06-Recording).
