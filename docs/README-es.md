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

**Notas de la release:**
La descripción de la release se genera automáticamente, en inglés:
- `What's changed`: el cuerpo de la etiqueta anotada, seguido del enlace de comparación con la etiqueta de la versión inmediatamente anterior.
- `Compatibility`: las familias de versión de la aplicación (ej: `OPS 3.4.x`) y la versión del plugin. Se obtienen del elemento `<compatibility>` del `version.xml`, con la sintaxis propuesta para PKP 3.6 ([pkp/pkp-lib#12480](https://github.com/pkp/pkp-lib/pull/12480)) (`application` es `ojs2`, `ops` u `omp`):

```xml
<compatibility application="ops">
	<release>~3.4.0.0</release>
</compatibility>
```

  Sin el elemento, la familia se obtiene del `.gitlab-ci.yml` (el `ref: stable-X_Y_0` de la plantilla de CI y los grupos `ojs`, `ops` u `omp`). Si ninguno de los dos indica la aplicación y la versión, la sección se omite.

  Coloque los elementos `<compatibility>` al final del `version.xml`, después del `<release>` principal (y del `<class>`, si existe), como en el DTD de PKP. OJS/OPS/OMP 3.3 lee el `version.xml` sin respetar la jerarquía y tomaría un `<release>` anidado que venga antes del principal como la versión del plugin; el workflow falla en ese caso.
- `How to update` (indica el archivo `.tar.gz` adjunto a la release) o, en la primera release del plugin, `Installation`.

Escriba los cambios en el cuerpo de la etiqueta, en inglés, uno por línea:

```bash
git tag -a v1.2.0.1 -m "Release v1.2.0.1" -m "- Fixes the submission report export."
```

En correcciones de seguridad, describa el efecto de forma genérica, sin detallar la falla. Si la etiqueta no tiene cuerpo, la release se publica sin la lista de cambios.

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
