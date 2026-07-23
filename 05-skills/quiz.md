# quiz.md — Introduction to Agent Skills

## Instruções

Responda cada questão antes de consultar o gabarito.
O objetivo não é acertar tudo — é identificar o que ainda não está consolidado.

---

## Bloco 1 — Fundamentos de Skills

**Q1. Múltipla escolha**

O que é uma skill no Claude Code?

a) Um comando slash que você digita explicitamente para ativar uma funcionalidade
b) Uma pasta contendo um arquivo SKILL.md com nome e descrição no frontmatter, que Claude descobre e usa automaticamente quando a tarefa corresponde
c) Uma extensão instalada via marketplace que adiciona ferramentas ao Claude Code
d) Um arquivo de configuração que substitui o CLAUDE.md para tarefas específicas

---

**Q2. Múltipla escolha**

Como Claude decide se deve usar uma skill?

a) O usuário deve mencionar o nome da skill explicitamente no prompt
b) Claude carrega todas as skills disponíveis e usa todas simultaneamente
c) Claude compara semanticamente a solicitação do usuário contra as descrições das skills disponíveis e ativa as que correspondem
d) Skills são ativadas em ordem alfabética até que uma produza um resultado satisfatório

---

**Q3. Verdadeiro ou falso**

Quando Claude Code inicia, ele carrega o conteúdo completo de todas as skills disponíveis no contexto.

---

**Q4. Associação**

Associe cada localização de skill ao seu escopo correto:

A. ~/.claude/skills — 1. Compartilhada com o time via Git — qualquer pessoa que clonar o repo a recebe
B. .claude/skills — 2. Organização inteira — maior prioridade
C. Enterprise managed settings — 3. Segue o usuário em todos os projetos
D. Plugins — 4. Distribuição ampla via marketplace

---

**Q5. Resposta curta**

Qual é o sinal mais claro de que você precisa criar uma skill?

---

## Bloco 2 — Estrutura e Frontmatter

**Q6. Múltipla escolha**

Quais campos são obrigatórios no frontmatter de um SKILL.md?

a) name, description e allowed-tools
b) name e description apenas
c) name, description e model
d) Apenas description — name é inferido do nome do diretório

---

**Q7. Verdadeiro ou falso**

O arquivo SKILL.md pode ser colocado diretamente na raiz da pasta skills, sem um diretório nomeado intermediário.

---

**Q8. Múltipla escolha**

Qual é a função do campo allowed-tools no frontmatter de uma skill?

a) Define quais usuários têm permissão para usar a skill
b) Lista as ferramentas externas que a skill pode instalar
c) Restringe quais ferramentas Claude pode usar quando a skill está ativa — sem pedir permissão para as listadas
d) Especifica quais ferramentas Claude deve evitar em toda a sessão

---

**Q9. Múltipla escolha**

Um desenvolvedor quer criar uma skill de onboarding de codebase que só pode ler arquivos, nunca modificar. Qual configuração de frontmatter é mais adequada?

a) model: read-only
b) allowed-tools: Read, Grep, Glob, Bash
c) permissions: readonly
d) Não é possível restringir ferramentas em skills — isso é feito apenas em hooks

---

**Q10. Resposta curta**

Qual é a regra prática para o tamanho do SKILL.md? O que fazer quando esse limite é excedido?

---

## Bloco 3 — Matching e Descrições

**Q11. Múltipla escolha**

Por que a descrição é o campo mais importante de uma skill?

a) Porque é o único campo que Claude lê — as instruções são ignoradas
b) Porque é o critério de matching — determina se a skill ativa ou não para uma solicitação
c) Porque é exibida ao usuário antes de Claude executar qualquer ação
d) Porque afeta a velocidade de processamento da skill

---

**Q12. Múltipla escolha**

Uma skill com a descrição "Reviews pull requests" não está disparando quando o usuário diz "can you check my changes before I push?" O que provavelmente está errado?

a) A skill está instalada no lugar errado
b) A descrição não tem sobreposição semântica suficiente com a forma como o usuário faz a solicitação — faltam trigger phrases
c) O campo allowed-tools está bloqueando a ativação
d) Skills não funcionam com solicitações em inglês informal

---

**Q13. Verdadeiro ou falso**

Matching semântico significa que qualquer solicitação vagamente relacionada ao tema da skill vai ativá-la automaticamente.

---

**Q14. Múltipla escolha**

Qual das descrições abaixo está escrita de forma mais eficaz?

a) "Helps with code review."
b) "Does PR reviews when asked."
c) "Reviews pull requests for code quality, security issues, and test coverage. Use when reviewing PRs, checking code changes, analyzing a diff, or when asked to review code before merging."
d) "IMPORTANT: Use this skill for ALL code review tasks without exception."

---

## Bloco 4 — Hierarquia de Prioridade

**Q15. Múltipla escolha**

Qual é a ordem correta de prioridade quando duas skills têm o mesmo nome?

a) Project → Personal → Enterprise → Plugins
b) Plugins → Project → Personal → Enterprise
c) Enterprise → Personal → Project → Plugins
d) Personal → Enterprise → Project → Plugins

---

**Q16. Verdadeiro ou falso**

Se você tem uma personal skill chamada "code-review" e a organização tem uma enterprise skill com o mesmo nome, sua skill pessoal tem prioridade porque foi criada por você.

---

**Q17. Múltipla escolha**

Um desenvolvedor percebe que sua personal skill está sendo ignorada e a enterprise skill com o mesmo nome está sendo usada. Qual é a solução mais simples?

a) Deletar a enterprise skill
b) Mover a personal skill para o nível de projeto
c) Renomear a personal skill para algo mais específico, como "frontend-code-review"
d) Adicionar IMPORTANT à descrição da personal skill para aumentar sua prioridade

---

## Bloco 5 — Progressive Disclosure e Scripts

**Q18. Múltipla escolha**

Qual é o principal benefício de usar progressive disclosure em skills complexas?

a) Permite que múltiplos usuários editem a skill simultaneamente
b) Mantém SKILL.md lean com instruções essenciais enquanto material detalhado fica em arquivos separados que Claude lê apenas quando necessário
c) Aumenta a velocidade de matching semântico
d) Permite que a skill funcione sem conexão com a internet

---

**Q19. Múltipla escolha**

Como scripts em uma skill devem ser referenciados no SKILL.md?

a) O conteúdo do script deve ser copiado diretamente para o SKILL.md
b) Claude deve ser instruído a ler o script para entender o que ele faz
c) Claude deve ser instruído a executar o script — não a lê-lo — para que apenas o output consuma tokens
d) Scripts não podem ser usados em skills — apenas em hooks

---

**Q20. Verdadeiro ou falso**

Colocar todo o conteúdo de uma skill em um único arquivo SKILL.md de 2.000 linhas é equivalente a usar progressive disclosure — o resultado final para Claude é o mesmo.

---

## Bloco 6 — Skills vs. Outras Features

**Q21. Múltipla escolha**

Qual é a principal diferença entre Skills e CLAUDE.md?

a) CLAUDE.md é para desenvolvedores. Skills são para usuários não técnicos
b) CLAUDE.md carrega em toda conversa. Skills carregam sob demanda quando a tarefa corresponde
c) Skills são mais poderosas do que CLAUDE.md e devem substituí-lo completamente
d) CLAUDE.md suporta múltiplos arquivos. Skills são limitadas a um único arquivo

---

**Q22. Múltipla escolha**

Um time quer que Claude sempre use TypeScript strict mode em todo o projeto. Onde essa instrução deve ficar?

a) Em uma skill chamada "typescript-strict"
b) Em um hook PostToolUse
c) No CLAUDE.md do projeto
d) Em um subagent dedicado ao TypeScript

---

**Q23. Múltipla escolha**

Qual é a diferença entre Skills e Subagents?

a) Skills são para projetos grandes. Subagents são para projetos pequenos
b) Skills adicionam conhecimento à conversa atual. Subagents rodam em contexto isolado e separado
c) Skills requerem configuração de admin. Subagents podem ser criados por qualquer usuário
d) Não há diferença prática — são implementações diferentes do mesmo conceito

---

**Q24. Múltipla escolha**

Um desenvolvedor quer que um linter rode automaticamente toda vez que Claude salva um arquivo. Qual feature é mais adequada?

a) Uma skill com allowed-tools: Bash
b) Um hook PostToolUse com matcher para eventos de escrita de arquivo
c) Um subagent dedicado a linting
d) Uma entrada no CLAUDE.md instruindo Claude a sempre rodar o linter

---

## Bloco 7 — Compartilhamento e Subagents

**Q25. Múltipla escolha**

Qual é a forma mais simples de compartilhar skills com o time?

a) Exportar as skills como arquivo ZIP e distribuir por email
b) Commitar .claude/skills/ no repositório — qualquer pessoa que clonar o repo recebe as skills automaticamente
c) Publicar as skills no marketplace da Anthropic
d) Copiar manualmente os arquivos SKILL.md para a máquina de cada membro do time

---

**Q26. Verdadeiro ou falso**

Subagents built-in como Explorer, Plan e Verify podem acessar skills listadas em .claude/skills/.

---

**Q27. Múltipla escolha**

Como skills são carregadas em custom subagents?

a) Automaticamente — subagents herdam todas as skills da conversa principal
b) Apenas quando o usuário menciona o nome da skill no prompt de delegação
c) Explicitamente listadas no campo skills do frontmatter do arquivo do agente — carregadas no startup do subagent
d) Via comando /skills dentro da sessão do subagent

---

**Q28. Resposta curta**

Qual é a diferença entre como skills são carregadas na conversa principal versus em subagents?

---

## Bloco 8 — Troubleshooting

**Q29. Múltipla escolha**

Uma skill existe e passa na validação estrutural, mas Claude não a usa quando esperado. Qual é a causa mais provável?

a) A skill está instalada no nível errado (personal vs. project)
b) A descrição não tem sobreposição semântica suficiente com a forma como o usuário faz solicitações
c) O arquivo SKILL.md está vazio
d) Claude Code precisa ser atualizado para suportar essa skill

---

**Q30. Múltipla escolha**

Um desenvolvedor atualiza a descrição de uma skill mas o comportamento não muda. O que provavelmente está errado?

a) A descrição tem mais de 1.024 caracteres
b) Claude Code não foi reiniciado após a mudança — skills são carregadas no startup
c) A skill está em conflito com uma enterprise skill
d) O campo model está incompatível com a nova descrição

---

**Q31. Múltipla escolha**

Um script referenciado por uma skill falha com "permission denied." Qual é a solução?

a) Mover o script para dentro do SKILL.md
b) Adicionar o script ao campo allowed-tools
c) Executar chmod +x no script para dar permissão de execução
d) Reescrever o script como instrução em linguagem natural no SKILL.md

---

**Q32. Verdadeiro ou falso**

Usar forward slashes em paths dentro de skills é necessário apenas no Linux e Mac — no Windows, backslashes funcionam normalmente.

---

**Q33. Resposta curta**

Descreva o processo de troubleshooting recomendado quando uma skill não está disparando como esperado.

---

---

## Gabarito comentado

**Q1 — b)**
Uma skill é uma pasta contendo um arquivo SKILL.md com nome e descrição no frontmatter. Claude descobre skills automaticamente no startup e as ativa quando a solicitação do usuário corresponde semanticamente à descrição.

**Q2 — c)**
Claude compara semanticamente a solicitação do usuário contra as descrições de todas as skills disponíveis. Matching semântico significa que sobreposição de intenção é suficiente — não é necessário usar as palavras exatas da descrição.

**Q3 — Falso**
Quando Claude Code inicia, ele carrega apenas o nome e a descrição de cada skill — não o conteúdo completo. O conteúdo do SKILL.md só é carregado quando a skill é ativada para uma tarefa específica. Isso mantém o contexto eficiente.

**Q4 — Associação correta:**
A. ~/.claude/skills → 3. Segue o usuário em todos os projetos
B. .claude/skills → 1. Compartilhada com o time via Git
C. Enterprise managed settings → 2. Organização inteira — maior prioridade
D. Plugins → 4. Distribuição ampla via marketplace

**Q5**
O sinal mais claro é quando você se pega explicando a mesma coisa ao Claude repetidamente. Cada vez que você re-descreve um processo, formato ou checklist para Claude, essa instrução é uma skill esperando para ser escrita.

**Q6 — b)**
name e description são os únicos campos obrigatórios. allowed-tools e model são opcionais mas poderosos quando necessários.

**Q7 — Falso**
O SKILL.md deve estar dentro de um diretório nomeado — não na raiz da pasta skills. A estrutura correta é skills/nome-da-skill/SKILL.md. Colocar o arquivo diretamente em skills/SKILL.md faz com que a skill não seja descoberta.

**Q8 — c)**
allowed-tools restringe quais ferramentas Claude pode usar quando a skill está ativa, sem pedir permissão para as ferramentas listadas. Se omitido, a skill não restringe nada — Claude usa seu modelo de permissão normal.

**Q9 — b)**
allowed-tools: Read, Grep, Glob, Bash restringe Claude a apenas essas ferramentas quando a skill está ativa — sem edição, sem escrita. É a forma correta de criar uma skill read-only.

**Q10**
A regra prática é manter SKILL.md abaixo de 500 linhas. Quando esse limite é excedido, o conteúdo deve ser dividido em arquivos de referência separados (references/, scripts/, assets/) que Claude lê apenas quando necessário — progressive disclosure.

**Q11 — b)**
A descrição é o critério de matching — é o que Claude usa para decidir se a skill é relevante para uma solicitação. Uma skill com instruções perfeitas e descrição fraca nunca vai disparar. Uma skill com descrição precisa e instruções razoáveis vai funcionar na maioria dos casos.

**Q12 — b)**
A descrição "Reviews pull requests" não tem sobreposição semântica suficiente com "can you check my changes before I push?" Adicionar trigger phrases que correspondem a como o usuário realmente faz solicitações resolve o problema.

**Q13 — Falso**
Matching semântico requer sobreposição suficiente de intenção — não é ativado por qualquer menção vaga ao tema. Se a sobreposição não for suficiente, a skill não dispara. Testar com variações reais de solicitação é necessário para confirmar que o matching funciona.

**Q14 — c)**
A terceira opção responde as duas perguntas que uma boa descrição deve responder: o que a skill faz e quando Claude deve usá-la. Inclui trigger phrases específicas que correspondem a como usuários realmente fazem solicitações. As outras opções são vagas, genéricas ou dependem de ênfase que não afeta o matching.

**Q15 — c)**
A ordem correta é Enterprise → Personal → Project → Plugins. Enterprise tem a maior prioridade, plugins têm a menor.

**Q16 — Falso**
Enterprise skills têm a maior prioridade e sobrescrevem personal skills com o mesmo nome. A hierarquia é Enterprise → Personal → Project → Plugins — independente de quem criou a skill.

**Q17 — c)**
Renomear a personal skill para algo mais específico é a solução mais simples e prática. "frontend-code-review" não vai colidir com a enterprise "code-review" e ainda descreve melhor o propósito da skill.

**Q18 — b)**
Progressive disclosure mantém SKILL.md lean com instruções essenciais enquanto material detalhado fica em arquivos separados. Claude lê esses arquivos apenas quando a tarefa específica requer aquela profundidade — mantendo o contexto eficiente e o arquivo principal fácil de manter.

**Q19 — c)**
Claude deve ser instruído a executar o script — não a lê-lo. Quando Claude executa um script, apenas o output consome tokens. Se Claude lê o script, todo o conteúdo do script é carregado no contexto.

**Q20 — Falso**
Um SKILL.md de 2.000 linhas carrega todo o conteúdo no contexto quando a skill ativa. Com progressive disclosure, apenas o SKILL.md lean é carregado inicialmente — os arquivos de referência são lidos apenas quando Claude determina que precisa deles para a tarefa específica.

**Q21 — b)**
CLAUDE.md carrega em toda conversa — sempre presente no contexto, independente da tarefa. Skills carregam sob demanda quando a solicitação corresponde à descrição. Skills são para expertise específica de tarefa que não precisa estar presente em toda conversa.

**Q22 — c)**
"Sempre usar TypeScript strict mode" é um padrão de projeto que se aplica em toda conversa — exatamente o caso de uso do CLAUDE.md. Uma skill seria inadequada porque carregaria apenas quando uma solicitação específica correspondesse à sua descrição.

**Q23 — b)**
Skills adicionam conhecimento à conversa atual — quando uma skill ativa, suas instruções se juntam ao contexto existente. Subagents rodam em contexto isolado e separado — recebem uma tarefa, trabalham independentemente, retornam resultados.

**Q24 — b)**
Um hook PostToolUse com matcher para eventos de escrita de arquivo é a ferramenta correta para operações que devem rodar automaticamente em eventos específicos. Hooks são event-driven. Skills são request-driven — ativariam apenas quando você pedisse explicitamente.

**Q25 — b)**
Commitar .claude/skills/ no repositório é suficiente. Qualquer pessoa que clonar o repo recebe as skills automaticamente. Updates chegam no próximo pull — sem instalação extra necessária.

**Q26 — Falso**
Built-in agents como Explorer, Plan e Verify não podem acessar skills. Apenas custom subagents definidos em .claude/agents/ podem usar skills, e apenas quando listadas explicitamente no frontmatter do agente.

**Q27 — c)**
Skills devem ser listadas explicitamente no campo skills do frontmatter do arquivo do agente. Em subagents, skills são carregadas no startup — não sob demanda como na conversa principal.

**Q28**
Na conversa principal, skills carregam sob demanda — Claude carrega apenas nome e descrição no startup e lê o conteúdo completo apenas quando a skill é ativada para uma tarefa. Em subagents, skills listadas no frontmatter são carregadas no startup do subagent — todas de uma vez, antes de qualquer tarefa ser executada.

**Q29 — b)**
Quando uma skill existe e passa na validação mas não dispara, a causa é quase sempre a descrição. Claude usa matching semântico — se não há sobreposição suficiente entre a solicitação e a descrição, a skill não ativa.

**Q30 — b)**
Skills são carregadas no startup do Claude Code. Qualquer mudança em um SKILL.md — incluindo a descrição — só tem efeito após reiniciar. Esquecer de reiniciar é a causa mais comum de "por que minha mudança não funcionou?"

**Q31 — c)**
Scripts precisam de permissão de execução para rodar. chmod +x scripts/seu-script.sh resolve o problema de "permission denied."

**Q32 — Falso**
Use forward slashes em todos os paths dentro de skills, inclusive no Windows. Backslashes causam problemas de compatibilidade — forward slashes funcionam em todos os sistemas operacionais.

**Q33**
Processo recomendado: primeiro verificar a descrição e testar com variações de solicitação — adicionar trigger phrases se necessário. Se a skill não aparece na lista de skills disponíveis, verificar a estrutura do diretório (SKILL.md dentro de pasta nomeada, nome exato do arquivo) e reiniciar o Claude Code. Executar claude --debug para ver erros de loading. Se a skill errada está sendo usada, tornar as descrições mais distintas. Se há conflito de prioridade, verificar a hierarquia e renomear se necessário.