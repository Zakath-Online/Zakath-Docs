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

Zakath-Engine and Zakath-Integrations publish to npm as `@zakath-online/engine` and `@zakath-online/integrations`. Publishing the GitHub release in step 4 starts the `Publish` workflow in that repository. It:

1. checks that the release tag matches the version in `package.json`;
2. runs `pnpm check`;
3. runs `npm publish --provenance --access public`, so every version on npm links back to the commit and workflow that built it.

The workflow needs an npm automation token for the `zakath-online` npm organisation, stored as the `NPM_TOKEN` repository secret. Nothing has been published yet: until the first release, Zakath-Web keeps consuming Zakath-Engine through a commit-pinned Git dependency.
