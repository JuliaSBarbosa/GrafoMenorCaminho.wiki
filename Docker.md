<html>
<body>
<!--StartFragment--><h1>Docker e Análise de Desempenho</h1><h2>Objetivo</h2><p>O Docker foi utilizado para criar um ambiente padronizado para executar e comparar os algoritmos <strong>Dijkstra</strong> e <strong>A*</strong>.</p><p>O container possui todas as dependências necessárias, evitando a instalação manual de Python, Pandas, Matplotlib e Psutil.</p><h2>Estrutura</h2><pre><code>GrafoMenorCaminho/
|-- app/
|   |-- algorithms.py
|   |-- metrics.py
|   |-- graph_generator.py
|   |-- main.py
|   `-- requirements.txt
|-- output/
|-- scripts/
|   |-- start.bat
|   `-- start.sh
|-- Dockerfile
`-- docker-compose.yml</code></pre><h3>Arquivos principais</h3><ul><li><code>Dockerfile</code>: define a imagem Python e instala as dependências.</li><li><code>docker-compose.yml</code>: constrói e executa o container.</li><li><code>algorithms.py</code>: contém Dijkstra, A* e a geração das grades.</li><li><code>metrics.py</code>: mede tempo, memória e operações realizadas.</li><li><code>graph_generator.py</code>: gera os gráficos comparativos.</li><li><code>main.py</code>: coordena os experimentos e salva os resultados.</li><li><code>output/</code>: recebe os arquivos produzidos pelo container.</li></ul><h2>Execução</h2><p>No Windows:</p><pre><code>scripts\start.bat</code></pre><p>Também é possível executar diretamente:</p><pre><code>docker compose up --build</code></pre><p>No Linux ou macOS:</p><pre><code>chmod +x scripts/start.sh
./scripts/start.sh</code></pre><h2>Fluxo de execução</h2><pre><code>Docker Compose
      |
      v
Construção da imagem Python 3.11
      |
      v
Instalação das dependências
      |
      v
Geração das grades ponderadas
      |
      v
Execução de Dijkstra e A*
      |
      v
Coleta das métricas
      |
      v
Geração de CSV, JSON e gráficos</code></pre><h2>Experimento</h2><p>Foram utilizadas grades quadradas com os seguintes tamanhos:</p><ul><li>10×10</li><li>20×20</li><li>30×30</li><li>40×40</li><li>50×50</li></ul><p>Cada tamanho foi executado <strong>três vezes</strong> para cada algoritmo.</p><p>A mesma grade foi utilizada pelo Dijkstra e pelo A* em cada repetição, garantindo uma comparação justa. As grades possuem células livres, obstáculos e células lentas com custo maior.</p><h2>Métricas coletadas</h2><ul><li>tempo de execução em milissegundos</li><li>memória utilizada em megabytes</li><li>quantidade de nós visitados</li><li>quantidade de nós expandidos</li><li>custo total do caminho</li><li>confirmação de que um caminho foi encontrado</li></ul><h2>Resultados por tamanho</h2><div><div>
Grade | Dijkstra (ms) | A* (ms) | Expandidos Dijkstra | Expandidos A*
-- | -- | -- | -- | --
10×10 | 0,246 | 0,228 | 69,00 | 45,33
20×20 | 1,126 | 0,613 | 318,00 | 134,33
30×30 | 4,590 | 1,813 | 712,00 | 257,67
40×40 | 6,265 | 1,862 | 1.277,33 | 330,00
50×50 | 8,841 | 2,163 | 1.974,00 | 427,33

</div></div><h2>Análise dos resultados</h2><p>Os dois algoritmos encontraram caminhos com o mesmo custo, confirmando que ambos retornaram uma solução ótima nos cenários avaliados.</p><p>O A* apresentou menor tempo médio e expandiu menos nós. Isso acontece porque utiliza a heurística de Manhattan para direcionar a busca ao objetivo.</p><p>O Dijkstra explora as posições pelo menor custo acumulado, sem estimar a direção do objetivo. Por isso, tende a visitar uma região maior da grade.</p><p>As medições de memória foram muito pequenas e podem variar conforme o sistema e a execução. Nesse experimento, tempo e quantidade de nós são indicadores mais representativos.</p><h2>Arquivos gerados</h2><pre><code>output/
|-- metrics.csv
|-- metrics.json
|-- performance_graph.png
`-- iterations_graph.png</code></pre><ul><li><code>metrics.csv</code>: contém todas as medições individuais.</li><li><code>metrics.json</code>: contém o resumo das médias.</li><li><code>performance_graph.png</code>: compara o tempo dos algoritmos.</li><li><code>iterations_graph.png</code>: compara a quantidade de nós expandidos.</li></ul><h2>Integração com CI/CD</h2><p>O GitHub Actions também valida os arquivos Python, executa os testes dos algoritmos e constrói a imagem Docker.</p><p>Se algum teste ou construção falhar, o processo é interrompido e o deploy no GitHub Pages não é realizado.</p><h2>Conclusão</h2><p>O Docker tornou o experimento reproduzível e independente das configurações da máquina.</p><p>Nos testes realizados, o <strong>A*</strong> apresentou melhor desempenho que o Dijkstra, principalmente nas grades maiores, pois utilizou a heurística para reduzir a área explorada.</p><!--EndFragment-->

<img width="763" height="455" alt="image" src="https://github.com/user-attachments/assets/05c795d7-35e2-40ef-8ac7-b3309d074ac0" />

<img width="767" height="456" alt="image" src="https://github.com/user-attachments/assets/cfbc268a-29a8-49f6-b244-94f8eec0c6fd" />


</body>
</html>