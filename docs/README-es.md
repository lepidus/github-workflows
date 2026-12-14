# github-workflows

[Português Brasileiro](../README.md) | [English](README-en.md) | **Español**

Workflows reutilizables de GitHub Actions para plugins de Lepidus.

## Workflows disponibles

### `generate-package.yml`

Valida el `version.xml` y genera un paquete `.tar.gz` como asset de release al crear una etiqueta.

**Validaciones realizadas:**
- El campo `application` del `version.xml` corresponde al nombre del plugin
- El campo `release` corresponde a la etiqueta creada
- El campo `date` corresponde a la fecha actual

**Dependencias de Composer:**
Si el plugin tiene un `composer.json`, el workflow ejecuta `composer install --no-dev` antes de empaquetar, y `vendor/` se incluye en el paquete. El `composer.lock` debe estar versionado; sin él, el workflow falla.

**Archivos excluidos del paquete:**
`tests`, `cypress`, `resources`, `AGENTS.md`, `CLAUDE.md`, `node_modules`, `package.json`, `package-lock.json`, `vite.config.js`, `i18nExtractKeys.vite.js`, `playwright.config.js`

#### Cómo usar

En el repositorio del plugin, cree `.github/workflows/generate-package.yml`:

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
      plugin_name: nombreDeSuPlugin
    permissions:
      contents: write
```

#### Requisitos

- El repositorio debe tener un archivo `version.xml` en la raíz con los campos `application`, `release` y `date`
- Las etiquetas deben seguir el patrón `v*` (ej: `v1.0.0.0`)
