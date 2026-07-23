Status do 07-mcp:

concepts.md ✅
usage.md ✅
insights.md ⬜ Próximo
quiz.md ⬜ Pendente
quiz_eng.md ⬜ Pendente

---

07-mcp/insights.md

# insights.md — Introduction to Model Context Protocol

## 1. Mudanças de mentalidade

### MCP não é sobre Claude — é sobre o ecossistema

A tendência inicial é pensar em MCP como "uma forma de dar ferramentas ao Claude." Isso é verdade, mas é uma visão estreita.

MCP é um protocolo aberto suportado por múltiplos clientes — Claude, ChatGPT, VS Code, Cursor. Um MCP server construído uma vez pode ser usado por qualquer aplicação que suporte o protocolo. Isso muda o modelo mental de "integração com Claude" para "infraestrutura de ferramentas reutilizável."

---

### A distinção entre quem controla cada primitivo é mais importante do que parece

Tools, resources e prompts não são apenas três formas diferentes de expor funcionalidade. Eles representam três modelos de controle fundamentalmente diferentes:

- Tools: Claude decide quando usar
- Resources: sua aplicação decide quando buscar
- Prompts: o usuário decide quando acionar

Escolher o primitivo errado não apenas produz código mais complexo — produz uma experiência de usuário fundamentalmente diferente da intencionada. Um workflow que deveria ser acionado pelo usuário implementado como tool vai ser acionado por Claude em momentos que o usuário não esperava.

---

### MCP é sobre deslocar responsabilidade, não sobre adicionar capacidade

O insight central do MCP é que a responsabilidade de implementar integrações pode ser deslocada de quem constrói a aplicação para quem constrói o servidor MCP.

Sem MCP, cada desenvolvedor que quer integrar Claude com GitHub precisa implementar todas as ferramentas do zero. Com MCP, o servidor GitHub MCP implementa uma vez — e todos os desenvolvedores se beneficiam.

Isso muda a pergunta de "como implemento essa integração?" para "existe um MCP server para isso?"

---

## 2. O que o material sugere que vai importar na prática

### A description da tool é tão importante quanto a implementação

Claude usa a description para decidir quando chamar uma tool. Uma tool com implementação perfeita e description vaga vai ser chamada nos momentos errados — ou não vai ser chamada quando deveria.

A description deve responder: o que essa tool faz e quando Claude deve usá-la? Assim como descriptions de skills no Claude Code, a linguagem da description afeta diretamente o comportamento.

---

### Resources são subutilizados em favor de tools

A tendência é implementar tudo como tool — incluindo operações de leitura que seriam mais apropriadas como resources.

A diferença prática: quando você usa um resource para injetar conteúdo no prompt, Claude já tem a informação disponível sem precisar fazer uma tool call. Isso reduz latência, tokens e complexidade do fluxo.

Para dados que são contexto de entrada — documentos referenciados, configurações, dados de perfil — resources são mais eficientes do que tools.

---

### O MCP Inspector é essencial no desenvolvimento — não opcional

A tentação é pular o inspector e testar diretamente na aplicação. Isso torna o ciclo de desenvolvimento muito mais lento.

O inspector permite testar tools individualmente, verificar schemas, confirmar que resources retornam os dados corretos e validar que prompts geram as mensagens esperadas — tudo sem precisar de uma aplicação completa rodando.

---

### Validação de inputs com ValueError é o padrão correto

Quando uma tool recebe um input inválido — como um doc_id que não existe — levantar ValueError é a forma correta de comunicar o erro ao Claude. O SDK captura a exceção e a formata como uma resposta de erro que Claude pode interpretar e comunicar ao usuário.

Retornar None ou uma string vazia não comunica o erro de forma que Claude possa processar adequadamente.

---

### Templated resources são mais versáteis do que parecem

A URI docs://documents/{doc_id} não é apenas uma conveniência de roteamento. Ela cria um namespace claro para seus recursos e permite que clientes construam URIs programaticamente sem conhecer a implementação do servidor.

Isso é especialmente útil quando você tem hierarquias de recursos — docs://projects/{project_id}/documents/{doc_id} — onde o cliente pode navegar a hierarquia de forma previsível.

---

## 3. O que funciona melhor do que parece

### Prompts com múltiplas mensagens para workflows complexos

A maioria das implementações usa prompts com uma única UserMessage. Mas prompts podem retornar sequências de mensagens — incluindo AssistantMessages — para criar contexto de conversa mais rico.

Isso é útil para workflows que precisam estabelecer um padrão de resposta antes de fazer a pergunta principal, ou para guiar Claude através de um processo multi-etapa com checkpoints intermediários.

---

### Separar servidor e cliente em projetos reais

O curso constrói ambos para fins didáticos. Na prática, você raramente vai implementar os dois. Entender essa separação ajuda a identificar qual papel seu projeto ocupa no ecossistema:

- Você está construindo ferramentas para outros usarem? → MCP Server
- Você está construindo uma aplicação que usa ferramentas existentes? → MCP Client
- Você está construindo uma plataforma completa? → Ambos, mas em módulos separados

---

### MIME types afetam como o cliente processa a resposta

Definir o MIME type correto não é apenas documentação — afeta o comportamento do cliente. Um resource com mime_type="application/json" vai ser parseado como JSON pelo cliente. Um resource com mime_type="text/plain" vai ser retornado como string.

Usar o MIME type errado pode fazer o cliente processar os dados de forma incorreta sem nenhuma mensagem de erro óbvia.

---

## 4. O que funciona pior do que parece

### Implementar tudo como tool quando resources seriam mais adequados

Tools têm overhead: Claude precisa decidir chamá-las, fazer a chamada, receber o resultado e incorporar ao contexto. Para dados que são contexto de entrada — não ações — esse overhead é desnecessário.

Se o dado vai ser injetado no prompt de qualquer forma, um resource é mais eficiente e mais claro sobre a intenção.

---

### MCP servers sem tratamento adequado de erros

Um MCP server que retorna erros genéricos ou falha silenciosamente é difícil de debugar — especialmente porque o erro acontece em um processo separado da aplicação principal.

Erros específicos com mensagens claras — "Doc with id X not found" em vez de "Error" — permitem que Claude comunique o problema ao usuário de forma útil e permitem que você identifique o problema rapidamente no inspector.

---

### Assumir que MCP é apenas para Claude

MCP é um protocolo aberto. Servidores MCP construídos para Claude funcionam com qualquer cliente que suporte o protocolo. Projetar servidores com essa portabilidade em mente — descriptions claras, schemas bem definidos, erros informativos — produz servidores mais robustos e reutilizáveis.