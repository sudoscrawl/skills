---
name: version-control
description: "Runs the git flow for any change to a git repository: a branch per feature or fix, atomic conventional commits, pull requests and releases. Use it automatically, without being asked, BEFORE the first file edit of any task that adds, fixes, refactors or documents something in a git repo, even a one-line change, and whenever the user mentions a commit, branch, pull request, changelog, version, tag or release. Not for read-only questions about code."
---

# Version control

Carry each change from a clean branch to an open pull request without making the user drive git.

The user installed this skill so that branching, committing, pushing a feature branch and opening its pull request happen without being asked each time. Treat that as their standing request. It gives way to anything more specific: if the user says not to commit or push, or a permission is refused, stop there and say what was left undone.

**Always ask before:** merging, force-pushing, deleting a branch, discarding or stashing work, rewriting pushed commits, pushing to the default branch, and pushing a tag or publishing a release. Never skip hooks with `--no-verify`.

Read [references/git-rules.md](references/git-rules.md) before the first commit of a session. It holds the message format, how to split commits, and the reason for each rule.

## 1. Before the first edit

Look first:

```sh
git status --short --branch
git log --oneline -15
git branch --show-current
git remote -v
```

Read the repo's own rules if it has them (`CONTRIBUTING.md`, `CLAUDE.md`, `AGENTS.md`, a commitlint config). **The repo's rules and visible history win over this skill.**

Stop and tell the user if a merge, rebase or cherry-pick is in progress, or HEAD is detached. If the folder is not a git repo, carry on without this skill.

**Protect work already in progress.** If the status shows changes you did not make, they belong to the user. Save a snapshot so you can tell your edits from theirs later:

```sh
git stash create    # prints a commit id and changes nothing; keep the id
```

It does not cover untracked files, so if you must edit one of those, ask first.

**Choose the branch:**

- On a feature branch that this task continues: stay on it.
- On the default branch, or on a branch about something else: create a new one.
- In a repo with no commits yet: make the first commit on the default branch, then branch.

```sh
git fetch origin
git switch --no-track -c feat/short-name origin/main
```

Use the repo's real default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`). Branch from the local default branch instead if there is no remote, the fetch fails, or the local one has commits the remote lacks; in that last case, tell the user, because the PR will include them. If git refuses to switch because of the user's changes, do not stash: branch from the current HEAD if it is the default branch, otherwise ask.

Name it `<type>/<two-to-four-words>`, with the same types as commits: `feat/csv-export`, `fix/week-rounding`.

If the request holds several unrelated features, give each its own branch and PR, one after the other. If one needs another, branch from that one and say so in the PR.

## 2. Commit as you go

Commit each time one logical change is complete and works, not once at the end.

1. Run the repo's own checks for what you touched (Makefile, package scripts, CI workflow). Do not commit code you know is broken.
2. Read `git status` and `git diff`. Group the changes by purpose. If a message would need "and", it is probably two commits.
3. Stage only the files for one group, by name. Never use `git add -A` or `git add .`.
4. Read `git diff --cached`. Look for secrets, debug code, build output and the user's own edits.
5. Commit, then repeat for the next group.

**When a file holds two groups of your changes,** `git add -p` does not work for an agent. Write the wanted hunks to a patch file and stage it with `git apply --cached <patch>`.

**When a file also holds the user's edits,** stage only yours, using the snapshot id:

```sh
git diff <snapshot> -- path/to/file > <temp>/mine.patch
git apply --cached --check <temp>/mine.patch && git apply --cached <temp>/mine.patch
```

If that fails because the edits overlap, ask. If the user already had changes staged, ask before committing, since a commit would take them too.

If you find a secret in the changes, do not commit it. Say where it is.

## 3. Open the pull request

When the whole task is finished and its checks pass:

1. Run the full test suite once. If something fails, fix it. If it already failed before your change, say so in the PR. Do not open a PR for work you know is broken.
2. Confirm the branch does one thing: `git log --oneline <default>..HEAD` and `git diff --stat <default>...HEAD`.
3. If the default branch moved and this branch has not been pushed, rebase onto it. If it has been pushed, leave it and mention it, since a rebase would need a force push.
4. `git push -u origin HEAD`.
5. Look for an open PR first (`gh pr view`). If there is one, the push updated it; correct its description if needed. Otherwise use `gh pr create`, with the title in commit format.

Follow the repo's PR template if there is one. Otherwise:

```markdown
## Why
The problem, in a sentence or two.

## What changed
The approach, and anything a reviewer should look at closely.

## How it was tested
The commands that were actually run, and their results.
```

Suggest how to merge it: squash if it has one meaningful commit, a merge commit if it has several worth keeping. Leave the merging to the user.

With no remote, stop after committing. If `gh` is missing or signed out, or the host is not GitHub, push and give the user the branch name. If the user cannot push to the remote, ask before forking.

## 4. Release, only when asked

Follow [references/release.md](references/release.md).

## Tell the user

The user is learning git from this. When you finish, say what is on which branch, link the PR, and give a **one-line reason** for the rule that mattered most this time, such as: "Two commits, because the rename can now be reverted without losing the fix." Vary it, and skip rules they clearly know. Do not lecture.
