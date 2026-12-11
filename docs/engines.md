# Motores da Ponos

Os quatro motores são capacidades especializadas dentro do ambiente de orquestração.

## Iasmi — Auto Architect

Iasmi recebe um objetivo em linguagem natural e propõe um grafo para executá-lo.

1. O usuário descreve o resultado desejado.
2. Escolhe um provedor e modelo disponíveis.
3. Iasmi gera uma estrutura com título, nós, posições, portas e conexões.
4. A aplicação normaliza a estrutura, verifica os tipos de nós aceitos e ajusta provedores aos que estão configurados.
5. O grafo gerado é colocado no canvas para inspeção e edição.

A geração é uma proposta de fluxo, não uma garantia de que todas as chamadas externas serão bem-sucedidas. O usuário ainda pode revisar nós, conexões, prompts e modelos antes de executar.

## Eleini — Conscious Arena

Eleini compara respostas de múltiplos modelos em paralelo e produz uma síntese julgada.

- Configuração atual: de **2 a 4 modelos** por arena.
- Cada modelo recebe o mesmo prompt e contexto.
- As respostas e latências são registradas individualmente.
- Uma etapa de julgamento recebe os resultados bem-sucedidos e produz a síntese final.
- Falhas individuais são registradas; a arena precisa de ao menos uma resposta válida para continuar.

Eleini é útil quando uma tarefa se beneficia de abordagens independentes antes da consolidação.

## Loanna — Guarded Browsing / Self-Healing

Loanna valida uma saída contra regras configuradas. As verificações disponíveis incluem:

- JSON válido e estrutura definida por um schema.
- Palavras ou termos obrigatórios.
- Palavras ou termos proibidos.
- Expressão regular.
- Limite máximo de caracteres.

Se a saída não passar e a autocorreção estiver habilitada com um modelo de reparo disponível, Loanna pode solicitar correções e validar novamente. O código limita o processo a **duas tentativas**. O resultado é identificado como aprovado, corrigido ou falho, com as mensagens de validação.

A validação é baseada nas regras configuradas; não significa comprovação geral de veracidade do conteúdo.

## Edouardos — Time-Travel Debugger

Edouardos registra snapshots de execuções para permitir inspeção posterior.

Na interface, o usuário pode:
- Navegar pela linha do tempo de snapshots.
- Restaurar um snapshot.
- Criar uma bifurcação (fork) a partir de um snapshot.
- Comparar duas execuções.
- Comparar a saída final ou a saída de um nó específico.
- Inspecionar diferenças linha a linha.

O diff identifica linhas iguais, adicionadas e removidas. Isso permite examinar como uma alteração no fluxo ou na configuração mudou o resultado.
