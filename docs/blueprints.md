# Blueprints e modelos de fluxo

A Ponos inclui sete estruturas de início rápido no código atual. Elas criam grafos editáveis no canvas; não são serviços externos nem execuções automáticas por si só.

## Blueprints espaciais

### Parallel Full-Stack RFC
Uma entrada é distribuída para três ramos especializados: arquitetura de backend, desenho de banco de dados e arquitetura de frontend. Um nó de transformação reúne as três respostas em uma RFC consolidada.

### Code Audit & Refactor
O código de entrada segue para uma auditoria de segurança e também para o engenheiro de refatoração. A auditoria alimenta a refatoração junto com o código original. A saída pode ser roteada como resposta completa ou apenas bloco de código.

### Multi-Agent Debate
Uma pergunta alimenta dois ramos independentes: um defensor de proposta e um crítico adversarial. Um nó de síntese recebe os dois argumentos e produz o veredito final.

### Git Diff → PR
Um diff é analisado e encaminhado a um gerador que prepara uma descrição de Pull Request em Markdown.

## Templates de início rápido

Além dos blueprints espaciais, a tela inicial oferece três templates nomeados:

1. **Multi-Model Code Audit:** Input → Eleini Arena → Loanna JSON Guard → relatório validado.
2. **Spec-to-Architecture:** entrada de especificação → arquiteto de sistemas → revisor de segurança → RFC.
3. **Git Diff to PR Description:** diff → gerador semântico → descrição de PR.

Os nomes e a composição podem evoluir conforme a implementação.
