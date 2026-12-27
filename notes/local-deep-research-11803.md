# local-deep-research issue 11803

[Issue 11803](https://github.com/LearningCircuit/local-deep-research/issues/11803): two PubMed search quality tools exit 0 when no case could be scored.

Patch: [`0001-pubmed-tools-exit-nonzero-when-unscored.patch`](../patches/local-deep-research/0001-pubmed-tools-exit-nonzero-when-unscored.patch), prepared on 2026-12-26 against `main` at `f671cb3`.

**Do not submit this.** Another contributor opened [PR 11878](https://github.com/LearningCircuit/local-deep-research/pull/11878) with the same approach on 2026-12-26. Use this patch only if that pull request is closed without merging.

## Before opening the pull request

1. Check that nobody has claimed the issue, then comment "I'm working on this" on it.
2. Fork the project and push the branch `fix/pubmed-tools-exit-code` to the fork.
3. Read the change well enough to answer review questions. The project asks for that on AI-assisted work.

## Pull request

Title: Exit nonzero when PubMed quality tools leave cases unscored

```markdown
Fixes #11803

`search_features.py` and `publication_filters.py` exited 0 when an invalid native control left a case unscored. `search_features.py` also exited 0 when `validation_failures` was not empty, because the result of `main()` was never used as the exit status.

Both tools now exit 1 in those cases and name each affected case with its reasons. The names go to stderr because the JSON report goes to stdout.

**Side effect:** a phrase-index miss makes the native control invalid, so the `phrase-index` cohort now exits 1 whenever PubMed reports one. That follows from the issue, and I noted it in the README. If you would rather exempt that cohort, I can change it.

**Tests**

- `test_feature_cli_fails_for_unscored_and_failed_cases`: exit status, stderr and valid JSON on stdout for a clean, an unscored and a failed case
- `test_feature_module_exits_with_the_cli_status`: the module run as `python -m` exits with that status
- `test_cli_fails_when_a_case_is_unscored`: the same for `publication_filters.py`

Five of the new test cases fail without the change. All 475 tests in `tests/benchmarks/search_quality` pass with it, and Ruff passes. I did not run the tools against live PubMed.

I used an AI assistant to prepare this change.
```
