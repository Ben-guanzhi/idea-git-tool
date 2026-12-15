# idea-git-tool

> **维护模式（2026-12-08 裁定）**：本项目进入维护模式，默认不再主动开发；
> git 历史、构建脚本与 README 保持可用，新需求另议。该裁定依据工作区全项目
> 深度分析（`ANALYSIS-workspace-full-2026-12-08.md`）：2026-10-15 起无提交，
> 为工具带中最低活跃项。

A desktop Git client with IDEA-style staging, built with Tauri 2 (Rust + git2)
and React 19 + TypeScript.

## Features

- **Status & staging** — working-tree / index diff with per-file and per-directory
  checkboxes for stage, unstage, and discard.
- **Merge & conflicts** — three-way merge, conflict resolution (accept ours /
  theirs, or edit inline), and abort-merge.
- **History** — commit log with an expandable per-commit file tree and inline diffs.
- **Branches & remotes** — create / delete / checkout branches, plus push / fetch /
  pull.
- **Rebase & stash** — replay the current branch onto another (conflicts reuse
  the same resolution UI, with continue / abort), plus stash save / apply /
  pop / drop.
- **Tags** — lightweight and annotated tags: create, list, and delete.
- **Inline diff** — IDEA-style split diff viewer using UTF-16-safe char-level diff
  ranges, and a text editor for editing conflict files in place.

## Development

Tauri 2 + Vite + React 19 + TypeScript.

```bash
npm install
npm run tauri dev   # run the desktop app
npm run build       # type-check and build the frontend
```

## Layout

- `src/` — React frontend; `App.tsx` is the main view.
- `src-tauri/` — Rust backend; Tauri commands wrapping git2 (see `src-tauri/src/lib.rs`).

## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
