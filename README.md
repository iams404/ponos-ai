<div align="center">
  <img src="assets/ponos-mark.svg" alt="Símbolo geométrico da Ponos" width="76" />
  <h1>PONOS</h1>
  <p><strong>Orquestração visual de modelos de IA por grafos.</strong></p>
  <p>Gratuito · BYOK · Local-first · Sem conta Ponos</p>
</div>

---

Ponos é um ambiente visual para construir e executar **grafos acíclicos direcionados (DAGs)** que conectam modelos de IA, fontes de dados, requisições HTTP, transformações e validações.

Em vez de limitar o trabalho a uma conversa linear, o canvas permite criar ramificações independentes, executar nós da mesma camada em paralelo e reunir resultados por portas nomeadas.

Este repositório apresenta o projeto e sua documentação pública. **Ele não contém o código-fonte da aplicação.**

## O que a Ponos faz

- Constrói fluxos visuais com nós conectáveis e portas de entrada/saída nomeadas.
- Executa grafos completos, nós individuais ou subgrafos a partir de um nó.
- Transmite progresso e conteúdo durante a execução.
- Encaminha partes de respostas por saída completa, bloco de código, caminho JSON ou Regex.
- Registra latência, tokens estimados e velocidade quando disponíveis.
- Salva grafos localmente e permite importar/exportar pipelines em JSON.
- Compila um grafo para TypeScript ou Python.

## Quatro motores

| Motor | Função |
| --- | --- |
| **Iasmi** | Converte um objetivo em linguagem natural em uma proposta de grafo editável. |
| **Eleini** | Executa de 2 a 4 modelos em paralelo e sintetiza as respostas com um modelo julgador. |
| **Loanna** | Valida saídas com regras configuráveis e pode solicitar até duas tentativas de autocorreção. |
| **Edouardos** | Registra snapshots, restaura ou bifurca execuções e compara resultados por diff. |

## Nós e operações

O canvas inclui Input Source, Machine Input, GitHub Repository, HTTP Request, AI Node, Eleini Arena, Loanna Guard, Transform / Parser e Export Artifact.

Transform / Parser pode mesclar entradas, remover Markdown, extrair blocos de código, interpretar JSON e aplicar Regex. HTTP Request oferece GET e POST. GitHub Repository permite selecionar arquivos de um repositório para carregar como contexto.

**Export Artifact consolida resultados para inspeção.** Não é um nó de envio externo por webhook.

## Machine Input

Machine Input repete o fluxo com entradas ou parâmetros organizados:

- **Batch / Array:** processa itens separados por linha, divisor ou array JSON.
- **Feedback Loop:** reexecuta o fluxo usando a saída do ciclo anterior.
- **Multi-Slot:** fornece entradas nomeadas por portas independentes.
- **Param Sweep:** testa combinações de temperaturas e system prompts.

Esses modos organizam execuções e experimentos; não fazem fine-tuning nem alteram os pesos de um modelo.

## Provedores

OpenAI · Google Gemini · Anthropic · Groq · OpenRouter · Ollama local.

Ponos usa BYOK (*Bring Your Own Key*). As credenciais armazenadas no navegador são protegidas por Web Crypto com PBKDF2 e AES-GCM. Durante a execução, as credenciais necessárias são encaminhadas por requisição à camada de proxy da aplicação.

## Documentação

- [Arquitetura e execução dos grafos](docs/architecture.md)
- [Os quatro motores](docs/engines.md)
- [Catálogo de nós](docs/nodes.md)
- [Machine Input em detalhe](docs/machine-input.md)
- [Provedores, BYOK e segurança](docs/providers-security.md)
- [Mapa da interface](docs/workspace.md)
- [Blueprints e fluxos de exemplo](docs/blueprints.md)

## Acessar

- **[Página oficial da Ponos](https://iams404.github.io/ponos-ai/)**
- **[Lançamento no Product Hunt](https://www.producthunt.com/posts/ponos)**
- **[Repositório público](https://github.com/iams404/ponos-ai)**

---

Ponos é um projeto independente e gratuito. A disponibilidade de modelos depende das credenciais e dos serviços configurados pelo usuário.
