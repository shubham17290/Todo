# task-board

The app inside [Todo](../README.md) — see the root README for the feature
list, architecture diagram and API reference. This file covers the layout
and build/run details.

A task board in [Blood](https://github.com/anomalyco/blood) 0.0.28 with
[blood-web](https://github.com/anomalyco/blood-web) islands: boards and tasks
in SQLite, pages rendered on the server, and a single small WASM island for
each task's **Move** buttons.

> Blood is early pre-alpha with no backward compatibility before 1.0. This is
> a learning project, not production software.

## Layout

```
task-board/
├── package.blood           # project config (blood new generates this, not blood.toml)
├── package.lock            # pinned dependencies
├── src/
│   ├── main.blood          # entry point: server start, routes register
│   ├── models.blood        # Board, Task structs (shared everywhere)
│   ├── db/
│   │   ├── schema.blood    # CREATE TABLE boards / tasks
│   │   └── queries.blood   # insert, list, update, delete functions
│   ├── routes/
│   │   ├── boards.blood    # /api/boards routes
│   │   └── tasks.blood     # /api/boards/:id/tasks routes
│   ├── pages/
│   │   ├── board_list.blood
│   │   └── board_view.blood  # server-rendered HTML
│   └── islands/
│       └── task_move.blood   # "Move" buttons, WASM island
├── public/
│   ├── styles.css
│   └── blood-*.min.js      # blood-web JS runtime (MIT, see BLOOD-WEB-LICENSE)
├── tests/
│   └── tasks_tests.blood   # basic CRUD tests (in-memory SQLite)
└── data/
    └── app.db              # SQLite file (gitignored, created on first run)
```

Rules of thumb this follows:

- DB code stays separate from routes. A route handler only reads the request,
  calls a query, and returns JSON or a page.
- Islands stay small. Only the Move buttons are an island; the rest of the
  page renders on the server (create-board / add-task forms work with 0 JS).
- Models live in one place, so DB, routes, pages and the island all use the
  same `Task` type.

## Run

Install Blood (Linux x86-64 / macOS arm64, needs Clang 16+; WASM builds also
need `wasm-ld`):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Then, from this directory:

```sh
blood test    # CRUD tests
blood check   # typecheck + ownership

# Build the Move island (public/task_move.wasm, gitignored)
blood build task_board.bw_call -o public/task_move.wasm \
  --emit cdylib --target wasm32-unknown-unknown --opt z --lto full

# Build and run the server on http://127.0.0.1:8546
blood build task_board.main -o target/task-board
./target/task-board --port 8546 --root .
```

`--root` is this directory (holds `public/` and `data/`); `--db` overrides the
SQLite path (default `<root>/data/app.db`).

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

Task status is one of `todo`, `doing`, `done`. Moving at the edge column
leaves the task where it is.

Pages: `GET /` (board list), `GET /boards/{id}` (three columns + Move island).

## License

[MIT](../LICENSE) © Shubham Maurya. The vendored blood-web JS runtime in
`public/` is MIT-licensed by its authors — see `public/BLOOD-WEB-LICENSE`.
