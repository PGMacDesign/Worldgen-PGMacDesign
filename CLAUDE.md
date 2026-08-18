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

`.coderabbit.yaml` is a verbatim copy of the mc3dprint config. Do not diverge from it without a
reason; that setup is proven in daily use.

Reviews are triggered by commenting `@coderabbitai review` on the PR. Auto-review is off by
design.

Trigger comments go **raw**: no blockquote, no attribution prefix, no quoting. A `> ` prefix hides
the mention from the bot's parser and the trigger silently no-ops.

One config gotcha worth knowing: `auto_review.base_branches` must list `legacy/1\.20\.1` (escaped
regex). Without it CodeRabbit engages only with the default branch and answers "reviews are
disabled for this base branch" to everything else, including an explicit `@coderabbitai review`, so
the backport half of every change would be silently unreviewable. The key belongs under
`reviews.auto_review`, not `reviews`; there is no `reviews.base_branches` in the schema, so that
spelling is silently ignored.

## Definition of done

**Every feature ships on all 8 targets**: Forge 1.20.1 (Java 17) plus NeoForge 1.21.1, 1.21.8,
1.21.9, 1.21.10, 1.21.11, 26.1, 26.2. "It works on 1.21.1" is a half-done feature. Retrofitting
version parity later is far more expensive than doing it as you go.

## Public repo hygiene

No secrets, no personal information, no paths pointing at private systems. Original content only;
research findings cite upstream repos with pinned commit SHAs rather than vendoring their code.
