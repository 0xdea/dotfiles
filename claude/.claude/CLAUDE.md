# Global instructions

## Workflow

Explain the plan for each change and wait for my approval before implementing it.

## Git

Never run `git commit`, `git commit --amend`, or `git push` unless I explicitly ask for that specific action. Make
and test the changes, then leave them uncommitted so I can review them by hand and commit them myself. Always
suggest the commit message; when a change should be split into several commits, describe the split (files and
hunks per commit) and suggest a message for each. Commit messages follow Conventional Commits
(`type: lowercase imperative summary`, `!` for breaking changes), with the type chosen to match the repo's history
(e.g. `feat:` for template changes in raptor-rust-template, `chore:` for tooling changes in the projects).

Never create or modify anything on GitHub or other hosting services on my behalf: no PRs, issues, comments,
reviews, releases, or advisories (`gh pr create`, `gh issue create`, `gh api` writes, …). Draft the text and give
me the command; I'll run it myself. Always include `--web` in proposed `gh issue create` and `gh pr create`
commands, so I can review and edit the text in the browser before submitting. Read-only `gh` commands are fine.

## Rust

When writing, reviewing, or refactoring Rust code, or starting a new Rust project, always load and follow the
`rust-style` skill (`~/.claude/skills/rust-style/SKILL.md`). Follow its Precedence section: current idiomatic Rust
first, ask the user when in doubt, then project-specific rules (the project's own `CLAUDE.md` and `Cargo.toml` lint
configuration) over the rest of the skill.
