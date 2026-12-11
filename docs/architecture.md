# Arquitetura da Ponos

Ponos é um ambiente visual de orquestração de modelos e operações por meio de grafos acíclicos direcionados (DAGs). O canvas representa o fluxo; os nós representam operações; as conexões representam a passagem de dados.

## 1. Estrutura do grafo

Cada grafo contém:
- **Nós:** fontes de entrada, agentes de IA, transformações, validação, integrações e saída.
- **Conexões:** ligam uma porta de saída a uma porta de entrada.
- **Portas nomeadas:** permitem que um nó receba ou encaminhe dados por campos distintos.
- **Configuração por nó:** provedor, modelo, prompts, parâmetros, regras e estado de execução, conforme o tipo.

As conexões precisam apontar para portas existentes. A execução calcula camadas topológicas e rejeita dependências circulares.

## 2. Execução por camadas

Nós que não dependem uns dos outros podem executar na mesma camada. A implementação executa os nós de uma camada em paralelo e só avança quando essa camada termina. Assim, um grafo pode abrir ramificações independentes e reuni-las mais adiante.

A execução emite eventos de progresso e conteúdo, incluindo início e conclusão do pipeline, início de nó, tokens transmitidos, conclusão e erros. A interface usa esses eventos para atualizar o canvas durante a execução.

## 3. Modos de execução

- **Grafo completo:** executa o fluxo inteiro.
- **Nó único:** executa somente o nó selecionado.
- **A partir de um nó:** executa o subgrafo downstream, isto é, o nó selecionado e os nós que dependem dele.

Em execuções parciais, resultados já disponíveis podem servir como entradas preservadas para o restante do fluxo.

## 4. Variáveis de prompt

Os templates de prompt reconhecem:
- `{{input}}` — entrada global do fluxo.
- `{{prev_output}}` — saída anterior disponível.
- `{{input.nome_da_porta}}` — conteúdo recebido por uma porta específica.

No Feedback Loop do Machine Input, `{{prev_cycle_output}}` permite reutilizar a saída do ciclo anterior.

## 5. Roteamento de saída

Portas de saída podem encaminhar:
- **Full:** saída completa.
- **Code block:** bloco de código extraído.
- **JSON path:** valor encontrado em um caminho JSON.
- **Regex:** trecho selecionado por expressão regular.

O roteamento permite que ramificações consumam apenas a parte relevante de uma resposta.

## 6. Persistência local

Os grafos de trabalho são salvos no armazenamento local do navegador. Exportação e importação de pipeline usam JSON.

## 7. Limites conceituais

Ponos organiza chamadas a modelos e operações determinísticas em um fluxo. Não é, por si só, um serviço de treinamento de pesos de modelos. Os modos iterativos repetem a execução do grafo com entradas ou parâmetros diferentes.
