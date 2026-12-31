## What changed

<!-- One focused change. Link the issue it closes, if any: Closes #… -->

## How I verified it

- [ ] `blood check` passes (in `task-board/`)
- [ ] `blood test` passes (in `task-board/`)
- [ ] Island + server still build (commands in the README quick start)
- [ ] `CHANGELOG.md` updated under *Unreleased* (for user-visible changes)

## Ground rules check

- [ ] SQL only in `task-board/src/db/`; handlers just read → query → return
- [ ] Islands stay small; pages render on the server, forms work with 0 JS
- [ ] `Board`/`Task` still defined once in `task-board/src/models.blood`
- [ ] No fake/seeded demo data
