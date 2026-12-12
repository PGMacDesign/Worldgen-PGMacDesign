# PGMacD WorldGen

Minecraft worldgen mod. **Read `docs/START-HERE.md` first** — it is the entry point and names the
reading order.

## Git workflow

- **All changes land via pull request.** Branch, push, open a PR, let CI run and get a Codex
  review, merge on green. **No direct pushes to `main`.**
- Every feature ships as a `main` + `legacy/1.20.1` pair. The same PR flow covers both.
- **Never** add `Co-Authored-By: Claude` or "Generated with Claude Code" to commits or PRs.
- No Linear ticket ids in committed files. They belong in branch names, commit messages, and PR
  descriptions.

## Code review

Codex reviews pull requests.

## Definition of done

**Every feature ships on all 8 targets**: Forge 1.20.1 (Java 17) plus NeoForge 1.21.1, 1.21.8,
1.21.9, 1.21.10, 1.21.11, 26.1, 26.2. "It works on 1.21.1" is a half-done feature. Retrofitting
version parity later is far more expensive than doing it as you go.

## Public repo hygiene

No secrets, no personal information, no paths pointing at private systems. Original content only;
research findings cite upstream repos with pinned commit SHAs rather than vendoring their code.
