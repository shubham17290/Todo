# Todo — Task Board in Blood

[![CI](https://github.com/shubham17290/Todo/actions/workflows/ci.yml/badge.svg)](https://github.com/shubham17290/Todo/actions/workflows/ci.yml)
[![Blood](https://img.shields.io/badge/Blood-0.0.28-orange)](https://github.com/anomalyco/blood)
[![SQLite](https://img.shields.io/badge/storage-SQLite-blue)](https://www.sqlite.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A kanban-style task board written in [Blood](https://github.com/anomalyco/blood)
(0.0.28): boards and tasks in **SQLite**, pages rendered on the **server**, a
**JSON API**, and one small **WASM island** for each task's **Move** buttons.
Everything else works with zero JavaScript — the create-board and add-task
forms are plain HTML form posts.

> Blood is early pre-alpha with no backward compatibility before 1.0. This is
> a learning project, not production software.

## Features

- **Boards & tasks** — create boards, add tasks, move them across
  `todo → doing → done` columns (moving at an edge column is a no-op).
- **Server-rendered pages** — board list at `/`, three-column board view at
  `/boards/{id}`; no client framework, no build step for pages.
- **One small island** — only the Move buttons hydrate as a WASM island
  ([blood-web](https://github.com/anomalyco/blood-web)); the rest of the page
  never ships JS.
- **JSON API** — full CRUD for boards and tasks, plus a `move` endpoint.
- **SQLite storage** — a single file (`data/app.db`, created on first run,
  gitignored). No external database to provision.
- **Clean layering** — SQL lives only in `src/db/`; route handlers read the
  request, call a query, and return JSON or a page. `Board`/`Task` models are
  defined once and shared by DB, routes, pages and the island.
- **Tested** — CRUD tests run against in-memory SQLite (`blood test`), and CI
  runs `blood check` + `blood test` + both builds on every push and PR.

## Architecture

```mermaid
flowchart LR
    Browser -->|HTML pages / form posts| Pages[src/pages]
    Browser -->|JSON| Routes[src/routes]
    Browser -->|Move clicks| Island[src/islands/task_move<br/>WASM island]
    Island -->|POST .../move| Routes
    Pages --> Queries[src/db/queries]
    Routes --> Queries
    Queries --> DB[(SQLite<br/>data/app.db)]
    Models[src/models<br/>Board · Task] -.shared by.-> Pages
    Models -.shared by.-> Routes
    Models -.shared by.-> Queries
    Models -.shared by.-> Island
```

## Quick start

Install Blood (Linux x86-64 / macOS arm64, needs Clang 16+; WASM builds also
need `wasm-ld`):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.28
export PATH="$HOME/.blood/bin:$PATH"
```

Then build and run:

```sh
cd task-board

blood test    # CRUD tests (in-memory SQLite)
blood check   # typecheck + ownership

# Build the Move island
blood build task_board.bw_call -o public/task_move.wasm \
  --emit cdylib --target wasm32-unknown-unknown --opt z --lto full

# Build and run the server on http://127.0.0.1:8546
blood build task_board.main -o target/task-board
./target/task-board --port 8546 --root .
```

`--root` is the `task-board/` directory (holds `public/` and `data/`);
`--db` overrides the SQLite path (default `<root>/data/app.db`).

## API

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/api/boards` | – | `[Board]` |
| POST | `/api/boards` | `{"name": "..."}` | `201 Board` |
| GET | `/api/boards/{id}` | – | `Board` |
| DELETE | `/api/boards/{id}` | – | `204` (deletes its tasks too) |
| GET | `/api/boards/{id}/tasks` | – | `[Task]` |
| POST | `/api/boards/{id}/tasks` | `{"title": "..."}` | `201 Task` |
| PATCH | `/api/boards/{id}/tasks/{task_id}` | `{"title": "...", "status": "doing"}` | `Task` |
| POST | `/api/boards/{id}/tasks/{task_id}/move` | `{"direction": "left" \| "right"}` | `Task` |
| DELETE | `/api/boards/{id}/tasks/{task_id}` | – | `204` |

Task status is one of `todo`, `doing`, `done`.

## Project layout

```
Todo/
├── README.md               # you are here
├── LICENSE                 # MIT
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .github/                # CI, Dependabot, issue/PR templates
└── task-board/             # the app — see task-board/README.md
    ├── package.blood       # project config (blood new generates this, not blood.toml)
    ├── package.lock        # pinned dependencies
    ├── src/
    │   ├── main.blood      # entry point: server start, routes register
    │   ├── models.blood    # Board, Task structs (shared everywhere)
    │   ├── db/             # schema + queries (all SQL lives here)
    │   ├── routes/         # /api/boards and /api/boards/:id/tasks
    │   ├── pages/          # server-rendered HTML
    │   └── islands/        # task_move.blood — "Move" buttons, WASM island
    ├── public/             # styles.css + blood-web JS runtime (MIT)
    ├── tests/              # CRUD tests (in-memory SQLite)
    └── data/               # app.db (gitignored, created on first run)
```

## Status & limitations

- Learning project on a pre-alpha language — expect breaking changes when
  Blood moves past 0.0.28.
- No authentication: anyone who can reach the server can edit every board.
  Run it locally or behind your own access control.
- Single-process SQLite; not built for multi-user concurrency.

## More main projects

Only the main ones — the rest live on
[my GitHub profile](https://github.com/shubham17290):

| Project | What it is |
| --- | --- |
| [PREPForge](https://github.com/shubham17290/PREPForge) | GATE CS & IT previous-year-question practice platform — Next.js, Express, Prisma/PostgreSQL |
| [inkspace](https://github.com/shubham17290/inkspace) | Editorial blogging platform — Next.js, TypeScript, Prisma/PostgreSQL, Auth.js |
| [Quest](https://github.com/shubham17290/Quest) | Study companion — Vue + Express + MongoDB: Pomodoro, flashcards, quizzes, planner |
| [BlogSpace](https://github.com/shubham17290/BlogSpace) | Full-stack blogging platform — React/Vite, Express, Supabase Auth + Postgres |
| [paigam](https://github.com/shubham17290/paigam) | WhatsApp-style chat app — Node.js, Express 5, MongoDB/Mongoose, EJS |
| [_SHuBH_](https://github.com/shubham17290/_SHuBH_) | Developer portfolio — React, TypeScript, Vite, Tailwind CSS |

## Contributing

Issues and PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Please
keep the layering rules: SQL only in `src/db/`, islands stay small, models
defined once in `src/models.blood`.

## License

[MIT](LICENSE) © Shubham Maurya. The vendored blood-web JS runtime in
`task-board/public/` is MIT-licensed by its authors — see
`task-board/public/BLOOD-WEB-LICENSE`.
