Entendido. Vou avaliar durante a geração e propor se fizer sentido.

Começando agora.

---

10-api/concepts.md

# Building with the Claude API — Conceitos

## Visão geral do curso

Este módulo cobre a API da Anthropic em profundidade técnica: desde a primeira chamada até sistemas completos com RAG, tool use, agentes, workflows e MCP. É o curso mais extenso da trilha — cobre fundamentos que os outros módulos introduzem e os aprofunda com implementação real.

## Arquitetura de uma requisição

Toda interação com a API segue um fluxo de cinco etapas:

1. Requisição do cliente para seu servidor
2. Requisição do seu servidor para a API da Anthropic
3. Processamento pelo modelo (tokenização → embedding → contextualização → geração)
4. Resposta da API para seu servidor
5. Resposta do seu servidor para o cliente

**Por que um servidor intermediário é obrigatório:** a API key nunca deve ser exposta em código client-side. Qualquer pessoa com acesso ao código do browser pode extrair a key e fazer requisições não autorizadas. A key fica no servidor; o cliente fala com o seu servidor.

## Processamento interno do modelo

Quando uma requisição chega, o modelo executa quatro etapas antes de gerar qualquer token:

**Tokenização:** o texto é quebrado em tokens — palavras inteiras, partes de palavras, espaços, símbolos. Aproximação útil: 1 token ≈ 1 palavra.

**Embedding:** cada token é convertido em um vetor numérico longo que representa seus possíveis significados. O significado exato de cada dimensão do vetor não é interpretável por humanos — é aprendido durante o treinamento.

**Contextualização:** os embeddings são refinados com base nas palavras ao redor para determinar o significado mais provável no contexto específico.

**Geração:** os embeddings contextualizados passam por uma camada de saída que calcula probabilidades para cada possível próximo token. O modelo não escolhe sempre o token de maior probabilidade — usa uma combinação de probabilidade e aleatoriedade controlada (temperatura).

## Condições de parada

Após cada token gerado, o modelo verifica três condições:

- `max_tokens` atingido — limite definido na requisição
- Token de fim de sequência gerado — o modelo decidiu parar
- Stop sequence encontrada — uma string predefinida que encerra a geração

## Parâmetros obrigatórios da Messages API

Toda chamada a `messages.create` exige três parâmetros:

- `model` — qual modelo processa a requisição
- `max_tokens` — teto de tokens na resposta (não é alvo, é limite)
- `messages` — array de objetos com `role` (`user` ou `assistant`) e `content`

Parâmetros opcionais relevantes: `system`, `tools`, `temperature`, `stop_sequences`, `thinking`, `stream`.

## Temperatura

Valor decimal entre 0 e 1 que controla a distribuição de probabilidade sobre os tokens candidatos.

- **0.0** — completamente determinístico, sempre escolhe o token de maior probabilidade
- **1.0** — distribuição mais uniforme, maior variedade e criatividade

Faixas práticas:
- 0.0–0.3: respostas factuais, extração, código, classificação
- 0.4–0.7: sumarização, conteúdo educacional, resolução de problemas
- 0.8–1.0: brainstorming, escrita criativa, marketing, geração de ideias

Temperatura não garante outputs diferentes — apenas altera a probabilidade de obtê-los.

## Streaming

Com streaming, a API envia eventos incrementais em vez de esperar a resposta completa. Tipos de eventos relevantes:

- `MessageStart` — início de uma nova mensagem
- `ContentBlockStart` — início de um bloco de conteúdo
- `ContentBlockDelta` — fragmento do texto gerado
- `ContentBlockStop` — bloco concluído
- `MessageDelta` — mensagem concluída
- `MessageStop` — fim da transmissão

O SDK oferece `client.messages.stream()` com `stream.text_stream` para iterar diretamente sobre os fragmentos de texto, e `stream.get_final_message()` para obter a mensagem completa após o streaming.

## Structured data e prefilling

Para obter JSON limpo sem texto explicativo ao redor, combinar duas técnicas:

**Assistant prefilling:** adicionar uma mensagem com role `assistant` antes de enviar a requisição, fazendo Claude continuar a partir daquele ponto. Exemplo: prefill com ` ```json` força Claude a continuar com conteúdo JSON.

**Stop sequences:** encerrar a geração quando Claude tentar fechar o bloco de código com ` ``` `.

Resultado: JSON puro sem markdown ao redor, pronto para `json.loads()`.

## Prompt evaluation

Sistema para medir objetivamente a qualidade de prompts antes de ir para produção.

**Por que é necessário:** testar um prompt uma ou duas vezes e considerar suficiente é o erro mais comum. Usuários reais fornecem inputs inesperados que quebram prompts que pareciam sólidos em testes limitados.

**Pipeline de cinco etapas:**
1. Rascunhar o prompt
2. Criar dataset de avaliação (20–30 casos representativos)
3. Executar cada caso pelo prompt
4. Passar os outputs por um grader
5. Calcular score médio, ajustar o prompt, repetir

**Tipos de graders:**

*Code grader* — validação programática: sintaxe JSON (`json.loads`), sintaxe Python (`ast.parse`), sintaxe regex (`re.compile`). Retorna 0 ou 10. Rápido, determinístico, ideal para critérios objetivos.

*Model grader* — outro modelo avalia a qualidade. Pede strengths, weaknesses e reasoning além do score numérico — sem esse contexto, modelos tendem a dar scores medianos. Usa temperatura 0 para consistência. Mais flexível, cobre critérios subjetivos.

*Human grader* — revisão manual. Mais preciso para qualidade geral, mas lento e caro.

**Score combinado:** média entre code grader e model grader dá peso igual a critérios objetivos e subjetivos.

**Geração de dataset com Claude:** usar Haiku (mais rápido e barato) para gerar casos de teste. O processo em duas etapas — gerar ideias diversas primeiro, depois expandir cada ideia em um caso completo — produz datasets mais variados do que gerar casos diretamente.

**PromptEvaluator:** classe que encapsula todo o pipeline com suporte a concorrência via `ThreadPoolExecutor`. Parâmetro `max_concurrent_tasks` controla paralelismo — começar com valor baixo (1–3) para evitar rate limiting.

## Prompt engineering

Técnicas para melhorar a qualidade e consistência dos outputs:

**Clareza e diretividade:** começar com um verbo de ação ("Write", "Generate", "Create"). A primeira linha é a mais importante. Usar instruções, não perguntas.

**Especificidade:** definir guidelines de output (comprimento, formato, atributos) e/ou passos de processo (sequência de raciocínio antes da resposta). Guidelines de output devem estar em quase todo prompt. Passos de processo são úteis para problemas complexos com múltiplas perspectivas.

**Tags XML:** usar para delimitar seções quando o prompt inclui grandes volumes de dados ou mistura tipos de conteúdo diferentes. Tags descritivas (`<athlete_information>`, `<my_code>`, `<docs>`) são mais úteis que genéricas (`<data>`).

**Exemplos (one-shot / multi-shot):** fornecer pares input/output de exemplo, especialmente para casos extremos e formatos complexos. Usar tags XML para estruturar os exemplos. Explicar por que o output de exemplo é bom. Buscar exemplos nos outputs de maior score das avaliações.

## Tool use

Ferramentas são funções definidas pelo desenvolvedor que Claude pode solicitar durante uma conversa. Claude decide quando chamar; o código do desenvolvedor executa.

**Definição de uma ferramenta:** JSON Schema com `name`, `description` e `input_schema`. A description é o que Claude lê para decidir se deve chamar a ferramenta — descriptions vagas são a principal causa de uso incorreto.

**Fluxo de tool use:**
1. Enviar mensagem com array `tools`
2. Claude responde com `stop_reason: "tool_use"` e bloco `tool_use` contendo `id`, `name` e `input`
3. Executar a função com os parâmetros fornecidos
4. Retornar resultado como mensagem `user` com bloco `tool_result` referenciando o `tool_use_id`
5. Repetir até `stop_reason: "end_turn"`

**Tool runner do SDK:** disponível para TypeScript, Python e Ruby. Constrói schemas a partir das funções reais e gerencia o loop automaticamente. Elimina o while loop manual, o switch de stop_reason e a escrita de schemas JSON.

**Fine-grained tool calling:** desabilita validação JSON no lado da API, entregando chunks assim que Claude os gera. Útil para streaming de argumentos de ferramentas em tempo real. Requer tratamento de JSON inválido no cliente.

**Text editor tool:** ferramenta built-in com schema fornecido pela Anthropic. O desenvolvedor fornece a implementação das operações (`view`, `str_replace`, `create`, `insert`, `undo_edit`). Schema atual: `text_editor_20250728` / `str_replace_based_edit_tool`. O dispatcher roteia pelo campo `command` dentro do `tool_input`.

**Web search tool:** server tool — Anthropic executa, resultado vem na mesma resposta sem agent loop. Schema: `web_search_20250305`. Parâmetros: `max_uses` (limite de buscas por requisição) e `allowed_domains` (restringe a domínios específicos). Requer habilitação no console da Anthropic.

**Batch tool:** permite que Claude solicite múltiplas tool calls simultaneamente em uma única resposta, reduzindo o número de turnos necessários.

## RAG — Retrieval Augmented Generation

Técnica para trabalhar com documentos grandes demais para caber em um único prompt. Em vez de incluir o documento inteiro, divide-se em chunks e inclui apenas os mais relevantes para cada pergunta.

**Quando usar:** documentos muito grandes, múltiplos documentos, necessidade de otimizar custo e latência. RAG adiciona complexidade — só vale quando os benefícios superam o custo de implementação.

**Estratégias de chunking:**

*Size-based (por caracteres):* divide em blocos de tamanho fixo com overlap. Mais simples, funciona com qualquer tipo de documento incluindo código. Fallback confiável para produção. Risco: corta palavras e perde contexto de seção.

*Structure-based (por seção):* divide em headers, parágrafos ou seções. Produz chunks mais significativos. Só funciona quando a estrutura do documento é garantida.

*Sentence-based (por sentença):* divide em sentenças e agrupa com overlap. Meio-termo entre size-based e semantic-based.

*Semantic-based:* agrupa sentenças relacionadas por similaridade semântica. Mais preciso, mais caro computacionalmente.

Não existe estratégia universalmente melhor — depende do tipo de documento e do caso de uso.

**Embeddings:** representação numérica do significado de um texto. Vetor de floats entre -1 e +1. O significado de cada dimensão não é interpretável — é aprendido durante o treinamento do modelo de embedding. Provider recomendado: VoyageAI (`voyage-3-large`). `input_type="query"` para buscas, `input_type="document"` para indexação.

**Cosine similarity:** métrica para comparar embeddings. Varia de -1 a 1 (1 = muito similar, -1 = muito diferente). Cosine distance = 1 - cosine similarity (valores menores = mais similar).

**BM25 (lexical search):** algoritmo de busca por correspondência exata de termos. Complementa a busca semântica para casos onde termos específicos (IDs, códigos, nomes técnicos) precisam ser encontrados exatamente. Parâmetros: `k1` (saturação de frequência de termos, padrão 1.5) e `b` (normalização por tamanho do documento, padrão 0.75).

**Reciprocal Rank Fusion (RRF):** técnica para combinar resultados de múltiplos índices de busca. Fórmula: `RRF(d) = Σ(1 / (k + rank_i(d)))`. Normaliza rankings de sistemas com escalas diferentes. `k=60` é o valor clássico; valores menores produzem resultados mais contrastantes.

**Pipeline RAG completo:**
1. Chunking do documento
2. Geração de embeddings para cada chunk
3. Armazenamento em vector store
4. Geração de embedding para a query do usuário
5. Busca por similaridade no vector store
6. Construção do prompt com os chunks mais relevantes
7. Chamada à API com o prompt enriquecido

## Features de Claude

### Extended thinking

Permite que Claude raciocine antes de responder. Ativado com `thinking: {"type": "enabled", "budget_tokens": N}`. Mínimo de 1024 tokens de budget. `max_tokens` deve ser maior que `budget_tokens`.

A resposta inclui blocos `ThinkingBlock` (raciocínio visível) e `TextBlock` (resposta final). Blocos de thinking têm assinatura criptográfica que impede adulteração.

`RedactedThinkingBlock` ocorre quando o raciocínio é sinalizado por sistemas de segurança internos. O conteúdo cifrado deve ser preservado e retornado em conversas futuras.

Incompatível com: message prefilling e temperature.

String para forçar redacted thinking em testes: `ANTHROPIC_MAGIC_STRING_TRIGGER_REDACTED_THINKING_46C9A13E193C177646C7398A98432ECCCE4C1253D5E2D82641AC0E52CC2876CB`

### Image support

Imagens são enviadas como blocos `image` dentro de mensagens `user`. Formatos: base64 ou URL. Limite: 100 imagens por requisição, 5MB por imagem. Custo em tokens: `(width × height) / 750`.

As mesmas técnicas de prompt engineering para texto se aplicam a imagens — prompts detalhados com metodologia passo a passo produzem resultados muito melhores que perguntas simples.

### PDF support

PDFs são enviados como blocos `document` com `type: "base64"` e `media_type: "application/pdf"`. Claude extrai texto, imagens, tabelas e estrutura do documento.

### Citations

Permite que Claude referencie trechos específicos dos documentos fornecidos. Ativado adicionando `title` e `citations: {"enabled": True}` ao bloco `document`.

Funciona com PDFs (retorna número de página) e texto plano (retorna posição de caractere). A resposta inclui blocos com `cited_text`, `document_index`, `document_title` e localização da citação.

### Prompt caching

Armazena o trabalho de pré-processamento de partes estáticas do prompt para reutilização em requisições subsequentes. Cache dura 1 hora.

Ativado adicionando `cache_control: {"type": "ephemeral"}` a blocos específicos. Requer forma expandida do bloco (não shorthand). Conteúdo mínimo para caching: 1024 tokens (soma de todos os blocos até o breakpoint).

Ordem de processamento: tools → system prompt → messages. Até 4 breakpoints por requisição.

Mudança de qualquer caractere no conteúdo cacheado invalida o cache daquele componente.

`response.usage` reporta `cache_creation_input_tokens` (primeira requisição) e `cache_read_input_tokens` (requisições subsequentes).

Padrão para cachear tools: clonar a lista, clonar o último tool, adicionar `cache_control` ao clone.
Padrão para cachear system prompt: converter de string para lista com bloco `{"type": "text", "text": system, "cache_control": {"type": "ephemeral"}}`.

### Files API e Code Execution

**Files API:** upload de arquivos antecipado com referência por ID em requisições futuras. Útil para arquivos grandes ou referenciados múltiplas vezes. Operações: `upload`, `list`, `delete`, `download`, `retrieve_metadata`. Beta — requer header `files-api-2025-04-14`.

**Code Execution:** server tool que executa Python em container Docker isolado sem acesso à rede. Schema: `code_execution_20250825`. Beta — requer header `code-execution-2025-08-25`. `max_tokens` deve ser alto (10000+) pois code execution gera muito mais tokens.

**Combinação Files API + Code Execution:** Files API é o mecanismo para entrada e saída de dados no container. Fluxo: upload do arquivo → bloco `container_upload` na mensagem → Claude escreve e executa código → outputs disponíveis via Files API para download.

Cada execução de código começa com slate limpo — sem variáveis ou imports de execuções anteriores.

## MCP na API

MCP resolve o problema de manutenção de integrações com serviços de terceiros. O provedor do serviço publica e mantém o servidor MCP.

**Três primitivos do MCP:**

*Tools:* funções que Claude pode chamar para executar ações. Definidas com `@mcp.tool()` no Python SDK. O decorator gera o JSON Schema automaticamente a partir de type hints e `Field` do Pydantic.

*Resources:* dados que o servidor expõe para leitura. Dois tipos: diretos (URI estático como `docs://documents`) e templated (URI com parâmetros como `docs://documents/{doc_id}`). Definidos com `@mcp.resource()`. MIME type indica o formato dos dados.

*Prompts:* templates de instruções pré-testadas que clientes podem usar. Definidos com `@mcp.prompt()`. Retornam lista de mensagens prontas para enviar ao modelo.

**MCP Inspector:** ferramenta de desenvolvimento para testar servidor MCP sem conectar a uma aplicação. Iniciado com `mcp dev mcp_server.py`. Interface browser na porta 6277.

**Arquitetura cliente-servidor:**
- MCP Client: classe customizada que encapsula a sessão e expõe `list_tools()`, `call_tool()`, `list_prompts()`, `get_prompt()`, `read_resource()`
- Client Session: conexão real com o servidor (parte do SDK Python do MCP)
- Comunicação mais comum: stdio (standard input/output) na mesma máquina

**Adicionando MCP ao Claude Code:**
`claude mcp add [server-name] [command-to-start-server]`

## Agentes e workflows

**Workflows:** série predefinida de chamadas ao modelo para resolver um problema conhecido. Usar quando os passos exatos são conhecidos antecipadamente.

**Agentes:** Claude recebe ferramentas e decide como usá-las para atingir um objetivo. Usar quando os passos não são conhecidos antecipadamente.

Recomendação geral: preferir workflows onde possível. São mais confiáveis, testáveis e previsíveis. Agentes oferecem flexibilidade mas têm taxa de sucesso menor e são mais difíceis de avaliar.

**Padrões de workflow:**

*Evaluator-Optimizer:* produtor gera output → grader avalia → feedback volta ao produtor → repete até aprovação. Exemplo: gerar modelo 3D → renderizar → comparar com imagem original → corrigir.

*Parallelização:* dividir uma tarefa complexa em sub-tarefas independentes executadas simultaneamente → agregar resultados. Cada sub-tarefa pode ter prompt, ferramentas e critérios especializados. Útil quando uma decisão envolve múltiplos critérios independentes.

*Chaining:* dividir tarefa grande em etapas sequenciais focadas. Cada etapa recebe o output da anterior. Útil quando Claude ignora algumas constraints em prompts longos — separar geração de revisão produz resultados mais consistentes.

*Routing:* categorizar o input primeiro → encaminhar para pipeline especializado. Input vai para apenas um pipeline, não todos. Útil quando tipos diferentes de request precisam de abordagens diferentes.

**Ferramentas abstratas vs. especializadas:** ferramentas genéricas e combináveis (`bash`, `read`, `write`, `edit`) produzem agentes mais flexíveis do que ferramentas hiper-especializadas (`refactor_code`, `install_dependencies`). Claude Code demonstra esse princípio — usa ferramentas básicas para resolver problemas que os desenvolvedores nunca anteciparam explicitamente.

**Environment inspection:** Claude precisa observar os resultados de suas ações para operar efetivamente. Antes de modificar um arquivo, lê o conteúdo atual. Após executar uma ação em UI, recebe screenshot. Projetar agentes sempre com a pergunta: "Como Claude vai saber se essa ação funcionou?"