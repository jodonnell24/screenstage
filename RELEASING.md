# Releasing

This repo publishes the `screenstage` npm package on npmjs.org, with a scoped GitHub Packages mirror published from version tags.

## Release Setup

- The npm package name is `screenstage`.
- `package.json` points at `https://github.com/jodonnell24/screenstage`.
- The release workflow uses npm trusted publishing for npmjs.org.
- The release workflow also publishes a scoped GitHub Packages mirror.
- The workflow runs on Node 22.14.0 and upgrades npm before publishing.

## Local Release Checklist

1. Update `CHANGELOG.md`.
2. Bump the package version:

```bash
npm version patch
```

3. Verify the package contents:

```bash
npm run check
npm run build
npm run pack:check
```

4. Inspect the generated tarball list from `npm pack --dry-run` and confirm it only includes:
   - `dist/`
   - `package.json`
   - `readme.md`
   - `LICENSE`
   - `CHANGELOG.md`

5. Push the version tag:

```bash
git push --follow-tags
```

6. Publish manually only if you intentionally want to bypass the tag workflow:

```bash
npm publish --access public
```

## GitHub Release Workflow

The release workflow publishes on version tags that start with `v`, for example:

- `v0.1.0`
- `v0.1.1`

It will:

1. install dependencies
2. run `npm run check`
3. run `npm run build`
4. publish to npmjs.org through npm trusted publishing
5. publish a scoped mirror to GitHub Packages as `@<owner>/screenstage`

The npm trusted publisher must match exactly:

- GitHub user or org: `jodonnell24`
- repository: `screenstage`
- workflow filename: `release.yml`
- environment: blank

If you prefer release notes first, create the GitHub release from the pushed tag after CI passes.

## GitHub Packages Mirror

The release workflow also publishes a mirror package to GitHub Packages so the repo can show a package entry under its Packages area.

Mirror package shape:

- npmjs.org: `screenstage`
- GitHub Packages: `@<owner>/screenstage`

The workflow rewrites the package name only inside CI before the GitHub Packages publish step. The source `package.json` remains the unscoped npmjs package definition.

## Authentication Model

This repo now uses two different publish auth paths:

- npmjs.org publish: npm trusted publishing through GitHub Actions OIDC
- GitHub Packages mirror: the built-in `GITHUB_TOKEN` with `packages: write`

That means:

- no `NPM_TOKEN` repository secret is required for npmjs releases
- no manually-added `GITHUB_TOKEN` secret is required for GitHub Packages
