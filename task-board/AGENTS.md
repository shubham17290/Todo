This is a Blood package (`package.blood` + `.blood` files), pinned to Blood 0.0.28.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

Layout rules for this app:
- SQL lives only in `src/db/`; route handlers in `src/routes/` read the request, call a query, and return JSON/a page.
- Pages in `src/pages/` are server-rendered. The only island is `src/islands/task_move.blood` (Move buttons) — keep islands small.
- `Board`/`Task` are defined once in `src/models.blood` and shared by DB, routes, pages and the island.
