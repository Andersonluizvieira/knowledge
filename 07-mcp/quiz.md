Status do 07-mcp:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ⬜ Próximo
quiz_eng.md ⬜ Pendente

---

07-mcp/quiz.md

# quiz.md — Introduction to Model Context Protocol

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Fundamentos do MCP

**Q1. Múltipla escolha**

O que é o Model Context Protocol (MCP)?

a) Uma linguagem de programação para criar ferramentas de IA
b) Um padrão aberto para conectar aplicações de IA a sistemas externos — fontes de dados, ferramentas e workflows
c) Um modelo de linguagem especializado em integração de sistemas
d) Uma API proprietária da Anthropic para conectar Claude a serviços externos

---

**Q2. Múltipla escolha**

Qual é a analogia mais adequada para descrever o MCP?

a) Um banco de dados para armazenar conversas com Claude
b) Um compilador que transforma código Python em chamadas de API
c) Uma porta USB-C para aplicações de IA — fornece uma forma padronizada de conectar a sistemas externos
d) Um proxy reverso que intercepta requisições HTTP

---

**Q3. Múltipla escolha**

Sem MCP, qual é o principal problema ao integrar Claude com um serviço como GitHub?

a) Claude não consegue processar dados do GitHub
b) O desenvolvedor precisa escrever e manter todos os schemas de ferramentas e funções de integração manualmente
c) GitHub não permite acesso via API
d) Claude só pode se conectar a serviços aprovados pela Anthropic

---

**Q4. Verdadeiro ou falso**

MCP é um protocolo proprietário da Anthropic que funciona exclusivamente com Claude.

---

**Q5. Resposta curta**

Qual é a diferença fundamental entre usar MCP e chamar APIs diretamente?

---

## Bloco 2 — Arquitetura e Transporte

**Q6. Múltipla escolha**

Quais são os dois componentes principais de um MCP client?

a) Um frontend e um backend
b) Um banco de dados e um servidor web
c) Uma REST API e um endpoint GraphQL
d) Um MCP Client class e uma Client Session

---

**Q7. Múltipla escolha**

Qual é o setup de transporte mais comum para MCP?

a) HTTP sobre rede local
b) WebSockets para comunicação bidirecional
c) stdio (stdin/stdout) — cliente e servidor na mesma máquina
d) gRPC para comunicação de alta performance

---

**Q8. Verdadeiro ou falso**

MCP é transport agnostic — cliente e servidor podem se comunicar por diferentes protocolos dependendo do setup.

---

**Q9. Múltipla escolha**

Qual mensagem o MCP client envia para descobrir quais ferramentas estão disponíveis no servidor?

a) GetToolsMessage
b) ToolDiscoveryRequest
c) ListToolsRequest
d) FetchCapabilitiesRequest

---

**Q10. Múltipla escolha**

No fluxo completo de uma requisição, em qual etapa o MCP Server faz a chamada real à API externa (como GitHub)?

a) Quando o usuário envia a pergunta
b) Quando Claude decide que precisa de uma ferramenta
c) Quando o MCP Client envia um CallToolRequest ao MCP Server
d) Quando sua aplicação recebe a resposta final de Claude

---

## Bloco 3 — Os Três Primitivos

**Q11. Associação**

Associe cada primitivo ao seu modelo de controle correto:

A. Tools — 1. Controlado pelo usuário — acionado por interações na UI
B. Resources — 2. Controlado pelo modelo — Claude decide quando usar
C. Prompts — 3. Controlado pela aplicação — seu código decide quando buscar

---

**Q12. Múltipla escolha**

Um desenvolvedor quer dar ao Claude a capacidade de calcular raízes quadradas executando código JavaScript. Qual primitivo é mais adequado?

a) Resource — porque envolve buscar um resultado
b) Prompt — porque é uma instrução para Claude
c) Tool — porque Claude precisa de uma nova capacidade que ele decide quando usar
d) Nenhum — Claude já consegue calcular raízes quadradas sem ferramentas

---

**Q13. Múltipla escolha**

Uma aplicação precisa mostrar uma lista de documentos disponíveis em um menu de autocomplete quando o usuário digita @. Qual primitivo é mais adequado?

a) Tool — porque Claude precisa buscar os documentos
b) Resource — porque a aplicação controla quando buscar os dados para a UI
c) Prompt — porque é uma interação iniciada pelo usuário
d) Nenhum — usar uma API REST diretamente é mais simples

---

**Q14. Múltipla escolha**

Um usuário clica em um botão "Format Document" que aciona um workflow pré-definido e testado. Qual primitivo é mais adequado?

a) Tool — porque envolve modificar um documento
b) Resource — porque precisa buscar o conteúdo do documento
c) Prompt — porque é um workflow acionado pelo usuário
d) Nenhum dos três — usar um endpoint REST é mais adequado

---

**Q15. Resposta curta**

Por que escolher o primitivo errado pode causar problemas além de complexidade técnica?

---

## Bloco 4 — Tools

**Q16. Múltipla escolha**

Qual é a principal vantagem de usar o decorator @mcp.tool() do Python SDK em vez de escrever schemas JSON manualmente?

a) Tools definidas com decorator são executadas mais rapidamente
b) O SDK gera automaticamente o schema correto a partir de type hints e Field descriptions — sem necessidade de escrever JSON manualmente
c) Decorators permitem que tools sejam compartilhadas entre múltiplos servidores
d) Tools com decorator têm acesso a mais funcionalidades do MCP

---

**Q17. Múltipla escolha**

Uma tool recebe um doc_id que não existe no dicionário de documentos. Qual é a forma correta de comunicar esse erro?

a) Retornar None
b) Retornar uma string vazia
c) Levantar ValueError com uma mensagem descritiva
d) Retornar False

---

**Q18. Verdadeiro ou falso**

A description de uma tool afeta apenas a documentação — não influencia quando Claude decide chamá-la.

---

**Q19. Múltipla escolha**

Qual dos elementos abaixo NÃO é gerado automaticamente pelo Python MCP SDK ao definir uma tool com decorator?

a) O schema JSON da tool
b) A validação de tipos dos parâmetros
c) O registro da tool no servidor
d) A lógica de negócio da função

---

## Bloco 5 — Resources

**Q20. Múltipla escolha**

Qual é a diferença entre um direct resource e um templated resource?

a) Direct resources são mais rápidos. Templated resources são mais seguros
b) Direct resources têm URI estática. Templated resources têm parâmetros na URI que são parseados e passados como argumentos para a função
c) Direct resources retornam JSON. Templated resources retornam texto
d) Direct resources são criados pela Anthropic. Templated resources são criados pelo desenvolvedor

---

**Q21. Múltipla escolha**

Qual MIME type é mais adequado para um resource que retorna uma lista de IDs de documentos?

a) text/plain
b) application/pdf
c) application/json
d) text/html

---

**Q22. Verdadeiro ou falso**

Ao definir um resource com o Python MCP SDK, você precisa converter manualmente os dados de retorno para JSON antes de retorná-los.

---

**Q23. Múltipla escolha**

Qual é a principal vantagem de usar resources em vez de tools para injetar conteúdo de documentos no prompt?

a) Resources são mais seguros porque não permitem modificações
b) Resources eliminam a necessidade de tool calls — o conteúdo é injetado diretamente no contexto inicial, reduzindo latência e tokens
c) Resources têm limite de tamanho maior do que tools
d) Resources são processados mais rapidamente pelo modelo

---

**Q24. Múltipla escolha**

Um resource templated tem a URI docs://projects/{project_id}/documents/{doc_id}. Como o SDK passa os parâmetros para a função?

a) Como uma lista na ordem em que aparecem na URI
b) Como um dicionário com chave "params"
c) Como keyword arguments — project_id e doc_id são passados pelo nome
d) Como uma string JSON que a função precisa parsear

---

## Bloco 6 — Prompts

**Q25. Múltipla escolha**

Qual é o principal benefício de definir prompts em um MCP server em vez de deixar usuários escreverem seus próprios?

a) Prompts no servidor são executados mais rapidamente
b) Como autor do servidor, você pode criar, testar e refinar prompts que funcionam consistentemente — usuários se beneficiam dessa expertise sem precisar ser especialistas em prompt engineering
c) Prompts no servidor têm acesso a mais ferramentas
d) Prompts no servidor são automaticamente atualizados pela Anthropic

---

**Q26. Múltipla escolha**

O que uma função de prompt deve retornar no Python MCP SDK?

a) Uma string com as instruções para Claude
b) Um dicionário com campos "system" e "user"
c) Uma lista de mensagens (list[base.Message])
d) Um objeto JSON com o schema do prompt

---

**Q27. Verdadeiro ou falso**

Um prompt MCP pode retornar apenas uma única UserMessage — múltiplas mensagens não são suportadas.

---

**Q28. Múltipla escolha**

No MCP Inspector, o que você vê ao testar um prompt?

a) O resultado final que Claude retornaria
b) As mensagens exatas que serão enviadas ao Claude, incluindo como variáveis são interpoladas no template
c) O schema JSON do prompt
d) O histórico de execuções anteriores do prompt

---

## Bloco 7 — MCP Inspector e Desenvolvimento

**Q29. Múltipla escolha**

Como você inicia o MCP Inspector para testar seu servidor?

a) python mcp_server.py --inspect
b) mcp dev mcp_server.py
c) uv run inspector mcp_server.py
d) mcp start --debug mcp_server.py

---

**Q30. Verdadeiro ou falso**

O MCP Inspector descarta o estado do servidor entre tool calls — cada teste começa do zero.

---

**Q31. Múltipla escolha**

Qual é a sequência correta para testar um workflow de edição e verificação no MCP Inspector?

a) Testar a read tool, depois a edit tool, depois a read tool novamente
b) Testar a edit tool, depois a read tool para confirmar as mudanças
c) Testar ambas as tools simultaneamente
d) A ordem não importa — o inspector não mantém estado

---

**Q32. Resposta curta**

Por que usar o MCP Inspector durante o desenvolvimento em vez de testar diretamente na aplicação completa?

---

---

## 🎓 Questões oficiais do curso

**QO1. Múltipla escolha**

You're building an MCP client to connect your application to an MCP server. What are the two main components you need?

a) A frontend and a backend
b) A database and a web server
c) A REST API and a GraphQL endpoint
d) An MCP Client class and a Client Session

---

**QO2. Múltipla escolha**

Your MCP client needs to find out what tools are available from an MCP server. What message type should it send?

a) ListToolsRequest
b) CallToolRequest
c) ToolDiscoveryRequest
d) GetToolsMessage

---

**QO3. Múltipla escolha**

You've built an MCP server and want to test if your tools work correctly before connecting to a full application. What's the easiest way to do this?

a) Write separate test scripts for each tool
b) Test everything manually in the terminal
c) Use the built-in MCP Inspector with mcp dev mcp_server.py
d) Connect directly to Claude first

---

**QO4. Múltipla escolha**

You're building a chat app where users ask Claude about their GitHub data. Without MCP, what's the main problem you'd face?

a) GitHub doesn't allow API access
b) You'd have to write and maintain all the GitHub tool code yourself
c) Claude can't understand GitHub data
d) Users can't ask questions about repositories

---

**QO5. Múltipla escolha**

You're deciding how to implement a new feature in your MCP server. Users should be able to click a button to trigger a "summarize document" workflow. Which MCP primitive should you use?

a) Resources — because you need to fetch document data
b) Functions — because it involves processing
c) Prompts — because users control when to start the workflow
d) Tools — because the AI needs new capabilities

---

**QO6. Múltipla escolha**

You're using the Python MCP SDK to create a tool that reads files. What's the easiest way to define this tool?

a) Use the @mcp.tool() decorator on a Python function
b) Create a separate configuration file
c) Write JSON schemas manually
d) Send HTTP requests to register the tool

---

**QO7. Múltipla escolha**

You want to create a resource that fetches different documents based on their ID, like docs://documents/report.pdf. What type of resource should you use?

a) A templated resource with parameters in the URI
b) A tool instead of a resource
c) A direct resource with a static URI
d) A database query resource

---

## Gabarito comentado

**Q1 — b)**
MCP é um padrão aberto para conectar aplicações de IA a sistemas externos. Não é uma linguagem de programação, não é um modelo e não é proprietário da Anthropic — é um protocolo aberto suportado por múltiplos clientes e servidores.

**Q2 — c)**
A analogia do USB-C captura a essência do MCP: assim como USB-C fornece uma forma padronizada de conectar dispositivos eletrônicos independente do fabricante, MCP fornece uma forma padronizada de conectar aplicações de IA a sistemas externos independente do provedor.

**Q3 — b)**
Sem MCP, o desenvolvedor precisa escrever todos os schemas de ferramentas, implementar todas as funções de integração e manter esse código ao longo do tempo. GitHub tem funcionalidade massiva — isso representa um volume enorme de trabalho de implementação e manutenção.

**Q4 — Falso**
MCP é um protocolo aberto suportado por múltiplos clientes — Claude, ChatGPT, VS Code, Cursor e outros. Um MCP server construído uma vez pode ser usado por qualquer aplicação que suporte o protocolo.

**Q5**
Com MCP, os schemas de ferramentas e as funções de execução já estão definidos no servidor MCP — você não precisa implementá-los. Chamando APIs diretamente, você precisa escrever todos os schemas de ferramentas manualmente, implementar todas as funções de integração e manter esse código. MCP desloca essa responsabilidade de implementação para o autor do servidor MCP.

**Q6 — d)**
Os dois componentes principais são o MCP Client class — uma classe customizada que facilita o uso da sessão — e a Client Session — a conexão real com o servidor, parte do Python MCP SDK.

**Q7 — c)**
O setup mais comum roda cliente e servidor na mesma máquina comunicando via stdio (stdin/stdout). MCP também suporta HTTP e WebSockets para setups em rede.

**Q8 — Verdadeiro**
MCP é transport agnostic — cliente e servidor podem se comunicar por stdio, HTTP, WebSockets ou outros protocolos dependendo do setup.

**Q9 — c)**
ListToolsRequest é a mensagem que o cliente envia para perguntar ao servidor "quais ferramentas você oferece?" O servidor responde com ListToolsResult contendo a lista de ferramentas disponíveis.

**Q10 — c)**
A chamada real à API externa acontece quando o MCP Client envia um CallToolRequest ao MCP Server. O servidor processa a requisição, faz a chamada à API externa (GitHub, por exemplo) e retorna o resultado como CallToolResult.

**Q11 — Associação correta:**
A. Tools → 2. Controlado pelo modelo — Claude decide quando usar
B. Resources → 3. Controlado pela aplicação — seu código decide quando buscar
C. Prompts → 1. Controlado pelo usuário — acionado por interações na UI

**Q12 — c)**
Tool é o primitivo correto porque Claude precisa de uma nova capacidade de ação — executar código JavaScript — e Claude decide quando usar essa capacidade. Resources são para buscar dados. Prompts são para workflows acionados pelo usuário.

**Q13 — b)**
Resource é o primitivo correto porque a aplicação controla quando buscar os dados para popular o autocomplete. Não é Claude que decide buscar a lista — é o código da aplicação que reage ao evento de o usuário digitar @.

**Q14 — c)**
Prompt é o primitivo correto porque é um workflow pré-definido e testado que o usuário aciona explicitamente ao clicar no botão. O usuário controla quando o workflow começa.

**Q15**
Escolher o primitivo errado muda quem controla o comportamento — e isso afeta a experiência do usuário de forma fundamental. Um workflow que deveria ser acionado pelo usuário implementado como tool vai ser acionado por Claude em momentos inesperados. Um dado que deveria ser contexto de entrada implementado como tool adiciona latência e tokens desnecessários. A escolha do primitivo não é apenas técnica — é uma decisão de design de produto.

**Q16 — b)**
O decorator @mcp.tool() gera automaticamente o schema JSON correto a partir de type hints Python e Field descriptions. Sem o SDK, você precisaria escrever esses schemas JSON manualmente — um processo tedioso e propenso a erros.

**Q17 — c)**
Levantar ValueError com uma mensagem descritiva é a forma correta. O SDK captura a exceção e a formata como uma resposta de erro que Claude pode interpretar e comunicar ao usuário de forma útil. Retornar None ou string vazia não comunica o erro de forma que Claude possa processar adequadamente.

**Q18 — Falso**
A description afeta diretamente quando Claude decide chamar a tool. Claude usa a description para determinar se a tool é relevante para a tarefa atual. Uma description vaga ou imprecisa resulta em tool calls nos momentos errados ou ausência de tool calls quando deveriam acontecer.

**Q19 — d)**
A lógica de negócio da função é responsabilidade do desenvolvedor — o SDK não gera isso automaticamente. O SDK gera o schema JSON, fornece validação de tipos e registra a tool automaticamente via decorator.

**Q20 — b)**
Direct resources têm URI estática que nunca muda — adequados para operações sem parâmetros. Templated resources têm parâmetros na URI (como {doc_id}) que o SDK parseia automaticamente e passa como keyword arguments para a função.

**Q21 — c)**
application/json é o MIME type correto para dados estruturados como uma lista de IDs. Isso informa ao cliente como processar o conteúdo retornado — o cliente vai parsear o texto como JSON.

**Q22 — Falso**
O Python MCP SDK serializa automaticamente os valores de retorno. Você pode retornar listas, dicionários e outros tipos Python diretamente — o SDK converte para o formato correto.

**Q23 — b)**
Resources eliminam a necessidade de tool calls para buscar conteúdo que seria injetado no prompt de qualquer forma. O conteúdo é incluído diretamente no contexto inicial — Claude já tem a informação disponível sem precisar fazer uma tool call adicional, reduzindo latência e consumo de tokens.

**Q24 — c)**
O SDK parseia os parâmetros da URI e os passa como keyword arguments pelo nome. Para docs://projects/{project_id}/documents/{doc_id}, a função recebe project_id e doc_id como argumentos nomeados.

**Q25 — b)**
Como autor do servidor MCP, você pode investir tempo criando, testando e refinando prompts que funcionam consistentemente em diferentes cenários. Usuários se beneficiam dessa expertise sem precisar se tornar especialistas em prompt engineering.

**Q26 — c)**
Uma função de prompt deve retornar list[base.Message] — uma lista de mensagens que serão enviadas diretamente ao Claude. Isso permite criar tanto prompts simples com uma UserMessage quanto workflows complexos com múltiplas mensagens.

**Q27 — Falso**
Prompts podem retornar múltiplas mensagens — incluindo UserMessages e AssistantMessages — para criar fluxos de conversa mais complexos e estabelecer contexto antes da pergunta principal.

**Q28 — b)**
O MCP Inspector mostra as mensagens exatas que serão enviadas ao Claude, incluindo como as variáveis são interpoladas no template do prompt. Isso permite verificar que o prompt está correto antes de usuários começarem a depender dele.

**Q29 — b)**
O comando correto é mcp dev mcp_server.py. Isso inicia o servidor de desenvolvimento e fornece uma URL local para acessar o inspector no browser.

**Q30 — Falso**
O MCP Inspector mantém o estado do servidor entre tool calls. Edições feitas por uma tool persistem e podem ser verificadas com outra tool na sequência — permitindo testar workflows completos.

**Q31 — b)**
A sequência correta é: usar a edit tool para modificar o documento, depois usar a read tool para confirmar que as mudanças foram aplicadas. O inspector mantém o estado, então a leitura vai refletir as edições feitas.

**Q32**
O MCP Inspector permite testar tools individualmente, verificar schemas, confirmar que resources retornam os dados corretos e validar que prompts geram as mensagens esperadas — tudo sem precisar de uma aplicação completa rodando. Testar diretamente na aplicação significa que cada ciclo de iteração envolve iniciar a aplicação completa, navegar até o ponto de teste e interpretar o resultado em contexto. O inspector elimina esse overhead e fornece feedback imediato.

---

## 🎓 Gabarito — Questões oficiais do curso

**QO1 — d)**
Os dois componentes principais são o MCP Client class e a Client Session. O Client class é uma classe customizada que facilita o uso da sessão. A Client Session é a conexão real com o servidor — parte do SDK oficial — e requer gerenciamento cuidadoso de recursos.

**QO2 — a)**
ListToolsRequest é a mensagem que o cliente envia para descobrir quais ferramentas estão disponíveis. O servidor responde com ListToolsResult contendo a lista completa de ferramentas com seus schemas.

**QO3 — c)**
O MCP Inspector iniciado com mcp dev mcp_server.py é a forma mais fácil de testar tools sem conectar a uma aplicação completa. Ele fornece uma interface browser para testar tools individualmente, verificar resources e validar prompts.

**QO4 — b)**
Sem MCP, você precisaria escrever e manter todos os schemas de ferramentas e funções de integração com o GitHub manualmente. GitHub tem funcionalidade massiva — isso representa um volume enorme de trabalho de implementação e manutenção contínua.

**QO5 — c)**
Prompts são o primitivo correto para workflows que usuários acionam explicitamente — como clicar em um botão. Prompts são controlados pelo usuário. Tools são controladas por Claude. Resources são controlados pela aplicação.

**QO6 — a)**
O decorator @mcp.tool() em uma função Python é a forma mais fácil de definir uma tool. O SDK gera automaticamente o schema correto a partir de type hints e Field descriptions — sem necessidade de escrever JSON manualmente.

**QO7 — a)**
Um templated resource com parâmetros na URI é o tipo correto para buscar documentos diferentes baseado no ID. A URI docs://documents/{doc_id} permite que o cliente construa a URI com qualquer doc_id e o SDK parseia o parâmetro automaticamente.