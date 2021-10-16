## Guidelines to fetch and test a Pull Request (say, PR #200) locally

* install the [`git-pr`](https://github.com/erikmd/git-scripts/#git-pr) and [`git-prw`](https://github.com/erikmd/git-scripts/#git-prw) extra Git commands;
* `cd` in the `learn-ocaml` repository (in the sequel, we assume the remote `origin` is bound to URL `git@github.com:ocaml-sf/learn-ocaml.git`);
* run **`git pr 200 origin -f`** to force-fetch a *read-only branch* for PR #200,  
  or **`git prw 200 origin -f`** to get a *read-and-write branch*, i.e., `git push` will land in the PR-author's work branch.

## Checklist before merging a PR

* The CI checks must be green.
* Non-trivial PRs should have been tested locally (see the [Guidelines](#guidelines-to-fetch-and-test-a-pull-request-say-pr-200-locally) above).
* New user-facing features should be documented within the PR, in directory [docs/](https://github.com/ocaml-sf/learn-ocaml/tree/master/docs).
* The commits messages should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) guidelines.  
  This is necessary for properly generating the Release-Notes using [release-please](https://github.com/googleapis/release-please).

## Conventional Commits Types

As specified in commit [`87bb9b5`](https://github.com/ocaml-sf/learn-ocaml/commit/87bb9b5e838badf872b8d08228e6768ce45710b5), the table below summarizes the commit types (lowercase prefixes before a colon) that are recognized by [the release-please GHA](https://github.com/ocaml-sf/learn-ocaml/blob/master/.github/workflows/release.yml):

| commit type | `CHANGELOG` section title | Comments |
|-------------|---------------------------|----------|
| `feat`      | Features                  | Add a new feature (use `feat!` if it is non-backward compatible) |
| `fix`       | Bug Fixes                 | Patch a bug |
| `revert`    | Reverts                   | Revert commit (include that commit header, SHA1, and motivation) |
| `perf`      | Performance Improvements  | Change code to improve performance |
| `refactor`  | Code Refactoring          | Change code without adding a feature nor fixing a bug |
| `deps`      | Dependencies              | Change external dependencies (e.g., for scopes opam, docker) |
| `build`     | Build System              | Change the build system (e.g., for scopes dune, make, docker) |
| `test`      | Tests                     | Add missing tests or correct existing tests |
| `ci`        | CI/CD                     | Change the CI/CD configuration |
| `docs`      | Documentation             | Change documentation only |
| `style`     | Style                     | (hidden by default) Change code without affecting its meaning (white-space, formatting, semi-colons or so) |
| `chore`     | Miscellaneous Chores      | (hidden by default) Change files unrelated to code, tests, docs, build or ci config |

Here is an [example commit message header](https://github.com/ocaml-sf/learn-ocaml/commit/35941b5ebe8cb2b947cd6010118050a79c6e36f8):
```
fix(grader): Display negative numbers with mandatory parens; Fix #440
```

**TODO:** Recap the rules for commit message headers.

See also:

* [Conventional Commits v1.0.0 Summary](https://www.conventionalcommits.org/en/v1.0.0/#summary)
* [Angular's Commit Message Format](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit)
* [Semantic Versioning](https://semver.org/)

## Merging a PR

There are 3 PR merging strategies in GitHub (`Merge`, `Merge/Squash`, `Merge/Rebase`).

But for merging PRs, we should rather use `Merge` or `Merge/Squash`:

* `Merge` is always a good, standard choice;

* `Merge/Squash` is especially fine if we don't want to keep the commit history of the PR branch **or if the PR already contains only one commit**;

* whereas **`Merge/Rebase` has two drawbacks**:
  1. there is no mention anywhere of the PR number in the generated commits messages;
  2. and the resulting commits are not GPG-signed (cf. the missing `Verified` badge on those commits).
  
  Actually, `Merge/Rebase` might be handy in the specific case of "nested PR merging" (namely: we would `Merge/Rebase` an intermediate PR into a feature branch (for which the intermediate PR number would be useless), then create a subsequent PR, and finally `Merge` it from the feature branch intoto the `master` branch itself).

## Conventional Commits and (Merge vs. Merge/Squash)

The aim of this paragraph is to refine/relax the [constraint](https://github.com/ocaml-sf/learn-ocaml/wiki/Checklist-for-testing-and-merging-a-PR#checklist-before-merging-a-pr) above "The commits messages should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) guidelines."

* First, if `Merge/Squash` looks a sensible choice  
  (e.g. if the PR **contains only one commit**, or only focuses on one topic for which keeping the commits apart does not sound necessary),  
  then the conventional commit constraint is lifted for the PR contributor,  
  given *the Maintainer can easily refine the squashed-commit message*, selecting an appropriate [**commit type**](https://github.com/ocaml-sf/learn-ocaml/wiki/Checklist-for-testing-and-merging-a-PR#conventional-commits-types).

* Next, if `Merge` looks a better choice  
  (e.g. if the PR contains **several independent commits** that have to be kept for clarity),
  * then the Merge commit message does not matter (the Maintainer could just select the default one);
  * but **each individual commit of the PR should be relevant**:  
    for instance, partially-implemented feature commits, followed by fixups commits (even with a prefix `fix:`) are *not acceptable*,
    given the changelog will ultimately display only one commit for the `feat: Feature title`, so this one should be complete,
    *unless* of course if it can be split in *several sensible atomic commits*.

* Finally, note that for simplicity, **`Release PRs`** should rather be integrated using `Merge/Squash`. See e.g. [PR #442](https://github.com/ocaml-sf/learn-ocaml/pull/442#event-5472470397).