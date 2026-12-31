# Contributing

Thanks for your interest! This is a small learning project built on
[Blood](https://github.com/anomalyco/blood) 0.0.28 (pre-alpha), so keep
changes small and focused.

## Setup

```sh
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.28
export PATH="$HOME/.blood/bin:$PATH"
cd task-board
blood check   # typecheck + ownership
blood test    # CRUD tests (in-memory SQLite)
```

See the [README](README.md#quick-start) for building the WASM island and
running the server.

## Ground rules

- **SQL lives only in `task-board/src/db/`** — route handlers read the
  request, call a query, and return JSON or a page.
- **Islands stay small** — only interactive bits (currently the Move buttons)
  become WASM islands; pages render on the server and forms work with 0 JS.
- **Models are defined once** in `task-board/src/models.blood` and shared by
  DB, routes, pages and islands. Don't fork a second `Task` type.
- **No fake data** — empty states stay empty; don't seed demo boards.
- Run `blood check` and `blood test` before opening a PR; CI runs both plus
  the island and server builds.

## Pull requests

1. Fork, branch from `main`, make one focused change.
2. Describe what changed and how you verified it (commands + result).
3. Update `CHANGELOG.md` under *Unreleased* for user-visible changes.

## Issues

Use the issue templates. For bugs, include your Blood version
(`blood --version`), OS, the exact command, and what happened vs. what you
expected.
