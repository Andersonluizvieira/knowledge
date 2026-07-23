# Claude Developer Platform — Conceitos

## O que é a plataforma

A Claude Developer Platform é a infraestrutura da Anthropic para uso programático de Claude. Em vez de interagir via browser, você envia requisições estruturadas do seu código e recebe respostas estruturadas de volta, com controle total sobre modelo, tokens, ferramentas e instruções de sistema.

A plataforma é composta por:

- REST API chamável de qualquer linguagem
- SDKs para diferentes linguagens (TypeScript, Python, Ruby)
- Interfaces de linha de comando
- Console web para gerenciar API keys, monitorar uso, fazer deploy de managed agents e testar prompts

## As três camadas da plataforma

**Primitives (Primitivos)**
Os blocos de construção da API: Messages API, tool use, files, web search, code execution, MCP servers e skills. São os elementos que você chama diretamente do código.

**Infrastructure (Infraestrutura)**
O que você precisa para escalar sistemas agênticos além de um protótipo: managed agents, retries, filas, observabilidade, prompt caching, memória.

**Controls (Controles)**
As ferramentas para operar sistemas em produção: dashboards, evals, workspaces, limites de uso e gasto, logs de requisição.

Forma resumida: **build with primitives, scale on infrastructure, run with control.**

## Messages API

O ponto de entrada de toda chamada à API. A função `messages.create` recebe três parâmetros obrigatórios:

- `model` — qual modelo Claude processa a requisição
- `max_tokens` — limite máximo de tokens na resposta
- `messages` — array de objetos com roles `user` ou `assistant`

Parâmetros opcionais relevantes:

- `system` — system prompt que define o papel e comportamento de Claude
- `tools` — array de ferramentas disponíveis para Claude usar
- `thinking` — habilita extended thinking
- `context_management` — configura compactação de contexto

A resposta contém `content`, que é um array de blocos tipados — não uma string simples. Cada bloco tem um `type` que pode ser `text`, `tool_use`, `server_tool_use`, `thinking`, entre outros.

## Modelos disponíveis

A Anthropic oferece quatro tiers de modelos, selecionados via parâmetro `model`:

**Claude Fable**
Tier mais capaz, acima do Opus. Para os desafios mais difíceis. Custo significativamente maior que Opus.

**Claude Opus**
Mais capaz dos três tiers principais. Mais lento e mais caro. Indicado para raciocínio profundo, análise complexa, código multi-etapa e escrita com nuance.

**Claude Sonnet**
Ponto de equilíbrio entre inteligência, velocidade e custo. Funciona bem para a maioria do trabalho em produção.

**Claude Haiku**
Mais rápido e mais barato. Otimizado para velocidade e eficiência de custo. Indicado para trabalho de alto volume e baixa complexidade: classificação, extração, roteamento.

`response.usage` retorna os tokens de entrada e saída de cada chamada — base do cálculo de custo.

## Agent loop

Um agente é Claude em um loop autônomo, sem humano no meio. O padrão básico:

1. Enviar mensagem para Claude com ferramentas disponíveis
2. Claude responde com resposta final ou solicitação de uso de ferramenta
3. Seu código executa a ferramenta
4. Resultado volta para Claude
5. Repetir até `stop_reason` ser `end_turn`

`stop_reason` é o sinal de controle do loop:
- `end_turn` — Claude terminou, entregar resposta final
- `tool_use` — Claude solicitou ferramenta, executar e retornar resultado

Claude raciocina. Seu código executa. Essa divisão é fundamental.

## Tool use

Ferramentas são funções que você define e expõe para Claude. Claude decide quando chamá-las; seu código as executa.

Uma ferramenta é definida por três partes:

- `name` — identificador da ferramenta
- `description` — o que Claude lê para decidir se deve chamar a ferramenta. **Descrições vagas são a principal causa de falhas em agentes.**
- `input_schema` — JSON Schema dos parâmetros de entrada

Quando Claude solicita uma ferramenta, a resposta contém um bloco `tool_use` com `name`, `input` e `id`. O resultado é retornado como mensagem com role `user`, contendo um bloco `tool_result` com o `tool_use_id` correspondente.

O SDK oferece um **tool runner** (TypeScript, Python, Ruby) que constrói os schemas a partir das funções reais e gerencia o loop automaticamente.

## Extended thinking

Permite que Claude raciocine passo a passo antes de produzir a resposta final. O raciocínio é visível na resposta como blocos `thinking`.

No Opus 4.7, o thinking é **adaptativo**: Claude decide dinamicamente quando e quanto pensar. Ativado com `thinking: {"type": "adaptive"}`.

O parâmetro `effort` dentro de `output_config` controla a profundidade do raciocínio:
- `low`, `medium`, `high` (padrão), `xhigh`, `max`

Casos de uso adequados: matemática, lógica multi-etapa, debugging de código, análise regulatória, comparação de opções com trade-offs.

Casos inadequados: classificação simples, extração, boilerplate — adiciona latência e custo sem ganho real.

## Ferramentas built-in

### Server tools (executadas pela Anthropic)
Declaradas no array `tools`, executadas na infraestrutura da Anthropic. Não requerem agent loop — o resultado já vem na mesma resposta.

- `web_search` — busca na internet com citações
- `code_execution` — escreve e executa Python em sandbox
- `web_fetch` — recupera conteúdo completo de URLs

Blocos de resposta específicos: `server_tool_use` para a chamada, `bash_code_execution_tool_result` para resultado de execução de código.

### Client tools (executadas no seu código)
Disponíveis via SDK, com schema e runner fornecidos:

- `memory` — leitura e escrita de memória entre sessões
- `bash` — shell bash persistente para execução de comandos

## Skills

Skills são pacotes de instruções, scripts e recursos que Claude carrega dinamicamente. O núcleo de cada Skill é um arquivo `SKILL.md`.

Diferença fundamental:
- **Tools** — o que Claude pode fazer (acesso a dados e ações)
- **Skills** — como você quer que seja feito (procedimento e formato)

Comportamento de carregamento: apenas nome e descrição carregam no início. O conteúdo completo só é carregado quando o agente decide que a Skill é relevante — mantém o contexto enxuto.

Skills são enviadas uma vez para o workspace e referenciadas por ID. São anexadas via `container.skills` na requisição, como uma lista — múltiplas Skills podem ser combinadas na mesma chamada.

Skills são atualmente uma funcionalidade beta.

## MCP na plataforma

MCP resolve o problema de manutenção de integrações: o provedor do serviço publica e mantém o servidor MCP. Quando a API do serviço muda, o provedor atualiza o servidor — você não muda nada.

Distinção entre as três abordagens:
- **Tools** — para seus sistemas internos (você mantém)
- **Skills** — para seus processos (suas instruções)
- **MCP** — para serviços de terceiros (o provedor mantém)

Na API, a conexão é declarada em `mcp_servers` (tipo, URL, nome, token de autenticação) e o acesso é concedido via entrada `mcp_toolset` no array `tools`. Claude introspecta o servidor e descobre as ferramentas automaticamente — sem schemas para escrever.

Controle de acesso: `default_config: {"enabled": false}` desabilita tudo por padrão; ferramentas específicas são habilitadas individualmente em `configs`.

O conector MCP é atualmente beta — requer header beta nas requisições.

## Gerenciamento de contexto

Contexto é tudo que Claude vê em um turno: system prompt, histórico de mensagens, definições de ferramentas, resultados de ferramentas, arquivos, skills e blocos de thinking. É pago na entrada e na saída. Quando o contexto esgota, a requisição falha.

Quatro padrões para gerenciar contexto em agentes de longa duração:

**Just-in-time context**
Não carregar tudo antecipadamente. Carregar o que o agente precisa agora e deixá-lo buscar mais via ferramentas quando necessário. É um padrão de design — não requer nada especial na API.

**Server-side compaction**
Resumo automático de turnos antigos via chave `context_management` com `type: "compact"`. A API resume quando o input cruza o threshold de disparo.

**Prompt caching**
Marcar partes estáveis da requisição (system prompt, definições de ferramentas, documentos longos) para reutilização entre chamadas a uma fração do custo.

**Memory tool**
Claude lê e escreve em um diretório de memória via tool calls. O backend de armazenamento é implementado pelo desenvolvedor. Contexto sobrevive entre sessões.

## Managed Agents

Suite de APIs para construir e fazer deploy de agentes em escala, executando o agent loop na infraestrutura da Anthropic.

Quatro primitivos, nessa ordem:

**Agent** — persona reutilizável: modelo, system prompt e conjunto de ferramentas. Criado uma vez, usado em múltiplas sessões.

**Environment** — onde o agente executa: cloud ou local, configuração de rede, pacotes instalados. É o sandbox isolado.

**Session** — uma execução de um agente em um ambiente. É a unidade de trabalho. Sessões rodam em paralelo.

**Events** — como tudo flui: ações do agente, tool calls, resultados, respostas. Você envia eventos para a sessão e consome eventos de volta via stream.

Ordem de operação obrigatória: abrir o stream **antes** de enviar a mensagem de kickoff — o stream só entrega eventos que ocorrem após sua abertura.

Eventos relevantes para consumo:
- `agent.message` — texto de Claude
- `agent.tool_use` — ferramenta selecionada
- `session.status_idle` — agente concluiu

Managed agents incluem caching e compactação por padrão. Habilitados para todas as contas API sem acesso especial.

Quando usar managed agents vs. loop manual:
- **Managed agents** — loop longa duração, trabalho com arquivos, tarefas que precisam sobreviver a falhas de rede, paralelismo
- **Loop manual** — controle total sobre cada etapa, inspeção de cada tool call