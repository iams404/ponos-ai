# Catálogo de nós

Os nós são os blocos operacionais do canvas. Cada nó tem configuração própria e portas de entrada e saída.

## Fontes de entrada

### Input Source
Fornece o conteúdo inicial do fluxo. Pode incluir texto e arquivos anexados.

### Machine Input
Executa o mesmo fluxo em modos iterativos. Consulte [Machine Input](machine-input.md).

### GitHub Repository
Recebe uma URL de repositório, permite selecionar arquivos e carrega o conteúdo selecionado como entrada. O carregamento trabalha com uma lista filtrada de arquivos, não transforma o repositório inteiro em um contexto ilimitado.

## Requisições e agentes

### HTTP Request
Executa requisições **GET** ou **POST**. Permite configurar URL, cabeçalhos e corpo. A implementação inclui verificações para restringir destinos privados ou de loopback por padrão, reduzindo riscos de SSRF.

### AI Node
Executa um modelo escolhido com provedor, modelo, system prompt, prompt template, temperatura e limite de tokens configuráveis. A resposta pode ser transmitida enquanto é gerada.

### Eleini
Executa a arena multimodelo e entrega a síntese final, mantendo os resultados individuais para inspeção.

### Loanna
Aplica as regras de validação e, quando configurado, o fluxo de autocorreção.

## Transformação e saída

### Transform / Parser
Oferece operações determinísticas:
- Mesclar entradas.
- Remover formatação Markdown.
- Extrair blocos de código.
- Interpretar JSON.
- Extrair conteúdo por Regex.

### Export Artifact
Consolida o conteúdo recebido para inspeção como resultado do fluxo. Não é um webhook nem um serviço de entrega externa.

## Portas

As portas são nomeadas e podem ser adicionadas ou removidas em nós compatíveis. Portas de saída suportam roteamento por saída completa, bloco de código, caminho JSON ou Regex.

## Estado dos nós

Os nós expõem estados como ocioso, em execução, concluído, erro ou ignorado. A interface também apresenta dados de execução, como latência, tokens estimados e velocidade, quando disponíveis.
