# PGMacD WorldGen

Minecraft worldgen mod. **Read `docs/START-HERE.md` first** — it is the entry point and names the
reading order.

## Git workflow

- **All changes land via pull request.** Branch, push, open a PR, let CI and CodeRabbit run, merge
  on green. **No direct pushes to `main`.**
- Every feature ships as a `main` + `legacy/1.20.1` pair. The same PR flow covers both.
- **Never** add `Co-Authored-By: Claude` or "Generated with Claude Code" to commits or PRs.
- No Linear ticket ids in committed files. They belong in branch names, commit messages, and PR
  descriptions.

## CodeRabbit

Configured in `.coderabbit.yaml`. Auto-review is **enabled**, so every non-draft PR gets reviewed
without needing a label.

Two things that are easy to get wrong:

- `auto_review.base_branches` must list `legacy/1\.20\.1` (escaped regex). Without it CodeRabbit
  engages only with the default branch and answers "reviews are disabled for this base branch" to
  everything else, including an explicit `@coderabbitai review`. The legacy half of every change
  would be silently unreviewable.
- The key belongs under `reviews.auto_review`, not `reviews`. There is no `reviews.base_branches`
  in the schema, so that spelling is silently ignored.

To re-trigger a review, comment `@coderabbitai review`. Bot trigger commands go **raw**, with no
quoting or attribution prefix, or the mention is hidden from the parser and the trigger no-ops.

## Definition of done

**Every feature ships on all 8 targets**: Forge 1.20.1 (Java 17) plus NeoForge 1.21.1, 1.21.8,
1.21.9, 1.21.10, 1.21.11, 26.1, 26.2. "It works on 1.21.1" is a half-done feature. Retrofitting
version parity later is far more expensive than doing it as you go.

## Public repo hygiene

No secrets, no personal information, no paths pointing at private systems. Original content only;
research findings cite upstream repos with pinned commit SHAs rather than vendoring their code.
