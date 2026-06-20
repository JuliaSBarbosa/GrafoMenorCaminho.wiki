# CI/CD do Projeto Grafo Menor Caminho

Este projeto utiliza GitHub Actions para automatizar o processo de Integracao Continua (CI) e Continuous Delivery (CD).

O workflow esta configurado no arquivo:

```text
.github/workflows/ci.yml
```

Ele foi criado para validar o codigo automaticamente e, quando as validacoes passam, publicar a aplicacao estatica no GitHub Pages.

---

## Quando o workflow e executado

O workflow `CI/CD` pode ser executado em tres situacoes:

```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  workflow_dispatch:
```

Isso significa que ele roda:

- quando e feito um push na branch `main`
- quando e aberto ou atualizado um pull request para a branch `main`
- quando alguem executa manualmente pela aba Actions do GitHub

---

## Integracao Continua (CI)

A Integracao Continua e a etapa responsavel por verificar automaticamente se o projeto continua funcionando corretamente depois de uma alteracao no codigo.

No workflow, essa etapa aparece no job:

```yaml
jobs:
  testes:
```

Esse job roda em uma maquina Ubuntu fornecida pelo GitHub:

```yaml
runs-on: ubuntu-latest
```

### Etapas do CI

Primeiro, o workflow baixa o codigo do repositorio:

```yaml
- name: Baixar codigo do repositorio
  uses: actions/checkout@v4
```

Depois, ele configura o Node.js na versao 20:

```yaml
- name: Configurar Node.js
  uses: actions/setup-node@v4
  with:
    node-version: "20"
```

Em seguida, ele valida a sintaxe dos arquivos JavaScript do projeto:

```yaml
- name: Validar sintaxe JavaScript
  run: |
    node --check js/script.js
    node --check js/pathfinding.js
    node --check js/astar.js
    node --check js/metricas.js
    node --check js/mazeGenerator.js
```

Essa etapa verifica se os arquivos JavaScript possuem algum erro de sintaxe. Caso exista erro, o workflow falha e o deploy nao e executado.

Por fim, o workflow executa os testes automatizados:

```yaml
- name: Executar testes automatizados
  run: node tests/pathfinding.test.js
```

Os testes verificam o comportamento dos algoritmos de pathfinding, como Dijkstra e A*, garantindo que eles continuem retornando os resultados esperados.

---

## Continuous Delivery (CD)

O Continuous Delivery e a etapa responsavel por preparar e publicar automaticamente a aplicacao depois que o CI passa com sucesso.

No workflow, essa etapa aparece no job:

```yaml
deploy:
```

O job de deploy depende do job de testes:

```yaml
needs: testes
```

Isso significa que o deploy so acontece se os testes e as validacoes passarem.

Tambem existe uma condicao para impedir deploy em pull requests:

```yaml
if: github.event_name != 'pull_request'
```

Com isso:

- em pull requests, o workflow apenas valida o codigo
- em push na `main`, o workflow valida o codigo e depois publica o site

---

## Etapas do CD

Primeiro, o workflow baixa novamente o codigo do repositorio:

```yaml
- name: Baixar codigo do repositorio
  uses: actions/checkout@v4
```

Depois, ele prepara os arquivos que serao publicados no GitHub Pages:

```yaml
- name: Preparar arquivos do site
  run: |
    mkdir site
    cp index.html site/
    cp readme.md site/
    cp -r css site/
    cp -r js site/
```

Nessa etapa, e criada a pasta `site`, contendo apenas os arquivos necessarios para a aplicacao funcionar:

- `index.html`
- `readme.md`
- pasta `css`
- pasta `js`

Em seguida, o workflow configura o GitHub Pages:

```yaml
- name: Configurar GitHub Pages
  uses: actions/configure-pages@v5
```

Depois, os arquivos da pasta `site` sao enviados como artefato:

```yaml
- name: Enviar artefato do site
  uses: actions/upload-pages-artifact@v3
  with:
    path: site
```

Por fim, o site e publicado no GitHub Pages:

```yaml
- name: Publicar no GitHub Pages
  id: deployment
  uses: actions/deploy-pages@v4
```

---

## Permissoes usadas pelo workflow

O workflow possui as seguintes permissoes:

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

Essas permissoes permitem que o GitHub Actions:

- leia o conteudo do repositorio
- publique no GitHub Pages
- use autenticacao segura para realizar o deploy

---

## Controle de concorrencia

O workflow tambem possui uma configuracao de concorrencia:

```yaml
concurrency:
  group: pages
  cancel-in-progress: false
```

Essa configuracao evita conflitos entre publicacoes do GitHub Pages. Assim, os deploys sao organizados dentro do grupo `pages`.

---

## Fluxo completo do CI/CD

O funcionamento geral pode ser resumido assim:

```text
Alteracao no codigo
        |
        v
Push na main ou pull request
        |
        v
GitHub Actions inicia o workflow CI/CD
        |
        v
CI: valida sintaxe dos arquivos JavaScript
        |
        v
CI: executa testes automatizados
        |
        v
Se for pull request, o processo termina aqui
        |
        v
Se for push na main e os testes passarem
        |
        v
CD: prepara os arquivos estaticos
        |
        v
CD: envia o artefato para o GitHub Pages
        |
        v
CD: publica a aplicacao
```

---

## Resultado esperado

Quando alguem abre um pull request para a branch `main`, o GitHub Actions valida o codigo automaticamente.

Quando alguem faz push diretamente na branch `main`, o GitHub Actions valida o codigo e, se tudo estiver correto, publica automaticamente a aplicacao no GitHub Pages.

O site fica disponivel em:

```text
https://juliasbarbosa.github.io/GrafoMenorCaminho/
```

---

## Resumo

Neste projeto, o CI garante que o codigo esteja correto antes da entrega, executando validacoes de sintaxe e testes automatizados.

O CD garante que, apos uma alteracao aprovada na branch `main`, a aplicacao seja publicada automaticamente no GitHub Pages.

Assim, o projeto possui um fluxo automatizado de validacao e entrega continua, reduzindo erros manuais e facilitando a disponibilizacao da aplicacao.
