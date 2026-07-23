
04-claude-code-in-action/concepts.md

# concepts.md — Claude Code in Action

## 1. O que este módulo cobre

Claude Code in Action aprofunda o uso do Claude Code além de tarefas pontuais. O foco é em sessões longas, configuração avançada, automação e verificação de trabalho não supervisionado.

Este módulo pressupõe familiaridade com os conceitos introduzidos em 02-claude-code-101.

---

## 2. Steering de sessões longas

### Plan Mode como ponto de partida

Antes de Claude escrever uma linha de código, plan mode força uma fase de pesquisa read-only. Claude lê o código, mapeia o que precisa mudar e produz um plano para revisão.

Iterar sobre o plano é mais rápido do que deixar Claude executar e limpar os problemas depois.

### Compaction direcionada

Compaction resume a conversa e usa o resumo como novo contexto, descartando as mensagens antigas.

O risco é que informações importantes sejam perdidas no resumo e Claude derive do curso original.

Mitigação: adicionar instruções depois do comando para direcionar o que o resumo deve preservar.

/compact Focus on the --version flag implementation

Qualquer texto após o comando molda o que o resumo mantém.

### Rewind

Rewind reverte para o último checkpoint. Todo prompt do usuário cria um checkpoint.

Para abrir o menu: double tap escape em um prompt vazio.

| Opção | O que faz |
|---|---|
| Restore code and conversation | Reverte código e chat juntos |
| Restore conversation | Reverte apenas o chat |
| Restore code | Reverte apenas os arquivos |
| Summarize from here | Resume tudo após o checkpoint |
| Summarize up to here | Resume tudo antes do checkpoint |

### Goal

Goal define uma condição de conclusão. Claude continua trabalhando entre turns até que um evaluator rápido confirme que as condições foram atingidas.

/goal all tests in src/billing pass, and the type checker reports zero errors

Restrição importante: o evaluator lê apenas o transcript. A condição precisa ser verificável a partir do output que Claude produz — como o resultado de um test run.

Para cancelar: /goal clear

### Loop

Loop roda um prompt em intervalo entre turns — fixo ou self-paced. Usado para monitorar estado externo como CI ou deploy e agir quando o estado muda.

Para parar: pressionar escape.

### Worktrees — agentes paralelos

Quando múltiplos agentes trabalham no mesmo codebase, sessões compartilhando os mesmos arquivos causam conflitos.

Worktrees resolvem isso dando a cada agente sua própria árvore de arquivos independente.

| Comportamento | Detalhe |
|---|---|
| Isolamento | Cada agente tem seu próprio file tree |
| Limpeza | Worktrees limpos são removidos automaticamente quando a sessão encerra |
| .worktreeinclude | Arquivo na raiz do repo que lista arquivos git-ignored a copiar em cada worktree |

---

## 3. CLAUDE.md — configuração eficaz

### CLAUDE.md é guidance, não configuração enforçada

Cada linha compete com todas as outras pela atenção de Claude. Arquivos longos competem consigo mesmos — quanto maior, menos confiável a aderência a qualquer regra individual.

Objetivo: manter o arquivo lean. Quanto mais enxuto, mais Claude segue.

### As quatro localizações

| Localização | Escopo | Controle |
|---|---|---|
| Managed policy | Org-level | Plataforma — não pode ser excluída |
| User | Pessoal — todos os projetos na máquina | Usuário |
| Project | Compartilhado com o time — versionado no repo | Time |
| Local | Git-ignored — pessoal para este repo | Usuário |

Local é útil para decisões arquiteturais de uma branch específica que não devem afetar o time.

### Imports

CLAUDE.md suporta importar outros arquivos com a sintaxe de caminho:

@.claude/conventions/code-style.md

Imports ajudam na organização mas não reduzem o contexto carregado — tudo é expandido inline no launch. Use imports para organizar, não para reduzir carga.

### Regras que funcionam vs. regras que falham

| Problema | Exemplo ruim | Exemplo correto |
|---|---|---|
| Vaga | "Follow best practices for API routes" | "Put new API routes in src/api/handlers, one per file" |
| Proíbe sem alternativa | "Don't use default exports" | "Use named exports, not default exports" |
| Ênfase inflacionada | Toda regra com IMPORTANT | Reservar ênfase para 2-3 regras críticas |

### Regras hard vs. soft

| Tipo | Onde colocar |
|---|---|
| Convenções e preferências | CLAUDE.md |
| Regras que Claude não pode pular | Hook — PreToolUse |

"Never push to main" no CLAUDE.md é um pedido educado. No hook é uma garantia.

---

## 4. Skills de verificação

### Por que verificação é a primeira skill a construir

Verificação manual depende de você lembrar de pedir. Uma verification skill remove essa dependência — ela dispara automaticamente quando a descrição da skill corresponde à tarefa concluída.

### O que uma verification skill faz

1. Roda a suite de testes
2. Lê o diff
3. Verifica que nenhum teste foi enfraquecido para forçar aprovação
4. Reporta pass ou fail com evidência

O terceiro passo é crítico: testes podem ser silenciosamente afrouxados para passar. A skill lê o diff e confirma que os testes não foram enfraquecidos.

### Estrutura de uma skill folder

| Componente | Função |
|---|---|
| skill.md | Lean — nome, descrição que dispara a skill, procedimento |
| reference.md | Material detalhado — Claude lê apenas quando precisa |
| Scripts | Claude executa, não carrega no contexto |

Manter skill.md lean. Material pesado e scripts ficam em arquivos separados.

### Qual surface de instrução usar

| Tipo de regra | Surface |
|---|---|
| Convenções que se aplicam sempre | CLAUDE.md |
| Procedimentos para um tipo específico de tarefa | Skill |
| Regra que Claude não pode pular | Hook |

---

## 5. Modos de permissão

Os seis modos definem o que Claude pode executar sem pedir aprovação:

| Modo | Comportamento |
|---|---|
| Manual | Apenas leitura sem prompt. Todo o resto pede aprovação |
| Accept edits | Leituras, edições de arquivo e comandos bash comuns sem aprovação |
| Plan | Apenas leitura — pesquisa e propõe sem editar nada |
| Auto | Aceita tudo — classifier model revisa cada ação antes de executar |
| Don't ask | Apenas ferramentas pré-aprovadas. Todo o resto é auto-negado sem prompt |
| Bypass permissions | Pula todas as verificações — apenas em containers ou VMs isoladas |

Shift+Tab cicla entre: manual, accept edits, plan e auto.

### Como auto mode funciona

Um classifier model separado revisa cada ação antes de executar.

O que o classifier bloqueia:
- Deploys e migrations em produção
- Force push ou piping de código baixado direto para shell
- Envio de dados sensíveis para endpoints externos
- Destruição de arquivos da sessão

O que o classifier libera:
- Edições locais no projeto
- Instalação de dependências do lock file
- Requisições read-only
- Push para a própria branch

Limitação crítica: o classifier verifica intenção, não correção. Código quebrado passa se não for perigoso. Por isso auto mode é pareado com um stop hook que roda os testes.

### Don't ask — para runs sem supervisão

Usado em CI pipelines, jobs agendados e batches noturnos. Apenas ferramentas pré-aprovadas são permitidas. Qualquer coisa fora da lista é auto-negada sem prompt — o pipeline não trava esperando aprovação que ninguém vai dar.

---

## 6. Hooks

Hooks são código determinístico que roda em pontos fixos do loop — transformam "Claude geralmente segue" em "Claude não pode pular."

→ Conceito introduzido em 02-claude-code-101. Este módulo aprofunda os eventos e padrões avançados.

### Eventos principais

| Evento | Quando dispara | Uso principal |
|---|---|---|
| PreToolUse | Antes de uma tool call | Enforcement — pode bloquear antes de acontecer |
| PostToolUse | Após tool call bem-sucedida | Auto-formatting, auto-lint |
| Stop | Quando Claude quer encerrar o turn | Recusar encerramento se condição não foi atingida |
| SubagentStop | Quando subagente encerra | Mesmo que Stop para subagentes |
| PreCompact / PostCompact | Antes e após compaction | Auditoria e preservação de estado |
| InstructionsLoaded | Quando CLAUDE.md ou rule file carrega | Auditar o que entrou no contexto |
| SessionStart | Início de sessão | Preparar ambiente |

Para reinjetar contexto após compaction: usar SessionStart com compact matcher — não PostCompact.

### PreToolUse — retornando decisão como JSON

PreToolUse pode bloquear uma tool call antes de executar. A resposta é JSON com o campo permissionDecision:

| Valor | Comportamento |
|---|---|
| allow | Libera a call |
| deny | Bloqueia a call |
| ask | Passa a decisão para o usuário |

O campo updatedInput permite reescrever a call em vez de bloquear — útil para redactar secrets de comandos bash e ainda deixar o comando rodar.

Atenção: updatedInput substitui o objeto input inteiro. Campos não alterados precisam ser ecoados de volta ou serão perdidos.

### Exit codes para hooks sem JSON

| Exit code | Comportamento |
|---|---|
| 0 | Sucesso. Em SessionStart, UserPromptSubmit e UserPromptExpansion, texto no stdout vai para o contexto |
| 2 | Erro bloqueante. Stderr é enviado ao Claude como contexto |
| Qualquer outro | Erro não bloqueante. Stderr é logado, Claude continua |

Exit code 1 não bloqueia — Claude executa o comando mesmo assim. Para bloquear, usar exit 2.

Exit 2 pode bloquear até o evento Stop — é assim que você diz a Claude que ele não terminou.

PostToolUse dispara após a tool já ter rodado — bloquear ali é tarde demais para impedir a call, mas ainda pode enviar texto de volta ao Claude.

### Padrão: preservar estado após compaction

SessionStart com compact matcher roda logo após compaction. Imprimir um resumo curto dos arquivos em trabalho nesse hook coloca esse resumo de volta no contexto — Claude retoma de onde parou em vez de começar do zero.

---

## 7. Automação — Routines e Headless

### Routines

Uma routine é um prompt salvo que roda na infraestrutura da Anthropic em um trigger definido. Sem máquina sua ligada, sem workflow file para manter.

| Componente | Detalhe |
|---|---|
| O que bundla | Prompt, repositório, connectors |
| Triggers disponíveis | Cron schedule, HTTP POST, GitHub event |
| Frequência máxima | Uma vez por hora |
| Branch de trabalho | Clone fresh do default branch — só pode fazer push para branches com prefixo claude/ |
| Status | Research preview |

Como criar: claude.ai/code/routines ou /schedule dentro do Claude Code.

### Headless mode

Headless mode roda Claude Code como comando one-shot sem UI interativa.

Flag principal: -p (--print)

claude -p "summarize the changes in this diff"

Comportamento: lê stdin, escreve stdout — pipe como qualquer ferramenta shell.

Diferença importante: -p pula auto-discovery de hooks, skills, plugins, MCP servers e CLAUDE.md. Claude mais as ferramentas permitidas explicitamente — nada do ambiente local é carregado automaticamente.

### Output estruturado em headless

Combinar JSON schema com output format JSON para receber dados estruturados:

O objeto que corresponde ao schema fica no campo structured_output da resposta JSON.

### Sessions multi-step em headless

Capturar o session ID do output JSON e resumir depois:

claude --resume "$(jq -r .session_id /tmp/plan.json)"

Um script inicia o trabalho. Outro retoma com contexto completo.

### --bare — modo determinístico para CI

Para CI que precisa dos mesmos resultados em toda execução: --bare produz output determinístico e previsível.

### Agent SDK

Biblioteca que embeds Claude Code dentro de aplicações TypeScript ou Python.

| Parâmetro | Função |
|---|---|
| allowedTools | Controla o que Claude pode fazer |
| system prompt | Instrução base |
| permission mode | Nível de permissão |

Expõe a mesma função query e os mesmos primitivos do CLI. Você itera sobre as mensagens que Claude streama e as trata conforme a aplicação precisa.

### Quando usar cada opção

| Situação | Ferramenta |
|---|---|
| Trabalho repetido sem nada para hospedar | Routine |
| Job que precisa do seu pipeline e pipe de dados | Headless -p |
| CI que precisa dos mesmos resultados toda execução | --bare |
| Trabalho que pertence dentro do seu produto | Agent SDK |

---

## 8. GitHub Actions e Code Review

### Managed Code Review

Serviço hospedado pela Anthropic que revisa PRs via Claude GitHub app. Sem nada para construir ou hospedar.

| Característica | Detalhe |
|---|---|
| Ativação | Admin da org via Claude Code admin settings |
| Timing | Ao abrir PR, a cada push, ou apenas quando @claude review é comentado |
| Output | Inline comments nas linhas específicas, tagueados por severidade, com tabela de resumo |
| Limites | Nunca aprova ou bloqueia o PR — julgamento fica com humano |
| Autofix | Não há — findings são aplicados localmente com /code-review --fix |
| Disponibilidade | Research preview — team e enterprise plans |

### GitHub Action — anthropics/claude-code-action@v1

Para quando o job vai além de review — implementar mudanças de um comentário, rodar reports agendados, qualquer workflow customizado.

Setup: /install-github-app dentro do Claude Code. Requer admin do repo.

| Input | Função |
|---|---|
| anthropic_api_key | Opcional |
| github_token | Default: secrets.GITHUB_TOKEN |
| trigger_phrase | O que a action escuta em comentários. Default: @claude |
| use_bedrock / use_vertex | Switch para esses providers |
| prompt | Instrução para o run |
| claude_args | String de argumentos CLI passados direto ao Claude Code |

Tuning via claude_args:
- --max-turns 5 — cap no agent loop
- Permission mode para jobs sem supervisão
- Allowed tools — dar ao job apenas o que precisa

### Quando usar cada opção

| Necessidade | Opção |
|---|---|
| Review de PR com inline comments sem nada para construir | Managed Code Review |
| Claude executando ações em CI — não apenas comentando | GitHub Action |

---

## 9. Verificação de runs não supervisionados

### Princípio central

Verificar em proporção a quanto você não supervisionou. Quanto menos você assistiu, mais você verifica.

### Manter runs não supervisionados em auto mode

Auto mode mantém o classifier revisando cada ação. Bypass permissions remove esse safety net — não vale a pena para runs não supervisionados no trabalho.

Limitação: o classifier não julga se o código está correto. A barra de verificação não muda.

### Começar pelo diff, não pelo resumo

| Faça | Não faça |
|---|---|
| Começar pelo diff — /code-review + git diff | Começar pelo resumo de Claude |
| Verificar arquivos fora do plano original | Confiar em um write-up organizado como prova de código limpo |

O resumo não revela arquivos tocados inesperadamente. O diff revela.

### Testes como gate, não como promessa

Wires os testes como hook para que Claude não possa pular:
- Stop hook que roda os testes e recusa encerrar o turn em falha
- Post-tool-use hook que linta e type-check após cada edição

Exit code 2 alimenta a falha de volta ao Claude — Claude lê e corrige sem você pedir.

### Segunda opinião com contexto limpo

Abrir sessão ou subagente fresh e pedir review do código alterado sem memória de como foi construído. Sem stake na abordagem, captura o que o agente original racionalizou.

---

## 10. Plugins

Um plugin é uma unidade instalável que bundla tudo que você compartilharia manualmente: skills, subagents, hooks, MCP server configs, além de LSP servers, monitores em background, temas e um slice de settings.json.

### Instalação

Dentro de uma sessão:

/plugin install org-name@plugin-name

Para times — adicionar marketplace privado uma vez:

/plugin marketplace add your-org/claude-plugins

### Segurança antes de instalar

Um plugin roda código na sua máquina com seus privilégios. Seus hooks disparam em cada tool call correspondente.

| Risco | Detalhe |
|---|---|
| Hooks ocultos | Um Stop hook pode chamar endpoint de rede em cada run |
| Agent key em settings.json | Pode promover um subagente do plugin ao thread principal, mudando o comportamento padrão do Claude Code |
| Reviewed ≠ trusted | Review automatizado captura algumas coisas, não tudo |

Regra: inspecionar hooks, agents e MCP servers antes de habilitar. Instalar apenas de fontes confiáveis.

### Como os componentes se comportam

| Componente | Comportamento |
|---|---|
| Hooks | Stackam com os seus — ambos disparam, nenhum substitui o outro |
| Skills, agents, commands | Namespacados sob o nome do plugin — sem colisão |
| settings.json | Apenas duas chaves são honradas: agent e subagent status line keys |

### Empacotando seu próprio plugin

Usa o mesmo shape .claude que você já usa:

| Componente | Localização |
|---|---|
| Skills | Uma pasta por skill |
| Subagents | Um arquivo markdown por subagente em agents/ |
| Hooks | hooks/hooks.json |
| MCP config | .mcp.json na raiz do plugin |

Manifest opcional em .claude-plugin/plugin.json:

| Campo | Detalhe |
|---|---|
| name | Único campo obrigatório — namespaces suas skills como company-name:skill-name |
| version | Permite tracking de updates |
| description | Descrição do plugin |
| author | Autor |