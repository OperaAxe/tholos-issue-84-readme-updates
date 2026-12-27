# tholos-issue-84-readme-updates

Working notes and a patch for [mertkayacs/tholos issue 84](https://github.com/mertkayacs/tholos/issues/84): a stale test count and citation version in the Tholos README.

This is not a fork of Tholos and holds none of its source beyond the lines in the patch. Tholos is by Mert Kaya, under Apache-2.0.

## Contents

- [`patches/`](patches/): the two-line README fix
- [`notes/investigation.md`](notes/investigation.md): root cause, architecture and test results
- [`notes/pull-request.md`](notes/pull-request.md): draft question for the maintainer and draft pull request
- [`notes/next-contributions.md`](notes/next-contributions.md): shortlist of other issues and hackathons
- [`notes/local-deep-research-11803.md`](notes/local-deep-research-11803.md): a separate fix for local-deep-research, with its own patch

## Status on 2026-12-27

Neither patch here is needed any more. They are kept as a record of the work.

- Tholos issue 84 is closed. [PR 122](https://github.com/mertkayacs/tholos/pull/122) by another contributor made the same change.
- local-deep-research issue 11803 has an open fix by another contributor, [PR 11878](https://github.com/LearningCircuit/local-deep-research/pull/11878).

See [`notes/next-contributions.md`](notes/next-contributions.md) for what to work on next.

## Apply the patch

In a checkout of your Tholos fork:

```sh
git switch -c docs/fix-readme-test-count-citation-version
git am /path/to/0001-fix-readme-test-count-and-citation-version.patch
```
