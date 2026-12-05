# Worktree Cleaner

**Visual inspector & safe cleanup MCP App for Git worktrees left behind by AI coding agents.**

## Overview

Parallel AI coding workflows across Antigravity, Codex, Claude Code, Cursor, and Trae easily leave behind dozens of hidden Git worktrees and `10–50+ GB` of `node_modules`, `.build`, and `.next` caches. **Worktree Cleaner** brings a visual cleanup workbench directly into Antigravity:

- **4-Level Safety Classification (`Safe`, `Review`, `Active / Dirty`, `Ghost`)**: Automatically detects Squash/Rebase merges (`git cherry`), merged GitHub PRs, uncommitted files, and live processes (`lsof`) holding a directory open.
- **"What Changed" Context Recall**: Surfaces original agent task titles, base-branch diff summaries, and commit history so you never delete unfinished work blindly.
- **Precious Ignored Files Guard**: Flags untracked `.env*`, `*.pem`, and local SQLite files with one-click non-overwriting backup to your main repository.
- **Slim Caches Only or Trash-First Cleanup**: Reclaim gigabytes of build caches (`node_modules`, `.next`, `.build`, `target`, `DerivedData`) without touching source edits, or move stale worktrees to macOS Trash and run `git worktree prune`.

## Requirements

- **macOS 14+** (Apple Silicon / Intel) with `git` installed.

## Quick Start

Ask Antigravity:

- `"Open Worktree Cleaner to inspect and clean up my stale Git worktrees"`
- `"Scan all my AI agent worktrees and show how much disk space I can safely reclaim"`
