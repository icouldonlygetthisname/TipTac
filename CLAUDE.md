# TipTac Reborn (patched fork)

Fork of frozn/TipTac. `origin` is icouldonlygetthisname/TipTac and `upstream` is frozn. README.md lists every local fix, the WoW Forever notes, the upstream-update steps and the deploy dry run. Read it first.

- Work on a branch and merge to `main` through a PR on `origin`. Each commit message records the error it fixes.
- LibFroznFunctions is bundled four times (TipTac, TipTacItemRef, TipTacTalents, TipTacOptions). The copies must stay byte-identical. Bump `LIB_MINOR` when changing it, because LibStub loads only the highest version.
- Mark fixes with `Local fix`.
- **Deploy to both `_retail_` and `_forever_`.** Forever has its own AddOns folder. In November 2026 a Forever-only fix (the surname shown as a realm) was deployed only to `_retail_`, where it can't be seen. Run the newer-file check for each folder before copying.

## Keeping this file out of upstream

This CLAUDE.md belongs to the fork only. Start every branch meant for an upstream PR from `upstream/main` (`git switch -c <name> upstream/main`), never from this fork's own branches, which carry this file. Before opening the PR, `git diff --stat upstream/main...<name>` must not list CLAUDE.md. A .gitignore can't do this: the file is tracked, so git ignores the ignore rule.
