# insights.md — Claude 101

---

## 1. Mudanças de mentalidade

### Claude não é uma busca melhorada

A tendência natural de quem começa a usar Claude é tratá-lo como um motor de busca mais sofisticado — uma pergunta, uma resposta, encerrado.

Essa mentalidade produz resultados mediocres.

Claude é um sistema de processamento de linguagem. Ele não recupera informação armazenada — ele gera texto com base no que recebeu. Isso significa que a qualidade do que você fornece determina a qualidade do que você recebe.

Uma busca tolera perguntas vagas porque retorna links — e você filtra. Claude não retorna links. Ele interpreta, infere e responde. Se a entrada for vaga, a interpretação será arbitrária.

---

### A primeira resposta é um rascunho, não uma entrega

Tratar a primeira resposta como resultado final é o erro mais comum e mais custoso.

A primeira resposta revela como Claude interpretou o prompt. Às vezes a interpretação está correta. Frequentemente está parcialmente correta. Ocasionalmente está completamente equivocada.

O valor real está no ciclo — não na resposta inicial. Usuários que iteram consistentemente obtêm resultados significativamente melhores do que usuários que reformulam o prompt do zero a cada tentativa.

---

### Clareza no prompt não é sobre tamanho — é sobre precisão

Um prompt longo não é necessariamente um prompt bom.

Prompts longos com informação irrelevante ou contraditória produzem respostas piores do que prompts curtos e precisos. Claude processa tudo que está no contexto — incluindo o que não deveria estar lá.

A pergunta útil antes de enviar um prompt não é *"está detalhado o suficiente?"* mas *"está claro o suficiente?"*

---

### Quando Claude parece mais inteligente, geralmente é você sendo mais claro

Há uma correlação direta entre a qualidade do prompt e a aparente qualidade da resposta.

Isso não significa que Claude seja apenas um espelho. Mas significa que grande parte do que parece limitação do modelo é, na prática, limitação da instrução recebida.

Antes de concluir que Claude não consegue fazer algo, vale testar se o prompt descreve o que se quer com precisão suficiente.

---

## 2. O que o curso não diz explicitamente

### Modelo e plataforma são frequentemente confundidos — com consequências práticas

A distinção entre Claude o modelo e Claude.ai a plataforma não é apenas conceitual. Ela afeta expectativas.

Quando alguém diz *"Claude não lembra o que discutimos ontem"*, geralmente está descrevendo uma limitação do modelo — ausência de memória nativa entre sessões. Mas quando diz *"Claude não tem acesso ao meu Google Drive"*, está descrevendo uma limitação de configuração da plataforma — um Connector não instalado.

Confundir os dois leva a diagnósticos errados e soluções equivocadas.

---

### Alucinação não é mentira — é inferência sem ancoragem

Claude não fabrica informação com intenção de enganar. O modelo gera o texto mais provável dado o contexto — e às vezes o texto mais provável está errado.

Isso acontece com mais frequência em:
- Dados numéricos específicos
- Datas e eventos
- Citações e atribuições
- Informações sobre pessoas ou organizações menos conhecidas
- Versões de software e APIs

A implicação prática não é desconfiar de tudo — é saber onde verificar. Informação crítica sempre precisa de validação externa, independente de quão confiante Claude parecer.

---

### O contexto degrada — e isso não é óbvio para quem está dentro da conversa

Quando uma conversa se estende por muitas trocas, com correções, mudanças de direção e instruções acumuladas, o contexto se torna progressivamente menos coerente.

Claude não sinaliza isso ativamente. Ele continua respondendo — mas com aderência menor às instruções originais, maior inconsistência e menor precisão.

O problema é que quem está dentro da conversa raramente percebe a degradação gradual. A conversa parece contínua, mas o contexto efetivo está fragmentado.

Reiniciar não é admitir falha. É reconhecer que contexto limpo produz resultado melhor do que contexto degradado.

---

### Claude interpreta — não executa literalmente

Claude não executa instruções como um compilador executa código. Ele interpreta o que foi pedido e gera o que parece mais adequado.

Isso tem dois lados:

**Positivo:** Claude preenche lacunas razoavelmente, adapta o formato quando faz sentido e produz resultados úteis mesmo com instruções incompletas.

**Negativo:** Claude pode interpretar diferente do esperado sem sinalizar que está fazendo isso. A resposta parece correta — mas responde uma versão ligeiramente diferente da pergunta.

Quando o resultado não corresponde ao esperado, a primeira hipótese não deve ser *"Claude errou"* — deve ser *"Claude interpretou diferente do que eu pretendia"*. São problemas distintos com soluções distintas.

---

## 3. O que funciona melhor do que parece

### Pedir que Claude explicite incertezas

Por padrão, Claude tende a responder com confiança — mesmo quando não deveria. Instruir Claude a sinalizar quando não tem certeza muda o comportamento de forma significativa.

```
Se não tiver certeza sobre alguma informação, indique explicitamente.
Prefira dizer que não sabe a apresentar informação não verificada.
```

Essa instrução simples, adicionada ao início de tarefas que envolvem fatos específicos, reduz substancialmente o risco de alucinação não detectada.

---

### Mostrar um exemplo em vez de descrever o formato

Descrever o formato esperado funciona. Mostrar um exemplo funciona melhor.

Quando o formato é crítico — estrutura de JSON, layout de documento, estilo de escrita — incluir um exemplo no prompt produz aderência significativamente maior do que uma descrição textual do mesmo formato.

---

### Dividir tarefas complexas em etapas explícitas

Pedir que Claude execute uma tarefa complexa em uma única instrução frequentemente produz resultado superficial.

Dividir a mesma tarefa em etapas sequenciais — cada uma construindo sobre a anterior — produz resultado mais profundo e mais controlável.

```
Etapa 1: Liste os pontos principais do texto abaixo.
[texto]

— após resposta —

Etapa 2: Para cada ponto, identifique a evidência que o sustenta.

— após resposta —

Etapa 3: Com base nos pontos e evidências, produza uma síntese de 3 parágrafos.
```

---

### Reiniciar é mais rápido do que parece

A resistência a reiniciar uma conversa é psicológica — parece que o trabalho anterior será perdido.

Na prática, o que vale do trabalho anterior pode ser copiado para o novo contexto em algumas linhas. O que não vale ser copiado provavelmente não deveria estar influenciando a conversa de qualquer forma.

Conversas reiniciadas com contexto selecionado produzem resultados melhores do que conversas longas com contexto acumulado.

---

## 4. O que funciona pior do que parece

### Pedir para Claude "melhorar" sem especificar o que melhorar

*"Melhore esse texto"* é uma das instruções menos eficazes possíveis.

Claude vai melhorar algo — mas não necessariamente o que precisa ser melhorado. O resultado frequentemente parece diferente sem ser melhor para o objetivo específico.

Instruções eficazes de revisão especificam a dimensão:
- *"Melhore a clareza das frases longas"*
- *"Torne o tom mais direto"*
- *"Reduza repetições"*

---

### Corrigir Claude sem explicar o erro

*"Isso está errado, refaça"* sem especificar o que está errado e por quê produz uma resposta diferente — não necessariamente correta.

Claude não tem acesso ao critério de correção que está na cabeça do usuário. Sem esse critério explícito, a correção é uma tentativa no escuro.

---

### Acumular muitas instruções em uma única mensagem

Prompts com muitas instruções simultâneas — especialmente quando algumas são condicionais ou contraditórias — produzem respostas que atendem parte das instruções e ignoram outras.

Quando a tarefa exige muitas restrições, vale introduzi-las progressivamente ou verificar após a primeira resposta quais foram respeitadas.

---

## 5. Perguntas que ficaram em aberto

Questões que o Claude 101 levanta mas não responde completamente — e que os módulos seguintes devem endereçar:

**Sobre contexto e memória:**
- Qual é o limite exato da janela de contexto nos diferentes modelos Claude?
- Como Projects gerenciam contexto de forma diferente de uma conversa comum?
- O recurso de memória do Claude.ai é persistente entre dispositivos?

**Sobre o modelo:**
- Como o treinamento da Anthropic diferencia Claude de outros LLMs em termos de comportamento?
- O que significa Claude ser treinado com foco em segurança — e como isso aparece na prática?

**Sobre a plataforma:**
- Qual a diferença real entre usar Claude.ai e acessar o mesmo modelo via API?
- Skills criadas por usuários têm as mesmas capacidades que Skills da Anthropic?

**Sobre uso avançado:**
- Em que ponto faz sentido migrar de prompts manuais para automações com MCP?
- Como avaliar se um resultado de Claude é bom o suficiente para uso sem revisão humana?

---

Esses são os pontos de entrada naturais para os módulos seguintes.