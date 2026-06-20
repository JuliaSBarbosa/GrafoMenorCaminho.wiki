<html>
<body>
<!--StartFragment--><h1>Integração e Entrega Contínua (CI/CD)</h1><h2>Visão geral</h2><p>O projeto <strong>Grafo Menor Caminho</strong> utiliza o GitHub Actions para automatizar testes, validações, construção da imagem Docker e publicação da aplicação no GitHub Pages.</p><p>O workflow está localizado em:</p><pre><code>.github/workflows/ci.yml</code></pre><p>O CI e o CD estão reunidos em um único workflow chamado <code>CI/CD</code>.</p><hr><h2>Quando o workflow é executado</h2><p>O workflow é iniciado nas seguintes situações:</p><ul><li>push na branch <code>main</code></li><li>abertura ou atualização de pull request para a <code>main</code></li><li>execução manual pela aba <strong>Actions</strong> do GitHub</li></ul><pre><code>on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  workflow_dispatch:</code></pre><hr><h2>Integração Contínua (CI)</h2><p>A Integração Contínua é responsável por validar o projeto antes da publicação.</p><p>O job responsável por essa etapa chama-se <code>testes</code> e utiliza uma máquina virtual com Ubuntu:</p><pre><code>testes:
  runs-on: ubuntu-latest</code></pre><h3>1. Download do código</h3><pre><code>- name: Baixar codigo do repositorio
  uses: actions/checkout@v4</code></pre><p>Essa action baixa os arquivos do repositório para a máquina do GitHub Actions.</p><h3>2. Configuração do Node.js</h3><pre><code>- name: Configurar Node.js
  uses: actions/setup-node@v4
  with:
    node-version: "20"</code></pre><p>O Node.js 20 é configurado para validar e testar os arquivos JavaScript.</p><h3>3. Validação do JavaScript</h3><p>O workflow utiliza <code>node --check</code> para verificar erros de sintaxe:</p><pre><code>node --check js/script.js
node --check js/pathfinding.js
node --check js/astar.js
node --check js/metricas.js
node --check js/mazeGenerator.js</code></pre><p>Se algum arquivo possuir erro de sintaxe, o workflow será interrompido.</p><h3>4. Testes JavaScript</h3><pre><code>- name: Executar testes automatizados
  run: node tests/pathfinding.test.js</code></pre><p>Os testes verificam comportamentos dos algoritmos Dijkstra e A*, incluindo:</p><ul><li>tratamento de obstáculos</li><li>cálculo do menor custo</li><li>tratamento de terrenos lentos</li><li>situações em que não existe caminho</li><li>manutenção do custo ótimo</li></ul><h3>5. Validação do Python</h3><pre><code>- name: Validar sintaxe Python
  run: python -m py_compile app/algorithms.py app/metrics.py app/graph_generator.py app/main.py</code></pre><p>Essa etapa verifica a sintaxe dos arquivos utilizados pelo laboratório Docker.</p><h3>6. Testes Python</h3><pre><code>- name: Executar testes Python
  run: python tests/algorithms_test.py</code></pre><p>Os testes confirmam que:</p><ul><li>Dijkstra e A* encontram caminhos</li><li>os dois algoritmos retornam o mesmo custo ótimo</li><li>obstáculos e células lentas são respeitados</li></ul><h3>7. Construção da imagem Docker</h3><pre><code>- name: Construir imagem Docker
  run: docker build -t grafo-menor-caminho-metricas .</code></pre><p>O CI constrói a imagem Docker para garantir que:</p><ul><li>o <code>Dockerfile</code> está correto</li><li>as dependências podem ser instaladas</li><li>os arquivos da aplicação podem ser adicionados à imagem</li><li>o ambiente do laboratório pode ser reproduzido</li></ul><p>Nesta etapa, a imagem é construída, mas o experimento de métricas não é executado.</p><hr><h2>Continuous Delivery (CD)</h2><p>O CD é responsável pela publicação automática da aplicação no GitHub Pages.</p><p>O job de publicação chama-se <code>deploy</code> e depende do sucesso do CI:</p><pre><code>deploy:
  needs: testes</code></pre><p>Se alguma validação, teste ou construção Docker falhar, o deploy não será executado.</p><h3>Comportamento por evento</h3><div><div>
Evento | CI | Deploy
-- | -- | --
Pull request para main | Sim | Não
Push na main | Sim | Sim
Execução manual | Sim | Sim

</div></div><p>O deploy é bloqueado em pull requests por esta condição:</p><pre><code>if: github.event_name != 'pull_request'</code></pre><hr><h2>Preparação do site</h2><p>O workflow cria uma pasta chamada <code>site</code> e copia os arquivos necessários:</p><pre><code>mkdir site
cp index.html site/
cp readme.md site/
cp -r css site/
cp -r js site/</code></pre><p>O laboratório Python e os arquivos Docker não são publicados, pois fazem parte da análise de desempenho, não da aplicação web.</p><hr><h2>Publicação no GitHub Pages</h2><p>Primeiro, o ambiente do GitHub Pages é configurado:</p><pre><code>uses: actions/configure-pages@v5</code></pre><p>Depois, a pasta <code>site</code> é enviada como artefato:</p><pre><code>uses: actions/upload-pages-artifact@v3
with:
  path: site</code></pre><p>Por fim, o artefato é publicado:</p><pre><code>uses: actions/deploy-pages@v4</code></pre><p>A aplicação fica disponível em:</p><pre><code>https://juliasbarbosa.github.io/GrafoMenorCaminho/</code></pre><hr><h2>Permissões</h2><pre><code>permissions:
  contents: read
  pages: write
  id-token: write</code></pre><p>Essas permissões permitem:</p><ul><li>leitura do código do repositório</li><li>publicação no GitHub Pages</li><li>autenticação segura durante o deploy</li></ul><hr><h2>Fluxo completo</h2><pre><code>Push ou pull request
        |
        v
Download do código
        |
        v
Validação da sintaxe JavaScript
        |
        v
Testes JavaScript
        |
        v
Validação da sintaxe Python
        |
        v
Testes Python
        |
        v
Construção da imagem Docker
        |
        v
Todas as etapas passaram?
        |
   Não  |  Sim
    |   |   |
    v   |   v
Falha   | Pull request: encerra após o CI
        |
        v
Push na main ou execução manual
        |
        v
Preparação dos arquivos do site
        |
        v
Publicação no GitHub Pages</code></pre><h2>Conclusão</h2><p>O CI garante que os códigos JavaScript e Python estejam corretos, que os algoritmos passem nos testes e que a imagem Docker possa ser construída.</p><p>O CD somente publica a aplicação depois que todas essas verificações terminam com sucesso. Dessa forma, alterações com erros não são enviadas automaticamente para o GitHub Pages.</p><!--EndFragment-->
</body>
</html>