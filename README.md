# Nicholas Leiker — Titlepage

Personal portfolio hosted on GitHub Pages at https://leiker.net/.

This update preserves the existing title page and adds selected projects, experience, education, and the supplied résumé PDF. Project previews use actual application/store screenshots, captured sample program output, or explicitly labeled diagrams and study roadmap summaries.

## Deployment

GitHub Pages publishes the root of the `main` branch. All local project image and PDF links use relative URLs. The existing `CNAME` and HTTPS configuration remain unchanged.

## Reversing the portfolio expansion

The original title page is preserved in Git history. The pre-expansion commit is `dca0005d7224a27c8abf38b893594b44a9212558`. Revert the portfolio expansion commit (or the merge of its pull request) to restore the prior site without changing the domain or Pages settings. On GitHub, a merged pull request offers a **Revert** action. Alternatively, from a local clone use `git log --oneline` to find the update and `git revert <update-commit>`, then push the revert to `main` (for a merge commit use `git revert -m 1 <merge-commit>`).

Note: the résumé PDF is the user-supplied file, without redaction.
