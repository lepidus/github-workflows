# github-workflows

[Português Brasileiro](../README.md) | **English** | [Español](README-es.md)

Reusable GitHub Actions workflows for Lepidus plugins.

## Available workflows

### `generate-package.yml`

Validates `version.xml` and generates a `.tar.gz` package as a release asset when a tag is pushed.

**Validations performed:**
- The `application` field in `version.xml` matches the plugin name
- The `release` field matches the pushed tag
- The `date` field matches the current date

**Composer dependencies:**
If the plugin has a `composer.json`, the workflow runs `composer install --no-dev` before packaging, and `vendor/` is included in the package. The `composer.lock` must be committed; without it, the workflow fails.

**Files excluded from the package:**
`tests`, `cypress`, `resources`, `AGENTS.md`, `CLAUDE.md`, `node_modules`, `package.json`, `package-lock.json`, `vite.config.js`, `i18nExtractKeys.vite.js`, `playwright.config.js`

**Release notes:**
The release description is generated automatically, in English:
- `What's changed`: the body of the annotated tag, followed by the comparison link to the tag of the immediately previous version.
- `Compatibility`: the application version families (e.g. `OPS 3.4.x`) and the plugin version. They come from the `<compatibility>` element of `version.xml`, in the syntax proposed for PKP 3.6 ([pkp/pkp-lib#12480](https://github.com/pkp/pkp-lib/pull/12480)) (`application` is `ojs2`, `ops` or `omp`):

```xml
<compatibility application="ops">
	<release>~3.4.0.0</release>
</compatibility>
```

  Without the element, the family comes from `.gitlab-ci.yml` (the CI template `ref: stable-X_Y_0` and the `ojs`, `ops` or `omp` groups). If neither indicates the application and version, the section is omitted.

  Place the `<compatibility>` elements at the end of `version.xml`, after the main `<release>` (and `<class>`, if present), as in the PKP DTD. OJS/OPS/OMP 3.3 reads `version.xml` ignoring the hierarchy and would take a nested `<release>` that comes before the main one as the plugin version; the workflow fails in that case.
- `How to update` (points to the `.tar.gz` file attached to the release) or, on the plugin's first release, `Installation`.

Write the changes in the tag body, in English, one per line:

```bash
git tag -a v1.2.0.1 -m "Release v1.2.0.1" -m "- Fixes the submission report export."
```

For security fixes, describe the effect in general terms without detailing the flaw. If the tag has no body, the release is published without the list of changes.

#### Usage

In the plugin repository, create `.github/workflows/generate-package.yml`:

```yaml
on:
  push:
    tags:
      - 'v*'

name: Create release and tar.gz package for it

jobs:
  create-release:
    uses: lepidus/github-workflows/.github/workflows/generate-package.yml@main
    with:
      plugin_name: yourPluginName
    permissions:
      contents: write
```

#### Requirements

- The repository must have a `version.xml` file at the root with `application`, `release`, and `date` fields
- Tags must follow the `v*` pattern (e.g. `v1.0.0.0`)
