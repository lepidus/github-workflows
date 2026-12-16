# github-workflows

**Português Brasileiro** | [English](docs/README-en.md) | [Español](docs/README-es.md)

Workflows reutilizáveis do GitHub Actions para plugins da Lepidus.

## Workflows disponíveis

### `generate-package.yml`

Valida o `version.xml` e gera um pacote `.tar.gz` como asset de release ao criar uma tag.

**Validações realizadas:**
- O campo `application` do `version.xml` corresponde ao nome do plugin
- O campo `release` corresponde à tag criada
- O campo `date` corresponde à data atual

**Dependências do Composer:**
Se o plugin tiver `composer.json`, o workflow roda `composer install --no-dev` antes de empacotar, e o `vendor/` entra no pacote. O `composer.lock` precisa estar versionado; sem ele, o workflow falha.

**Arquivos excluídos do pacote:**
`tests`, `cypress`, `resources`, `AGENTS.md`, `CLAUDE.md`, `node_modules`, `package.json`, `package-lock.json`, `vite.config.js`, `i18nExtractKeys.vite.js`, `playwright.config.js`

**Notas da release:**
A descrição da release é montada automaticamente, em inglês:
- `What's changed`: o corpo da tag anotada, seguido do link de comparação com a tag da versão imediatamente anterior.
- `Compatibility`: as famílias de versão da aplicação (ex: `OPS 3.4.x`) e a versão do plugin. A informação vem do elemento `<compatibility>` do `version.xml`, na sintaxe proposta para o PKP 3.6 ([pkp/pkp-lib#12480](https://github.com/pkp/pkp-lib/pull/12480)) (`application` é `ojs2`, `ops` ou `omp`):

```xml
<compatibility application="ops">
	<release>~3.4.0.0</release>
</compatibility>
```

  Sem o elemento, a família vem do `.gitlab-ci.yml` (o `ref: stable-X_Y_0` do modelo de CI e os grupos `ojs`, `ops` ou `omp`). Se nenhum dos dois indicar a aplicação e a versão, a seção é omitida.

  Coloque os elementos `<compatibility>` no fim do `version.xml`, depois do `<release>` principal (e do `<class>`, se houver), como no DTD do PKP. O OJS/OPS/OMP 3.3 lê o `version.xml` sem respeitar a hierarquia e tomaria um `<release>` aninhado que venha antes do principal como a versão do plugin; o workflow falha nesse caso.
- `How to update` (indica o arquivo `.tar.gz` anexado à release) ou, na primeira release do plugin, `Installation`.

Escreva as mudanças no corpo da tag, em inglês, uma por linha:

```bash
git tag -a v1.2.0.1 -m "Release v1.2.0.1" -m "- Fixes the submission report export."
```

Em correções de segurança, descreva o efeito de forma genérica, sem detalhar a falha. Se a tag não tiver corpo, a release sai sem a lista de mudanças.

#### Como usar

No repositório do plugin, crie `.github/workflows/generate-package.yml`:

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
      plugin_name: nomeDoseuPlugin
    permissions:
      contents: write
```

#### Pré-requisitos

- O repositório deve ter um arquivo `version.xml` na raiz com os campos `application`, `release` e `date`
- As tags devem seguir o padrão `v*` (ex: `v1.0.0.0`)
