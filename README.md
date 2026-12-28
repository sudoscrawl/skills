# scrawl

My personal skills for [Claude Code](https://code.claude.com), kept like my dotfiles: small, readable, and changed when something annoys me.

## Install

Inside Claude Code:

```
/plugin marketplace add sudoscrawl/skills
/plugin install scrawl@sudoscrawl
```

## Skills

- **version-control** runs by itself when Claude changes code in a git repo. It starts a branch, makes small [conventional commits](https://www.conventionalcommits.org), pushes the branch and opens a pull request. It prepares releases when asked.
- **`/scrawl:explain [target]`** explains a change, a file or an idea from first principles in plain words, then asks you to explain it back.
- **`/scrawl:quiz [target]`** asks 3 to 5 questions, one at a time, and explains what you missed.

With no target, the last two use your most recent change.

> [!IMPORTANT]
> `version-control` commits, pushes feature branches and opens pull requests **without asking**. It asks before merging, force-pushing, deleting branches or publishing a release. To hold it back, say "don't commit" or "don't push", or put that in the repo's `CLAUDE.md`.

The git rules come from Linux, Git, Neovim, Angular and Google. See [git-rules.md](skills/version-control/references/git-rules.md) for the rules, reasons and sources. A repo's own rules always win.

Opening pull requests needs the [GitHub CLI](https://cli.github.com), signed in.

## Change a skill

Each skill is a Markdown file at `skills/<name>/SKILL.md`. Edit it, then try it without installing:

```sh
claude --plugin-dir .
claude plugin validate --strict .
```

Run `/reload-plugins` to pick up edits in an open session. Raise `version` in `.claude-plugin/plugin.json` when you publish a change, so that installed copies update.

[PLAN.md](PLAN.md) has what comes next.

## License

[MIT](LICENSE)
