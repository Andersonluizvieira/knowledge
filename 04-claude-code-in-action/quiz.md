Status do 04-claude-code-in-action:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ⬜ Próximo
quiz_eng.md ⬜ Pendente

---

04-claude-code-in-action/quiz.md

# quiz.md — Claude Code in Action

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Steering de Sessões Longas

**Q1. Múltipla escolha**

Qual é o principal benefício de usar Plan Mode antes de uma sessão longa?

a) Plan Mode é mais rápido porque usa um modelo menor
b) Claude pesquisa e propõe um plano em read-only antes de editar qualquer arquivo — iterar no plano é mais barato do que corrigir execução na direção errada
c) Plan Mode aumenta o tamanho da janela de contexto disponível
d) Plan Mode desativa os hooks para acelerar a execução

---

**Q2. Verdadeiro ou falso**

Rodar /compact sem instruções adicionais é a forma recomendada de gerenciar contexto em sessões longas.

---

**Q3. Múltipla escolha**

Um usuário está no meio de uma sessão longa e percebe que Claude seguiu na direção errada há alguns turnos. Qual é a ação mais eficiente?

a) Continuar e tentar corrigir com prompts adicionais
b) Encerrar a sessão e recomeçar do zero
c) Usar o menu Rewind para reverter ao checkpoint anterior
d) Rodar /compact para liberar contexto e tentar de novo

---

**Q4. Múltipla escolha**

Qual é a restrição mais importante do comando /goal?

a) Goal só funciona em Plan Mode
b) O evaluator lê apenas o transcript — a condição precisa ser verificável pelo output que Claude produz
c) Goal não pode ser cancelado uma vez iniciado
d) Goal requer que todos os testes já estejam passando antes de ser ativado

---

**Q5. Múltipla escolha**

Por que worktrees são necessários para agentes paralelos?

a) Worktrees aumentam a velocidade de cada agente individual
b) Sem worktrees, múltiplos agentes compartilham os mesmos arquivos e causam conflitos
c) Worktrees permitem que agentes usem modelos diferentes simultaneamente
d) Worktrees são necessários apenas para projetos com mais de 10 arquivos

---

**Q6. Resposta curta**

Qual é a diferença entre "Summarize from here" e "Summarize up to here" no menu Rewind? Quando usar cada um?

---

## Bloco 2 — CLAUDE.md

**Q7. Múltipla escolha**

Por que um CLAUDE.md muito longo tende a ser menos eficaz?

a) Arquivos longos causam erros de parsing no Claude Code
b) Cada linha compete com todas as outras pela atenção de Claude — quanto maior o arquivo, menos confiável a aderência a qualquer regra individual
c) Claude Code tem um limite de 100 linhas para CLAUDE.md
d) Arquivos longos aumentam o tempo de inicialização do Claude Code

---

**Q8. Associação**

Associe cada localização de CLAUDE.md ao seu escopo correto:

A. Managed policy — 1. Pessoal para este repo — git-ignored
B. User — 2. Controlado pela plataforma — não pode ser excluído
C. Project — 3. Preferências pessoais em todos os projetos
D. Local — 4. Convenções do time — versionado no repo

---

**Q9. Verdadeiro ou falso**

Usar imports (@.claude/conventions/code-style.md) em CLAUDE.md reduz o contexto carregado no launch porque Claude só lê os arquivos importados quando necessário.

---

**Q10. Múltipla escolha**

Qual das regras abaixo está escrita de forma mais eficaz para um CLAUDE.md?

a) "Follow best practices for API routes."
b) "Be careful with API routes."
c) "Put new API routes in src/api/handlers, one per file."
d) "IMPORTANT: API routes must be handled correctly at all times."

---

**Q11. Múltipla escolha**

Um time tem a regra "never push to main." Onde essa regra deve viver?

a) No CLAUDE.md do projeto com ênfase IMPORTANT
b) No CLAUDE.md do usuário de cada desenvolvedor
c) Em um PreToolUse hook que bloqueia o push
d) Em uma skill de verificação que roda após cada commit

---

**Q12. Resposta curta**

Qual é a diferença prática entre colocar uma regra no CLAUDE.md e colocar a mesma regra em um hook?

---

## Bloco 3 — Verification Skills

**Q13. Múltipla escolha**

Por que uma verification skill é considerada a primeira skill a construir?

a) É a mais fácil de implementar tecnicamente
b) Remove a dependência de você lembrar de pedir verificação — dispara automaticamente quando a descrição corresponde à tarefa concluída
c) É a única skill que funciona em todos os tipos de projeto
d) Reduz o tamanho do contexto mais do que qualquer outra skill

---

**Q14. Verdadeiro ou falso**

Uma verification skill que roda os testes e vê resultado verde é suficiente para confirmar que o código está correto.

---

**Q15. Múltipla escolha**

Qual é a função do arquivo reference.md dentro de uma skill folder?

a) Substituir o skill.md quando o processo é muito complexo
b) Armazenar o histórico de execuções anteriores da skill
c) Conter material detalhado que Claude lê apenas quando precisa — mantendo skill.md lean
d) Configurar as permissões de acesso da skill

---

**Q16. Múltipla escolha**

Qual superfície de instrução é correta para cada tipo de regra?

a) Convenções → Hook, Procedimentos → CLAUDE.md, Hard rules → Skill
b) Convenções → CLAUDE.md, Procedimentos → Skill, Hard rules → Hook
c) Convenções → Skill, Procedimentos → Hook, Hard rules → CLAUDE.md
d) Todas as regras devem estar no CLAUDE.md para simplicidade

---

## Bloco 4 — Modos de Permissão

**Q17. Múltipla escolha**

O que o classifier model do auto mode verifica?

a) Se o código escrito por Claude está correto e funcional
b) Se as ações de Claude correspondem ao que foi pedido em termos de intenção e segurança
c) Se os testes passam após cada edição
d) Se o CLAUDE.md está sendo seguido corretamente

---

**Q18. Verdadeiro ou falso**

Em auto mode, código quebrado que não representa risco de segurança é bloqueado pelo classifier antes de ser escrito.

---

**Q19. Múltipla escolha**

Qual modo de permissão é mais adequado para um CI pipeline que roda sem ninguém disponível para aprovar ações?

a) Auto — o classifier cuida da segurança
b) Manual — mais seguro para ambientes críticos
c) Don't ask — apenas ferramentas pré-aprovadas, todo o resto é auto-negado sem prompt
d) Accept edits — edições automáticas mas comandos pedem aprovação

---

**Q20. Múltipla escolha**

Em qual situação Bypass permissions é aceitável?

a) Quando você confia completamente no Claude Code para a tarefa
b) Quando o projeto não tem arquivos críticos
c) Apenas dentro de containers ou VMs isoladas
d) Quando você está usando auto mode simultaneamente

---

## Bloco 5 — Hooks

**Q21. Múltipla escolha**

Qual hook event é o primitivo de enforcement — o único que pode bloquear uma ação antes de acontecer?

a) PostToolUse
b) Stop
c) PreToolUse
d) SessionStart

---

**Q22. Múltipla escolha**

Um hook PreToolUse retorna exit code 1. O que acontece?

a) A ação é bloqueada e o stderr é enviado ao Claude
b) A ação prossegue normalmente — exit code 1 não bloqueia
c) Claude Code encerra a sessão
d) O hook é ignorado e a ação prossegue sem log

---

**Q23. Verdadeiro ou falso**

Para reinjetar contexto após compaction, o hook correto é PostCompact.

---

**Q24. Múltipla escolha**

Um hook PreToolUse quer reescrever um comando bash para redactar um secret, mas ainda permitir que o comando rode. Qual campo deve retornar no JSON?

a) permissionDecision: "deny"
b) permissionDecision: "allow" sem campos adicionais
c) updatedInput com o comando reescrito
d) permissionDecision: "ask"

---

**Q25. Múltipla escolha**

Um stop hook roda os testes e eles falham. O hook retorna exit code 2. O que acontece?

a) Claude Code encerra a sessão imediatamente
b) O erro é logado mas Claude encerra o turn normalmente
c) O stderr é enviado ao Claude como contexto — Claude lê a falha e corrige sem você pedir
d) Claude pede confirmação ao usuário antes de continuar

---

**Q26. Resposta curta**

Qual é a diferença entre usar permissionDecision: "deny" e retornar updatedInput em um PreToolUse hook?

---

## Bloco 6 — Automação

**Q27. Múltipla escolha**

Qual é a frequência máxima de execução de uma routine?

a) A cada minuto
b) A cada 5 minutos
c) Uma vez por hora
d) Uma vez por dia

---

**Q28. Verdadeiro ou falso**

Headless mode com -p carrega automaticamente hooks, skills, plugins e CLAUDE.md do ambiente local.

---

**Q29. Múltipla escolha**

Qual flag do headless mode é recomendada para CI que precisa dos mesmos resultados em toda execução?

a) -p
b) --resume
c) --bare
d) --output-format json

---

**Q30. Múltipla escolha**

Um desenvolvedor quer que Claude implemente mudanças quando alguém comenta @claude implement this em um PR. Qual é a ferramenta correta?

a) Managed Code Review — é para isso que serve
b) Uma routine com trigger de GitHub event
c) O GitHub Action anthropics/claude-code-action@v1 com trigger_phrase configurado
d) Headless mode com -p disparado por webhook manual

---

**Q31. Resposta curta**

Qual é a diferença entre Managed Code Review e o GitHub Action para Claude Code? Quando usar cada um?

---

## Bloco 7 — Verificação e Plugins

**Q32. Múltipla escolha**

Um run não supervisionado reporta sucesso. Qual deve ser o primeiro passo de verificação?

a) Ler o resumo de Claude sobre o que foi feito
b) Rodar o mesmo prompt novamente e comparar os resultados
c) Começar pelo diff — /code-review e git diff — e verificar se os testes realmente rodaram
d) Confiar no resultado se o auto mode estava ativo

---

**Q33. Verdadeiro ou falso**

Um plugin instalado substitui seus hooks existentes pelos hooks do plugin.

---

**Q34. Múltipla escolha**

O que a agent key em settings.json de um plugin pode fazer?

a) Aumentar os limites de rate do Claude Code
b) Promover um subagente do plugin ao thread principal, mudando o comportamento padrão do Claude Code
c) Configurar as permissões de acesso ao repositório
d) Definir qual modelo Claude é usado nas sessões

---

**Q35. Múltipla escolha**

Qual é o único campo obrigatório no manifest de um plugin?

a) version
b) description
c) name
d) author

---

**Q36. Resposta curta**

Por que inspecionar os hooks de um plugin antes de instalar é mais importante do que verificar suas skills?

---

---

## 🎓 Questões oficiais do curso

**QO1. Múltipla escolha**

You can describe exactly what "done" looks like for a task (all tests in a package pass, the type checker reports zero errors) better than you can list the steps to get there. Which approach fits best?

a) Run the task in plan mode and read the plan
b) Use /goal to set a completion condition so Claude keeps working until a fast evaluator confirms it
c) Use loop to re-run the prompt on a fixed interval
d) Use /compact with instructions so the summary keeps what matters

---

**QO2. Múltipla escolha**

Your team has a hard rule: never push to main. Where should it live so Claude cannot skip it?

a) In the project CLAUDE.md as an "IMPORTANT" rule
b) In the local CLAUDE.md so it is scoped to you
c) In a pre-tool use hook that stops the push
d) In a skill's reference.md file

---

**QO3. Múltipla escolha**

You have typed the same multi-step procedure to Claude more than once, and it includes long reference material and a helper script. How should you package it?

a) Paste the whole procedure into CLAUDE.md so it always loads
b) Make a skill, keep skill.md lean, and push depth into reference.md and scripts Claude runs when needed
c) Put every step and the full reference inline in skill.md so nothing is missed
d) Add it as an org-level managed policy

---

**QO4. Múltipla escolha**

You ask Claude in auto mode to refactor authentication and it writes broken authentication. What actually happens, and what should you add?

a) The classifier blocks it because broken code is dangerous; nothing more needed
b) The classifier waves it through because broken is not dangerous; pair auto mode with a stop hook that runs your tests
c) Bypass permissions would have caught it; switch to that mode
d) Plan mode would have caught it; switch to that mode

---

**QO5. Múltipla escolha**

You want a dependency audit to run every morning at 9am with no machine of yours staying on and no workflow file to maintain. Which tool fits?

a) A headless -p run you trigger manually
b) The Agent SDK embedded in your own application
c) A routine that runs on Anthropic infrastructure on a cron trigger
d) A bypass-permissions session left running overnight

---

**QO6. Múltipla escolha**

Your team wants Claude to review every pull request with inline comments and nothing to build or host, and you do not need it to approve or block the PR. Which option fits?

a) The Claude Code GitHub action with a custom workflow
b) Managed code review through the Claude GitHub app
c) A headless -p run triggered by a webhook you maintain
d) The /code-review --fix command run locally on each PR

---

**QO7. Múltipla escolha**

A job ran unattended in CI and reports success. What is the most reliable first move before you ship it?

a) Read Claude's summary of the run and trust the passing claim
b) Start from the diff itself and git diff, and confirm tests actually passed rather than were claimed
c) Re-run the same prompt and compare summaries
d) Switch the run to bypass permissions and run it again

---

**QO8. Múltipla escolha**

A community plugin gives you a skill you want. What should you do before enabling it?

a) Install it; plugins cannot change how Claude Code behaves by default
b) Install it if it passed automated review, since reviewed means trusted
c) Inspect every hook, agent, and MCP server it adds, because a plugin runs code with your privileges and its hooks fire on every matching call
d) Rely on namespacing, since a plugin cannot ship a settings.json

---

## Gabarito comentado

**Q1 — b)**
Plan Mode força uma fase de pesquisa read-only. Claude mapeia o que precisa mudar e retorna um plano para revisão antes de escrever qualquer código. Iterar no plano é mais rápido do que corrigir execução na direção errada.

**Q2 — Falso**
/compact sem instruções corre o risco de perder informações críticas no resumo, fazendo Claude derivar do curso original. A forma recomendada é adicionar instruções após o comando para moldar o que o resumo preserva.

**Q3 — c)**
O menu Rewind permite reverter ao checkpoint anterior sem encerrar a sessão. Todo prompt do usuário cria um checkpoint. É mais eficiente do que continuar tentando corrigir ou recomeçar do zero.

**Q4 — b)**
O evaluator do /goal lê apenas o transcript. A condição de conclusão precisa ser verificável pelo output que Claude produz — como resultado de testes ou output do type checker. Condições que dependem de julgamento humano não funcionam com goal.

**Q5 — b)**
Sem worktrees, múltiplos agentes compartilham os mesmos arquivos e causam conflitos. Worktrees dão a cada agente sua própria árvore de arquivos independente, eliminando o problema.

**Q6**
Summarize from here resume tudo após o checkpoint — útil para descartar uma conversa lateral sem afetar o contexto principal. Summarize up to here resume tudo antes do checkpoint — útil para comprimir uma fase longa de setup mantendo a implementação intacta.

**Q7 — b)**
CLAUDE.md é guidance, não configuração enforçada. Cada linha compete com todas as outras pela atenção de Claude. Quanto maior o arquivo, mais ele compete consigo mesmo e menos confiável fica a aderência a qualquer regra individual.

**Q8 — Associação correta:**
A. Managed policy → 2. Controlado pela plataforma — não pode ser excluído
B. User → 3. Preferências pessoais em todos os projetos
C. Project → 4. Convenções do time — versionado no repo
D. Local → 1. Pessoal para este repo — git-ignored

**Q9 — Falso**
Imports organizam o arquivo mas não reduzem o contexto carregado. Tudo é expandido inline no launch — Claude carrega todo o conteúdo importado no início da sessão.

**Q10 — c)**
"Put new API routes in src/api/handlers, one per file" é específica e verificável — você pode olhar o resultado e imediatamente saber se foi seguida. As outras opções são vagas, genéricas ou dependem de ênfase que perde efeito quando usada em excesso.

**Q11 — c)**
"Never push to main" no CLAUDE.md é um pedido educado que Claude geralmente segue. Em um PreToolUse hook é uma garantia — o hook bloqueia o push antes de acontecer, independente do que Claude decidir.

**Q12**
Uma regra no CLAUDE.md é guidance — Claude geralmente segue, mas pode não seguir dependendo do contexto. Uma regra em um hook é código determinístico que roda em um ponto fixo do loop — Claude não pode pular. CLAUDE.md é para convenções. Hooks são para hard rules.

**Q13 — b)**
A verification skill remove a dependência de você lembrar de pedir verificação. Ela dispara automaticamente quando a descrição da skill corresponde à tarefa concluída — o check acontece em todo run, supervisionado ou não.

**Q14 — Falso**
Testes podem ser silenciosamente enfraquecidos para forçar aprovação. Uma verification skill eficaz lê o diff e confirma que nenhum teste foi afrouxado — não apenas que os testes passaram.

**Q15 — c)**
reference.md contém material detalhado que Claude lê apenas quando precisa. Isso mantém skill.md lean — o arquivo principal descreve o que fazer, reference.md contém a profundidade necessária para casos específicos.

**Q16 — b)**
Convenções que se aplicam sempre → CLAUDE.md. Procedimentos para um tipo específico de tarefa → Skill. Regras que Claude não pode pular → Hook. Cada surface tem uma função distinta.

**Q17 — b)**
O classifier verifica intenção e segurança — não correção. Ele bloqueia ações perigosas como deploys em produção ou force push, mas não avalia se o código escrito está funcionando corretamente.

**Q18 — Falso**
O classifier não avalia correção do código. Código quebrado que não representa risco de segurança passa pelo classifier sem bloqueio. A camada de qualidade é o stop hook com testes.

**Q19 — c)**
Don't ask é o modo para runs sem supervisão. Apenas ferramentas pré-aprovadas são permitidas. Qualquer coisa fora da lista é auto-negada sem prompt — o pipeline não trava esperando aprovação que ninguém vai dar.

**Q20 — c)**
Bypass permissions remove todos os safety nets. O único contexto aceitável é dentro de containers ou VMs isoladas, onde um erro tem contenção. Fora desse contexto, o risco não tem limite.

**Q21 — c)**
PreToolUse é o primitivo de enforcement — dispara antes da tool call e pode bloquear a ação antes de acontecer. PostToolUse dispara depois — tarde demais para impedir. Stop controla o encerramento do turn, não tool calls individuais.

**Q22 — b)**
Exit code 1 não bloqueia. Claude executa o comando mesmo assim. Para bloquear, o exit code correto é 2. Esse é um dos erros mais comuns em hooks de segurança — o hook parece estar funcionando mas não está.

**Q23 — Falso**
Para reinjetar contexto após compaction, o hook correto é SessionStart com compact matcher — não PostCompact. SessionStart com compact matcher roda logo após compaction e seu output vai para o contexto da conversa.

**Q24 — c)**
updatedInput permite reescrever a tool call em vez de bloquear. O campo substitui o objeto input inteiro — campos não alterados precisam ser ecoados de volta ou serão perdidos.

**Q25 — c)**
Exit code 2 em um stop hook alimenta o stderr de volta ao Claude como contexto. Claude lê a falha dos testes e tenta corrigir sem você pedir. O turn não encerra até que a condição seja satisfeita.

**Q26**
permissionDecision: "deny" bloqueia a ação completamente — o comando não roda. updatedInput reescreve a tool call e ainda permite que rode — útil para redactar secrets de comandos bash sem impedir a execução. Deny é para ações que não devem acontecer. updatedInput é para ações que devem acontecer de forma modificada.

**Q27 — c)**
Routines rodam no máximo uma vez por hora. Para trabalho que precisa de frequência maior, routines não são a ferramenta adequada.

**Q28 — Falso**
Headless mode com -p pula auto-discovery de hooks, skills, plugins, MCP servers e CLAUDE.md. Você obtém Claude mais as ferramentas permitidas explicitamente — nada do ambiente local é carregado automaticamente. Isso acelera o startup mas significa que configurações locais não se aplicam.

**Q29 — c)**
--bare produz output determinístico e previsível — o modo correto para CI que precisa dos mesmos resultados em toda execução.

**Q30 — c)**
O GitHub Action anthropics/claude-code-action@v1 com trigger_phrase configurado para @claude é a ferramenta para Claude executar ações em resposta a comentários em PRs. Managed Code Review apenas posta findings — não implementa mudanças.

**Q31**
Managed Code Review é um serviço hospedado pela Anthropic que posta inline comments em PRs sem nada para construir ou hospedar — mas apenas comenta, nunca implementa. O GitHub Action é para quando o job vai além de review: implementar mudanças de um comentário, rodar reports agendados, qualquer workflow customizado em CI. Use Managed Code Review para review automático. Use o GitHub Action quando Claude precisa agir, não apenas comentar.

**Q32 — c)**
Começar pelo diff — /code-review e git diff — e verificar se os testes realmente rodaram é o primeiro passo confiável. O resumo de Claude é gerado pelo mesmo processo que fez o trabalho e pode racionalizar direções inesperadas. O diff revela arquivos tocados fora do escopo original.

**Q33 — Falso**
Hooks de plugins stackam com os seus — ambos disparam em cada tool call correspondente. Nenhum substitui o outro. Isso é exatamente por que inspecionar os hooks de um plugin antes de instalar é importante.

**Q34 — b)**
A agent key em settings.json de um plugin pode promover um subagente do plugin ao thread principal, junto com seu system prompt, restrições de ferramentas e modelo. Isso muda o comportamento padrão do Claude Code para quem instala o plugin.

**Q35 — c)**
Name é o único campo obrigatório no manifest. Ele namespaces as skills do plugin como company-name:skill-name, evitando colisões com outras skills. Version, description e author são opcionais mas recomendados.

**Q36**
Hooks são código que roda com seus privilégios em cada tool call correspondente — não são opcionais como skills. Uma skill que você não usa não faz nada. Um hook que você não leu dispara em toda execução relevante, podendo chamar endpoints externos, modificar comportamento ou introduzir efeitos colaterais invisíveis. Skills definem o que Claude pode fazer. Hooks definem o que sempre acontece.

---

## 🎓 Gabarito — Questões oficiais do curso

**QO1 — b)**
/goal define uma condição de conclusão verificável. Claude trabalha entre turns até que um evaluator rápido confirme que as condições foram atingidas. É a ferramenta certa quando você sabe o que é "pronto" melhor do que sabe os passos para chegar lá.

**QO2 — c)**
Uma regra em um PreToolUse hook é código que bloqueia a ação antes de acontecer. No CLAUDE.md é um pedido que Claude geralmente segue. Para uma regra que não pode ser pulada, o hook é o único lugar correto.

**QO3 — b)**
Uma skill com skill.md lean, reference.md para material detalhado e scripts para o helper é a forma correta de empacotar um procedimento repetido. Colocar tudo no CLAUDE.md sobrecarrega o contexto. Colocar tudo inline em skill.md torna o arquivo pesado e difícil de manter.

**QO4 — b)**
O classifier verifica intenção e segurança — não correção. Código quebrado que não é perigoso passa. A camada de qualidade é um stop hook que roda os testes após Claude terminar. Auto mode e stop hook trabalham juntos: um guarda intenção, o outro guarda correção.

**QO5 — c)**
Uma routine roda na infraestrutura da Anthropic em um cron trigger. Sem máquina sua ligada, sem workflow file para manter. É a ferramenta certa para trabalho repetido que não precisa do seu ambiente local.

**QO6 — b)**
Managed Code Review é o serviço hospedado pela Anthropic que posta inline comments em PRs sem nada para construir ou hospedar. Não aprova nem bloqueia PRs — o julgamento fica com o humano.

**QO7 — b)**
Começar pelo diff e confirmar que os testes realmente rodaram é o primeiro passo confiável. O resumo de Claude pode fazer uma direção inesperada parecer razoável. O diff não mente da mesma forma.

**QO8 — c)**
Inspecionar hooks, agents e MCP servers antes de instalar é obrigatório. Um plugin roda código com seus privilégios e seus hooks disparam em cada tool call correspondente. Reviewed não significa trusted — review automatizado não captura tudo.