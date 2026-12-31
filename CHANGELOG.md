# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-31

### Added

- Task board in Blood 0.0.28 under `task-board/`: boards and tasks in SQLite,
  server-rendered pages (board list + three-column board view), zero-JS
  create forms, and a small WASM island for the task Move buttons.
- JSON API: board/task CRUD plus `POST .../move` (`left`/`right`, edge
  columns are a no-op).
- CRUD tests against in-memory SQLite (`blood test`, 3/3 passing).
- Professional repo setup: full README with architecture diagram and API
  reference, MIT license, contributing guide, code of conduct, security
  policy, issue/PR templates, Dependabot, and CI (`blood check` +
  `blood test` + island/server builds on every push and PR).

[Unreleased]: https://github.com/shubham17290/Todo/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/shubham17290/Todo/releases/tag/v0.1.0
