
# insights.md — Introduction to Agent Skills

## 1. Mudanças de mentalidade

### Skills são sobre ensinar uma vez, não repetir sempre

O sinal mais claro de que você precisa de uma skill é quando você se pega explicando a mesma coisa ao Claude repetidamente. Cada vez que você re-descreve seu formato de PR, suas convenções de commit, ou seu checklist de review, você está fazendo trabalho que uma skill poderia fazer por você.

A mudança não é técnica — é de postura. Em vez de adaptar seu prompt a cada sessão, você investe uma vez em documentar o processo e deixa Claude aplicá-lo automaticamente.

---

### A descrição é o produto, não as instruções

A maioria das pessoas passa mais tempo escrevendo as instruções da skill do que a descrição. Isso está invertido.

As instruções definem o que Claude faz quando a skill ativa. A descrição define se a skill ativa. Uma skill com instruções perfeitas e descrição fraca nunca vai disparar. Uma skill com descrição precisa e instruções razoáveis vai funcionar na maioria dos casos.

Investir tempo na descrição — testando com variações de solicitação, adicionando trigger phrases — tem mais retorno do que refinar as instruções.

---

### Skills não substituem julgamento — elas padronizam execução

Uma skill encoda como um processo deve ser executado, não se ele deve ser executado. Você ainda decide quando delegar uma tarefa ao Claude. A skill garante que quando você delega, Claude executa do jeito certo — com seu checklist, seu formato, seus critérios.

---

## 2. O que o material sugere que vai importar na prática

### O campo allowed-tools é subutilizado

A maioria das pessoas cria skills apenas com name e description. allowed-tools é frequentemente ignorado, mas é onde skills ganham uma camada importante de segurança e previsibilidade.

Uma skill de onboarding de codebase que só pode ler arquivos — nunca modificar — é fundamentalmente mais segura do que uma skill sem restrições. Para qualquer skill onde a intenção é entender, não alterar, allowed-tools: Read, Grep, Glob é uma adição que custa nada e adiciona uma garantia real.

---

### Subagents não herdam skills — e isso surpreende todo mundo

É um dos comportamentos mais contraintuitivos do sistema. Você cria uma skill, ela funciona perfeitamente na conversa principal, você delega uma tarefa a um subagent esperando que ele use a skill — e ele não usa.

Subagents começam com contexto limpo. Skills precisam ser listadas explicitamente no frontmatter do agente. Built-in agents (Explorer, Plan, Verify) não podem acessar skills de forma alguma — apenas custom agents definidos em .claude/agents/.

Saber isso antes de encontrar o problema economiza tempo de debugging.

---

### Progressive disclosure é mais sobre manutenção do que sobre contexto

O argumento principal para progressive disclosure é eficiência de contexto — Claude só carrega o que precisa. Isso é verdade, mas o benefício mais imediato na prática é manutenção.

Um SKILL.md de 2.000 linhas é difícil de atualizar, difícil de revisar, e difícil de compartilhar com o time. Dividir em SKILL.md lean + reference files + scripts cria uma estrutura que você consegue manter ao longo do tempo sem que o arquivo vire um monolito que ninguém quer tocar.

---

### Enterprise skills têm prioridade absoluta — e isso é intencional

Se sua personal skill está sendo ignorada e você não sabe por quê, verifique se há uma enterprise skill com o mesmo nome antes de debugar qualquer outra coisa.

Enterprise skills existem exatamente para garantir que padrões obrigatórios não possam ser sobrescritos por customizações individuais. A hierarquia não é um bug — é o mecanismo que permite organizações enforçarem compliance enquanto ainda permitem customização nos níveis abaixo.

---

### Reiniciar o Claude Code é obrigatório após mudanças

Skills são carregadas no startup. Qualquer mudança em um SKILL.md — atualização de descrição, adição de instrução, correção de frontmatter — só tem efeito após reiniciar.

Esquecer isso é a causa mais comum de "por que minha mudança não funcionou?" durante desenvolvimento de skills.

---

## 3. O que funciona melhor do que parece

### Começar com a skill mais simples possível

A tentação é criar uma skill completa desde o início — com referências, scripts, allowed-tools, e instruções detalhadas. Skills simples, com apenas name, description e algumas linhas de instrução, já entregam valor imediato e são mais fáceis de iterar.

Comece simples. Adicione complexidade apenas quando você identificar que a skill simples não está cobrindo casos reais que você encontra.

---

### Testar com variações de solicitação antes de considerar pronto

Uma skill que dispara para "write a PR description" mas não dispara para "summarize my changes for a PR" ou "help me document this PR" ainda está incompleta.

Testar com pelo menos 3-5 variações de como você realmente faz solicitações — e adicionar as que falharem à descrição como trigger phrases — é o que separa uma skill que funciona às vezes de uma que funciona consistentemente.

---

### Usar o skills validator antes de compartilhar com o time

Problemas estruturais — nome do arquivo errado, frontmatter malformado, diretório no lugar errado — são invisíveis até você tentar usar a skill. O validator captura esses problemas em segundos.

Rodar o validator antes de commitar skills para o repositório do time evita que outros membros recebam skills quebradas.

---

## 4. O que funciona pior do que parece

### Colocar tudo no CLAUDE.md quando skills seriam mais eficientes

CLAUDE.md carrega em toda conversa. Se você tem um checklist de PR review de 50 linhas no CLAUDE.md, esse checklist está consumindo contexto quando você está escrevendo código, debugando, ou fazendo qualquer outra coisa que não seja review de PR.

Skills existem exatamente para esse caso — conhecimento específico de tarefa que só precisa estar presente quando a tarefa é relevante.

---

### Nomes genéricos para skills

"review", "check", "help" são nomes que colidem facilmente com outras skills — especialmente enterprise skills que podem ter os mesmos nomes. Nomes genéricos também tornam as descrições mais difíceis de diferenciar.

"frontend-accessibility-review", "backend-security-check", "api-documentation-helper" são nomes que raramente colidem e tornam o sistema de skills mais fácil de navegar.

---

### Assumir que matching semântico funciona sem testar

Matching semântico é poderoso mas não é mágico. "Explain this function" pode não corresponder a uma skill descrita como "explains code architecture with visual diagrams" se a sobreposição semântica não for suficiente.

A única forma de saber se uma skill vai disparar para uma solicitação específica é testar. Não assuma — verifique.