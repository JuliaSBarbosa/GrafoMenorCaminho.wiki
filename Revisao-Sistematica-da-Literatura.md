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

# 📚 Referências

1. CHAN, Ka Heng; MUSTAPAHA, Aida; LEE, Siaw Chong. *Shortest Pathfinding in a Standard Rectangular Maze using A Search Algorithm*. International Journal of Integrated Engineering, 2024.

2. HUSAIN, Zainab et al. *Search and Rescue in a Maze-like Environment with Ant and Dijkstra Algorithms*. Drones, 2022.

3. CUI, Bohan. *A Study of Heuristic-based Path Planning in Complex Maze Using the A Algorithm with Cost Optimization and Visualization*. HSET, 2024.

4. CHONG, Lee Siaw; YUN, Jessie Heng Xue. *Benchmarking Shortest Path Solutions in Mazes: A vs IDA Algorithms*. Springer, 2025.

5. KHERROUR, Aya et al. *A multi-algorithm pathfinding method*. Annals of Mathematics and Artificial Intelligence, 2025.

6. SOUSTEK, Petr et al. *Explanation and Speedup Comparison of Advanced Path-planning Algorithms Presented on Two-dimensional Grid*. MENDEL, 2022.

7. RACHMAWATI, Dian; GUSTIN, Lysander. *Analysis of Dijkstra’s Algorithm and A Algorithm in Shortest Path Problem*. Journal of Physics, 2020.

8. AIT BEN MOUH, Lhoussaine et al. *A Hybrid Approach of Dijkstra’s Algorithm and A Search*. Springer, 2023.

9. BRASIL, Pedro Medeiros de Assis et al. *Dijkstra and A Algorithms for Global Trajectory Planning in the TurtleBot 3 Mobile Robot*. Springer, 2021.

10. ANWAR, Yusuf; THAMRIN, Husni. *Comparison of A algorithm with hierarchical pathfinding A algorithm in 3D maze runner game*. AIP Conference Proceedings, 2024.

---

# 🚧 Próxima Etapa

A próxima fase do projeto consiste no desenvolvimento de uma implementação prática utilizando:

- labirinto em grid
- obstáculos
- ponto inicial e objetivo
- algoritmo de Dijkstra
- visualização do menor caminho encontrado