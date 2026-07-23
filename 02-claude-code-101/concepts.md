# concepts.md — Claude Code 101

## 1. O que é Claude Code

Claude Code é um agente de codificação desenvolvido pela Anthropic.

Diferente de assistentes de chat, Claude Code tem acesso direto ao sistema
de arquivos, ao terminal e à base de código do projeto. Ele lê, edita e
executa — não apenas sugere.

---

### Claude Code vs. Claude

| | Claude (chat) | Claude Code |
|---|---|---|
| Acesso a arquivos | ❌ | ✅ |
| Execução de comandos | ❌ | ✅ |
| Acesso ao terminal | ❌ | ✅ |
| Busca na web | ❌ | ✅ |
| Memória entre sessões | ❌ nativa | ✅ via CLAUDE.md |
| Modo de operação | Pergunta → Resposta | Agentic loop |

---

### Onde está disponível

| Ambiente | Observação |
|---|---|
| Terminal | Funcionalidades mais recentes chegam aqui primeiro |
| Visual Studio Code | Extensão oficial da Anthropic |
| JetBrains IDEs | Plugin oficial |
| Claude Desktop | Boa para rodar em background |
| Web (claude.ai/code) | Restrito a repositórios GitHub |

---

## 2. O que Claude Code consegue fazer

| Capacidade | Descrição |
|---|---|
| Ler e entender o código | Explica features, rastreia bugs em toda a base |
| Editar arquivos | Refatora funções e atualiza todas as referências |
| Executar comandos | Roda builds, testes, instala pacotes |
| Buscar na web | Consulta documentação e referências externas |
| Usar ferramentas externas | Via MCP — bancos de dados, APIs, serviços |

---

## 3. O Agentic Loop

O agentic loop é o mecanismo central de funcionamento do Claude Code.

```
Prompt
  ↓
Coletar contexto
  ↓
Tomar ação
  ↓
Verificar resultado
  ↓
Objetivo atingido? → Sim → Aguarda próximo prompt
        ↓
       Não
        ↓
  Repetir loop
```

**Etapas:**

| Etapa | O que acontece |
|---|---|
| Prompt | Usuário envia uma instrução |
| Coletar contexto | Claude lê arquivos, executa buscas, analisa o código |
| Tomar ação | Claude edita arquivo, executa comando, instala pacote |
| Verificar resultado | Claude avalia se o objetivo foi atingido |
| Decisão | Se sim, encerra. Se não, repete o loop |

O usuário pode interromper, redirecionar ou adicionar contexto em qualquer
ponto do loop.

---

## 4. Contexto e Janela de Contexto

A janela de contexto é a memória de trabalho do Claude Code.

Tudo que Claude processa ocupa espaço nela: mensagens, conteúdo de
arquivos, resultados de comandos, definições de ferramentas.

### O que consome contexto

| Fonte | Impacto |
|---|---|
| Mensagens da conversa | Moderado |
| Conteúdo de arquivos lidos | Alto |
| Resultados de comandos | Alto |
| Definições de ferramentas MCP | Persistente — mesmo sem uso ativo |
| Execução de subagentes | Isolado — não afeta o contexto principal |

### O que acontece quando o contexto se esgota

Claude Code compacta automaticamente a conversa — resume informações
importantes e remove resultados de ferramentas desnecessários.

> Esse processo pode perder detalhes. O gerenciamento proativo é
> preferível à compactação automática.

### Comandos de gerenciamento de contexto

| Comando | Função |
|---|---|
| `/compact` | Compacta manualmente — mantém memória do trabalho |
| `/clear` | Limpa tudo — sessão completamente nova |
| `/context` | Exibe estado atual com breakdown visual |

---

## 5. Ferramentas (Tools)

Ferramentas são o que diferencia um agente de um assistente de chat.

Claude Code usa ferramentas para executar ações reais no ambiente — não
apenas gerar texto sobre elas.

| Ferramenta | Função |
|---|---|
| Leitura de arquivos | Ler e entender o código do projeto |
| Edição de arquivos | Modificar código em múltiplos arquivos |
| Execução de comandos | Rodar builds, testes, instalações |
| Busca na web | Consultar documentação e referências externas |
| Ferramentas MCP | Conectar a sistemas externos configurados |

Claude usa compreensão semântica para decidir quando chamar uma ferramenta
e como usar o resultado.

---

## 6. Permissões

Claude Code opera com diferentes níveis de permissão configuráveis.

| Modo | Comportamento |
|---|---|
| **Default** | Pede permissão antes de editar arquivos ou executar comandos |
| **Auto-accept** | Edições de arquivo são automáticas. Comandos ainda pedem aprovação |
| **Plan Mode** | Usa apenas ferramentas de leitura. Nenhuma ação é executada |

Alternar entre modos: `Shift + Tab`

> Conceder permissão irrestrita para execução de comandos aumenta o risco
> de erros difíceis de detectar antes de acontecerem.

---

## 7. CLAUDE.md

CLAUDE.md é um arquivo Markdown adicionado à raiz do projeto.

Claude Code lê esse arquivo automaticamente no início de cada sessão.
O conteúdo é anexado ao prompt — fornecendo contexto persistente sem
depender da memória da conversa.

### Hierarquia

| Nível | Localização | Escopo |
|---|---|---|
| Projeto | Raiz do repositório | Compartilhado com o time via controle de versão |
| Usuário | Pasta de configuração do sistema | Pessoal — aplica a todos os projetos |

### O que pertence ao CLAUDE.md

| Categoria | Exemplos |
|---|---|
| Stack e arquitetura | Framework, ORM, padrões de roteamento |
| Comandos do projeto | Dev server, testes, lint, build |
| Convenções de código | Indentação, exports, estrutura de diretórios |
| Decisões arquiteturais | Server actions vs. API routes, padrões de autenticação |
| Armadilhas conhecidas | Integrações críticas, comportamentos não óbvios |

→ Como construir e manter o CLAUDE.md está em `usage.md`.

---

## 8. Subagentes

Subagentes são instâncias secundárias do Claude Code com janela de
contexto própria e isolada.

### Como funcionam

```
Agente principal
      ↓
  Delega tarefa
      ↓
  Subagente (contexto isolado)
      ↓
  Executa — lê arquivos, faz buscas, analisa
      ↓
  Resume os resultados
      ↓
Agente principal recebe apenas o resumo
```

### Benefício principal

O processo de exploração — tool calls, leituras de arquivo, resultados
intermediários — acontece no contexto do subagente. O agente principal
recebe apenas o resumo final, mantendo seu contexto limpo.

### Definição

Subagentes são definidos em arquivos Markdown com frontmatter YAML.

→ Aprofundado em `06-subagents`.

---

## 9. Skills

Skills são instruções reutilizáveis que Claude carrega sob demanda.

### Skills vs. MCP — consumo de contexto

| | Skills | Servidores MCP |
|---|---|---|
| O que carrega no contexto | Nome e descrição | Todas as definições de ferramentas |
| Quando carrega o conteúdo completo | Sob demanda — quando Claude determina necessário | Sempre — mesmo sem uso ativo |
| Impacto no contexto | Baixo | Persistente |

→ Aprofundado em `05-skills`.

---

## 10. MCP — Model Context Protocol

MCP é um protocolo aberto que permite ao Claude Code conectar-se a
ferramentas e fontes de dados externas.

### Tipos de servidor

| Tipo | Descrição |
|---|---|
| HTTP | Serviços remotos hospedados pelo provedor |
| Stdio | Processos locais executados na máquina do usuário |

### Escopos de configuração

| Escopo | Disponibilidade |
|---|---|
| Local | Projeto atual, apenas o usuário |
| User | Todos os projetos do usuário |
| Project | Via `.mcp.json` no repositório — toda a equipe automaticamente |

### Limite de contexto

Se as ferramentas MCP ultrapassarem 10% da janela de contexto, Claude
Code ativa automaticamente o modo de busca de ferramentas sob demanda.

→ Aprofundado em `07-mcp` e `08-mcp-advanced`.

---

## 11. Hooks

Hooks são comandos executados em pontos específicos do ciclo de vida do
Claude Code.

### Característica principal

Hooks são **determinísticos** — sempre executam, independente do que
Claude decidir.

### Hooks vs. instruções

| | Instrução no CLAUDE.md | Hook |
|---|---|---|
| Execução garantida | ❌ Claude pode ignorar | ✅ Sempre executa |
| Configuração | Texto em Markdown | `settings.json` |
| Natureza | Sugestiva | Determinística |

### Eventos disponíveis

| Evento | Quando executa |
|---|---|
| `PreToolUse` | Antes de uma chamada de ferramenta |
| `PostToolUse` | Após uma chamada de ferramenta completar |
| `UserPromptSubmit` | Quando o usuário envia um prompt |
| `Stop` | Quando Claude termina de responder |
| `Notification` | Quando Claude envia uma notificação |

### Exit codes — PreToolUse

| Exit code | Comportamento |
|---|---|
| `0` | Prosseguir normalmente |
| `2` | Bloquear a ação — stderr enviado ao Claude como feedback |
| Outro | Erro não bloqueante — exibido ao usuário |

Hooks configurados em `.claude/settings.json` podem ser versionados no
repositório e compartilhados com toda a equipe.
```
