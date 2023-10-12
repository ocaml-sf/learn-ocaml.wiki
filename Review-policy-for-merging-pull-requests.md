The learn-ocaml project currently has [3 core co-maintainers](https://github.com/ocaml-sf/learn-ocaml/blob/master/learn-ocaml-client.opam).

The learn-ocaml review policy for merging pull requests currently amounts to the following four rules:

1. If the PR author (who can just as well be a maintainer) has a question on one's own PR  
   (e.g., because there is some need for design/documentation confirmation):
   * **Ask and wait** for a review.
   * Merge after **one approval** by [@erikmd](https://github.com/erikmd) or [@yurug](https://github.com/yurug) or [@AltGr](https://github.com/AltGr).
2. If no discussion looks needed, but the PR is not trivial:
   * **Post a comment** in the PR saying so + *I'll merge the PR by This_Date (**in 4 days**) if no one objects by then*.
   * **Send an email** to `{EMD, YRG, LG}` with the GitHub PR comment URL.
3. If the PR is trivial (e.g., for a minor bugfix or a chore commit):
   * the PR author/maintainer can merge it at once, as soon as the **CI is green** :heavy_check_mark:
4. Before any merge:
   * **Assign** yourself the PR to be merged.
   * Make sure the PR has a **milestone**.
   * **Check** the PR [complies][PR-atomic-commits] with best practices (*atomic commits*, *conventional commits* → [CONTRIBUTING.md][CONTRIBUTING.md]).
   * **Check** the unit- and integration-tests suite from **CI is green** :heavy_check_mark:
   * **Check** whether the PR must be [merged as is, or squash-merged][PR-merge-or-squash] ([details](https://github.com/ocaml-sf/learn-ocaml/wiki/Checklist-for-testing-and-merging-a-PR#conventional-commits-and-merge-vs-mergesquash)).
   * **Merge** the PR!

[CONTRIBUTING.md]: https://github.com/ocaml-sf/learn-ocaml/blob/master/CONTRIBUTING.md
[PR-atomic-commits]: https://github.com/ocaml-sf/learn-ocaml/blob/v0.15.0/.github/PULL_REQUEST_TEMPLATE.md?plain=1#L16-L17
[PR-merge-or-squash]: https://github.com/ocaml-sf/learn-ocaml/blob/v0.15.0/.github/PULL_REQUEST_TEMPLATE.md?plain=1#L31-L38