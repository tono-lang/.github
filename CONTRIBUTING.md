# Contributing to Tono

Thanks for your interest in contributing.

## Workflow

- All changes land via **pull request**; direct pushes to `main` are blocked.
- A PR must pass all **required CI checks** (build, tests, coverage, lint,
  formatting, security, and code-quality) before it can be merged.

## Standards

- Code, comments, commit messages, and documentation are in **English**.
- **No emojis** in code, UI, comments, or commit messages.
- **New code must have tests.** Coverage gates are enforced in CI.
- Keep files focused: target ~300 lines, ceiling ~800 before splitting.

## Getting started

- **tono** (compiler): OCaml frontend (`dune build`) + Rust backend (`cargo build`).
- **runtimes**: one library per language under `ts/ rust/ go/ java/ python/`.
- **tree-sitter-tono**: `tree-sitter generate` and `tree-sitter test`.

Please run the test suite and make sure CI is green before opening a PR.
