# Release process

All projects are pre-1.0. This process will be formalised before the first public release.

## Versioning

- Code packages follow [Semantic Versioning](https://semver.org/).
- Methodologies have their own semantic versions, recorded in Zakath-Methodologies. Any change in values creates a new version.
- Zakath-Engine records both its own version and the methodology version in every result.

## Changelogs

Every repository keeps a `CHANGELOG.md` in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Add an entry under **Unreleased** in the same pull request as the change.

## Tagging a release

1. Move the **Unreleased** entries under a new version heading with the date.
2. Bump the version in `package.json` and, for the engine, `ENGINE_VERSION`.
3. Merge through a pull request.
4. Tag the merge commit as `vX.Y.Z` and publish a GitHub release using the changelog entry.

## Publishing

No package is published to npm yet. Zakath-Web consumes Zakath-Engine through a commit-pinned Git dependency.
