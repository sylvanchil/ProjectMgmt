# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A personal project management workspace using plain markdown files. No build system, no tests, no dependencies — just structured markdown tracked in git.

## Layout

```
projects/<project_name>/
  progress.md          # project status, goals, progress log, blockers
  todo_<task>.md       # one file per task
templates/             # canonical templates for new files
whim.md                # unstructured scratchpad for half-baked ideas
```

## Conventions

### File naming
- Project folders: `snake_case`
- Todo files: `todo_<descriptive_name>.md`

### Status vocabularies
- **progress.md** status: `active` | `paused` | `done`
- **todo** status: `pending` | `in-progress` | `blocked` | `done`
- **todo** priority: `low` | `medium` | `high`
- **idea** status: `raw` | `considered` | `planned` | `archived`

### Port assignments (tracked in progress.md)
Each project has a reserved port:
- stock: 30010
- pi_handy: 30020
- thebridge: 30080
- project_management: 30040
- things_to_try_and_learn: 30050

### Creating new files
Always copy from the matching template in `templates/`:
- New project → `templates/progress.md`
- New task → `templates/todo.md`
- New idea → `templates/idea.md`

Replace `{{date}}` placeholders with today's date (`YYYY-MM-DD`).

### Linking
`progress.md` files have a `## Links` section that should reference related todos and ideas by relative path.

## Git Workflow

Progress updates are committed directly to `master`. Commit messages should be short and descriptive (e.g., `update stock todo: mark db_completeness done`).
