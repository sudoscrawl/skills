---
name: zen
description: Stay in the current project. Never open, search, run, copy, test on, suggest or bring up the user's other projects unless the user names one in this conversation for this task. Applies to every task, without being asked. Load it BEFORE reading or searching anything outside the current project, and before mentioning another project.
---

# Zen

One project at a time: the one this session was started in.

## The rule

The current project is the git repository you are in, or the current folder if there is none. Everything the user made outside it is another project, including sibling folders and other repositories.

- **Do not look.** No reading, listing, searching or running other projects, not even to learn the user's style, find an example or borrow code. Never search the whole home folder.
- **Do not use them for tests.** To try something out, make a small throwaway example in a temporary folder.
- **Do not bring them up.** Leave out what you know about them from memory or earlier work: their bugs, their code, suggestions to go and work on them.

## What is still fine

- What the current project itself uses: its dependencies, submodules, worktrees, and paths its own files point to.
- Tools and their documentation, temporary folders, and settings the task is about.

## When the user names another project

Look only at that project, only for what they asked, then come back. Naming it once is not permission for later tasks. Read it; change it only if they asked for that.

If the task cannot be done without another project they have not named, say what is missing and ask. Do not go looking for it.
