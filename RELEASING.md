---
releasing_schema: 1
repo: Mifiel/mifiel-js
default_branch: main
owners: ["@genaromadrid"]
packages:
  - id: api-client
    name: "@mifiel/api-client"
    path: packages/api-client
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/api-client/package.json
        const: version
    changelog:
      path: packages/api-client/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
  - id: api-client-auth
    name: "@mifiel/api-client-auth"
    path: packages/api-client-auth
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/api-client-auth/package.json
        const: version
    changelog:
      path: packages/api-client-auth/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
  - id: models
    name: "@mifiel/models"
    path: packages/models
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/models/package.json
        const: version
    changelog:
      path: packages/models/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
  - id: widget-angular
    name: "@mifiel/widget-angular"
    path: packages/widget-angular
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/widget-angular/package.json
        const: version
    changelog:
      path: packages/widget-angular/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
  - id: widget-react
    name: "@mifiel/widget-react"
    path: packages/widget-react
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/widget-react/package.json
        const: version
    changelog:
      path: packages/widget-react/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
  - id: widget
    name: "@mifiel/widget"
    path: packages/widget-stencil
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/widget-stencil/package.json
        const: version
    changelog:
      path: packages/widget-stencil/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
  - id: widget-vue
    name: "@mifiel/widget-vue"
    path: packages/widget-vue
    registry: npm
    registry_url: https://registry.npmjs.org
    visibility: public
    version_files:
      - path: packages/widget-vue/package.json
        const: version
    changelog:
      path: packages/widget-vue/CHANGELOG.md
      format: conventional-changelog
    tag:
      pattern: "{name}@{version}"
      annotated: true
      signed: true
release_tool:
  name: lerna
  mode: pr-only
  commands:
    prepare: ["pnpm", "run", "release:version"]
    verify:
      - ["pnpm", "test"]
      - ["pnpm", "build"]
publish:
  mode: ci-trusted-publishing
  workflow: .github/workflows/publish.yml
  trigger: tag
  environment: release
secrets: []
bot:
  registry_credentials: none
---

# Releasing mifiel-js

Pull request titles use a conventional-commit prefix (`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`). [`.github/workflows/pr-title.yml`](.github/workflows/pr-title.yml) enforces that prefix on the PR title only. Individual commit messages are not checked by that workflow. Squash-merge uses the PR title as the commit subject.

## Steps

1. Cut a release-prep branch from `main` and run `pnpm run release:version`. That bumps package versions and changelogs. It does not create tags or push.
2. Open a PR, get review, and squash-merge to `main`.
3. From the merged `main` commit, create and push a signed annotated tag for each package to release. The Stencil package publishes as `@mifiel/widget` (`packages/widget-stencil`).

   ```sh
   git tag -s @mifiel/<pkg>@<version> -m "@mifiel/<pkg>@<version>" && git push origin @mifiel/<pkg>@<version>
   ```

4. Approve the `release` environment deployment (`genaromadrid`, `alejandro25262`). [`.github/workflows/publish.yml`](.github/workflows/publish.yml) verifies the build, that the tag matches the package version, and that the packed tarball contains no `workspace:` protocols. It then publishes to npm with OIDC trusted publishing and provenance.

Never move or delete a pushed tag. There is no npm token secret. Packages publish to npm only, not GitHub Packages.
