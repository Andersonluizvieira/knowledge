# quiz.md — Claude Code 101

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Fundamentos

**Q1. Múltipla escolha**

Qual é a principal diferença entre Claude Code e Claude.ai?

a) Claude Code é mais rápido porque usa um modelo diferente
b) Claude Code tem acesso direto a arquivos, terminal e base de código — Claude.ai não
c) Claude.ai suporta mais idiomas do que Claude Code
d) Claude Code só funciona com repositórios GitHub

---

**Q2. Verdadeiro ou falso**

O agentic loop do Claude Code termina sempre após a primeira ação executada.

---

**Q3. Múltipla escolha**

O que melhor descreve o agentic loop do Claude Code?

a) Claude recebe um prompt e retorna uma resposta de texto
b) Claude executa um comando e aguarda o próximo prompt
c) Claude coleta contexto, toma ação, verifica o resultado e repete até o objetivo ser atingido
d) Claude edita arquivos e pede aprovação para cada linha modificada

---

**Q4. Múltipla escolha**

Qual dos itens abaixo NÃO é uma capacidade nativa do Claude Code?

a) Ler e editar arquivos do projeto
b) Executar comandos no terminal
c) Fazer deploy automático em produção sem configuração adicional
d) Buscar documentação na web

---

**Q5. Resposta curta**

Por que é importante entender que Claude Code pode cometer erros? Como isso deve influenciar a forma de trabalhar com ele?

---

## Bloco 2 — Contexto e Janela de Contexto

**Q6. Múltipla escolha**

O que acontece quando a janela de contexto do Claude Code se esgota?

a) Claude Code encerra a sessão automaticamente
b) Claude Code compacta automaticamente a conversa, resumindo informações e removendo resultados desnecessários
c) Claude Code pede ao usuário para reiniciar manualmente
d) Claude Code ignora as mensagens mais antigas e continua normalmente

---

**Q7. Associação**

Associe cada comando ao seu comportamento correto:

A. /compact — 1. Exibe o estado atual do contexto com breakdown visual
B. /clear — 2. Compacta o contexto mantendo memória do trabalho anterior
C. /context — 3. Remove todo o contexto — sessão completamente nova

---

**Q8. Múltipla escolha**

Um desenvolvedor está trabalhando em uma nova feature e percebe que Claude começa a ignorar instruções dadas no início da sessão. Qual é a causa mais provável e a ação recomendada?

a) Claude Code tem um bug — reiniciar o terminal resolve
b) O contexto está sobrecarregado — usar /compact e continuar ou /clear e iniciar nova sessão
c) O prompt inicial estava errado — reescrever do zero
d) A feature é complexa demais para Claude Code

---

**Q9. Verdadeiro ou falso**

Prompts mais curtos e vagos consomem menos contexto do que prompts longos e detalhados.

---

**Q10. Resposta curta**

Cite duas estratégias para economizar espaço na janela de contexto durante uma sessão de desenvolvimento.

---

## Bloco 3 — Modos de Operação e Permissões

**Q11. Múltipla escolha**

No modo Auto-accept, qual é o comportamento correto do Claude Code?

a) Todas as ações — edições e comandos — são executadas sem aprovação
b) Nenhuma ação requer aprovação
c) Edições de arquivo são automáticas, mas comandos ainda requerem aprovação
d) Apenas leitura de arquivos é permitida sem aprovação

---

**Q12. Múltipla escolha**

Qual modo é mais adequado para revisar uma implementação complexa antes de qualquer código ser escrito?

a) Auto-accept
b) Approval
c) Plan Mode
d) Default

---

**Q13. Verdadeiro ou falso**

Conceder permissão irrestrita para execução de comandos é uma prática recomendada para aumentar a produtividade.

---

**Q14. Resposta curta**

Qual é a diferença prática entre usar Plan Mode e simplesmente pedir ao Claude para "planejar antes de executar" em uma mensagem?

---

## Bloco 4 — Workflow Explore → Plan → Code → Commit

**Q15. Múltipla escolha**

Por que o Plan Mode é recomendado na fase de Explore?

a) Porque é mais rápido do que o modo padrão
b) Porque Claude não pode editar arquivos em Plan Mode — apenas ler e analisar — eliminando o risco de alterações não intencionais
c) Porque Plan Mode usa menos contexto do que outros modos
d) Porque Plan Mode é obrigatório para projetos com mais de 10 arquivos

---

**Q16. Múltipla escolha**

Qual é o melhor momento para corrigir o rumo de uma implementação?

a) Após o commit, durante o code review
b) Durante a fase de Code, quando os erros aparecem
c) Durante a fase de Plan, antes de qualquer código ser escrito
d) Após o deploy, com base no feedback dos usuários

---

**Q17. Verdadeiro ou falso**

Um subagente revisor deve ter permissão para editar arquivos durante o code review para corrigir os problemas que encontrar.

---

**Q18. Múltipla escolha**

Para que serve o comando claude --from-pr?

a) Criar um novo PR a partir de uma branch existente
b) Retomar uma sessão do Claude Code vinculada a um PR específico
c) Fazer merge de um PR automaticamente
d) Listar os commits associados a um PR

---

**Q19. Resposta curta**

Por que é recomendado usar um subagente para code review em vez de pedir ao agente principal que revise o próprio trabalho?

---

## Bloco 5 — CLAUDE.md

**Q20. Múltipla escolha**

O que o CLAUDE.md resolve que a janela de contexto por si só não resolve?

a) Permite que Claude Code execute comandos mais rapidamente
b) Fornece contexto persistente entre sessões sem precisar repetir informações a cada vez
c) Aumenta o tamanho da janela de contexto disponível
d) Permite que Claude Code acesse a internet sem configuração adicional

---

**Q21. Associação**

Associe cada nível de CLAUDE.md ao seu escopo correto:

A. Projeto (raiz do repositório) — 1. Pessoal — aplica a todos os projetos do usuário
B. Usuário (pasta de configuração) — 2. Compartilhado com toda a equipe via controle de versão

---

**Q22. Verdadeiro ou falso**

Criar um CLAUDE.md completo e detalhado antes de começar a usar Claude Code em um projeto é a abordagem recomendada.

---

**Q23. Múltipla escolha**

Qual das informações abaixo tem MAIS valor em um CLAUDE.md?

a) "Escreva código limpo e bem documentado"
b) "Use boas práticas de segurança"
c) "Sempre use server actions em vez de API routes neste projeto"
d) "Prefira código simples a código complexo"

---

## Bloco 6 — Subagentes, Skills e MCP

**Q24. Múltipla escolha**

Qual é a principal vantagem de usar um subagente para exploração de codebase?

a) Subagentes são mais rápidos do que o agente principal
b) Subagentes operam em contexto isolado — o processo de exploração não polui o contexto da sessão principal
c) Subagentes têm acesso a mais ferramentas do que o agente principal
d) Subagentes podem editar arquivos sem pedir permissão

---

**Q25. Múltipla escolha**

Qual é a diferença entre Skills e servidores MCP em relação ao consumo de contexto?

a) Skills consomem mais contexto porque carregam mais ferramentas
b) Não há diferença — ambos carregam o mesmo volume de dados no contexto
c) Servidores MCP carregam todas as definições de ferramentas por padrão. Skills carregam apenas nome e descrição — o conteúdo completo é carregado sob demanda
d) MCP não consome contexto porque opera externamente ao Claude Code

---

**Q26. Verdadeiro ou falso**

Servidores MCP consomem espaço no contexto mesmo quando não estão sendo ativamente utilizados.

---

**Q27. Resposta curta**

Um time está configurando Claude Code para um projeto com integrações de Linear, GitHub e AWS. Como garantir que todos os membros do time tenham os mesmos servidores MCP automaticamente?

---

## Bloco 7 — Hooks

**Q28. Múltipla escolha**

Qual é a diferença fundamental entre uma instrução no CLAUDE.md e um hook?

a) Hooks são mais fáceis de configurar do que instruções no CLAUDE.md
b) Instruções no CLAUDE.md são determinísticas. Hooks são sugestivos
c) Hooks sempre executam — são determinísticos. Instruções no CLAUDE.md podem ser ignoradas por Claude dependendo do contexto
d) Não há diferença prática — ambos produzem o mesmo resultado

---

**Q29. Associação**

Associe cada evento de hook ao seu momento de execução:

A. PreToolUse — 1. Quando Claude termina de responder
B. PostToolUse — 2. Antes de uma chamada de ferramenta
C. Stop — 3. Após uma chamada de ferramenta completar

---

**Q30. Múltipla escolha**

Um hook PreToolUse retorna exit code 2. O que acontece?

a) Claude Code encerra a sessão
b) A ação é bloqueada e o stderr é enviado ao Claude como feedback
c) A ação prossegue normalmente com um aviso
d) Claude Code pede confirmação ao usuário antes de prosseguir

---

**Q31. Resposta curta**

Cite dois casos de uso onde um hook é mais adequado do que uma instrução no CLAUDE.md.

---

# Gabarito comentado

**Q1 — b)**
Claude Code tem acesso direto ao sistema de arquivos, terminal e base de código. Claude.ai opera apenas com texto — sem acesso ao ambiente do usuário. Essa diferença define o que cada um pode fazer.

**Q2 — Falso**
O agentic loop continua até que o resultado atinja o objetivo do prompt. Claude verifica o resultado após cada ação e decide se repete o loop ou encerra. O usuário pode interromper ou redirecionar em qualquer ponto.

**Q3 — c)**
O agentic loop é: coletar contexto → tomar ação → verificar resultado → repetir se necessário. É um ciclo contínuo, não uma troca única de pergunta e resposta.

**Q4 — c)**
Claude Code não faz deploy automático em produção sem configuração adicional. Leitura e edição de arquivos, execução de comandos e busca na web são capacidades nativas. Deploy requer integração específica.

**Q5**
Claude Code pode mal interpretar a intenção, introduzir bugs ou sobre-engenheirar soluções. Saber disso define a postura correta: manter supervisão ativa, especialmente em fases críticas. Usar Plan Mode antes de executar e subagentes para revisão são formas de mitigar esses riscos.

**Q6 — b)**
Quando a janela de contexto se esgota, Claude Code compacta automaticamente — resume informações importantes e remove resultados de ferramentas desnecessários. Esse processo pode perder detalhes, por isso o gerenciamento proativo com /compact é recomendado.

**Q7 — Associação correta:**
A. /compact → 2. Compacta o contexto mantendo memória do trabalho anterior
B. /clear → 3. Remove todo o contexto — sessão completamente nova
C. /context → 1. Exibe o estado atual do contexto com breakdown visual

**Q8 — b)**
Quando Claude começa a ignorar instruções anteriores, o contexto está sobrecarregado. /compact libera espaço mantendo memória do trabalho. /clear é mais adequado quando a feature atual é independente do que foi feito antes.

**Q9 — Falso**
Prompts vagos forçam Claude a explorar o código por conta própria para inferir a intenção — o que consome muito mais contexto do que as instruções adicionais que seriam necessárias em um prompt específico.

**Q10**
Qualquer duas das seguintes: ser específico nos prompts para evitar exploração desnecessária, desativar servidores MCP não relacionados ao projeto atual, usar subagentes para tarefas de exploração, usar Skills em vez de MCP quando possível, executar /compact antes de atingir o limite.

**Q11 — c)**
No modo Auto-accept, edições de arquivo são aprovadas automaticamente. Comandos de terminal ainda requerem aprovação explícita do usuário.

**Q12 — c)**
Plan Mode usa apenas ferramentas de leitura — Claude analisa e planeja sem executar nenhuma ação. É o modo ideal para revisar implementações complexas antes de qualquer código ser escrito.

**Q13 — Falso**
Permissão irrestrita para comandos significa que um erro pode acontecer antes de ser detectado. O nível de permissão deve ser calibrado conforme o risco da tarefa — não maximizado por padrão.

**Q14**
Plan Mode é uma restrição técnica — Claude fisicamente não pode editar arquivos nesse modo. Pedir ao Claude para "planejar antes de executar" é uma instrução que Claude pode ou não seguir. Plan Mode garante o comportamento. A instrução apenas sugere.

**Q15 — b)**
Plan Mode restringe Claude a ferramentas de leitura. Isso elimina o risco de alterações não intencionais durante a fase de exploração e planejamento.

**Q16 — c)**
A fase de Plan é o melhor momento para corrigir o rumo porque nenhum código foi escrito ainda. Correções durante ou após a fase de Code são mais custosas — exigem refatoração ou reversão de mudanças.

**Q17 — Falso**
Um subagente revisor deve ser configurado com ferramentas read-only. Um revisor que pode editar arquivos não está revisando — está co-desenvolvendo, o que elimina o benefício do contexto limpo e imparcial.

**Q18 — b)**
claude --from-pr retoma a sessão do Claude Code vinculada ao PR especificado. Útil para retomar trabalho em PRs com comentários de review ou builds com falha.

**Q19**
O agente principal carrega o viés de todas as decisões tomadas durante a sessão de desenvolvimento. Ele tende a defender as escolhas que fez. Um subagente revisor começa sem esse viés — vê o código como alguém externo à implementação, o que muda o que ele detecta.

**Q20 — b)**
CLAUDE.md fornece contexto persistente entre sessões. Sem ele, Claude começa cada sessão do zero — reexplorando o projeto, reaprendendo convenções, potencialmente fazendo suposições incorretas.

**Q21 — Associação correta:**
A. Projeto → 2. Compartilhado com toda a equipe via controle de versão
B. Usuário → 1. Pessoal — aplica a todos os projetos do usuário

**Q22 — Falso**
A abordagem recomendada é começar sem CLAUDE.md e construí-lo a partir de correções reais. Isso produz um arquivo focado e útil. Um CLAUDE.md criado do zero tende a ser genérico demais para fazer diferença.

**Q23 — c)**
Informações específicas do projeto — que Claude não conseguiria inferir sozinho — são o que torna o CLAUDE.md valioso. "Use server actions em vez de API routes" é uma decisão arquitetural específica. As outras opções são genéricas demais para influenciar o comportamento de Claude de forma significativa.

**Q24 — b)**
Subagentes operam em contexto isolado. Todo o processo de exploração — leitura de arquivos, tool calls, resultados intermediários — acontece na janela de contexto do subagente. O agente principal recebe apenas o resumo final.

**Q25 — c)**
Servidores MCP carregam todas as definições de ferramentas no contexto por padrão, mesmo quando não estão em uso. Skills carregam apenas nome e descrição — o conteúdo completo é carregado somente quando Claude determina que a Skill é necessária.

**Q26 — Verdadeiro**
Servidores MCP adicionam definições de ferramentas ao contexto permanentemente enquanto estão ativos. Em projetos com muitos servidores, esse overhead pode consumir uma fração significativa da janela de contexto antes de qualquer trabalho começar.

**Q27**
Usar escopo Project com um arquivo .mcp.json versionado no repositório. Qualquer membro do time que clonar o repositório terá os mesmos servidores MCP configurados automaticamente.

**Q28 — c)**
Hooks são determinísticos — sempre executam no evento configurado, independente do que Claude decidir. Instruções no CLAUDE.md são sugestivas — Claude pode ou não segui-las dependendo do contexto.

**Q29 — Associação correta:**
A. PreToolUse → 2. Antes de uma chamada de ferramenta
B. PostToolUse → 3. Após uma chamada de ferramenta completar
C. Stop → 1. Quando Claude termina de responder

**Q30 — b)**
Exit code 2 bloqueia a ação e envia o conteúdo do stderr ao Claude como feedback. Claude usa essa mensagem para entender por que foi bloqueado e ajustar o comportamento.

**Q31**
Qualquer dois dos seguintes: auto-formatação após edições de arquivo, bloqueio de comandos perigosos como rm -rf ou commits em main, log de auditoria de todos os comandos executados para compliance, notificações quando Claude termina uma tarefa longa.

