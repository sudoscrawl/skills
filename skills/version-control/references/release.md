# Release

Only when the user asks for one. Preparing it is safe. Pushing the tag is not, because it often publishes the package.

## 1. Look

- Find the last version: `git tag --sort=-v:refname | head`, and the version in the project's own file (`pyproject.toml`, `package.json`, `Cargo.toml`).
- Read the release workflow in `.github/workflows/`, if there is one. Note what triggers it (a tag, a GitHub release, a manual run) and what it publishes. Follow it instead of inventing a second process.
- List the changes: `git log --no-merges --oneline <last-tag>..<default>`. If there is no tag, use the whole history.
- Check that the default branch is up to date and its CI passes.

## 2. Choose the version

Versions are `MAJOR.MINOR.PATCH` ([Semantic Versioning](https://semver.org)):

- a breaking change: major, or minor while the version is still `0.x`
- otherwise any `feat`: minor
- otherwise: patch

If old commits have no types, read them and judge. Keep the repo's tag style (`v1.2.0` or `1.2.0`); use `v1.2.0` if there is none. Tell the user the version and which commit decided it.

## 3. Prepare it through a pull request

1. Start `release/vX.Y.Z` from the default branch.
2. Update the version everywhere it is stored, including lock files, with the project's own tool if it has one.
3. Add a dated section at the top of `CHANGELOG.md`, grouped as Breaking, Added, Fixed and Changed. Write for people who use the project, not as a copy of the commit list. Leave out `ci`, `test` and `chore` entries they would never notice.
4. Commit as `chore(release): vX.Y.Z`, then open the PR as usual.

## 4. Publish, after asking

Once the user has merged the PR, say exactly what will be published and where, then ask. After a yes:

```sh
git switch main && git pull --ff-only
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

Create the GitHub release with that changelog section as its notes, unless the workflow already does. Then watch the workflow and report whether it worked.

Never move or reuse a published tag. If a release is wrong, fix it with a new patch version.
