# Claude Developer Platform — Uso Prático

## Configuração inicial

**1. Obter API key**
Acesse platform.claude.com, compre créditos e gere uma API key. A key só é exibida uma vez — copie imediatamente.

**2. Armazenar a key com segurança**
Salve em arquivo `.env.local` ou variável de ambiente. Nunca hardcode em arquivos de código-fonte — é o caminho mais comum para vazamento no GitHub.

**3. Instalar o SDK**

TypeScript:
npm install @anthropic-ai/sdk

Python:
pip install anthropic

## Primeira chamada à API

Estrutura mínima funcional em TypeScript:

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Sua mensagem aqui" }],
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

Pontos obrigatórios:
- `response.content` é um array de blocos — sempre iterar e verificar `block.type`
- `max_tokens` é obrigatório — define o teto da resposta, não o tamanho real
- O client lê `ANTHROPIC_API_KEY` do ambiente automaticamente

## Escolhendo o modelo certo

**Workflow de seleção por custo crescente:**

1. Testar com Haiku primeiro — mais rápido e mais barato
2. Se a qualidade não for suficiente, subir para Sonnet
3. Só usar Opus quando a tarefa exigir raciocínio profundo ou análise complexa
4. Reservar Fable para os desafios mais difíceis onde o custo extra se justifica

**Avaliação antes de produção:**
Montar 20 a 30 exemplos representativos do workload real. Rodar os mesmos exemplos em cada tier. Parar no modelo mais barato cuja saída você colocaria em produção.

**Verificar custo por chamada:**
`response.usage` retorna `input_tokens` e `output_tokens`. O custo é calculado sobre esses dois valores.

**Roteamento por tipo de tarefa no mesmo endpoint:**
```python
def choose_model(task_type):
    if task_type == "classification":
        return "claude-haiku-4-5"
    elif task_type == "drafting":
        return "claude-sonnet-4-6"
    elif task_type == "complex_analysis":
        return "claude-opus-4-7"
```

## Implementando o agent loop manualmente

Estrutura completa em Python:

```python
messages = [{"role": "user", "content": "Sua tarefa aqui"}]

while True:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        tools=tools,
        messages=messages,
    )

    if response.stop_reason == "end_turn":
        for block in response.content:
            if block.type == "text":
                print(block.text)
        break

    if response.stop_reason == "tool_use":
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                result = run_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result,
                })
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})
```

Erros comuns:
- Não empurrar `response.content` de volta para `messages` antes dos tool results — quebra o histórico
- Não verificar `stop_reason` antes de processar — pode processar resposta final como tool call
- Esquecer de associar `tool_use_id` no `tool_result` — Claude não consegue correlacionar o resultado

## Definindo ferramentas

Estrutura de uma ferramenta bem definida:

```python
{
    "name": "lookup_building_code",
    "description": "Look up a specific building code section by its identifier. Returns the full text of that code section.",
    "input_schema": {
        "type": "object",
        "properties": {
            "section": {
                "type": "string",
                "description": "The building code section identifier to look up"
            }
        },
        "required": ["section"]
    }
}
```

**Regra para descriptions:**
A description é o que Claude lê para decidir se deve chamar a ferramenta. Descrições vagas produzem uso incorreto de ferramentas. Seja específico sobre o que a ferramenta faz e o que retorna.

**Dispatcher para múltiplas ferramentas:**

```python
def run_tool(name, tool_input):
    if name == "get_weather":
        return get_weather(tool_input["city"])
    elif name == "get_forecast":
        return get_forecast(tool_input["city"])
    raise ValueError(f"Unknown tool: {name}")
```

Adicionar uma ferramenta = adicionar ao array `tools` + adicionar um caso no dispatcher.

## Usando o tool runner do SDK

Elimina o loop manual, o switch de `stop_reason` e a escrita de schemas JSON:

```typescript
const runner = client.beta.messages.toolRunner({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Sua tarefa aqui" }],
  tools: [getWeather, getForecast], // funções reais, não schemas
});

const finalMessage = await runner.untilDone();
```

Quando usar o tool runner vs. loop manual:
- **Tool runner** — prototipagem rápida, ferramentas simples, quando o loop padrão é suficiente
- **Loop manual** — quando você precisa inspecionar cada turno, adicionar lógica entre tool calls, ou controlar o fluxo de forma não linear

## Habilitando extended thinking

```python
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},
    tools=[...],
    messages=[...],
)
```

Verificar blocos de thinking na resposta:

```python
for block in response.content:
    if block.type == "thinking":
        print("Raciocínio:", block.thinking)
    elif block.type == "text":
        print("Resposta:", block.text)
```

Quando ativar:
- Problemas com múltiplos passos de raciocínio
- Análise que envolve trade-offs entre opções
- Debugging de código complexo
- Análise regulatória ou de conformidade

Quando não ativar:
- Classificação simples
- Extração de dados
- Geração de boilerplate
- Qualquer tarefa onde uma resposta direta é suficiente

## Usando server tools

Web search — sem agent loop necessário:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    tools=[{"type": "web_search_20260209", "name": "web_search"}],
    messages=[{"role": "user", "content": "Sua pergunta aqui"}],
)

for block in response.content:
    if block.type == "server_tool_use":
        print(f"Ferramenta chamada: {block.name}")
    elif block.type == "text":
        print(block.text)
```

Code execution:

```python
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=1024,
    tools=[{"type": "code_execution_20260120", "name": "code_execution"}],
    messages=[{"role": "user", "content": "Calcule a média de [1,2,3,4,5]"}],
)

for block in response.content:
    if block.type == "bash_code_execution_tool_result":
        print(f"Saída: {block.content.stdout}")
    elif block.type == "text":
        print(block.text)
```

## Conectando a servidores MCP

```python
response = client.beta.messages.create(
    model="claude-opus-4-8",
    max_tokens=1000,
    messages=[{"role": "user", "content": "Sua tarefa aqui"}],
    mcp_servers=[
        {
            "type": "url",
            "url": "https://mcp.linear.app/mcp",
            "name": "linear",
            "authorization_token": os.environ["LINEAR_MCP_TOKEN"],
        }
    ],
    tools=[
        {
            "type": "mcp_toolset",
            "mcp_server_name": "linear",
        }
    ],
    betas=["mcp-client-2025-11-20"],
)
```

Restringir acesso a ferramentas específicas:

```python
tools=[
    {
        "type": "mcp_toolset",
        "mcp_server_name": "slack",
        "default_config": {"enabled": False},
        "configs": {
            "search_messages": {"enabled": True},
            "list_channels": {"enabled": True},
        },
    }
]
```

## Gerenciando contexto em agentes longos

**Compactação automática:**

```python
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    context_management={"edits": [{"type": "compact"}]},
    messages=messages,
)
```

**Prompt caching — marcar partes estáticas:**
Adicionar `cache_control` nas partes do prompt que não mudam entre chamadas (system prompt, definições de ferramentas, documentos de referência). O SDK e a documentação da API detalham a sintaxe exata por tipo de conteúdo.

**Just-in-time context — decisão de design:**
Não incluir documentos completos no system prompt. Expor ferramentas de busca e lookup. Deixar o agente puxar o que precisa quando precisa.

## Construindo um managed agent

Sequência obrigatória:

**1. Criar o agente (reutilizável):**

```python
agent = client.beta.agents.create(
    name="Nome do Agente",
    model="claude-opus-4-8",
    system="Instruções do agente aqui.",
    tools=[
        {"type": "agent_toolset_20260401", "default_config": {"enabled": True}}
    ],
)
```

**2. Criar o ambiente:**

```python
environment = client.beta.environments.create(
    name="nome-do-ambiente",
    config={
        "type": "cloud",
        "networking": {"type": "unrestricted"},
    },
)
```

**3. Criar a sessão:**

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    title="Título da sessão",
)
```

**4. Abrir o stream ANTES de enviar o kickoff:**

```python
with client.beta.sessions.events.stream(session_id=session.id) as stream:
    client.beta.sessions.events.send(
        session_id=session.id,
        events=[
            {
                "type": "user.message",
                "content": [{"type": "text", "text": "Sua tarefa aqui"}],
            }
        ],
    )

    for event in stream:
        if event.type == "agent.message":
            for block in event.content:
                if block.type == "text":
                    print(block.text, end="", flush=True)
        elif event.type == "agent.tool_use":
            print(f"\n[ferramenta] {event.name}")
        elif event.type == "session.status_idle":
            print("\n--- Agente concluído ---")
            break
```

**Erro crítico a evitar:** enviar o kickoff antes de abrir o stream. O stream só entrega eventos que ocorrem após sua abertura — eventos anteriores são perdidos.

## Usando Skills

```python
# 1. Fazer upload da Skill (uma vez)
skill = client.beta.skills.create(
    display_title="Nome da Skill",
    files=files_from_dir("pasta-da-skill"),
)

# 2. Anexar à requisição
response = client.beta.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=4096,
    betas=["skills-2025-10-02", "code-execution-2025-08-25"],
    container={
        "skills": [
            {
                "type": "custom",
                "skill_id": skill.id,
                "version": "latest",
            }
        ]
    },
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
    messages=[{"role": "user", "content": "Sua tarefa aqui"}],
)
```

Skills são beta — incluir o header beta correspondente.

## Usando Claude Code para gerar integrações

Quando o arquivo já tem a estrutura (stubs de funções), um único prompt bem formado é suficiente:

Estrutura do prompt eficaz:
1. Nomear o arquivo a ser modificado
2. Nomear o padrão a ser usado (ex: tool runner)
3. Descrever o estado final esperado

Claude Code detecta o SDK TypeScript automaticamente e invoca a skill Claude API. Se não detectar, invocar manualmente com `/claude-api`.

Para adicionar a skill via marketplace:
/plugin marketplace add AnthropicsSkills

(Atenção ao "s" no final de "Anthropics".)