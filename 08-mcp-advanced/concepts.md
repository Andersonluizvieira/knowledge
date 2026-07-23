100% no quiz. Tenho todo o conteúdo do 08-mcp-advanced. Vou gerar os arquivos um por vez.

---

08-mcp-advanced/concepts.md

# concepts.md — Model Context Protocol: Advanced Topics

## 1. Sampling

Sampling permite que um servidor MCP acesse um modelo de linguagem como Claude através do cliente MCP conectado — sem precisar de chave de API própria ou integrar diretamente com o modelo.

### O problema que Sampling resolve

Sem sampling, um servidor MCP que precisa gerar texto (ex: resumir dados de pesquisa) teria que:
- Ter sua própria chave de API
- Gerenciar autenticação
- Arcar com os custos de geração de texto
- Implementar toda a integração com Claude

Com sampling, o servidor delega essa responsabilidade ao cliente.

### Como Sampling funciona

```
1. Servidor completa seu trabalho (ex: busca artigos da Wikipedia)
2. Servidor cria um prompt pedindo geração de texto
3. Servidor envia sampling request ao cliente
4. Cliente chama Claude com o prompt fornecido
5. Cliente retorna o texto gerado ao servidor
6. Servidor usa o texto gerado em sua resposta
```

### Benefícios

| Benefício | Descrição |
|---|---|
| Reduz complexidade do servidor | Servidor não precisa integrar com LLMs diretamente |
| Desloca custo | Cliente paga pelo uso de tokens, não o servidor |
| Sem API keys no servidor | Servidor não precisa de credenciais para Claude |
| Ideal para servidores públicos | Evita que usuários aleatórios gerem texto ilimitado às custas do servidor |

---

## 2. Log e Progress Notifications

Notificações de log e progresso fornecem feedback em tempo real durante operações longas — sem elas, usuários não sabem se uma operação está rodando ou travada.

### Como funcionam

O objeto Context é passado automaticamente para funções de tool e fornece métodos para comunicar com o cliente durante a execução:

| Método | Função |
|---|---|
| context.info() | Envia mensagens de log ao cliente |
| context.report_progress(current, total) | Atualiza progresso com valor atual e total |

### Callbacks no cliente

| Callback | Quando configurar |
|---|---|
| logging_callback | Na criação da ClientSession |
| progress_callback | Em cada chamada individual de tool |

### Opções de apresentação

| Tipo de aplicação | Como apresentar |
|---|---|
| CLI | Print de mensagens e progresso no terminal |
| Web | WebSockets, server-sent events ou polling |
| Desktop | Progress bars e status displays na UI |

Implementar notificações é opcional — você pode ignorá-las, mostrar apenas alguns tipos, ou apresentá-las como fizer sentido para sua aplicação.

---

## 3. Roots

Roots são um sistema de permissões que define quais arquivos e pastas um servidor MCP pode acessar.

### O problema que Roots resolve

Sem roots, quando um usuário pede para Claude "converter biking.mp4", Claude não sabe onde o arquivo está no sistema de arquivos. Exigir que usuários sempre forneçam caminhos completos não é user-friendly.

### Como Roots funciona

```
1. Usuário pede para converter um arquivo de vídeo
2. Claude chama list_roots para ver quais diretórios pode acessar
3. Claude chama read_dir nos diretórios acessíveis para encontrar o arquivo
4. Ao encontrar, Claude chama a tool de conversão com o caminho completo
```

### Benefícios

| Benefício | Descrição |
|---|---|
| User-friendly | Usuários não precisam fornecer caminhos completos |
| Busca focada | Claude só procura em diretórios aprovados |
| Segurança | Previne acesso acidental a arquivos fora das áreas aprovadas |
| Flexibilidade | Roots podem ser fornecidos via tools ou injetados diretamente em prompts |

### Implementação

O SDK MCP não enforça restrições de roots automaticamente — você precisa implementar isso. O padrão típico é criar uma função helper is_path_allowed() que:

1. Recebe o caminho de arquivo solicitado
2. Obtém a lista de roots aprovados
3. Verifica se o caminho está dentro de um dos roots
4. Retorna true/false para permissão de acesso

---

## 4. Tipos de mensagem JSON

MCP usa mensagens JSON para toda comunicação entre clientes e servidores.

### Categorias de mensagem

**Request-Result Messages** — sempre em pares:

| Request | Result |
|---|---|
| Call Tool Request | Call Tool Result |
| List Prompts Request | List Prompts Result |
| Read Resource Request | Read Resource Result |
| Initialize Request | Initialize Result |

**Notification Messages** — unidirecionais, sem resposta esperada:

| Notificação | Propósito |
|---|---|
| Progress Notification | Atualizações de operações longas |
| Logging Message Notification | Mensagens de log do sistema |
| Tool List Changed Notification | Quando tools disponíveis mudam |
| Resource Updated Notification | Quando resources são modificados |

### Origem das mensagens

| Origem | Tipos |
|---|---|
| Client messages | Requests que clientes enviam a servidores + notifications |
| Server messages | Requests que servidores enviam a clientes + notifications |

MCP é um protocolo bidirecional — tanto clientes quanto servidores podem iniciar comunicação.

### Especificação oficial

A lista completa de tipos de mensagem está definida no repositório oficial da especificação MCP:
https://github.com/modelcontextprotocol/modelcontextprotocol

Os tipos são escritos em TypeScript por conveniência — não porque são executados como TypeScript, mas porque TypeScript fornece uma forma clara de descrever estruturas de dados.

---

## 5. Transport STDIO

O transport STDIO é o mais comum para desenvolvimento — cliente lança o servidor MCP como subprocess e se comunica via stdin/stdout.

### Como funciona

```
Cliente → stdin do servidor  (cliente envia mensagens)
Servidor → stdout           (servidor responde)
```

Qualquer lado pode enviar mensagem a qualquer momento.

**Limitação:** só funciona quando cliente e servidor estão na mesma máquina.

### Sequência de inicialização MCP

Todo connection MCP deve começar com um handshake de três mensagens:

```
1. Initialize Request    ← Cliente envia
2. Initialize Result     ← Servidor responde com capabilities
3. Initialized Notification ← Cliente confirma (sem resposta esperada)
```

Apenas após esse handshake é possível enviar outros requests.

### Quatro padrões de comunicação

| Padrão | Canal |
|---|---|
| Client → Server request | Cliente escreve no stdin |
| Server → Client response | Servidor escreve no stdout |
| Server → Client request | Servidor escreve no stdout |
| Client → Server response | Cliente escreve no stdin |

### Testando STDIO no terminal

É possível testar um servidor MCP diretamente no terminal sem escrever um cliente separado:

```bash
uv run server.py
```

Cole mensagens JSON diretamente no terminal e veja as respostas do servidor.

---

## 6. Transport StreamableHTTP

StreamableHTTP permite que clientes MCP se conectem a servidores hospedados remotamente via HTTP — abrindo possibilidades para servidores MCP públicos.

### O problema fundamental do HTTP

HTTP é projetado para clientes fazerem requests a servidores — não o contrário. Isso cria limitações para MCP, que é bidirecional:

| Direção | HTTP padrão |
|---|---|
| Cliente → Servidor | ✅ Fácil — servidor tem URL conhecida |
| Servidor → Cliente | ❌ Difícil — cliente não tem URL conhecida |

### Tipos de mensagem afetados pelas limitações HTTP

| Categoria | Mensagens afetadas |
|---|---|
| Server-initiated requests | Create Message requests, List Roots requests |
| Notifications | Progress notifications, Logging notifications, Initialized notifications, Cancelled notifications |

### Como StreamableHTTP resolve o problema — SSE

StreamableHTTP usa Server-Sent Events (SSE) como workaround:

**Sequência de inicialização:**
1. Cliente envia Initialize Request
2. Servidor responde com Initialize Result + header mcp-session-id
3. Cliente envia Initialized Notification com o session ID

**Estabelecimento da conexão SSE:**
4. Cliente faz GET request para estabelecer conexão SSE persistente
5. Servidor usa esse canal para enviar mensagens ao cliente a qualquer momento

**Tool calls — duas conexões SSE:**

| Conexão | Propósito | Duração |
|---|---|---|
| Primary SSE | Server-initiated requests | Permanente |
| Tool-specific SSE | Criada para cada tool call | Fecha quando resultado é enviado |

**Roteamento de mensagens:**
- Progress notifications → Primary SSE connection
- Logging messages e tool results → Tool-specific SSE connection

---

## 7. Flags de configuração do StreamableHTTP

Duas flags controlam o comportamento do transport:

### stateless_http

Elimina o problema de coordenação em deployments com load balancer — mas com trade-offs significativos.

**Problema que resolve:** com múltiplas instâncias do servidor atrás de um load balancer, requests de um mesmo cliente podem ser roteados para instâncias diferentes. A GET SSE connection e os POST requests podem ir para servidores diferentes, criando problema de coordenação.

**Quando stateless_http=True:**

| Funcionalidade | Status |
|---|---|
| Session IDs | ❌ Clientes não recebem |
| Server-to-client requests | ❌ GET SSE pathway indisponível |
| Sampling | ❌ Não funciona |
| Progress reports | ❌ Não funciona |
| Subscriptions | ❌ Não funciona |
| Client initialization | ✅ Não é mais necessária |

### json_response

Desabilita streaming para respostas de POST requests — cliente recebe apenas o resultado final como JSON simples.

**Quando json_response=True:**
- Sem mensagens de progresso intermediárias
- Sem log statements durante execução
- Apenas o resultado final da tool

### Quando usar cada flag

| Flag | Usar quando |
|---|---|
| stateless_http=True | Scaling horizontal com load balancers, sem necessidade de comunicação server-to-client |
| json_response=True | Sem necessidade de streaming, integração com sistemas que esperam JSON simples |

---

## 8. Comparação de transports

| Característica | STDIO | StreamableHTTP (stateful) | StreamableHTTP (stateless) |
|---|---|---|---|
| Mesma máquina obrigatório | ✅ | ❌ | ❌ |
| Comunicação bidirecional | ✅ | ✅ via SSE | ❌ |
| Sampling | ✅ | ✅ | ❌ |
| Progress notifications | ✅ | ✅ | ❌ |
| Horizontal scaling | ❌ | ❌ | ✅ |
| Session management | N/A | ✅ | ❌ |
| Ideal para | Desenvolvimento e testes | Produção com funcionalidade completa | Produção com escala massiva |