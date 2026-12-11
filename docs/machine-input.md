# Machine Input

Machine Input executa um fluxo repetidamente com entradas ou parâmetros organizados. Não altera os pesos internos de um modelo e não deve ser descrito como treinamento automático de modelos.

## Batch / Array

Divide uma entrada em itens e executa o grafo para cada item.

Delimitadores disponíveis:
- Uma linha por item.
- Separador `---`.
- Array JSON.

A implementação limita o lote a **50 itens** e processa até **3 execuções de item em paralelo**. Os resultados individuais são consolidados e podem ser exportados em Markdown ou como dataset JSONL.

## Feedback Loop

Repete o fluxo usando o resultado do ciclo anterior como contexto para o próximo.

- Limite configurável de ciclos, com máximo efetivo de **5**.
- Palavra-chave opcional para encerrar quando aparecer na saída.
- A variável `{{prev_cycle_output}}` permite inserir explicitamente a saída anterior no texto de entrada.
- Erros interrompem o loop e ficam registrados no resultado.

## Multi-Slot

Define várias entradas nomeadas em um único nó. Cada slot gera uma porta de saída própria, permitindo encaminhar valores diferentes para nós ou campos específicos do grafo. O nó também disponibiliza uma representação consolidada dos slots.

## Param Sweep

Testa combinações de temperaturas e system prompts no mesmo fluxo.

- Temperaturas podem ser listadas separadas por vírgulas, ponto e vírgula ou espaços.
- Prompts de sistema podem ser separados por `---`.
- A combinação de parâmetros gera execuções independentes.
- O código limita a grade a **16 combinações**.
- Os resultados recebem pontuação e são ordenados para destacar a melhor execução segundo os critérios internos.

## Resultados e exportação

O painel de resultados permite selecionar execuções individuais e exportar:
- Resultados consolidados em Markdown.
- Registros de dataset em JSONL.

A exportação JSONL organiza entradas e saídas em registros, útil para preparar dados de avaliação ou outros fluxos de trabalho. Isso não significa que a Ponos execute fine-tuning do modelo.
