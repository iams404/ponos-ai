# Interface do Workspace

A interface é dividida entre a tela inicial e o workspace de construção e execução.

## Tela inicial

A tela inicial apresenta:
- Acesso ao workspace.
- Criação de canvas vazio.
- Abertura do comando de Iasmi.
- Acesso ao painel de configuração de provedores.
- Blueprints de início rápido.
- Preferência para abrir diretamente no workspace nas próximas visitas.

## Workspace

### Barra superior
A barra superior concentra o nome do grafo, adição de nós, Iasmi, Edouardos, configuração de provedores, execução e ações de organização/importação/exportação.

### Painel lateral
Exibe blueprints e grafos salvos localmente. Permite criar, selecionar e excluir grafos.

### Canvas
O canvas é a área espacial onde os nós são posicionados e conectados. Permite mover e ampliar a visualização, adicionar nós, criar conexões, inserir um nó em uma conexão e usar o minimapa e controles de navegação.

### Configuração de nós
Os painéis dos nós expõem campos específicos de cada tipo: prompts e modelos, portas, arquivos selecionados, requisições HTTP, regras de validação, modos iterativos e resultados.

### Iasmi Command Bar
Abre um campo para descrever o objetivo do pipeline, escolher um provedor/modelo configurado e solicitar a geração do grafo.

### Edouardos Inspector
Apresenta a linha do tempo de snapshots e a comparação de execuções.

### BYOK Drawer
Permite escolher um provedor, inserir ou atualizar credenciais, configurar URL-base quando aplicável, testar a conexão, escolher modelos disponíveis e limpar o cofre.

### Compile Modal
Compila o grafo atual para TypeScript (Node.js 20+) ou Python 3. O código pode ser copiado ou baixado.

## Atalhos

- **Ctrl/Cmd + Enter:** executar o grafo completo.
- **Ctrl/Cmd + I:** abrir ou fechar Iasmi.
- **Esc:** fechar menus e painéis flutuantes compatíveis.

## Ferramentas do canvas

- Auto-Layout.
- Limpar saídas.
- Exportar pipeline em JSON.
- Importar pipeline em JSON.
- Resetar canvas.
- Compilar para TypeScript ou Python.
