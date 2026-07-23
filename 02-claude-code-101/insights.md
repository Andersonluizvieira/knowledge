`02-claude-code-101/insights.md`

```md
# insights.md — Claude Code 101

## 1. Mudanças de mentalidade

### A transição de chat para agente não é óbvia

Quem vem do Claude.ai tende a usar Claude Code como um chat melhorado —
faz uma pergunta, recebe uma resposta, aplica manualmente. Isso desperdiça
o principal diferencial do Claude Code: a capacidade de agir diretamente
no ambiente.

A mudança real é delegar execução, não apenas consulta. Claude Code não
é um assistente que sugere — é um agente que faz.

---

### Controle e autonomia não são opostos

A tendência inicial é escolher entre dois extremos: aprovar tudo
manualmente (lento) ou aceitar tudo automaticamente (arriscado).

O equilíbrio está em usar o modo correto para o momento:

| Momento | Modo recomendado |
|---|---|
| Implementação complexa desconhecida | Plan Mode |
| Tarefas repetitivas e bem definidas | Auto-accept |
| Mudanças críticas ou irreversíveis | Default (approval) |

Alternar entre modos conforme o contexto é uma habilidade — não uma
configuração única e permanente.

---

### Prompt vago não é prompt simples — é prompt caro

A intuição de que um prompt curto consome menos contexto está errada.

Um prompt vago força Claude a explorar o código por conta própria para
inferir o que você quer. Essa exploração consome muito mais contexto do
que as instruções adicionais que você economizou no prompt.

Prompts específicos são mais baratos em contexto e produzem resultados
melhores.

---

## 2. O que o curso não diz explicitamente

### CLAUDE.md é subestimado por quem começa

A maioria dos usuários novos ignora o CLAUDE.md ou cria um genérico
demais. O arquivo só se torna valioso quando reflete correções reais —
padrões que Claude errou e que você documentou para não precisar corrigir
de novo.

Começar sem CLAUDE.md e construí-lo a partir de correções reais é
contraintuitivo, mas produz um arquivo muito mais útil do que tentar
criar um completo do zero.

---

### O subagente revisor resolve um problema que não parece óbvio

Depois de uma sessão longa de desenvolvimento, o agente principal carrega
o viés de todas as decisões tomadas durante a sessão. Ele tende a
defender as escolhas que fez, mesmo quando há problemas.

Um subagente revisor começa sem esse viés. Ele vê o código como alguém
que não participou da implementação — e isso muda o que ele detecta.

Configurar o subagente revisor como read-only é crítico. Um revisor que
pode editar arquivos não é um revisor — é um segundo agente de
desenvolvimento.

---

### Hooks existem porque instruções não são garantias

Qualquer instrução dada ao Claude — seja no prompt, seja no CLAUDE.md —
é uma sugestão que Claude pode ou não seguir dependendo do contexto.

Hooks são a única forma de garantir que algo sempre aconteça.

Se formatação automática, bloqueio de comandos perigosos ou log de
auditoria são requisitos — não preferências — eles pertencem a um hook,
não a uma instrução.

---

### MCP tem custo de contexto que não aparece na interface

Servidores MCP adicionam definições de ferramentas ao contexto
permanentemente, mesmo quando não estão sendo usados ativamente.

Em projetos com muitos servidores configurados, esse overhead pode
consumir uma fração significativa da janela de contexto antes de qualquer
trabalho começar.

`/mcp` + `/context` juntos revelam esse custo. Vale verificar
regularmente em projetos com muitas integrações.

---

### O workflow Explore → Plan → Code → Commit parece lento e não é

A resistência natural é pular direto para o código. O Plan Mode parece
uma etapa extra desnecessária.

Na prática, o tempo gasto no Plan Mode é recuperado na fase de Code —
porque Claude já sabe o que fazer e por quê. Sem o plano, Claude explora
durante a execução, o que é mais lento, consome mais contexto e produz
resultados menos previsíveis.

---

## 3. O que funciona melhor do que parece

### Definir critérios de sucesso explícitos

Claude precisa saber o que "correto" significa para encerrar o loop com
confiança. Sem critérios explícitos, ele pode encerrar cedo demais ou
continuar além do necessário.

Incluir critérios de sucesso no prompt — especialmente para tarefas
complexas — reduz o número de iterações necessárias.

---

### Pedir ao Claude que salve correções no CLAUDE.md durante a sessão

Em vez de acumular correções mentalmente para atualizar o CLAUDE.md
depois, peça ao Claude para salvar a correção imediatamente:

```
Save this to CLAUDE.md: always use server actions instead of API routes.
```

Isso mantém o arquivo atualizado sem overhead adicional.

---

### Usar `--from-pr` para retomar contexto de PRs

Retomar trabalho em um PR sem `--from-pr` significa reexplicar todo o
contexto da implementação. Com `--from-pr`, Claude recupera o estado da
sessão vinculada ao PR automaticamente.

```bash
claude --from-pr <PR_NUMBER>
```

---

## 4. O que funciona pior do que parece

### Auto-accept sem critérios de sucesso definidos

Auto-accept acelera a execução, mas sem critérios claros de sucesso,
Claude pode completar tarefas de forma tecnicamente correta mas
funcionalmente inadequada — e você só descobre depois.

---

### CLAUDE.md genérico demais

Um CLAUDE.md com informações genéricas não ajuda. Claude já tenta seguir
boas práticas por padrão.

O valor do CLAUDE.md está em informações específicas do projeto que
Claude não conseguiria inferir sozinho:

| Tem valor | Não tem valor |
|---|---|
| `Use server actions instead of API routes` | `Write clean code` |
| `All API routes go in app/api/` | `Follow best practices` |
| `Use pnpm, not npm` | `Be consistent` |

---

### Muitos servidores MCP ativos simultaneamente

Cada servidor MCP ativo adiciona overhead de contexto. Em sessões longas
com muitos servidores, esse overhead se acumula e reduz o espaço
disponível para o trabalho real.

---

### Corrigir Claude sem explicar o erro

Dizer `"isso está errado, refaça"` sem especificar o que está errado
produz uma resposta diferente — não necessariamente correta.

Claude não tem acesso ao critério de correção que está na sua cabeça.
Sem esse critério explícito, a correção é uma tentativa no escuro.

---

## 5. Perguntas em aberto para módulos seguintes

**Sobre subagentes:**
- Como estruturar hierarquias de subagentes para projetos complexos?
- Qual o limite prático de subagentes paralelos antes de haver degradação?
- Como subagentes com memória persistente gerenciam conflitos de contexto?

→ `06-subagents`

**Sobre Skills:**
- Como Skills e MCP se complementam na prática?
- Quando criar uma Skill vs. configurar um servidor MCP?

→ `05-skills`

**Sobre MCP:**
- Como construir um servidor MCP customizado?
- Como gerenciar autenticação em servidores MCP remotos?
- Quais são os padrões de produção para MCP em times grandes?

→ `07-mcp` e `08-mcp-advanced`

**Sobre hooks:**
- É possível usar hooks para integrar com sistemas de CI/CD externos?
- Como testar hooks antes de aplicar em produção?
- Hooks podem ser condicionais baseados em variáveis de ambiente?
```
