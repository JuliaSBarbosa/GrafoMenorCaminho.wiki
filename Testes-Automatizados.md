# Testes Automatizados no Projeto

## Contexto

Neste projeto, os testes foram aplicados para verificar se as principais regras dos algoritmos de menor caminho continuam funcionando corretamente durante a evolução do código. A ideia central dos testes é garantir que uma alteração feita no projeto não quebre comportamentos que já estavam funcionando.

Como o projeto trabalha com algoritmos de busca em grade, como Dijkstra e A*, os testes foram direcionados para partes importantes da lógica: validação de vizinhos, tratamento de obstáculos, custo de células lentas e situações em que não existe caminho possível.

## Por que testar?

Os testes ajudam a confirmar se o código produz o resultado esperado em cenários conhecidos. Isso é importante porque, mesmo uma alteração pequena, como mudar o custo de uma célula, pode alterar totalmente o resultado dos algoritmos.

No nosso caso, os testes servem para verificar automaticamente se:

- obstáculos estão sendo ignorados como caminhos válidos;
- células lentas estão sendo consideradas com custo maior;
- o algoritmo de Dijkstra encontra o menor custo correto;
- o algoritmo A* também encontra o menor custo esperado;
- o sistema identifica corretamente quando não existe caminho possível.

Assim, os testes funcionam como uma forma de proteção contra erros futuros.

## Como os testes foram implementados

Os testes estão no arquivo:

`tests/pathfinding.test.js`

Eles foram escritos em JavaScript usando o módulo nativo `assert` do Node.js. Esse módulo permite comparar o resultado obtido pelo código com o resultado esperado.

Como os algoritmos usam propriedades do navegador, como `classList`, foi criada uma classe falsa chamada `FakeClassList`. Ela simula o comportamento básico do `classList` real, permitindo testar os algoritmos no Node.js sem precisar abrir o navegador.

Também foram criadas funções auxiliares para montar matrizes de células, simulando a grade usada na aplicação.

## Casos testados

### 1. Validação de vizinhos

O teste verifica se uma célula marcada como obstáculo não aparece na lista de vizinhos válidos. Isso garante que paredes não sejam consideradas como caminho.

### 2. Dijkstra com célula lenta

Foi criado um cenário em que o caminho direto passa por uma célula lenta. O teste verifica se o Dijkstra prefere um desvio com custo total menor, confirmando que o algoritmo considera pesos diferentes nas células.

### 3. A* com célula lenta

O mesmo cenário também é testado com o algoritmo A*. Isso garante que a heurística de Manhattan ajuda na busca, mas não faz o algoritmo ignorar o menor custo real.

### 4. Caminho inexistente

Também foi testado um caso em que o ponto inicial está bloqueado por obstáculos. Nesse cenário, o algoritmo deve retornar que nenhum caminho foi encontrado.

## Integração com GitHub Actions

Além dos testes locais, foi criada uma Action no GitHub para executar a validação automaticamente sempre que houver `push` ou `pull_request` na branch `main`.

O workflow está no arquivo:

`.github/workflows/ci.yml`

Ele executa duas etapas principais:

1. Validação de sintaxe dos arquivos JavaScript com `node --check`.
2. Execução dos testes automatizados com `node tests/pathfinding.test.js`.

Isso garante que o repositório seja validado automaticamente pelo GitHub, sem depender apenas de testes manuais.

## Validação da Action

Para confirmar que a Action realmente detectava erros, foi feito um teste proposital: alteramos temporariamente o custo da célula lenta de `5` para `1`.

Essa alteração quebrou o comportamento esperado pelos testes, fazendo a Action falhar. Depois disso, o erro foi corrigido, restaurando o custo correto da célula lenta para `5`.

Esse processo foi importante porque mostrou que:

- os testes realmente estavam sendo executados;
- a Action conseguia detectar falhas;
- o histórico do repositório registra que a validação foi testada de forma prática;
- após a correção, o projeto voltou ao comportamento esperado.

## Conclusão

Os testes automatizados foram aplicados no projeto para aumentar a confiabilidade do código e verificar automaticamente as regras principais dos algoritmos de caminho mínimo.

Com a integração ao GitHub Actions, cada alteração enviada ao repositório passa por uma validação automática. Isso ajuda a evitar que erros sejam incorporados ao projeto sem serem percebidos.

Dessa forma, os testes deixam de ser apenas uma verificação manual e passam a fazer parte do fluxo de desenvolvimento do projeto.