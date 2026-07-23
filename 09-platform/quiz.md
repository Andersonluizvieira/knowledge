09-platform/quiz.md

# Quiz — Claude Developer Platform

## Múltipla escolha

**1. Quais são os três parâmetros obrigatórios da função `messages.create`?**

a) model, system prompt e API key
b) model, max_tokens e messages
c) system prompt, temperature e messages
d) API key, workspace e max_tokens

**2. Quando Claude solicita o uso de uma ferramenta, quem executa a função?**

a) Claude executa internamente durante a geração da resposta
b) A Anthropic executa automaticamente nos seus servidores
c) Seu código executa e envia o resultado de volta
d) O SDK bloqueia a requisição até aprovação humana

**3. Qual é o valor de `stop_reason` que indica que Claude terminou e a resposta final está pronta?**

a) `tool_done`
b) `complete`
c) `end_turn`
d) `finished`

**4. Por que descrições vagas em ferramentas são problemáticas?**

a) Causam erro de validação na API
b) São a principal causa de agentes que não usam as ferramentas disponíveis ou as usam incorretamente
c) Aumentam o custo de tokens desnecessariamente
d) Impedem o uso de múltiplas ferramentas simultaneamente

**5. Qual modelo é mais indicado para classificação de alto volume com baixo custo?**

a) Claude Fable
b) Claude Opus
c) Claude Sonnet
d) Claude Haiku

**6. O que diferencia server tools de ferramentas customizadas?**

a) Server tools são mais rápidas porque usam cache automático
b) Server tools são executadas pela Anthropic — o resultado já vem na mesma resposta, sem agent loop necessário
c) Server tools só funcionam com managed agents
d) Server tools não aparecem no array `tools` da requisição

**7. Qual é a ordem correta ao construir um managed agent?**

a) Session → Agent → Environment → Events
b) Environment → Session → Agent → Events
c) Agent → Environment → Session → Events
d) Agent → Session → Environment → Events

**8. Por que o stream de eventos deve ser aberto antes de enviar a mensagem de kickoff em managed agents?**

a) Por requisito de autenticação — o token só é válido após o stream abrir
b) Para reservar capacidade no servidor antes da execução
c) O stream só entrega eventos que ocorrem após sua abertura — eventos anteriores são perdidos
d) O SDK não permite enviar mensagens antes de estabelecer o stream

---

## Verdadeiro ou Falso

**9. `response.content` é uma string com o texto de resposta de Claude.**

**10. Extended thinking deve ser ativado em todas as tarefas para garantir maior qualidade.**

**11. MCP é mais vantajoso para integrações com serviços de terceiros do que para sistemas internos.**

**12. Just-in-time context é um recurso especial da API que precisa ser ativado explicitamente.**

**13. O agente (Agent) em managed agents é reutilizável entre múltiplas sessões.**

---

## Associação

**14. Associe cada recurso ao problema que resolve:**

| Recurso | Problema |
|---|---|
| A. Prompt caching | 1. Contexto não sobrevive entre sessões |
| B. Server-side compaction | 2. Custo alto de tokens repetidos em system prompts longos |
| C. Memory tool | 3. Histórico de conversa cresce até estourar o contexto |
| D. Just-in-time context | 4. Carregar informação desnecessária no início da sessão |

---

## Resposta curta

**15. Qual é a diferença fundamental entre tools e skills? Dê um exemplo de quando usar cada um.**

**16. Qual erro crítico de sequência pode fazer um managed agent parecer que travou sem motivo aparente?**

**17. Por que é recomendado testar modelos começando pelo Haiku e subindo de tier, em vez de começar pelo Opus?**

---

## 🎓 Questões do quiz oficial do curso

**Q1. Which three parameters does the messages.create call itself require?**

a) A model, a system prompt, and an API key
b) A model, a max tokens limit, and a list of messages ✓
c) A system prompt, a temperature, and a list of messages
d) An API key, a workspace, and a max tokens limit

**Explicação:** `messages.create` exige `model`, `max_tokens` e `messages`. O system prompt é opcional — define comportamento mas não é obrigatório para a chamada funcionar. A API key é configurada no cliente, não passada por chamada.

---

**Q2. When Claude decides to use a tool, who actually executes it?**

a) Claude runs it inside the model during the response
b) Anthropic runs it on their servers automatically
c) Your code runs it and sends the result back ✓
d) The SDK blocks the request until a human approves it

**Explicação:** Claude solicita a execução da ferramenta — seu código executa a função e devolve o resultado como `tool_result`. Claude não executa código. A Anthropic só executa server tools (web search, code execution), não ferramentas customizadas.

---

**Q3. Why does context management matter for long-running agents?**

a) Claude refuses requests that use more than half the window
b) Old messages are deleted automatically after ten turns
c) The window is finite and you pay for what's in it — so the goal is fitting the right things in ✓
d) Bigger contexts always improve quality, so you want them full

**Explicação:** O contexto tem limite físico e custo financeiro. Quando o contexto esgota, a requisição falha. Contextos maiores não garantem melhor qualidade — garantem custo maior. O objetivo é colocar as informações certas, não todas as informações.

---

**Q4. Which jobs are the best fit for a managed agent?**

a) Single questions that need one fast answer
b) Long-running, sandboxed, or background work ✓
c) High-volume classification at the lowest cost
d) Anything where you need to inspect every tool call yourself

**Explicação:** Managed agents são projetados para loops longos, trabalho com arquivos, tarefas que precisam sobreviver a falhas de rede e execução paralela. Para perguntas únicas, o overhead não se justifica. Para classificação de alto volume, Haiku com chamadas diretas é mais eficiente. Para inspeção de cada tool call, o loop manual dá mais controle.

---

**Q5. In Claude Code, which slash command invokes the built-in skill for working with the Claude API?**

a) /anthropic-api
b) /claude-sdk
c) /claude-api ✓
d) /api-tools

**Explicação:** `/claude-api` invoca a skill Claude API diretamente. Claude Code também detecta o SDK TypeScript automaticamente e invoca a skill sem o comando explícito. Para adicionar a skill via marketplace: `/plugin marketplace add AnthropicsSkills`.

---

## Gabarito

**Múltipla escolha:** 1-b, 2-c, 3-c, 4-b, 5-d, 6-b, 7-c, 8-c

**Verdadeiro ou Falso:**
- 9 — Falso. `response.content` é um array de blocos tipados. Sempre iterar e verificar `block.type`.
- 10 — Falso. Extended thinking adiciona latência e custo sem ganho em tarefas simples. Usar apenas quando a tarefa envolve raciocínio multi-etapa ou trade-offs.
- 11 — Verdadeiro. Para sistemas internos que você controla, ferramentas customizadas são mais diretas. MCP brilha quando o provedor do serviço mantém a integração.
- 12 — Falso. Just-in-time context é um padrão de design — uma decisão arquitetural sobre o que carregar e quando. Não requer nenhum recurso especial da API.
- 13 — Verdadeiro. O Agent define modelo, system prompt e ferramentas — é criado uma vez e reutilizado em múltiplas Sessions.

**Associação:** A-2, B-3, C-1, D-4

**Respostas curtas:**

15. Tools conectam Claude a dados e ações — seu código executa a função. Skills ensinam um procedimento — Claude segue as instruções do SKILL.md. Exemplo: tool para buscar um ticket no banco de dados; skill para formatar o relatório de status no padrão da equipe.

16. Enviar a mensagem de kickoff antes de abrir o stream. O stream só entrega eventos que ocorrem após sua abertura — a resposta do agente é perdida e a sessão parece travar.

17. Porque o modelo mais barato que produz saída aceitável é a escolha correta. Começar pelo Opus e descer é mais caro e produz viés de confirmação — a tendência de aceitar a qualidade do Opus como necessária quando Haiku teria sido suficiente.