10-api/quiz.md

# Quiz — Building with the Claude API

## Múltipla escolha

**1. Por que você nunca deve fazer chamadas à API da Anthropic diretamente do código client-side?**

a) Porque o browser não suporta requisições HTTP
b) Porque a API key ficaria exposta e qualquer pessoa poderia extraí-la e fazer requisições não autorizadas
c) Porque chamadas client-side são mais lentas que chamadas server-side
d) Porque a API só aceita requisições de servidores

**2. Qual é a sequência correta de etapas que o modelo executa ao processar uma requisição?**

a) Geração → Tokenização → Embedding → Contextualização
b) Contextualização → Tokenização → Embedding → Geração
c) Tokenização → Embedding → Contextualização → Geração
d) Embedding → Tokenização → Geração → Contextualização

**3. Você quer que Claude gere histórias criativas e imprevisíveis. Qual configuração de temperatura usar?**

a) 0.0
b) 0.3
c) 0.5
d) 1.0

**4. Qual técnica combinar para obter JSON limpo sem texto explicativo ao redor?**

a) System prompt + stop sequences
b) Assistant prefilling + stop sequences
c) Temperature baixa + max_tokens alto
d) Streaming + JSON parsing

**5. Por que testar um prompt uma ou duas vezes antes de ir para produção é insuficiente?**

a) Porque Claude muda de comportamento com frequência
b) Porque usuários reais fornecem inputs inesperados que quebram prompts que pareciam sólidos em testes limitados
c) Porque a API tem limites de rate que afetam os testes
d) Porque prompts precisam ser testados em múltiplos modelos

**6. Qual é a principal diferença entre um code grader e um model grader?**

a) Code graders são mais caros; model graders são mais baratos
b) Code graders validam critérios objetivos programaticamente; model graders avaliam qualidade subjetiva usando outro modelo
c) Code graders funcionam apenas com Python; model graders funcionam com qualquer linguagem
d) Code graders são mais lentos; model graders são mais rápidos

**7. Qual é a principal causa de agentes que não usam ferramentas disponíveis ou as usam incorretamente?**

a) Schemas JSON mal formatados
b) Temperatura muito alta
c) Descriptions de ferramentas vagas ou imprecisas
d) Excesso de ferramentas disponíveis simultaneamente

**8. Qual estratégia de chunking é mais indicada para produção quando você não tem garantias sobre a estrutura do documento?**

a) Semantic-based chunking
b) Structure-based chunking
c) Size-based chunking com overlap
d) Sentence-based chunking

**9. O que é cosine distance e como interpretar seus valores?**

a) Medida de comprimento de vetores; valores maiores indicam vetores mais longos
b) 1 menos cosine similarity; valores menores indicam maior similaridade
c) Produto escalar de dois vetores; valores negativos indicam oposição
d) Média dos valores de dois embeddings; valores próximos de 0 indicam diferença

**10. Por que BM25 complementa a busca semântica em vez de substituí-la?**

a) BM25 é mais rápido que busca semântica
b) BM25 encontra correspondências exatas de termos; busca semântica encontra conteúdo conceitualmente relacionado
c) BM25 funciona sem embeddings; busca semântica requer GPU
d) BM25 é mais preciso para textos longos; busca semântica para textos curtos

**11. Qual é o conteúdo mínimo necessário para que o prompt caching funcione?**

a) 512 tokens
b) 1024 tokens
c) 2048 tokens
d) 4096 tokens

**12. Extended thinking é incompatível com qual parâmetro?**

a) `max_tokens`
b) `tools`
c) `temperature`
d) `system`

**13. O que acontece com variáveis e imports entre execuções de código no Code Execution tool?**

a) São preservados automaticamente entre execuções
b) São salvos em cache por 5 minutos
c) Cada execução começa com ambiente completamente limpo
d) Dependem do tamanho do código executado

**14. Qual é a diferença fundamental entre workflows e agentes?**

a) Workflows usam Claude; agentes usam outros modelos
b) Workflows têm passos predefinidos; agentes decidem os passos com base nas ferramentas disponíveis
c) Workflows são mais caros; agentes são mais baratos
d) Workflows funcionam offline; agentes requerem conexão constante

**15. Qual padrão de workflow é mais adequado quando Claude ignora algumas constraints em prompts longos?**

a) Parallelização
b) Routing
c) Chaining
d) Evaluator-Optimizer

---

## Verdadeiro ou Falso

**16. `response.content` pode ser tratado como string quando a resposta contém apenas texto.**

**17. O cache de prompt é invalidado se qualquer caractere do conteúdo cacheado mudar.**

**18. Ferramentas abstratas e genéricas produzem agentes mais flexíveis do que ferramentas hiper-especializadas.**

**19. Em MCP, resources são usados para executar ações; tools são usados para expor dados.**

**20. Environment inspection é opcional para agentes que executam apenas operações de leitura.**

---

## Associação

**21. Associe cada padrão de workflow ao problema que resolve:**

| Padrão | Problema |
|---|---|
| A. Evaluator-Optimizer | 1. Tipos diferentes de request precisam de abordagens diferentes |
| B. Parallelização | 2. Output precisa ser refinado iterativamente até atingir critério de qualidade |
| C. Chaining | 3. Decisão complexa envolve múltiplos critérios independentes |
| D. Routing | 4. Prompt longo com muitas constraints produz resultados inconsistentes |

---

## Resposta curta

**22. Explique por que a description de uma ferramenta é mais importante que sua implementação do ponto de vista do comportamento do agente.**

**23. Qual é a diferença prática entre usar BM25 sozinho e usar um Retriever com RRF combinando BM25 e busca semântica? Dê um exemplo de quando cada abordagem falharia.**

**24. Por que preferir workflows em vez de agentes para a maioria das aplicações em produção?**

---

## 🎓 Questões do quiz oficial do curso

**Q1 — Quiz on accessing Claude with the API**

You want to send a request to Claude's API. What's the minimum information you must include?

a) Only the API key and your question
b) Just your message text
c) API key, model name, messages, and max tokens ✓
d) Your name, email, and message

**Explicação:** `messages.create` exige `model`, `max_tokens` e `messages`. A API key é configurada no cliente, não passada por chamada. System prompt, temperature e tools são opcionais.

---

**Q2 — Quiz on accessing Claude with the API**

You ask Claude "What is pizza?" and it answers. Then you ask "What toppings are popular?" but Claude doesn't understand what you're referring to. What's the problem?

a) Your internet connection is slow
b) Claude is broken
c) You asked too quickly
d) Claude doesn't remember previous messages ✓

**Explicação:** Claude não armazena histórico entre chamadas. Cada requisição é independente. Para manter contexto, você deve enviar o histórico completo de mensagens em cada chamada.

---

**Q3 — Quiz on accessing Claude with the API**

Users complain your chat app feels slow because they wait 20 seconds staring at a loading spinner. What can fix this?

a) Asking shorter questions
b) Using a faster internet connection
c) Enabling response streaming ✓
d) Using a different web browser

**Explicação:** Streaming envia tokens incrementalmente assim que são gerados. O usuário vê texto aparecer progressivamente em vez de esperar a resposta completa.

---

**Q4 — Quiz on accessing Claude with the API**

You're building a web app that talks to Claude. Where should you store your API key?

a) In your mobile app that users install
b) In a text file on the user's computer
c) On your server that users can't access ✓
d) In your JavaScript code that users download

**Explicação:** API key em código client-side é acessível a qualquer pessoa que inspecione o código. A key deve ficar no servidor, que faz as chamadas à API em nome do cliente.

---

**Q5 — Quiz on accessing Claude with the API**

You want Claude to give very predictable, consistent answers for a factual Q&A app. What temperature setting should you use?

a) Temperature doesn't matter for facts
b) Low temperature (near 0.0) ✓
c) Medium temperature (around 0.5)
d) High temperature (near 1.0)

**Explicação:** Temperature baixa faz Claude escolher quase sempre o token de maior probabilidade, produzindo respostas mais determinísticas e consistentes.

---

**Q6 — Quiz on accessing Claude with the API**

You're building an app that needs clean JSON from Claude with no extra text or formatting. How do you get just the raw JSON?

a) Send the request multiple times and pick the best one
b) Ask Claude very nicely to only return JSON
c) Combine prefilled messages and stop sequences ✓
d) Use a very high temperature setting

**Explicação:** Prefill com ` ```json` força Claude a continuar com conteúdo JSON. Stop sequence ` ``` ` encerra quando Claude tenta fechar o bloco. Resultado: JSON puro sem markdown.

---

**Q7 — Quiz on prompt evaluation**

You wrote a prompt and tested it once. It worked fine, so you deployed it to production. What's the main risk?

a) Users will provide unexpected inputs that break it ✓
b) The prompt will become too expensive
c) The prompt will work too slowly
d) Other developers won't understand it

**Explicação:** Um prompt testado com poucos exemplos controlados frequentemente falha com inputs reais de usuários. Avaliação sistemática com dataset representativo é necessária antes de produção.

---

**Q8 — Quiz on prompt evaluation**

You need test cases for your prompt evaluation. Which model should you use for generation?

a) The most expensive model available
b) Multiple models combined
c) A faster model like Haiku ✓
d) The same model you're testing

**Explicação:** Geração de dataset é uma tarefa simples que não requer o modelo mais capaz. Haiku é mais rápido e barato, reduzindo o custo do pipeline de avaliação.

---

**Q9 — Quiz on prompt engineering techniques**

What is the main purpose of using XML tags in prompts?

a) To reduce the token count of prompts
b) To increase the processing speed of AI models
c) To add structure and clarity, especially when including large amounts of content ✓
d) To make prompts look more professional

**Explicação:** Tags XML criam delimitadores claros entre seções do prompt, especialmente úteis quando há grandes volumes de dados ou mistura de tipos de conteúdo diferentes.

---

**Q10 — Quiz on tool use with Claude**

When Claude decides to use a tool, who actually executes it?

a) Claude runs it inside the model during the response
b) Anthropic runs it on their servers automatically
c) Your code runs it and sends the result back ✓
d) The SDK blocks the request until a human approves it

**Explicação:** Claude solicita a execução — seu código executa a função e retorna o resultado como `tool_result`. Claude não executa código. A Anthropic só executa server tools como web search e code execution.

---

**Q11 — Quiz on features of Claude**

You're making many requests with the same large system prompt. What feature would make your requests faster and cheaper?

a) PDF processing
b) Citations
c) Extended thinking
d) Prompt caching ✓

**Explicação:** Prompt caching armazena o trabalho de pré-processamento de partes estáticas. System prompts grandes e estáticos são os candidatos ideais — o ganho é proporcional ao tamanho e à frequência de uso.

---

**Q12 — Quiz on features of Claude**

What is a key limitation of Claude's Code Execution tool?

a) It can only run JavaScript code
b) It has no network access and runs in an isolated Docker container ✓
c) It requires users to provide their own execution environment
d) It can only process text files

**Explicação:** Code execution roda em container Docker isolado sem acesso à rede. Por isso a Files API é o mecanismo para entrada e saída de dados no ambiente de execução.

---

**Q13 — Quiz on Model Context Protocol**

You're building a document system where users can type @document_name to reference files. What MCP feature is best for exposing the document contents?

a) Tools
b) Clients
c) Prompts
d) Resources ✓

**Explicação:** Resources expõem dados para leitura — exatamente o caso de uso de referência a documentos. Tools são para ações; prompts são para templates de instruções.

---

**Q14 — Quiz on Agents and Workflows**

You need to choose between a workflow and an agent. Reliability and predictable results are most important. Which should you pick?

a) Always use an agent for maximum flexibility
b) Use a workflow since it's more reliable and testable ✓
c) Combine both approaches equally
d) Use whichever is easier to code

**Explicação:** Workflows têm passos predefinidos, são mais fáceis de testar e produzem comportamento mais previsível. Agentes oferecem flexibilidade mas com menor taxa de sucesso e avaliação mais difícil.

---

## Gabarito

**Múltipla escolha:** 1-b, 2-c, 3-d, 4-b, 5-b, 6-b, 7-c, 8-c, 9-b, 10-b, 11-b, 12-c, 13-c, 14-b, 15-c

**Verdadeiro ou Falso:**
- 16 — Falso. `response.content` é sempre um array de blocos tipados. Mesmo com apenas texto, iterar e verificar `block.type` é o contrato correto da API.
- 17 — Verdadeiro. Qualquer mudança — um caractere, uma vírgula — invalida o cache daquele componente.
- 18 — Verdadeiro. Ferramentas genéricas permitem que Claude combine-as de formas não antecipadas. Claude Code demonstra isso com `bash`, `read`, `write`, `edit`.
- 19 — Falso. É o inverso: tools executam ações; resources expõem dados para leitura.
- 20 — Falso. Environment inspection é necessária mesmo para operações de leitura — Claude precisa verificar o que leu para decidir o próximo passo corretamente.

**Associação:** A-2, B-3, C-4, D-1

**Respostas curtas:**

22. Claude lê a description para decidir quando e como chamar a ferramenta — não o código. Uma implementação perfeita com description vaga produz uso incorreto ou ausência de uso. A description é a interface entre Claude e a ferramenta; o código é a implementação que Claude nunca vê.

23. BM25 sozinho falha para queries conceituais onde o usuário não usa os termos exatos do documento. Busca semântica sozinha falha para IDs, códigos de erro e termos técnicos raros que aparecem em contextos semanticamente diferentes. O Retriever com RRF combina os dois: BM25 garante que `INC-2023-Q4-011` seja encontrado onde aparece; busca semântica garante que "problemas de estabilidade" encontre a seção de engenharia de software mesmo sem usar essa expressão exata.

24. Workflows têm passos predefinidos, são mais fáceis de testar (você sabe exatamente o que cada etapa deve produzir), têm comportamento previsível e taxa de sucesso maior. Agentes oferecem flexibilidade mas com menor confiabilidade, avaliação mais difícil e comportamento menos previsível. Para produção, confiabilidade supera flexibilidade na maioria dos casos.