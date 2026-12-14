# Changelog

## Unreleased

- Stream `undoturn diff` output so patches larger than 64 MiB no longer fail.
- Don't report a Git failure when a reader like `head` closes a diff pipe early.

## 0.2.0

- Retain the newest 100 checkpoints by default, with a configurable limit and
  a manual `undoturn prune --dry-run` preview that preserves pending redo steps.
- Checkpoint and undo parent-repository edits in projects with tracked
  submodules, without touching the submodule checkouts.

## 0.1.0

- Save working-tree snapshots, including untracked files, without changing the
  Git index, HEAD, branches, or stash.
- Undo, redo, list, diff, and restore checkpoints with the `undoturn` command.
- Install or remove pre-turn hooks for Claude Code, Codex, Cursor, and Gemini CLI.
