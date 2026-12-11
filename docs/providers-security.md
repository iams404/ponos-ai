# Provedores, BYOK e segurança

## Provedores disponíveis no código

A configuração atual inclui:
- OpenAI
- Google Gemini
- Anthropic (Claude)
- Groq
- OpenRouter
- Ollama local

A disponibilidade de modelos depende do provedor e da conexão. A interface permite selecionar modelos disponíveis e testar a conexão.

## BYOK — Bring Your Own Key

O usuário fornece suas próprias credenciais de provedor. A aplicação mantém um cofre no navegador e usa criptografia Web Crypto com derivação de chave PBKDF2 e AES-GCM para proteger os dados armazenados localmente.

Durante uma execução, as credenciais necessárias são encaminhadas à camada de proxy da aplicação para fazer a chamada ao provedor. O desenho do servidor é stateless: não existe uma conta Ponos nem um banco de dados de credenciais no produto.

## Streaming

As execuções de pipeline e as respostas dos provedores usam eventos enviados pelo servidor (Server-Sent Events) para transmitir progresso e conteúdo à interface.

## Ollama

Ollama pode ser configurado como provedor local, com endereço-base próprio e descoberta de modelos disponíveis no serviço local.

## Requisições HTTP e proteção de rede

O nó HTTP inclui validação de URL e proteção contra SSRF. Destinos privados e de loopback são bloqueados por padrão, com exceções controladas pela configuração do nó. Endereços de metadados de nuvem são rejeitados.

## Limites da descrição de segurança

A criptografia do cofre e as proteções de rede descrevem mecanismos presentes no código. Elas não substituem revisão de segurança independente, configuração segura do ambiente ou proteção da própria máquina e das chaves de API do usuário.
