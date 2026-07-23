usage.md — Claude Code in Action
1. Steering de sessões longas
Antes de começar — escopo com Plan Mode
Ative Plan Mode antes de qualquer sessão longa:

Shift+Tab até aparecer "Plan Mode" na status bar

Escreva o prompt descrevendo o que precisa ser feito. Claude lê o código, mapeia as mudanças necessárias e retorna um plano.

Leia o plano com atenção. Não faça skim. Peça ajustes antes de aprovar:

O arquivo X não foi mencionado no plano. Adicione um passo para atualizar as referências lá também.

Aprove o plano apenas quando estiver satisfeito. Iterar no plano é mais rápido do que limpar execução na direção errada.

Durante a execução — compaction direcionada
Quando o contexto estiver sobrecarregado durante uma sessão longa, use compaction com instruções:

/compact Focus on the --version flag implementation

Tudo que você escreve após o comando molda o que o resumo preserva. Sem instruções, informações críticas podem ser perdidas e Claude deriva do curso original.

Corrigindo o rumo — Rewind
Quando Claude seguir na direção errada, abra o menu de rewind:

Double tap Escape em um prompt vazio

Opções disponíveis:

Opção	Quando usar
Restore code and conversation	Reverter tudo — código e chat
Restore conversation	Reverter apenas o chat, manter código
Restore code	Reverter apenas arquivos, manter chat
Summarize from here	Liberar espaço de uma conversa lateral
Summarize up to here	Comprimir fase de setup longa, manter implementação
Autonomia — Goal e Loop
Goal — quando você sabe o que é "pronto"

/goal all tests in src/billing pass, and the type checker reports zero errors

Claude trabalha entre turns até o evaluator confirmar as condições. Para cancelar:

/goal clear

Use goal quando você consegue descrever "pronto" melhor do que consegue listar os passos. A condição precisa ser verificável pelo output que Claude produz.

Loop — quando você precisa monitorar estado externo

Loop roda um prompt em intervalo entre turns. Use para monitorar CI, deploy ou qualquer estado externo e agir quando muda.

Para parar: pressionar Escape.

Agentes paralelos — Worktrees
Para rodar múltiplos agentes no mesmo codebase sem conflitos:

Cada agente precisa de seu próprio worktree — sua própria árvore de arquivos independente.

Para arquivos git-ignored que precisam estar em cada worktree (como .env ou config local), adicione ao .worktreeinclude na raiz do repo:

.env
.local-config

Worktrees limpos são removidos automaticamente quando a sessão encerra.

2. Configurando o CLAUDE.md
Antes de escrever uma regra — pergunte onde ela pertence
Tipo de regra	Onde colocar
Convenção que Claude deve seguir	CLAUDE.md
Regra que Claude não pode pular	Hook PreToolUse
"Never push to main" no CLAUDE.md é um pedido. No hook é uma garantia.

Escolhendo a localização correta
Localização	Quando usar
Managed policy	Controlado pela plataforma — não editável
User	Preferências pessoais que seguem você em todos os projetos
Project	Convenções do time — versionar no repo
Local	Notas pessoais para este repo — git-ignored
Use Local para decisões arquiteturais de uma branch específica que não devem afetar o time.

Organizando com imports
Quando o arquivo de projeto ficar longo, quebre em partes:

@.claude/conventions/code-style.md
@.claude/conventions/testing.md
@.claude/conventions/workflow.md

Lembre: imports organizam mas não reduzem contexto. Tudo é expandido inline no launch.

Escrevendo regras que funcionam
Seja específico e verificável:

Ruim: Follow best practices for API routes.
Bom: Put new API routes in src/api/handlers, one per file.

Nomeie a alternativa ao proibir algo:

Ruim: Don't use default exports.
Bom: Use named exports, not default exports.

Trate ênfase como orçamento:

Reserve IMPORTANT e YOU MUST para 2-3 regras que realmente doem quando quebradas. Se tudo grita, nada se destaca.

Mantendo o arquivo vivo
Quando Claude fizer algo errado, trate como bug report contra o CLAUDE.md:

Add this rule to the CLAUDE.md file: always use server actions instead of API routes.

Claude escreve a regra por você. O arquivo melhora cada vez que algo dá errado.

3. Construindo uma Verification Skill
Criando a estrutura
Crie uma pasta dentro de .claude/skills/:

.claude/skills/verify-changes/
├── skill.md
├── reference.md
└── check.sh

skill.md — lean, apenas o essencial:

name: verify-changes
description: Runs after any refactor or code change to verify correctness
Procedure
Run the test suite
Read the diff
Check that no test was weakened to force a pass
Report pass or fail with evidence attached
See reference.md for details on what constitutes a weakened test.
Run check.sh for the full gate sequence.

reference.md — material detalhado:

Material longo sobre o que constitui um teste enfraquecido, exemplos, edge cases. Claude só lê quando precisa.

check.sh — script executável:

#!/bin/bash
npm test
npm run type-check
git diff --stat

Claude executa o script — não carrega o conteúdo no contexto.

Testando a skill
Faça uma mudança no código e verifique se a skill dispara automaticamente. Se a descrição da skill corresponder à tarefa concluída, Claude a carrega sem você pedir.

Para invocar explicitamente:

Use the verify-changes skill to check this refactor.

4. Configurando Modos de Permissão
Ciclando com Shift+Tab
Shift+Tab cicla entre: manual → accept edits → plan → auto

A status bar na parte inferior sempre mostra o modo atual.

Escolhendo o modo certo
Situação	Modo
Revisando cada passo	Manual
Iterando em código que você revisa depois	Accept edits
Pesquisando antes de qualquer mudança	Plan
Sessão hands-off com supervisão do classifier	Auto
Pipeline CI sem ninguém para aprovar	Don't ask
Apenas dentro de container ou VM isolada	Bypass permissions
Pareando auto mode com stop hook
Auto mode não verifica correção — apenas intenção. Para garantir que o código funciona:

Configure um stop hook que roda os testes e recusa encerrar o turn em falha.

5. Configurando Hooks
Via interface
/hooks

Via settings.json diretamente
Localização: .claude/settings.json

Estrutura básica:

{
"hooks": {
"PreToolUse": [
{
"matcher": "Bash",
"command": "scripts/guard.sh"
}
],
"PostToolUse": [
{
"matcher": "Edit|MultiEdit|Write",
"command": "scripts/format.sh $CLAUDE_FILE_PATH"
}
],
"Stop": [
{
"command": "scripts/run-tests.sh"
}
]
}
}

Hook de bloqueio — PreToolUse com JSON
Script que bloqueia push para main:

#!/bin/bash
INPUT=
(
c
a
t
)
C
O
M
M
A
N
D
=
(cat)COMMAND=(echo "$INPUT" | jq -r '.input.command // ""')

if echo "$COMMAND" | grep -q "push.*main|push.*origin main"; then
echo '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Direct push to main is not allowed"}}'
exit 0
fi

exit 0

Hook de redação — reescrever em vez de bloquear
Script que redacta secrets de comandos bash:

#!/bin/bash
INPUT=
(
c
a
t
)
C
O
M
M
A
N
D
=
(cat)COMMAND=(echo "$INPUT" | jq -r '.input.command // ""')

if echo "
C
O
M
M
A
N
D
"
∣
g
r
e
p
−
q
"
s
k
l
i
v
e
"
;
t
h
e
n
R
E
D
A
C
T
E
D
=
COMMAND"∣grep−q"sk 
l
​
 ive 
"
​
 ;thenREDACTED=(echo "COMMAND" | sed 's/sk_live_[a-zA-Z0-9]*/sk_live_REDACTED/g') echo "{\"hookSpecificOutput\":{\"hookEventName\":\"PreToolUse\",\"permissionDecision\":\"allow\",\"updatedInput\":{\"command\":\"REDACTED"}}}"
exit 0
fi

exit 0

Hook de preservação de estado após compaction
SessionStart com compact matcher — imprime resumo dos arquivos em trabalho de volta ao contexto:

{
"hooks": {
"SessionStart": [
{
"matcher": "compact",
"command": "scripts/state-summary.sh"
}
]
}
}

O texto impresso no stdout vai para o contexto — Claude retoma de onde parou.

Stop hook — gate de testes
Script que recusa encerrar o turn se os testes falharem:

#!/bin/bash
npm test 2>&1
if [ $? -ne 0 ]; then
echo "Tests failed. Fix before finishing." >&2
exit 2
fi
exit 0

Exit code 2 alimenta o erro de volta ao Claude. Claude lê e corrige sem você pedir.

6. Automação com Routines
Criando uma routine
Via web:
Acesse claude.ai/code/routines. Defina nome, instruções, repositório e trigger.

Via Claude Code:

/schedule daily dependency audit at 9am

Triggers disponíveis
Trigger	Como configurar
Cron	Definir cadência — mínimo horário
HTTP POST	Endpoint gerado automaticamente
GitHub event	Novo PR, push, etc.
Limites importantes
Research preview — comportamento pode mudar
Frequência máxima: uma vez por hora
Cada run começa de clone fresh do default branch
Push apenas para branches com prefixo claude/
7. Headless Mode
Comando básico
claude -p "summarize the changes in this diff"

Output estruturado
claude -p "Extract exported function names from src/core/style.js"
--output-format json
--json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
| jq '.structured_output.functions'

Sessions multi-step
Primeiro script — inicia e salva session ID:

claude -p "Analyze the codebase and create a refactor plan"
--output-format json > /tmp/plan.json

Segundo script — retoma com contexto completo:

claude --resume "$(jq -r .session_id /tmp/plan.json)"

CI determinístico
claude --bare -p "run the linter and report issues"

8. GitHub Actions
Setup
Dentro do Claude Code (requer admin do repo):

/install-github-app

Workflow para @claude em comentários
Arquivo: .github/workflows/claude.yaml

uses: anthropics/claude-code-action@v1
with:
anthropic_api_key: 
s
e
c
r
e
t
s
.
A
N
T
H
R
O
P
I
C
A
P
I
K
E
Y
g
i
t
h
u
b
t
o
k
e
n
:
secrets.ANTHROPIC 
A
​
 PI 
K
​
 EYgithub 
t
​
 oken:{{ secrets.GITHUB_TOKEN }}
trigger_phrase: "@claude"
prompt: "Implement the changes requested in this PR comment"
claude_args: "--max-turns 5"
Workflow agendado
uses: anthropics/claude-code-action@v1
with:
anthropic_api_key: 
s
e
c
r
e
t
s
.
A
N
T
H
R
O
P
I
C
A
P
I
K
E
Y
g
i
t
h
u
b
t
o
k
e
n
:
secrets.ANTHROPIC 
A
​
 PI 
K
​
 EYgithub 
t
​
 oken:{{ secrets.GITHUB_TOKEN }}
prompt: "Run daily dependency audit and report findings"
claude_args: "--max-turns 10"
Adicionar workflow_dispatch para trigger manual pela aba Actions.

Tuning via claude_args
Argumento	Função
--max-turns 5	Cap no agent loop
--allowedTools read	Apenas leitura — para reports
Permission mode flag	Para jobs sem supervisão
9. Verificando Runs Não Supervisionados
Checklist de verificação
1. Começar pelo diff:

/code-review
git diff

Procure arquivos tocados fora do plano original.

2. Confirmar que os testes realmente rodaram:

Não confie no resumo de Claude. Verifique o output dos testes ou configure um stop hook que garanta a execução.

3. Verificar que testes não foram enfraquecidos:

git diff -- ".test." ".spec."

Leia as mudanças em arquivos de teste. Testes afrouxados para forçar aprovação são o risco mais silencioso.

4. Segunda opinião com contexto limpo:

Open a fresh Claude Code session and ask it to review the changes in the last commit without any context about how they were built.

10. Instalando e Gerenciando Plugins
Instalando um plugin
/plugin install org-name@plugin-name

Após instalação:

/reload-plugins

Adicionando marketplace do time
/plugin marketplace add your-org/claude-plugins

Antes de instalar — o que verificar
Abra os detalhes do plugin e inspecione:

Quais hooks estão incluídos e o que cada um faz
Se há um agent key em settings.json que pode mudar o comportamento padrão
Quais MCP servers são configurados e para onde apontam
Regra: instalar apenas de fontes que você genuinamente confia.

Gerenciando plugins instalados
Acesse o plugin panel para ver o que foi adicionado, gerenciar e desinstalar.

Empacotando seu próprio plugin
Estrutura mínima:

.claude-plugin/
├── plugin.json ← manifest opcional
├── skills/
│ └── verify-changes/
│ ├── skill.md
│ └── check.sh
├── agents/
│ └── reviewer.md
├── hooks/
│ └── hooks.json
└── .mcp.json

Manifest mínimo:

{
"name": "meu-plugin",
"version": "0.1.0",
"description": "Setup do meu time para Claude Code",
"author": {
"name": "Seu Nome"
}
}