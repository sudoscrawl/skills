---
name: version-control
description: "Keeps local git history clean for any change to a git repository: a branch per feature, and atomic conventional commits. Never pushes or opens pull requests by itself. Use it automatically, without being asked, BEFORE the first file edit of any task that adds, fixes, refactors or documents something in a git repo, even a one-line change, and whenever the user mentions a commit or branch. Not for read-only questions about code."
---

# Version control

Put each feature on its own branch, and each change in its own commit, without making the user drive git.

The user installed this skill so that branching and committing happen without being asked each time. Treat that as their standing request. It gives way to anything more specific: if the user says not to commit, or a permission is refused, stop there and say what was left undone.

**Stay local.** Never push, open a pull request, tag or release unless the user asks for it. A finished task ends with local commits.

**Always ask before:** merging, deleting a branch, discarding or stashing work, and rewriting pushed commits. Never skip hooks with `--no-verify`.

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

A branch holds a whole feature: every commit it takes, including its fixes, tests, docs and refactors. Do not make a branch for each change.

- Starting a new feature, or a piece of work as big as one: create a branch.
- Continuing a feature, or making a small change while on its branch: stay there, and give the change its own commit.
- A small standalone change on the default branch, such as a typo or a quick fix: commit it there.
- A small change requested together with a feature: put it on the feature's branch, as its own commit.
- In a repo with no commits yet: make the first commit on the default branch, then branch.

```sh
git fetch origin
git switch --no-track -c feat/short-name origin/main
```

Use the repo's real default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`). Branch from the local default branch instead if there is no remote, the fetch fails, or the local one has commits the remote lacks; in that last case, tell the user, because the new branch will include them. If git refuses to switch because of the user's changes, do not stash: branch from the current HEAD if it is the default branch, otherwise ask.

Name it `<type>/<two-to-four-words>`, with the same types as commits: `feat/csv-export`, `fix/week-rounding`.

If the request holds several unrelated features, give each its own branch, one after the other. If one needs another, branch from that one and tell the user.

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

## Tell the user

The user is learning git from this. When you finish, say what is on which branch and that it has not been pushed, and give a **one-line reason** for the rule that mattered most this time, such as: "Two commits, because the rename can now be reverted without losing the fix." Vary it, and skip rules they clearly know. Do not lecture.
