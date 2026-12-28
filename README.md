# scrawl

A set of [Claude Code](https://code.claude.com) skills, designed by me for my personal software engineering environment. Very opinionated.

## Install

```
/plugin marketplace add sudoscrawl/skills
/plugin install scrawl@sudoscrawl
```

## Skills

| Skill | Runs | Does |
| --- | --- | --- |
| `version-control` | automatically | Branches, atomic commits, pull requests, releases |
| `writing` | automatically | Minimal Markdown and docs |
| `/scrawl:explain` | when typed | Explains code or an idea from first principles |
| `/scrawl:quiz` | when typed | Tests whether you understood it |

> [!IMPORTANT]
> `version-control` pushes branches and opens pull requests without asking. It asks before anything hard to undo. To stop it, say "don't push", or write that in the repo's `CLAUDE.md`.

Pull requests need the [GitHub CLI](https://cli.github.com), signed in. The git rules and their sources are in [git-rules.md](skills/version-control/references/git-rules.md).

## Change

Edit `skills/<name>/SKILL.md`, then try it:

```sh
claude --plugin-dir .
```

Raise `version` in `.claude-plugin/plugin.json` when publishing, or installed copies won't update.
