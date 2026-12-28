# Git rules

Taken from the contribution guides of large, long-lived projects. A repo's own rules come first: uv, for example, does not use Conventional Commits, so a commit there should not either.

## Commit messages

```
type(scope): summary

Problem: what was wrong or missing, and why it matters.

Solution: what this change does about it.
```

**Types**

- `feat`: a new feature
- `fix`: a bug fix
- `docs`: documentation only
- `refactor`: neither fixes a bug nor adds a feature
- `perf`: makes something faster
- `test`: adds or corrects tests only
- `build`: build system or dependencies
- `ci`: CI configuration
- `chore`: upkeep that fits nothing above
- `revert`: undoes an earlier commit

**Rules**

- Write the summary as an order: "add export command", not "added" or "adds". It should complete "If applied, this commit will ...".
- Start it in lowercase, with no final period. Aim for about 50 characters and stay under 72.
- The scope is optional: the part of the project affected, as the history already names it.
- Add a body whenever the reason is not obvious from the summary. Explain why; the diff already shows what. A typo fix needs no body. Wrap it at 72 characters.
- Mark a breaking change with `!` before the colon, or a `BREAKING CHANGE: ...` footer that tells users what to do.
- Link issues in the footer: `Fixes #12`.

*Why:* the history becomes searchable, and tools can work out the next version and changelog from it.

## One logical change per commit

- Put each separate purpose in its own commit: a fix, a rename and a dependency bump make three.
- A single purpose stays in one commit, even across many files.
- Tests go in the same commit as the code they cover.
- Moving, renaming or reformatting code goes in its own commit, before the change that needs it.
- Leave cosmetic changes to unrelated files out.
- The project should build and pass its tests after every commit.

*Why:* any one change can be reviewed or reverted alone, and `git bisect` can find the commit that caused a bug, which only works if every commit runs.

Example. The working tree has a rounding fix with its test, a README typo and a new flag:

```
fix(weeks): count partial weeks as passed
docs: fix typo in install steps
feat(cli): add --json flag
```

The first two are small and unrelated to the flag. If the flag is the task, they belong on their own branches unless the user prefers one PR.

## Branches

- One branch per feature or fix, started from an up-to-date default branch.
- Keep branches short-lived. Long ones drift and conflict.
- Bring a branch up to date by rebasing, but only before others use it. Rebasing rewrites commits, so pushed work needs a force push.

*Why:* the default branch always works, and an unfinished idea never blocks an urgent fix.

## Pull requests

- One self-contained change per PR. About 100 changed lines is comfortable to review and 1,000 is usually too many.
- Put a large refactor in its own PR, before the feature that needs it.
- Squash a PR with one meaningful commit. Use a merge commit when it has several worth keeping.

*Why:* small PRs get read properly, so bugs are found sooner.

## Sources

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): message format, breaking changes
- [Angular commit guidelines](https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md): types, summary style
- [Linux: submitting patches](https://github.com/torvalds/linux/blob/master/Documentation/process/submitting-patches.rst): one logical change, bisectable series
- [Git: SubmittingPatches](https://github.com/git/git/blob/master/Documentation/SubmittingPatches): separate commits, imperative mood
- [Neovim: CONTRIBUTING](https://github.com/neovim/neovim/blob/master/CONTRIBUTING.md): problem and solution bodies, feature branches, when to squash
- [Google: small CLs](https://github.com/google/eng-practices/blob/master/review/developer/small-cls.md): PR size, separate refactors, tests with code
- [uv: CONTRIBUTING](https://github.com/astral-sh/uv/blob/main/CONTRIBUTING.md): releases prepared through a pull request

The branch naming pattern, the `chore` type and the summary length are common conventions rather than rules from these guides.
