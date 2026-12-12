# Documentation audit — December 2026

Audit date: 2026-12-12. Compared all Markdown files with the code and git history. Only Markdown files were changed.

## Mismatches found and fixed

1. `CLAUDE.md` said the repo stays private; it is public on GitHub.
2. README had no live link, and the deploy section used a `<user>` placeholder instead of https://nobody174.github.io/simplecal/ .
3. README and the roadmap framed success as the 3500–4500 zone; the status text and week card count days at or above the goal.
4. README said all countable foods have chips `2 3 4 5` and listed only `Liten / Vanlig / Stor` for meals; several items use `1 2 3`, and bowls have `Liten / Stor`.
5. README data model lacked `profile.welcomed`.
6. CHANGELOG had no dates and lacked the 2026-11-28 LICENSE and documentation commits.
7. README had no status line, run/test notes or doc index.

## Not fixed (outside Markdown)

- The GitHub About text says the app shows "days in the 3500-4500 kcal zone". The code counts days with the goal reached.

## Unverified

- The backlog items that need a real iPhone or the live https site (Add to Home Screen, offline, splash screens).
- The kcal values and bowl weights (marked provisional in the app).
