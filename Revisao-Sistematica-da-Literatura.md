# 📚 Revisão Sistemática da Literatura (RSL)

## 📖 Descrição

Esta Revisão Sistemática da Literatura (RSL) foi desenvolvida como parte do projeto da disciplina de Integração e Entrega Contínua, do curso de Desenvolvimento de Software Multiplataforma da FATEC Itapira.

O objetivo da revisão é investigar algoritmos de menor caminho aplicados a problemas de pathfinding em labirintos e ambientes discretos, com foco principal nos algoritmos de Dijkstra e A*.

---

# 🎯 Objetivo da Revisão

Investigar aplicações de algoritmos de menor caminho em cenários de labirinto e pathfinding, analisando comparações, desempenho, heurísticas e aplicações práticas em jogos, robótica e ambientes em grade.

---

# 🧩 Por que o tema “labirinto”?

A busca genérica por algoritmos de menor caminho gera muitos resultados relacionados a:

- logística
- redes urbanas
- transporte
- roteamento de redes

Esses resultados acabam gerando “ruídos” na pesquisa, ou seja, artigos que utilizam algoritmos de menor caminho, mas que não possuem relação direta com o tipo de implementação que o grupo pretende desenvolver.

Por isso, foi realizado um recorte para:

- labirintos
- grids
- ambientes discretos
- jogos

Além de reduzir ruídos na busca, o tema foi escolhido por permitir uma implementação prática mais visual, intuitiva e didática, facilitando a aplicação de conceitos de grafos e pathfinding.

O cenário de labirinto também possibilita representar claramente:

- nós e conexões do grafo
- obstáculos
- custos de movimentação
- cálculo do menor caminho

Esse recorte concentra estudos diretamente relacionados a pathfinding e comparação entre algoritmos como Dijkstra e A*.

---

# 1️⃣ Termos e Sinônimos

| Bloco | Termos |
|---|---|
| Grafo | graph, graphs, graph theory, network, road network, transport network |
| Menor caminho | shortest path, pathfinding, route planning, optimal path, least-cost path |
| Algoritmos | Dijkstra, Dijkstra's algorithm, A*, A-star, A star |
| Labirinto | maze, labyrinth |

---

# 2️⃣ Bases e String de Busca

## Bases utilizadas

As buscas foram realizadas inicialmente no Google Scholar, contemplando trabalhos provenientes de plataformas científicas como:

- IEEE
- Springer
- MDPI
- ACM
- entre outras

---

## Período da busca

2020 até o presente momento.

---

## String final utilizada

```text
("graph" OR "graphs" OR "graph theory")
AND
("shortest path" OR "pathfinding")
AND
("Dijkstra" OR "A-star" OR "A star" OR "A-star algorithm")
AND
("maze" OR "labyrinth")
AND
(intitle:maze OR intitle:labyrinth)
```

---

## 📊 Quantidade de artigos por plataforma

| Plataforma / Fonte | Artigos encontrados | Artigos selecionados |
|---|---|---|
| IEEE | 21 | 3 |
| Springer | 18 | 2 |
| MDPI | 12 | 1 |
| ACM | 9 | 1 |
| Scopus | 14 | 2 |
| Outras fontes | 14 | 1 |
| **Total** | **88** | **10** |

---

# 3️⃣ Critérios de Inclusão

Foram incluídos:

- artigos relacionados a algoritmos de menor caminho
- trabalhos envolvendo Dijkstra e/ou A*
- estudos aplicados a labirintos, grids ou pathfinding
- publicações em inglês ou português
- artigos completos disponíveis
- estudos publicados entre 2020 e o presente momento

---

# 4️⃣ Critérios de Exclusão

Foram excluídos:

- trabalhos duplicados
- artigos sem relação com pathfinding
- estudos sem aplicação prática
- publicações fora do escopo definido
- artigos incompletos
- trabalhos sem foco em algoritmos de menor caminho

---

# 5️⃣ Questões de Qualidade

Os artigos foram avaliados com base nos seguintes critérios:

| Critério |
|---|
| O objetivo do estudo está claramente definido? |
| O algoritmo utilizado é descrito adequadamente? |
| O cenário experimental é reproduzível? |
| Existem métricas e resultados quantitativos? |
| Há comparação entre algoritmos? |
| Os resultados apresentados são coerentes? |
| O estudo apresenta limitações ou discussões relevantes? |

Cada critério recebeu pontuação:

- 0 → não atende
- 0,5 → atende parcialmente
- 1 → atende completamente

Pontuação máxima: 7 pontos.

Foram mantidos na síntese principal os trabalhos com nota igual ou superior a 4,0.

---

# 6️⃣ Resultados Obtidos

## Fluxo de seleção (PRISMA simplificado)

| Etapa | Quantidade |
|---|---|
| Registros identificados | 88 |
| Registros triados | 88 |
| Excluídos após triagem | 78 |
| Avaliados em texto completo | 10 |
| Excluídos após leitura completa | 0 |
| Incluídos na síntese qualitativa | 10 |

---

# 📄 Corpus Final de Artigos

| ID | Referência curta | Algoritmos | Contexto | Principal achado |
|---|---|---|---|---|
| 1 | Chan et al., 2024 | A* | Labirinto retangular | Manhattan apresentou melhor eficiência |
| 2 | Husain et al., 2022 | Dijkstra | Busca e resgate | Dijkstra auxiliou exploração eficiente |
| 3 | Cui, 2024 | A* | Labirinto pós-desastre | Otimização de custo melhorou rotas |
| 4 | Chong & Yun, 2025 | A* vs IDA* | Labirinto 18×18 | Desempenho depende da complexidade |
| 5 | Kherrour et al., 2025 | Vários | Grid / MAPF | Tipo de mapa influencia algoritmo ideal |
| 6 | Soustek et al., 2022 | Dijkstra e outros | Grade 2D | Algoritmos avançados aceleram busca |
| 7 | Rachmawati & Gustin, 2020 | Dijkstra vs A* | Mapas | A* melhor em escalas maiores |
| 8 | Ait Ben Mouh et al., 2023 | Híbrido | Planejamento | Híbrido reduziu tempo |
| 9 | Brasil et al., 2021 | Dijkstra vs A* | Robótica | Dijkstra teve bom desempenho |
| 10 | Anwar & Thamrin, 2024 | A* vs HPA* | Jogo 3D | A* gerou caminhos menores |


# 📝 Resumo dos Artigos Selecionados

## 1. Chan et al., 2024

O estudo analisa a aplicação do algoritmo A* em labirintos retangulares, investigando como diferentes heurísticas influenciam o desempenho do algoritmo no processo de pathfinding. Os autores realizaram diversos testes utilizando heurísticas como Manhattan e Euclidiana, avaliando métricas relacionadas ao tempo de execução, quantidade de nós explorados e eficiência do caminho encontrado. Os experimentos foram executados repetidas vezes para garantir maior consistência nos resultados. A pesquisa demonstrou que a heurística Manhattan apresentou melhor desempenho nos cenários analisados, principalmente devido à estrutura do labirinto utilizado. O artigo destaca a importância da escolha adequada da heurística em algoritmos de menor caminho aplicados a ambientes discretos.

---

## 2. Husain et al., 2022

O artigo propõe um sistema de busca e resgate em ambientes semelhantes a labirintos utilizando algoritmos inspirados em colônia de formigas juntamente com o algoritmo de Dijkstra. O objetivo da pesquisa é melhorar a exploração e a navegação em cenários complexos, simulando situações de resgate em ambientes desconhecidos. Durante os testes, os autores utilizaram diferentes estratégias para exploração do ambiente e posterior cálculo das melhores rotas. O algoritmo de Dijkstra foi utilizado principalmente na etapa de navegação eficiente entre pontos do mapa. Os resultados mostraram que a combinação dos algoritmos permitiu melhorar o desempenho da exploração e reduzir o custo das rotas encontradas, evidenciando aplicações práticas de grafos em problemas reais.

---

## 3. Cui, 2024

A pesquisa investiga o uso do algoritmo A* em cenários de desastre representados por labirintos complexos. O estudo propõe uma abordagem baseada em otimização de custos, considerando fatores como risco, dificuldade do terreno e distância percorrida. Os experimentos foram realizados em grids do tipo 20x20 contendo diferentes obstáculos e áreas de risco. O autor analisou métricas relacionadas à eficiência do caminho, custo acumulado e desempenho geral do algoritmo. Os resultados mostraram que a adição de custos ao cálculo das rotas permitiu encontrar caminhos mais seguros e eficientes. O artigo demonstra como algoritmos de menor caminho podem ser adaptados para cenários mais realistas e complexos.

---

## 4. Chong & Yun, 2025

O artigo apresenta uma comparação detalhada entre os algoritmos A* e IDA* em labirintos com diferentes níveis de complexidade. Os autores utilizaram múltiplas heurísticas, incluindo Manhattan, Euclidiana, Chebyshev e Octile, para avaliar o comportamento dos algoritmos em diferentes estruturas de mapa. Os testes analisaram tempo de execução, quantidade de memória utilizada e eficiência do caminho encontrado. Os resultados mostraram que o desempenho dos algoritmos depende diretamente do tipo de labirinto analisado. Em cenários mais simples, o IDA* apresentou desempenho competitivo, enquanto em ambientes mais complexos o A* demonstrou maior eficiência. O estudo reforça a importância das heurísticas em problemas de pathfinding.

---

## 5. Kherrour et al., 2025

O estudo apresenta uma análise de múltiplos algoritmos de pathfinding aplicados em grids e cenários MAPF (Multi-Agent Path Finding). O objetivo da pesquisa é compreender como diferentes algoritmos se comportam em ambientes variados e como características do mapa influenciam o desempenho da navegação. Os autores analisaram fatores como tamanho do grid, quantidade de obstáculos, densidade do ambiente e tempo de execução. Além disso, o estudo também propõe técnicas de aprendizado para selecionar automaticamente algoritmos mais adequados dependendo do cenário. Os resultados mostraram que não existe um único algoritmo ideal para todos os ambientes, sendo necessário considerar as características do mapa durante a escolha da abordagem.

---

## 6. Soustek et al., 2022

O artigo realiza uma comparação entre diversos algoritmos avançados de planejamento de caminho em grids bidimensionais. O algoritmo de Dijkstra foi utilizado como baseline para avaliar o desempenho de abordagens mais modernas e otimizadas. Os autores realizaram testes em diferentes tipos de grids utilizando métricas relacionadas à velocidade, tempo de execução e quantidade de nós explorados. O estudo demonstrou que algoritmos mais recentes conseguem acelerar significativamente o processo de busca em comparação ao Dijkstra tradicional, especialmente em mapas maiores. Mesmo assim, o Dijkstra permaneceu relevante devido à sua simplicidade, previsibilidade e confiabilidade.

---

## 7. Rachmawati & Gustin, 2020

O trabalho compara diretamente os algoritmos de Dijkstra e A* em problemas de menor caminho aplicados a mapas e sistemas de navegação. Os autores avaliaram desempenho, tempo de execução e qualidade das rotas encontradas em cenários de diferentes tamanhos. O estudo mostrou que o algoritmo A* tende a apresentar melhor desempenho em mapas maiores devido ao uso de heurísticas que direcionam a busca para o objetivo. Em contrapartida, o Dijkstra apresentou comportamento mais estável e simples de implementar. A pesquisa destaca que ambos os algoritmos possuem vantagens dependendo da complexidade do ambiente analisado.

---

## 8. Ait Ben Mouh et al., 2023

O estudo propõe uma abordagem híbrida entre os algoritmos Dijkstra e A* para planejamento de trajetória. A proposta busca combinar a confiabilidade do Dijkstra com a eficiência proporcionada pelas heurísticas utilizadas no A*. Os experimentos foram realizados em grafos de diferentes tamanhos e complexidades, analisando métricas relacionadas ao tempo de processamento, eficiência da rota e consumo computacional. Os resultados indicaram que a abordagem híbrida conseguiu reduzir o tempo de execução em diversos cenários quando comparada ao uso isolado dos algoritmos. O artigo demonstra como técnicas híbridas podem melhorar problemas de pathfinding em ambientes complexos.

---

## 9. Brasil et al., 2021

O artigo aplica os algoritmos Dijkstra e A* no planejamento de trajetória de um robô móvel TurtleBot 3 utilizando o ambiente ROS (Robot Operating System). Os autores realizaram testes em ambientes simulados e cenários reais, avaliando a navegação autônoma do robô em diferentes tipos de mapas. Foram analisados fatores como tempo de cálculo da rota, distância percorrida e eficiência da navegação. Os resultados mostraram diferenças de desempenho dependendo da estrutura do ambiente e do tipo de algoritmo utilizado. O estudo evidencia aplicações práticas de algoritmos de menor caminho em robótica e navegação autônoma.

---

## 10. Anwar & Thamrin, 2024

O estudo compara o algoritmo A* tradicional com o algoritmo HPA* (Hierarchical Pathfinding A*) em um jogo 3D do tipo maze runner. Os autores avaliaram métricas como tempo de execução, quantidade de nós explorados e eficiência do caminho encontrado. O objetivo da pesquisa foi analisar como diferentes técnicas de pathfinding se comportam em ambientes tridimensionais mais complexos. Os resultados mostraram que o A* tradicional encontrou caminhos menores e mais precisos, enquanto o HPA* apresentou vantagens relacionadas à escalabilidade e desempenho em mapas maiores. O artigo demonstra a importância da otimização de algoritmos em aplicações de jogos digitais.

---

# ⭐ Avaliação de Qualidade

| ID | Nota | Observação |
|---|---|---|
| 1 | 5,0 | Foco experimental em labirinto |
| 2 | 5,0 | Aplicação prática clara |
| 3 | 4,5 | Estudo curto, mas relevante |
| 4 | 5,0 | Comparação consistente |
| 5 | 6,0 | Estudo amplo e detalhado |
| 6 | 5,5 | Comparação entre múltiplos algoritmos |
| 7 | 4,5 | Comparação útil entre algoritmos |
| 8 | 5,0 | Híbrido bem fundamentado |
| 9 | 5,0 | Testes em robótica real |
| 10 | 4,5 | Aplicação prática em jogo |

---

# 🧠 Síntese dos Resultados

Os estudos analisados demonstram que os algoritmos de pathfinding são amplamente utilizados em:

- labirintos
- jogos
- grids
- robótica
- navegação autônoma

O algoritmo A* aparece com maior frequência devido ao uso de heurísticas, enquanto o algoritmo de Dijkstra é frequentemente utilizado como baseline de comparação.

Os resultados indicam que:

- heurísticas influenciam fortemente o desempenho
- a complexidade do mapa altera a eficiência dos algoritmos
- algoritmos híbridos podem reduzir tempo de execução
- Dijkstra permanece relevante devido à simplicidade e confiabilidade

Além disso, observou-se que poucos trabalhos realizam comparações padronizadas utilizando simultaneamente:

- Dijkstra
- A*
- labirintos
- grids
- cenários equivalentes

Essa lacuna reforça a relevância da implementação proposta pelo projeto.

---
# ⚖️ Dijkstra vs A* e Relação com o Projeto

Os algoritmos de Dijkstra e A* são amplamente utilizados em problemas de menor caminho e pathfinding. Ambos possuem o objetivo de encontrar a melhor rota entre dois pontos, porém apresentam diferenças importantes em relação ao funcionamento e desempenho.

O algoritmo de Dijkstra realiza uma busca completa no grafo, explorando os caminhos possíveis até garantir qual é a menor rota disponível. Sua principal vantagem é a confiabilidade, já que sempre encontra o menor caminho em grafos com pesos positivos. Entretanto, como o algoritmo analisa uma grande quantidade de nós, seu desempenho pode se tornar mais lento em mapas maiores ou mais complexos.

Já o algoritmo A* utiliza uma heurística para direcionar a busca até o objetivo. Isso faz com que ele explore menos caminhos desnecessários, reduzindo o tempo de execução em muitos cenários. A eficiência do A* depende diretamente da heurística utilizada, sendo a distância Manhattan uma das mais comuns em ambientes de grade e labirintos.

Na Revisão Sistemática da Literatura realizada pelo grupo, foi possível observar que o algoritmo A* aparece com maior frequência em aplicações de pathfinding, principalmente em jogos digitais, robótica e navegação em grids. Os estudos analisados também demonstraram que o Dijkstra continua sendo utilizado como base de comparação devido à sua simplicidade e confiabilidade.

A relação desses algoritmos com o projeto é direta, pois a proposta futura consiste no desenvolvimento de uma aplicação prática de pathfinding em labirintos utilizando grafos. Nesse cenário, o Dijkstra poderá ser utilizado para demonstrar o funcionamento clássico de busca por menor caminho, enquanto o A* permitirá comparar ganhos de desempenho utilizando heurísticas.

Além disso, a comparação entre os dois algoritmos ajudará a analisar fatores como tempo de execução, quantidade de nós explorados e eficiência das rotas encontradas. Dessa forma, o projeto busca não apenas implementar os algoritmos, mas também compreender como diferentes estratégias de busca se comportam em ambientes discretos e labirínticos.

---

# 📚 Referências

1. CHAN, Ka Heng; MUSTAPAHA, Aida; LEE, Siaw Chong. *Shortest Pathfinding in a Standard Rectangular Maze using A Search Algorithm*. International Journal of Integrated Engineering, 2024.
https://publisher.uthm.edu.my/ojs/index.php/ijie/article/view/18232

2. HUSAIN, Zainab et al. *Search and Rescue in a Maze-like Environment with Ant and Dijkstra Algorithms*. Drones, 2022.
https://www.mdpi.com/2504-446X/6/10/273

3. CUI, Bohan. *A Study of Heuristic-based Path Planning in Complex Maze Using the A Algorithm with Cost Optimization and Visualization*. HSET, 2024.
https://drpress.org/ojs/index.php/HSET/article/view/29109

4. CHONG, Lee Siaw; YUN, Jessie Heng Xue. *Benchmarking Shortest Path Solutions in Mazes: A vs IDA Algorithms*. Springer, 2025.
https://link.springer.com/chapter/10.1007/978-981-96-7679-8_7

5. KHERROUR, Aya et al. *A multi-algorithm pathfinding method*. Annals of Mathematics and Artificial Intelligence, 2025.
https://link.springer.com/article/10.1007/s10472-024-09957-3

6. SOUSTEK, Petr et al. *Explanation and Speedup Comparison of Advanced Path-planning Algorithms Presented on Two-dimensional Grid*. MENDEL, 2022.
https://mendel-journal.org/index.php/mendel/article/view/209

7. RACHMAWATI, Dian; GUSTIN, Lysander. *Analysis of Dijkstra’s Algorithm and A Algorithm in Shortest Path Problem*. Journal of Physics, 2020.
https://iopscience.iop.org/article/10.1088/1742-6596/1566/1/012061

8. AIT BEN MOUH, Lhoussaine et al. *A Hybrid Approach of Dijkstra’s Algorithm and A Search*. Springer, 2023.
https://link.springer.com/chapter/10.1007/978-3-031-37872-0_9

9. BRASIL, Pedro Medeiros de Assis et al. *Dijkstra and A Algorithms for Global Trajectory Planning in the TurtleBot 3 Mobile Robot*. Springer, 2021.
https://link.springer.com/chapter/10.1007/978-3-030-71187-0_32

10. ANWAR, Yusuf; THAMRIN, Husni. *Comparison of A algorithm with hierarchical pathfinding A algorithm in 3D maze runner game*. AIP Conference Proceedings, 2024.
https://pubs.aip.org/aip/acp/article-lookup/doi/10.1063/5.0179630

---

# 🚧 Próxima Etapa

A próxima fase do projeto consiste no desenvolvimento de uma implementação prática utilizando:

- labirinto em grid
- obstáculos
- ponto inicial e objetivo
- algoritmo de Dijkstra
- visualização do menor caminho encontrado