# scrawl: plan

**Goal:** your own Claude Code plugin, grown like your dotfiles: small, readable, and changed whenever something annoys you. gstack and superpowers are the long-term model, not something to copy on day one.

## How it works
- A skill is a folder with a `SKILL.md`: Markdown instructions Claude follows when the skill runs.
- `version-control` runs **automatically** whenever Claude changes code in a git repo, and `writing` whenever it writes Markdown. Every other skill runs only when you type it (`disable-model-invocation: true`).
- Claude picks up an automatic skill from its description, which can occasionally miss. If testing shows misses, I'll add a small startup hook that reminds it.
- Skills work in any language: they read the repo's own setup (Makefile, `pyproject.toml`, CI) instead of assuming one.
- Claude Code comes first. Instructions stay plain Markdown so Codex and others can be added later.
- The plugin is named `scrawl`, so typed skills are `/scrawl:explain` and `/scrawl:quiz`.
- This repo is both the plugin and its marketplace: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `skills/`.
- To install: `/plugin marketplace add sudoscrawl/skills`, then `/plugin install scrawl@sudoscrawl`.

## v0.1: git and understanding
- `version-control`: one skill for the whole git flow, run without you asking:
  - **Branch:** before the first edit, starts one branch per feature or fix from an up-to-date `main`, named like `feat/short-name`.
  - **Commit:** after each working change, commits it, splitting unrelated changes. It leaves alone edits you already had in progress.
  - **PR:** when the work is finished and tests pass, pushes the branch and opens a PR saying what changed, why, and how it was tested.
  - **Release:** when you ask for one, picks the version from the commits, updates the changelog, and tags.
  - **Still asks first:** merging, force-pushing, deleting branches, and publishing a release, since these are hard to undo.
- `/explain`: explains a change, a file or an idea so that it really makes sense:
  - **First principles:** starts from the basic problem and facts, then builds up to why the code has to look this way.
  - **Feynman style:** plain words, one concrete example or analogy, and every technical term defined when it first appears.
  - **Back to the code:** points to the key lines, says where the analogy stops being true, and covers what could break.
  - **Your turn:** asks you to explain it back in your own words, then re-explains only the parts that were shaky.
- `/quiz`: asks you 3 to 5 questions about that change, one at a time, and explains what you missed.
- `writing`: runs automatically for Markdown and docs. Says everything needed in as few words as possible.

## Git rules, taken from real projects
- Use `type(scope): summary`, imperative, lowercase, no final period (Conventional Commits, Angular).
- One logical change per commit, and the project should still work after each one (Linux, Git).
- The body states the problem, then the solution (Neovim). Breaking changes get `!` or `BREAKING CHANGE:`.
- Work on a feature branch and rebase it on `main`. Squash one-commit PRs; merge PRs with several meaningful commits (Neovim).
- Keep PRs small, put refactors in their own PR, and ship tests with the code they cover (Google).
- A repo's own rules win. uv, for example, doesn't use Conventional Commits.
- `version-control` gives a one-line reason for the rule it applies, so you learn them. Your newer repos already use `feat:`/`fix:`; the main new habit is branching instead of working on `main`.

## Build order
1. Save this plan as `PLAN.md`, then add the two manifests and a README. Check with `claude plugin validate --strict .`
2. Write the shared git rules file with source links, then the branch and commit parts of `version-control`. Try them on a throwaway repo with mixed changes, checking that the skill starts by itself.
3. Add the PR and release parts to the same skill, tested the same way without touching your real repos.
4. Add `/explain` and `/quiz`. Try them on a recent change in `finite`.
5. Install from GitHub, use it for a week, note what annoys you, and fix that before adding more.

## Later, only once you miss them
- v0.2: `/spec` (interviews you before coding), `/debug` (finds the cause before fixing), `/verify` (proves it works).
- v0.3: `/plan`, `/build` and `/review`, joined into one flow: spec, plan, build, review, PR.
