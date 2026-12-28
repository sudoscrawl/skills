# scrawl

A set of [Claude Code](https://code.claude.com) skills, designed by me for my personal software engineering environment. Very opinionated.

## Install

```
/plugin marketplace add sudoscrawl/skills
/plugin install scrawl@sudoscrawl
```

To update:

```
/plugin marketplace update sudoscrawl
/plugin update scrawl@sudoscrawl
/reload-plugins
```

## Skills

| Skill | Runs | Does |
| --- | --- | --- |
| `version-control` | automatically | A branch per feature, atomic conventional commits |
| `writing` | automatically | Minimal Markdown and docs |
| `zen` | automatically | Stays in the current project unless you name another |
| `/scrawl:ideate` | when typed | Grills an idea down to its simplest, best version |
| `/scrawl:spec` | when typed | Turns an idea into a one-page spec before any code |
| `/scrawl:debug` | when typed | Finds and explains a bug's cause, then fixes it once you agree |
| `/scrawl:explain` | when typed | Explains code or an idea from first principles |
| `/scrawl:quiz` | when typed | Tests whether you understood it |

`version-control` commits without asking, but never pushes unless told to. The git rules and their sources are in [git-rules.md](skills/version-control/references/git-rules.md).

## Change

Edit `skills/<name>/SKILL.md`, then try it:

```sh
claude --plugin-dir .
```

Raise `version` in `.claude-plugin/plugin.json` when publishing, or installed copies won't update.
