# Drafts

**Do not post these.** Issue 84 was closed on 2026-12-27 by [PR 122](https://github.com/mertkayacs/tholos/pull/122). Nothing here was posted.

## Question for issue 84

> PR #94 already fixes this, but it looks like the bot closed it by mistake. Do you plan to reopen it? Since 0.4.0 is out, the BibTeX version now needs to be 0.4.0 rather than 0.3.0. If you'd rather have a new PR, I'm happy to take this one.

## Before opening a pull request

1. Wait for the maintainer's answer.
2. Comment `/claim` on the issue. This starts a 48-hour window to open a pull request.
3. Push the branch to a real fork of Tholos. This repository is not one.
4. Recheck the version in `pyproject.toml` and `CITATION.cff`.

Tholos rules that are easy to miss: no AI signatures or generated co-author trailers in commits, and a bot closes any pull request whose title or description contains the word "bounty".

## Pull request

Title: `docs(readme): fix stale test count and citation version`

```markdown
## Summary

Remove the hardcoded test count from the README's CI sentence, so it no longer goes stale when tests change. Update the BibTeX version to 0.4.0 to match `pyproject.toml` and `CITATION.cff`.

Closes #84

## How I tested it

- `uv run pytest -q tests/test_package.py tests/test_release.py`: 5 passed
- Full pytest suite on Python 3.13, run in four groups: 1199 passed
- `uv run ruff check`: passed
- `rg -n '1,092|version = \{0\.1\.3\}' README.md`: no matches

## Checklist

- [x] One topic, small diff
- [ ] Tests added or updated for behaviour changes (not applicable, docs only)
- [x] The repository's checks pass locally
- [x] Docs updated if behaviour changed
- [x] Title follows Conventional Commits
- [x] No secrets, tokens, personal paths, binaries or generated files
```
