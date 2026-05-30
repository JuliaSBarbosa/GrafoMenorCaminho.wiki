# 🧪 Relatório de Testes Manuais

## 📖 Informações Gerais

| Campo | Descrição |
|---------|---------|
| Projeto | Grafo Menor Caminho |
| Tipo de Teste | Funcional / Interface |
| Responsável | Amábile Silvério, Gustavo Marques, João Moimaz e Julia Barbosa|
| Data do Teste | 28/05/2026 |
| Versão do Sistema | v1.0 |
| Ambiente | Navegador Web |
| Objetivo Geral | Validar manualmente as principais funcionalidades da aplicação |

---

# 📋 Casos de Teste

## CT-001 — Carregamento da Aplicação

| Campo | Valor |
|---------|---------|
| Módulo | Tela Principal |
| Tipo | Interface / Funcional |
| Prioridade | Alta |
| Objetivo | Verificar se a aplicação abre corretamente no navegador |
| Pré-condição | Arquivo `index.html` disponível |
| Passos | Abrir a aplicação e verificar grade, botões e controles |
| Resultado Esperado | Aplicação carregada sem erros visuais |
| Resultado Obtido | Aplicação carregou corretamente |
| Status | ✅ Aprovado |

<img width="1312" height="842" alt="image" src="https://github.com/user-attachments/assets/5b2cb68c-8928-445c-90c4-c687ea915163" />


---

## CT-002 — Geração de Novo Labirinto

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Novo Labirinto |
| Tipo | Funcional |
| Prioridade | Alta |
| Objetivo | Verificar a geração de um novo labirinto |
| Pré-condição | Aplicação carregada |
| Passos | Informar linhas e colunas e clicar em **Novo Labirinto** |
| Resultado Esperado | Nova grade gerada com obstáculos |
| Resultado Obtido | Labirinto gerado corretamente |
| Status | ✅ Aprovado |

<img width="1305" height="890" alt="image" src="https://github.com/user-attachments/assets/062db9c2-0b3d-475b-8db5-37e3b044a1d3" />


---

## CT-003 — Seleção do Ponto Inicial

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Modo Início |
| Tipo | Funcional |
| Prioridade | Alta |
| Objetivo | Validar a seleção da célula inicial |
| Passos | Selecionar o modo **Início** e clicar em uma célula livre |
| Resultado Esperado | Célula marcada como início |
| Resultado Obtido | Ponto inicial marcado corretamente |
| Status | ✅ Aprovado |

<img width="1304" height="611" alt="image" src="https://github.com/user-attachments/assets/43e32d9e-efe4-4df4-8e79-a09f41338030" />


---

## CT-004 — Seleção do Ponto Objetivo

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Modo Objetivo |
| Tipo | Funcional |
| Prioridade | Alta |
| Objetivo | Validar a seleção da célula objetivo |
| Passos | Selecionar o modo **Objetivo** e clicar em uma célula livre |
| Resultado Esperado | Célula marcada como objetivo |
| Resultado Obtido | Objetivo marcado corretamente |
| Status | ✅ Aprovado |

<img width="1331" height="731" alt="image" src="https://github.com/user-attachments/assets/59f3500b-21ae-4c0d-adba-fb917117cc01" />


---

## CT-005 — Criação de Obstáculos

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Modo Parede |
| Tipo | Funcional |
| Prioridade | Média |
| Objetivo | Validar a criação de obstáculos |
| Passos | Selecionar o modo **Parede** e clicar/arrastar sobre células |
| Resultado Esperado | Células transformadas em obstáculos |
| Resultado Obtido | Obstáculos criados corretamente |
| Status | ✅ Aprovado |

<img width="1323" height="668" alt="image" src="https://github.com/user-attachments/assets/10e27d5a-1877-4d5d-9f66-2735ff64df8f" />


---

## CT-006 — Criação de Células Lentas

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Modo Lento |
| Tipo | Funcional |
| Prioridade | Média |
| Objetivo | Validar a criação de células lentas |
| Passos | Selecionar o modo **Lento** e clicar em células livres |
| Resultado Esperado | Células marcadas como lentas |
| Resultado Obtido | Células lentas criadas corretamente |
| Status | ✅ Aprovado |

<img width="1306" height="894" alt="image" src="https://github.com/user-attachments/assets/ee3b127e-7ff8-4422-a3b2-7d0405d16332" />

---

## CT-007 — Execução do Algoritmo Dijkstra

| Campo | Valor |
|---------|---------|
| Módulo | Busca de Caminho |
| Tipo | Funcional |
| Prioridade | Alta |
| Objetivo | Verificar a execução do algoritmo Dijkstra |
| Passos | Selecionar início, objetivo, escolher Dijkstra e executar |
| Resultado Esperado | Caminho encontrado e métricas exibidas |
| Resultado Obtido | Caminho exibido corretamente |
| Status | ✅ Aprovado |

<img width="1297" height="904" alt="image" src="https://github.com/user-attachments/assets/13019ccb-d27e-4dc8-b1c5-50ced0e0c274" />


---

## CT-008 — Execução do Algoritmo A*

| Campo | Valor |
|---------|---------|
| Módulo | Busca de Caminho |
| Tipo | Funcional |
| Prioridade | Alta |
| Objetivo | Verificar a execução do algoritmo A* |
| Passos | Selecionar início, objetivo, escolher A* e executar |
| Resultado Esperado | Caminho encontrado e métricas exibidas |
| Resultado Obtido | Caminho exibido corretamente |
| Status | ✅ Aprovado |

<img width="1313" height="891" alt="image" src="https://github.com/user-attachments/assets/c00f135c-c529-4310-a840-2798ac263b65" />

---

## CT-009 — Cenário Sem Caminho Possível

| Campo | Valor |
|---------|---------|
| Módulo | Busca de Caminho |
| Tipo | Funcional |
| Prioridade | Alta |
| Objetivo | Verificar tratamento de caminho inexistente |
| Passos | Bloquear totalmente a rota com obstáculos |
| Resultado Esperado | Mensagem informando ausência de caminho |
| Resultado Obtido | Mensagem exibida corretamente |
| Status | ✅ Aprovado |

<img width="1031" height="852" alt="image" src="https://github.com/user-attachments/assets/705bcc3d-51fa-48d1-9686-60065d4e313f" />


---

## CT-010 — Busca Sem Início ou Objetivo

| Campo | Valor |
|---------|---------|
| Módulo | Busca de Caminho |
| Tipo | Funcional / Validação |
| Prioridade | Alta |
| Objetivo | Impedir execução sem pontos obrigatórios |
| Passos | Executar busca sem selecionar início e objetivo |
| Resultado Esperado | Mensagem de validação |
| Resultado Obtido | Mensagem exibida corretamente |
| Status | ✅ Aprovado |

<img width="928" height="873" alt="image" src="https://github.com/user-attachments/assets/1e8a9bff-d0de-4cfb-a781-1221f7a41779" />


---

## CT-011 — Limpeza do Caminho

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Limpar Caminho |
| Tipo | Funcional |
| Prioridade | Média |
| Objetivo | Verificar remoção do caminho encontrado |
| Passos | Executar busca e clicar em **Limpar Caminho** |
| Resultado Esperado | Caminho removido mantendo demais elementos |
| Resultado Obtido | Caminho removido corretamente |
| Status | ✅ Aprovado |

<img width="1003" height="909" alt="image" src="https://github.com/user-attachments/assets/7f63c1ee-3ede-4f92-b801-0e282195830c" />


---

## CT-012 — Reset da Seleção

| Campo | Valor |
|---------|---------|
| Módulo | Grade / Resetar |
| Tipo | Funcional |
| Prioridade | Média |
| Objetivo | Verificar limpeza das seleções |
| Passos | Definir início, objetivo e executar busca; depois clicar em **Resetar** |
| Resultado Esperado | Início, objetivo e caminho removidos |
| Resultado Obtido | Reset realizado corretamente |
| Status | ✅ Aprovado |

<img width="898" height="909" alt="image" src="https://github.com/user-attachments/assets/4e985433-9588-4adb-90b2-1b35fdbcf6b3" />


---

# 📊 Resumo dos Testes

| Código | Funcionalidade | Status |
|---------|---------|---------|
| CT-001 | Carregamento da aplicação | ✅ Aprovado |
| CT-002 | Geração de labirinto | ✅ Aprovado |
| CT-003 | Seleção de início | ✅ Aprovado |
| CT-004 | Seleção de objetivo | ✅ Aprovado |
| CT-005 | Criação de obstáculos | ✅ Aprovado |
| CT-006 | Criação de células lentas | ✅ Aprovado |
| CT-007 | Execução do Dijkstra | ✅ Aprovado |
| CT-008 | Execução do A* | ✅ Aprovado |
| CT-009 | Cenário sem caminho | ✅ Aprovado |
| CT-010 | Busca sem início ou objetivo | ✅ Aprovado |
| CT-011 | Limpeza do caminho | ✅ Aprovado |
| CT-012 | Reset da seleção | ✅ Aprovado |

---

## 🔗 Relação com Issues

| Caso de Teste | Funcionalidade | Issue |
|---|---|---|
| CT-001 | Carregamento da aplicação | [#1 - RF01: Modelar grade do labirinto (grafo implícito)](../../issues/1) |
| CT-002 | Geração de labirinto | [#2 - RF02: Gerador de labirinto aleatório](../../issues/2) |
| CT-003 | Seleção de início | [#4 - RF04: Seleção de início e objetivo na grade](../../issues/4) |
| CT-004 | Seleção de objetivo | [#4 - RF04: Seleção de início e objetivo na grade](../../issues/4) |
| CT-005 | Criação de obstáculos | [#3 - RF03: Modo edição - pintar paredes e livres](../../issues/3) |
| CT-006 | Células lentas | [#5 - RF05: Implementar Dijkstra para menor caminho](../../issues/5) |
| CT-007 | Algoritmo Dijkstra | [#5 - RF05: Implementar Dijkstra para menor caminho](../../issues/5) |
| CT-008 | Algoritmo A* | [#6 - RF06: Implementar A* com heurística Manhattan](../../issues/6) |
| CT-009 | Caminho inexistente | [#10 - RF10: Mensagem sem caminho e validações](../../issues/10) |
| CT-010 | Validação sem início/fim | [#10 - RF10: Mensagem sem caminho e validações](../../issues/10) |
| CT-011 | Limpeza do caminho | [#11 - RF11: Limpar caminho e resetar início/fim](../../issues/11) |
| CT-012 | Reset da seleção | [#11 - RF11: Limpar caminho e resetar início/fim](../../issues/11) |

---

# ✅ Conclusão

Os testes manuais permitiram validar o funcionamento da aplicação sob a perspectiva do usuário final.

Foi possível verificar:

- Funcionamento correto da interface;
- Manipulação da grade e dos elementos visuais;
- Execução dos algoritmos Dijkstra e A*;
- Tratamento de erros e validações;
- Exibição adequada dos resultados.

Os resultados demonstram que as funcionalidades principais da aplicação estão operando conforme esperado, contribuindo para a qualidade e confiabilidade do sistema.