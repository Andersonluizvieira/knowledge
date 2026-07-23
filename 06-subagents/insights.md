# insights.md — Introduction to Subagents

## 1. Mudanças de mentalidade

### Subagents não são sobre especialização — são sobre isolamento de contexto

A intuição inicial é criar subagents porque eles são "especialistas" em algo. Essa é a intuição errada.

O valor real dos subagents é o isolamento de contexto. Um subagent de code review não é melhor do que o thread principal porque sabe mais sobre code review — Claude já sabe. Ele é melhor porque vê o código sem o histórico de como foi construído, e porque todo o trabalho de exploração fica fora do seu contexto principal.

Criar subagents com base em "expertise" sem considerar o isolamento de contexto é o anti-padrão mais comum.

---

### A pergunta certa não é "o que o subagent sabe" — é "o que o subagent precisa ver"

Antes de criar um subagent, a pergunta útil é: o trabalho intermediário importa para o meu thread principal?

Se você precisa reagir ao que está sendo descoberto em tempo real — manter no thread principal. Se você só precisa do resultado final — delegar.

Essa distinção resolve a maioria das dúvidas sobre quando usar subagents.

---

### Perder visibilidade é o custo, não um bug

Quando um subagent termina, toda a conversa é descartada. Você não vê os 15 arquivos que foram lidos, as buscas que foram feitas, os caminhos que foram explorados.

Isso é intencional — é o que mantém o contexto principal limpo. Mas significa que se você precisar entender como o subagent chegou a uma conclusão, você não vai conseguir. Aceitar esse tradeoff conscientemente é o que separa uso eficaz de uso frustrado.

---

## 2. O que o material sugere que vai importar na prática

### A descrição faz dois trabalhos — e a maioria das pessoas conhece apenas um

A maioria das pessoas entende que a descrição controla quando o subagent é ativado. Menos pessoas percebem que a descrição também molda o input prompt que o agente principal escreve para o subagent.

Isso significa que melhorar a descrição não é apenas sobre trigger — é sobre qualidade do input que o subagent recebe. Uma descrição que diz "You must tell the agent precisely which files to review" faz o agente principal escrever um prompt muito mais específico, o que produz um resultado muito melhor.

---

### Output format é o que transforma um subagent de "vaguely helpful" para "reliably useful"

Sem output format definido, subagents tendem a continuar pesquisando indefinidamente — sem saber quando estão "prontos." Com output format, o subagent tem um checklist claro: quando cada seção está preenchida, o trabalho está feito.

O output format também determina se o resultado é utilizável pelo thread principal. Um resumo não estruturado força o agente principal a interpretar o que recebeu. Um formato estruturado com seções claras pode ser processado diretamente.

---

### Obstacle reporting é a seção que mais frequentemente falta

A seção "Obstacles Encountered" no output format é a que mais frequentemente é omitida — e a que mais frequentemente faz falta.

Quando um subagent descobre um workaround durante o trabalho — uma dependência que precisou de configuração especial, um comando que precisou de flags específicas — essa informação precisa aparecer no resumo. Se não aparecer, o thread principal vai redescobrir os mesmos problemas por conta própria.

Incluir explicitamente uma seção de obstacles no output format é o que garante que essa informação suba.

---

### Test runner é o anti-padrão menos óbvio

Expert claims e sequential pipelines são anti-padrões que fazem sentido intuitivo evitar. Test runner é menos óbvio.

A lógica parece razoável: delegar a execução de testes para um subagent para não poluir o contexto principal. O problema é que quando testes falham, você precisa do output completo para diagnosticar. Um subagent que retorna "tests failed" te força a criar scripts adicionais para obter informação que teria sido visível diretamente.

Testes são um dos casos onde o trabalho intermediário importa — e portanto pertencem ao thread principal.

---

### Sequential pipelines falham exatamente onde parecem mais úteis

A ideia de um pipeline de subagents — um reproduz o bug, outro debugga, outro corrige — parece elegante. O problema é que bug fixing é sequencialmente dependente por natureza. O que o segundo subagent precisa fazer depende do que o primeiro descobriu, e essa informação se perde na transferência.

Pipelines de subagents funcionam apenas quando as tarefas são genuinamente independentes — quando o output de um não precisa informar o trabalho do próximo.

---

## 3. O que funciona melhor do que parece

### Code review com subagent vs. thread principal

A diferença de qualidade entre pedir ao thread principal para revisar código que ele ajudou a criar versus usar um subagent revisor com contexto limpo é real e consistente.

O thread principal tem viés — ele participou das decisões de implementação e tende a defender as escolhas que fez. O subagent revisor vê o código como alguém externo à implementação. Essa separação captura problemas que o thread principal racionalizaria.

---

### System prompts customizados mudam o comportamento de forma significativa

O system prompt padrão do Claude Code é otimizado para código conciso e técnico. Para tarefas de copywriting ou styling, esse prompt trabalha contra você.

Um subagent com system prompt focado em tom, audiência e estilo — sem as instruções de coding do prompt padrão — produz resultados genuinamente diferentes. Não é apenas sobre o que você pede, é sobre o contexto base no qual o pedido é processado.

---

### Precarregar arquivos do design system no system prompt do subagent

Um subagent de styling que começa cada sessão lendo os arquivos de tokens e variáveis do design system tem acesso a esse contexto antes de qualquer tarefa. Isso é mais confiável do que instruir Claude a ler esses arquivos em cada solicitação — o subagent já sabe onde estão e os carrega automaticamente.

---

## 4. O que funciona pior do que parece

### Subagents com "proactively" na descrição sem critério claro

Adicionar "proactively" à descrição faz Claude sugerir o subagent com mais frequência. Sem um critério claro de quando sugerir, isso pode resultar em sugestões inapropriadas que interrompem o fluxo de trabalho.

"Proactively suggest running this agent after major code changes" é específico o suficiente. "Proactively help with code" não é.

---

### Subagents com acesso a todas as ferramentas por padrão

Criar um subagent e deixar todas as ferramentas habilitadas por conveniência elimina um dos benefícios principais — clareza de papel e prevenção de efeitos colaterais.

Um subagent de research com acesso a Edit e Write pode acidentalmente modificar arquivos. Um subagent de review com acesso irrestrito pode fazer mudanças que deveriam ser revisadas pelo thread principal primeiro.

Definir ferramentas com cuidado não é burocracia — é o que torna o papel do subagent previsível.

---

### Esperar que subagents substituam comunicação clara no thread principal

Subagents não resolvem problemas de clareza de instrução. Se o thread principal não sabe o que quer, o subagent também não vai saber — a descrição e o input prompt vão ser vagos, e o resultado vai refletir isso.

Subagents amplificam a qualidade das instruções que recebem. Instruções claras produzem resultados claros. Instruções vagas produzem resultados vagos — e você perdeu a visibilidade do processo para descobrir onde deu errado.