Status do 08-mcp-advanced:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ⬜ Próximo
quiz_eng.md ⬜ Pendente

---

08-mcp-advanced/quiz.md

# quiz.md — Model Context Protocol: Advanced Topics

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Sampling

**Q1. Múltipla escolha**

O que é sampling no MCP?

a) Um método para coletar dados de múltiplas fontes simultaneamente
b) Uma forma de servidores acessarem modelos de linguagem através do cliente MCP conectado — sem precisar de chave de API própria
c) Um processo para validar credenciais de clientes
d) Uma técnica para otimizar performance do servidor

---

**Q2. Múltipla escolha**

Qual é o principal benefício de usar sampling em um servidor MCP público?

a) Sampling torna o servidor mais rápido
b) O servidor não precisa de chave de API e não arca com os custos de geração de texto — o cliente paga pelo uso de tokens
c) Sampling permite que o servidor acesse múltiplos modelos de linguagem simultaneamente
d) O servidor pode gerar texto ilimitado sem custo adicional

---

**Q3. Verdadeiro ou falso**

Mensagens MCP fornecidas pelo servidor durante sampling são garantidamente compatíveis com o Anthropic SDK sem nenhuma conversão.

---

**Q4. Múltipla escolha**

Qual é a sequência correta do fluxo de sampling?

a) Cliente chama Claude → Servidor recebe resultado → Servidor cria prompt
b) Servidor cria prompt → Servidor envia sampling request → Cliente chama Claude → Cliente retorna resultado ao servidor
c) Cliente envia sampling request → Servidor chama Claude → Servidor retorna resultado
d) Servidor chama Claude diretamente → Cliente recebe notificação

---

**Q5. Múltipla escolha**

Onde o sampling_callback é configurado no cliente?

a) Em cada chamada individual de tool
b) No arquivo de configuração do servidor
c) Na inicialização da ClientSession
d) No frontmatter do arquivo de configuração MCP

---

**Q6. Resposta curta**

Por que sampling é especialmente valioso para servidores MCP públicos?

---

## Bloco 2 — Log e Progress Notifications

**Q7. Múltipla escolha**

Como o objeto Context chega a uma função de tool no Python MCP SDK?

a) O desenvolvedor precisa instanciar e passar manualmente
b) É passado automaticamente pelo SDK como argumento da função
c) É importado como variável global do módulo mcp
d) É retornado pela função de inicialização do servidor

---

**Q8. Associação**

Associe cada método do Context ao seu propósito:

A. context.info() — 1. Atualiza progresso com valor atual e total
B. context.report_progress() — 2. Envia mensagens de log ao cliente

---

**Q9. Verdadeiro ou falso**

O logging_callback e o progress_callback são configurados no mesmo lugar — ambos na criação da ClientSession.

---

**Q10. Múltipla escolha**

Implementar progress notifications em um servidor MCP é:

a) Obrigatório — sem elas o servidor não funciona corretamente
b) Obrigatório apenas para tools que levam mais de 10 segundos
c) Opcional — são melhorias de UX que você pode ignorar, mostrar parcialmente ou apresentar como fizer sentido
d) Obrigatório apenas em produção, opcional em desenvolvimento

---

**Q11. Múltipla escolha**

Um desenvolvedor configura o logging_callback mas não configura o progress_callback. Qual é o resultado?

a) Nenhum dos dois funciona — ambos precisam ser configurados juntos
b) O servidor retorna erro ao tentar enviar progress updates
c) Logs aparecem corretamente mas progress updates não são exibidos
d) Progress updates aparecem mas logs não funcionam

---

## Bloco 3 — Roots

**Q12. Múltipla escolha**

O que são roots no MCP?

a) Os arquivos de configuração principal dos servidores MCP
b) Usuários administrativos com acesso total ao sistema
c) Um sistema que define quais arquivos e pastas um servidor MCP pode acessar
d) Os endpoints principais de comunicação entre clientes e servidores

---

**Q13. Múltipla escolha**

Sem roots, qual é o problema quando um usuário pede para Claude "converter biking.mp4"?

a) Claude não consegue processar arquivos de vídeo
b) Claude não tem como saber onde o arquivo está no sistema de arquivos
c) O servidor MCP não tem permissão para acessar arquivos locais
d) O formato MP4 não é suportado pelo MCP

---

**Q14. Verdadeiro ou falso**

O Python MCP SDK enforça automaticamente as restrições de roots — você não precisa implementar nenhuma verificação de permissão nas suas tools.

---

**Q15. Múltipla escolha**

Qual é o padrão correto para implementar verificação de roots em uma tool?

a) Verificar roots apenas quando o usuário solicitar explicitamente
b) Criar uma função helper is_path_allowed() que verifica se o path solicitado está dentro dos roots aprovados, e chamá-la em qualquer tool que acessa arquivos
c) Confiar no SDK para bloquear automaticamente acesso fora dos roots
d) Implementar verificação apenas em tools que modificam arquivos — leitura é sempre permitida

---

**Q16. Múltipla escolha**

Quais são os dois benefícios principais de roots?

a) Performance e segurança
b) User-friendly (sem necessidade de caminhos completos) e segurança (limita acesso ao sistema de arquivos)
c) Velocidade e compatibilidade
d) Simplicidade de implementação e escalabilidade

---

## Bloco 4 — Tipos de Mensagem JSON

**Q17. Múltipla escolha**

Qual é a diferença entre Request-Result messages e Notification messages no MCP?

a) Request-Result são enviadas pelo cliente. Notifications são enviadas pelo servidor
b) Request-Result sempre vêm em pares — você envia um request e espera um result. Notifications são unidirecionais e não requerem resposta
c) Request-Result são síncronas. Notifications são assíncronas
d) Não há diferença prática — são apenas nomes diferentes para o mesmo conceito

---

**Q18. Associação**

Classifique cada mensagem como Request-Result ou Notification:

A. Call Tool Request/Result — 1. Notification
B. Progress Notification — 2. Request-Result
C. Read Resource Request/Result — 2. Request-Result
D. Tool List Changed Notification — 1. Notification

---

**Q19. Verdadeiro ou falso**

No MCP, apenas clientes podem iniciar comunicação — servidores só respondem a requests.

---

**Q20. Múltipla escolha**

Por que os tipos de mensagem MCP são escritos em TypeScript na especificação oficial?

a) Porque MCP é executado em runtime TypeScript
b) Porque TypeScript é a linguagem oficial da Anthropic
c) Por conveniência — TypeScript fornece uma forma clara de descrever estruturas de dados e tipos, não porque são executados como TypeScript
d) Porque o SDK Python converte automaticamente de TypeScript para Python

---

## Bloco 5 — Transport STDIO

**Q21. Múltipla escolha**

Como o transport STDIO funciona?

a) Cliente e servidor se comunicam via HTTP requests
b) Cliente lança o servidor como subprocess e se comunica via stdin/stdout
c) Cliente e servidor se comunicam via WebSockets
d) Cliente e servidor compartilham memória diretamente

---

**Q22. Múltipla escolha**

Qual é a sequência correta de inicialização de uma conexão MCP?

a) Initialized Notification → Initialize Request → Initialize Result
b) Initialize Request → Initialized Notification → Initialize Result
c) Initialize Result → Initialize Request → Initialized Notification
d) Initialize Request → Initialize Result → Initialized Notification

---

**Q23. Verdadeiro ou falso**

Com STDIO transport, apenas o cliente pode iniciar comunicação — o servidor só pode responder.

---

**Q24. Múltipla escolha**

Qual é a principal limitação do transport STDIO?

a) Não suporta progress notifications
b) Só funciona quando cliente e servidor estão na mesma máquina
c) Não suporta sampling
d) Tem limite de tamanho de mensagem de 1MB

---

**Q25. Resposta curta**

Por que testar um servidor MCP diretamente no terminal colando mensagens JSON é útil durante o desenvolvimento?

---

## Bloco 6 — Transport StreamableHTTP

**Q26. Múltipla escolha**

Qual problema fundamental do HTTP o StreamableHTTP resolve?

a) HTTP é muito lento para comunicação em tempo real
b) HTTP não suporta JSON nativo
c) HTTP é projetado para clientes fazerem requests a servidores — servidores não conseguem facilmente iniciar requests a clientes
d) HTTP não suporta conexões persistentes

---

**Q27. Múltipla escolha**

Como o StreamableHTTP resolve o problema de comunicação server-to-client?

a) Usando WebSockets para comunicação bidirecional
b) Usando Server-Sent Events (SSE) — o cliente estabelece uma conexão GET persistente que o servidor usa para enviar mensagens
c) Usando polling — o cliente verifica periodicamente se há mensagens do servidor
d) Usando callbacks HTTP que o servidor chama no cliente

---

**Q28. Múltipla escolha**

Durante uma tool call com StreamableHTTP stateful, quantas conexões SSE existem?

a) Uma — a conexão primária persistente
b) Três — uma por tipo de mensagem
c) Duas — uma primária persistente e uma específica para a tool call que fecha quando o resultado é enviado
d) Zero — tool calls usam HTTP padrão, não SSE

---

**Q29. Múltipla escolha**

Qual header é retornado pelo servidor durante a inicialização do StreamableHTTP e deve ser incluído em todos os requests subsequentes?

a) Authorization
b) mcp-session-id
c) X-MCP-Client-ID
d) Content-Type

---

**Q30. Verdadeiro ou falso**

Com StreamableHTTP stateful, progress notifications são enviadas pela tool-specific SSE connection.

---

## Bloco 7 — Flags de Configuração

**Q31. Múltipla escolha**

O que stateless_http=True desabilita?

a) Apenas progress notifications
b) Apenas sampling
c) Session IDs, server-to-client requests, sampling, progress reports e subscriptions
d) Apenas a necessidade de inicialização do cliente

---

**Q32. Múltipla escolha**

Quando faz sentido usar stateless_http=True?

a) Quando você quer funcionalidade MCP completa em produção
b) Quando você precisa de scaling horizontal com load balancer e não precisa de comunicação server-to-client
c) Quando você quer melhorar a performance de progress notifications
d) Quando o servidor precisa usar sampling

---

**Q33. Múltipla escolha**

O que json_response=True faz?

a) Converte todas as mensagens MCP para JSON automaticamente
b) Desabilita streaming para respostas de POST requests — cliente recebe apenas o resultado final como JSON simples, sem mensagens intermediárias
c) Habilita suporte a JSON Schema para validação de tools
d) Força o servidor a retornar erros em formato JSON

---

**Q34. Verdadeiro ou falso**

É seguro desenvolver com STDIO transport e deployar com StreamableHTTP stateless sem testar com o transport de produção primeiro.

---

**Q35. Resposta curta**

Um desenvolvedor habilita stateless_http=True para escalar seu servidor. Quais funcionalidades param de funcionar e por quê?

---

---

## 🎓 Questões oficiais do curso

**QO1. Múltipla escolha**

Your MCP server needs to use Claude to summarize data, but you don't want the server to handle API costs. What feature should you use?

a) Roots
b) Progress notifications
c) Logging
d) Sampling

---

**QO2. Múltipla escolha**

Your MCP tool sends a "Call Tool Request" and expects to get back results. What type of message pattern is this?

a) Progress message
b) Notification message
c) Request-result message
d) Logging message

---

**QO3. Múltipla escolha**

Your StreamableHTTP server needs to send progress updates to clients, but HTTP doesn't normally allow server-initiated requests. How does StreamableHTTP solve this?

a) It creates Server-Sent Events (SSE) connections
b) It stores messages in a database
c) It uses WebSockets instead
d) It switches to stdio transport

---

**QO4. Múltipla escolha**

A user asks Claude to "convert video.mp4" but Claude doesn't know where the file is located. What MCP feature helps solve this?

a) Roots
b) Progress notifications
c) JSON messages
d) Sampling

---

**QO5. Múltipla escolha**

You want simpler HTTP responses without streaming, just getting the final result as plain JSON. Which flag should you enable?

a) streaming=False
b) simple_mode=True
c) stateless_http=True
d) json_response=True

---

**QO6. Múltipla escolha**

You're developing an MCP server locally and want the simplest way to test communication between client and server on the same machine. Which transport should you use?

a) HTTP transport
b) WebSocket transport
c) StreamableHTTP transport
d) Stdio transport

---

**QO7. Múltipla escolha**

Which transport method requires both client and server to run on the same machine?

a) TCP transport
b) Stdio transport
c) WebSocket transport
d) HTTP transport

---

**QO8. Múltipla escolha**

What are roots in MCP?

a) The main configuration files for MCP servers
b) Administrative users with full system access
c) A system that tells MCP servers what files/folders it can access
d) The primary communication endpoints between clients and servers

---

**QO9. Múltipla escolha**

What is the correct sequence for MCP connection initialization?

a) Initialized Notification → Initialize Request → Initialize Result
b) Initialize Request → Initialized Notification → Initialize Result
c) Initialize Result → Initialize Request → Initialized Notification
d) Initialize Request → Initialize Result → Initialized Notification

---

**QO10. Múltipla escolha**

What is sampling in MCP?

a) A method for collecting data from multiple sources
b) A way for servers to access language models through connected MCP clients
c) A process for validating client credentials
d) A technique for optimizing server performance

---

## Gabarito comentado

**Q1 — b)**
Sampling é uma forma de servidores acessarem modelos de linguagem através do cliente MCP conectado. O servidor não precisa de chave de API própria — ele delega a chamada ao Claude para o cliente, que já tem as credenciais e a conexão necessárias.

**Q2 — b)**
O principal benefício é que o servidor não arca com os custos de geração de texto. O cliente paga pelo uso de tokens. Isso é especialmente valioso para servidores públicos — sem sampling, qualquer usuário poderia gerar texto ilimitado às custas do servidor.

**Q3 — Falso**
Mensagens MCP não são garantidamente compatíveis com o Anthropic SDK. É necessário escrever lógica de conversão para transformar mensagens MCP no formato que o SDK espera. Esquecer essa conversão é uma das causas mais comuns de falhas em implementações de sampling.

**Q4 — b)**
A sequência correta é: servidor completa seu trabalho → servidor cria prompt → servidor envia sampling request ao cliente → cliente chama Claude → cliente retorna o texto gerado ao servidor → servidor usa o texto em sua resposta.

**Q5 — c)**
O sampling_callback é configurado na inicialização da ClientSession — não em chamadas individuais de tool. É uma configuração de sessão que define como o cliente vai lidar com todos os sampling requests daquela sessão.

**Q6**
Em servidores públicos, qualquer usuário pode fazer requests. Sem sampling, o servidor precisaria de sua própria chave de API e arcaria com todos os custos de geração de texto — potencialmente ilimitados. Com sampling, cada cliente usa suas próprias credenciais e paga pelo seu próprio uso, tornando o servidor viável economicamente mesmo com muitos usuários.

**Q7 — b)**
O objeto Context é passado automaticamente pelo SDK como argumento da função de tool. O desenvolvedor não precisa instanciar ou passar manualmente — basta declarar o parâmetro context: Context na assinatura da função.

**Q8 — Associação correta:**
A. context.info() → 2. Envia mensagens de log ao cliente
B. context.report_progress() → 1. Atualiza progresso com valor atual e total

**Q9 — Falso**
Os dois callbacks são configurados em lugares diferentes. logging_callback vai na criação da ClientSession. progress_callback vai em cada chamada individual de tool. Configurar apenas um resulta em comportamento parcial.

**Q10 — c)**
Implementar progress notifications é completamente opcional. São melhorias de experiência do usuário — você pode ignorá-las, mostrar apenas alguns tipos ou apresentá-las de qualquer forma que faça sentido para sua aplicação.

**Q11 — c)**
Com logging_callback configurado mas sem progress_callback, logs aparecem corretamente mas progress updates não são exibidos. Os dois são independentes e precisam ser configurados separadamente para funcionar juntos.

**Q12 — c)**
Roots são um sistema que define quais arquivos e pastas um servidor MCP pode acessar — funcionam como um sistema de permissões para o sistema de arquivos.

**Q13 — b)**
Sem roots, Claude não tem como saber onde o arquivo está no sistema de arquivos. O usuário sabe que biking.mp4 está na pasta Movies, mas Claude não tem esse contexto. Roots resolvem isso fornecendo a Claude uma lista de diretórios onde pode procurar.

**Q14 — Falso**
O SDK MCP não enforça restrições de roots automaticamente. O desenvolvedor precisa implementar a verificação de permissão — tipicamente uma função is_path_allowed() — e chamá-la em todas as tools que acessam arquivos. Sem essa implementação, roots são apenas metadados sem efeito de segurança real.

**Q15 — b)**
O padrão correto é criar uma função helper is_path_allowed() que verifica se o path solicitado está dentro dos roots aprovados, e chamá-la em qualquer tool que acessa arquivos antes de executar a operação.

**Q16 — b)**
Os dois benefícios principais são: user-friendly (usuários não precisam fornecer caminhos completos — Claude encontra os arquivos nos roots aprovados) e segurança (limita o acesso ao sistema de arquivos a diretórios específicos, prevenindo acesso acidental a arquivos sensíveis).

**Q17 — b)**
Request-Result messages sempre vêm em pares — você envia um request e espera um result correspondente. Notification messages são unidirecionais — informam sobre eventos mas não requerem resposta.

**Q18 — Classificação correta:**
A. Call Tool Request/Result → Request-Result
B. Progress Notification → Notification
C. Read Resource Request/Result → Request-Result
D. Tool List Changed Notification → Notification

**Q19 — Falso**
MCP é um protocolo bidirecional — tanto clientes quanto servidores podem iniciar comunicação. Servidores podem enviar requests a clientes (como Create Message requests para sampling e List Roots requests) e notifications (como progress e logging).

**Q20 — c)**
Os tipos são escritos em TypeScript por conveniência — TypeScript fornece uma forma clara e expressiva de descrever estruturas de dados e tipos. Não são executados como TypeScript e não significam que MCP é uma tecnologia TypeScript.

**Q21 — b)**
Com STDIO transport, o cliente lança o servidor MCP como subprocess e se comunica via stdin/stdout. Cliente envia mensagens escrevendo no stdin do servidor. Servidor responde escrevendo no stdout.

**Q22 — d)**
A sequência correta é: Initialize Request → Initialize Result → Initialized Notification. Qualquer request enviado antes desse handshake completar vai falhar.

**Q23 — Falso**
Com STDIO transport, qualquer lado pode iniciar comunicação a qualquer momento. Tanto cliente quanto servidor podem enviar mensagens — cliente via stdin do servidor, servidor via stdout.

**Q24 — b)**
A principal limitação do STDIO transport é que só funciona quando cliente e servidor estão na mesma máquina. Para deployments remotos, é necessário usar StreamableHTTP ou outro transport de rede.

**Q25**
Testar diretamente no terminal colando mensagens JSON permite ver exatamente o que o servidor recebe e retorna sem nenhuma camada de abstração do cliente. É especialmente útil para debugar problemas de formato de mensagem, verificar que o handshake de inicialização está funcionando corretamente e validar respostas de tools antes de escrever qualquer código de cliente.

**Q26 — c)**
O problema fundamental é que HTTP é projetado para clientes fazerem requests a servidores — servidores não conseguem facilmente iniciar requests a clientes porque clientes não têm URLs conhecidas. Isso limita funcionalidades MCP que dependem de comunicação server-to-client como sampling e progress notifications.

**Q27 — b)**
StreamableHTTP usa Server-Sent Events (SSE) como workaround. O cliente estabelece uma conexão GET persistente e o servidor usa esse canal para enviar mensagens ao cliente a qualquer momento — criando comunicação bidirecional efetiva sobre HTTP.

**Q28 — c)**
Durante uma tool call com StreamableHTTP stateful, existem duas conexões SSE: a conexão primária persistente (para server-initiated requests) e uma conexão específica para a tool call que fecha automaticamente quando o resultado é enviado.

**Q29 — b)**
O header mcp-session-id é retornado pelo servidor durante a inicialização e deve ser incluído em todos os requests subsequentes. Esquecer esse header faz o servidor tratar cada request como uma nova sessão.

**Q30 — Falso**
Progress notifications são enviadas pela primary SSE connection — a conexão persistente. A tool-specific SSE connection é usada para logging messages e tool results.

**Q31 — c)**
stateless_http=True desabilita: session IDs, server-to-client requests (GET SSE pathway), sampling, progress reports e subscriptions. O único benefício é que a inicialização do cliente não é mais necessária.

**Q32 — b)**
stateless_http=True faz sentido quando você precisa de scaling horizontal com load balancer e não precisa de comunicação server-to-client. Resolve o problema de coordenação entre múltiplas instâncias do servidor, mas ao custo de funcionalidades importantes.

**Q33 — b)**
json_response=True desabilita streaming para respostas de POST requests. Em vez de receber múltiplas mensagens SSE durante a execução da tool, o cliente recebe apenas o resultado final como JSON simples — sem mensagens de progresso ou log intermediárias.

**Q34 — Falso**
Desenvolver com STDIO e deployar com StreamableHTTP stateless sem testar com o transport de produção é arriscado. Funcionalidades que funcionam perfeitamente com STDIO — sampling, progress notifications, logging — param de funcionar com stateless_http=True. O curso recomenda explicitamente testar com o mesmo transport que será usado em produção.

**Q35**
Com stateless_http=True, as seguintes funcionalidades param de funcionar: sampling (porque depende de server-to-client requests via GET SSE), progress notifications (porque dependem do canal SSE persistente), logging notifications (mesmo motivo), e server-initiated requests em geral. A causa é que stateless_http elimina o pathway GET SSE — o mecanismo que permite comunicação do servidor para o cliente. Sem esse canal, qualquer funcionalidade que requer o servidor iniciar comunicação com o cliente simplesmente não tem como funcionar.

---

## 🎓 Gabarito — Questões oficiais do curso

**QO1 — d)**
Sampling é a funcionalidade que permite ao servidor usar Claude através do cliente conectado sem precisar de chave de API própria. O cliente paga pelos tokens, não o servidor.

**QO2 — c)**
Call Tool Request seguido de Call Tool Result é um Request-Result message pattern — sempre em pares, onde você envia um request e espera um result correspondente.

**QO3 — a)**
StreamableHTTP resolve o problema usando Server-Sent Events (SSE). O cliente estabelece uma conexão GET persistente que o servidor usa para enviar mensagens — criando comunicação bidirecional sobre HTTP.

**QO4 — a)**
Roots resolvem esse problema fornecendo ao Claude uma lista de diretórios onde pode procurar. Claude chama list_roots para ver os diretórios acessíveis, depois procura o arquivo nesses diretórios.

**QO5 — d)**
json_response=True desabilita streaming e faz o servidor retornar apenas o resultado final como JSON simples — sem mensagens de progresso ou log intermediárias.

**QO6 — d)**
Stdio transport é o mais simples para desenvolvimento local — cliente e servidor na mesma máquina comunicando via stdin/stdout. Sem configuração de rede necessária.

**QO7 — b)**
Stdio transport requer que cliente e servidor estejam na mesma máquina — é sua principal limitação. Para deployments remotos, é necessário StreamableHTTP ou outro transport de rede.

**QO8 — c)**
Roots são um sistema que define quais arquivos e pastas um servidor MCP pode acessar — funcionando como um sistema de permissões para o sistema de arquivos local.

**QO9 — d)**
A sequência correta é: Initialize Request → Initialize Result → Initialized Notification. Essa ordem é obrigatória e não pode ser alterada.

**QO10 — b)**
Sampling é uma forma de servidores acessarem modelos de linguagem através dos clientes MCP conectados — sem precisar de chave de API própria ou integrar diretamente com o modelo.