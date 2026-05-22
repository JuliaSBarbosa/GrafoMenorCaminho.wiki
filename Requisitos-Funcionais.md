# 📋 Documentação de Requisitos Funcionais

Este documento apresenta os Requisitos Funcionais (RF) para o projeto **GrafoMenorCaminho**, mapeando as funcionalidades do sistema e seus respectivos responsáveis para o desenvolvimento.

---

## 📑 Tabela Geral de Requisitos

| ID | Descrição do Requisito Funcional | Integrante Responsável |
| :--- | :--- | :--- |
| **RF01** | O sistema representa o labirinto como grade (matriz), com células livres e células de parede. | João Gabriel Moimaz |
| **RF02** | O usuário pode gerar um labirinto novo, aleatório, e escolher o tamanho (largura e altura). | Gustavo Marques |
| **RF03** | O usuário pode editar a grade na mão, marcando célula como parede ou como livre. | Julia Barbosa |
| **RF04** | O sistema permite definir a célula de início e a célula de objetivo (por clique ou seleção). | Amábile Silvério |
| **RF05** | O sistema executa Dijkstra no grafo da grade e calcula o caminho mínimo, quando existir. | Amábile Silvério |
| **RF06** | O sistema executa A* para o mesmo problema, usando pelo menos uma heurística (ex.: Manhattan). | Gustavo Marques |
| **RF07** | O usuário escolhe qual algoritmo rodar: Dijkstra, A* ou os dois em sequência para comparar. | João Gabriel Moimaz |
| **RF08** | O sistema destaca na grade o caminho que foi encontrado (visual diferente de parede, início e fim). | Julia Barbosa |
| **RF09** | Depois da busca, o sistema mostra métricas: tempo, nós visitados ou expandidos, e tamanho do caminho. | Gustavo Marques |
| **RF10** | Quando não houver caminho entre início e fim, o sistema avisa de forma clara. | João Gabriel Moimaz |
| **RF11** | O usuário pode limpar o caminho calculado e resetar início e fim sem apagar o labirinto montado. | Julia Barbosa |
| **RF12** | O sistema tem uma tela ou seção Sobre, explicando Dijkstra e A* em linguagem simples e a ligação com a RSL do projeto. | Amábile Silvério |

---

## 👥 Divisão de Tarefas por Integrante

### 🧑‍💻 Amábile Silvério
* **RF04** — Definição de início e objetivo na grade.
* **RF05** — Implementação do algoritmo de Dijkstra.
* **RF12** — Criação da seção "Sobre" (Dijkstra, A* e RSL).

### 🧑‍💻 Gustavo Marques
* **RF02** — Geração de labirinto aleatório com tamanho dinâmico.
* **RF06** — Implementação do algoritmo A* (com heurística).
* **RF09** — Exibição de métricas pós-busca (tempo, nós e custo).

### 🧑‍💻 João Gabriel Moimaz
* **RF01** — Representação do labirinto como matriz/grade.
* **RF07** — Interface para seleção e comparação de algoritmos.
* **RF10** — Tratamento e aviso de caminhos inexistentes.

### 👩‍💻 Julia Barbosa
* **RF03** — Edição manual da grade (desenhar paredes/células livres).
* **RF08** — Realce visual do caminho mínimo encontrado.
* **RF11** — Funcionalidade de limpar caminho e resetar pontos.

---
📅 *Prazo final de desenvolvimento das tarefas acordado com o grupo: **23/05**.*