10-api/usage.md

# Building with the Claude API — Uso Prático

## Configuração do ambiente

**Instalação:**

```
pip install anthropic python-dotenv voyageai
```

**Configuração da API key:**

Criar arquivo `.env` no diretório do projeto:
```
ANTHROPIC_API_KEY="sua-key-aqui"
```

Nunca hardcode a key no código. Sempre adicionar `.env` ao `.gitignore`.

**Inicialização do cliente:**

```python
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()
client = Anthropic()
model = "claude-sonnet-4-5"
```

O cliente lê `ANTHROPIC_API_KEY` do ambiente automaticamente.

## Funções helper reutilizáveis

Padrão adotado em todos os notebooks do curso:

```python
from anthropic.types import Message

def add_user_message(messages, message):
    user_message = {
        "role": "user",
        "content": message.content if isinstance(message, Message) else message,
    }
    messages.append(user_message)

def add_assistant_message(messages, message):
    assistant_message = {
        "role": "assistant",
        "content": message.content if isinstance(message, Message) else message,
    }
    messages.append(assistant_message)

def chat(messages, system=None, temperature=1.0, stop_sequences=[], tools=None):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
        "stop_sequences": stop_sequences,
    }
    if tools:
        params["tools"] = tools
    if system:
        params["system"] = system
    message = client.messages.create(**params)
    return message

def text_from_message(message):
    return "\n".join([block.text for block in message.content if block.type == "text"])
```

As funções `add_user_message` e `add_assistant_message` aceitam string, lista de blocos ou objeto `Message` completo — necessário para tool use.

## Primeira chamada e extração de resposta

```python
messages = []
add_user_message(messages, "O que é computação quântica? Responda em uma frase.")
response = chat(messages)
print(response.content[0].text)
```

`response.content` é sempre um array de blocos. Iterar e verificar `block.type` antes de acessar `.text`.

## Conversas multi-turno

Claude não armazena histórico — você mantém e envia a cada chamada:

```python
messages = []

add_user_message(messages, "Defina computação quântica em uma frase.")
response = chat(messages)
answer = text_from_message(response)
add_assistant_message(messages, answer)

add_user_message(messages, "Escreva mais uma frase sobre o tema.")
final_answer = chat(messages)
```

Sem o histórico completo, Claude não sabe a que "mais uma frase" se refere.

## System prompts

```python
system = """
Você é um tutor de matemática paciente.
Não responda diretamente às perguntas dos alunos.
Guie-os passo a passo até a solução.
"""

response = chat(messages, system=system)
```

A API não aceita `system=None` — incluir o parâmetro apenas quando houver valor.

## Temperatura por caso de uso

```python
# Respostas factuais e consistentes
response = chat(messages, temperature=0.0)

# Brainstorming e criatividade
response = chat(messages, temperature=1.0)
```

## Streaming

```python
with client.messages.stream(
    model=model,
    max_tokens=1000,
    messages=messages
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    
    final_message = stream.get_final_message()
```

`stream.text_stream` filtra automaticamente blocos que não são texto. `stream.get_final_message()` retorna a mensagem completa após o streaming — usar para persistência.

## Structured data com prefilling e stop sequences

```python
messages = []
add_user_message(messages, "Gere uma regra EventBridge da AWS como JSON")
add_assistant_message(messages, "```json")

text = chat(messages, stop_sequences=["```"])
clean_json = json.loads(text.strip())
```

O prefill com ` ```json` força Claude a continuar com conteúdo JSON. A stop sequence ` ``` ` encerra quando Claude tenta fechar o bloco.

## Pipeline de prompt evaluation

**Estrutura completa com PromptEvaluator:**

```python
evaluator = PromptEvaluator(max_concurrent_tasks=1)

# Gerar dataset
dataset = evaluator.generate_dataset(
    task_description="Gerar plano alimentar de 1 dia para atleta",
    prompt_inputs_spec={
        "height": "Altura do atleta em cm",
        "weight": "Peso do atleta em kg",
        "goal": "Objetivo do atleta",
        "restrictions": "Restrições alimentares",
    },
    output_file="dataset.json",
    num_cases=3,
)

# Definir o prompt a avaliar
def run_prompt(prompt_inputs):
    prompt = f"""
    Gere um plano alimentar de um dia para o atleta.
    
    <athlete_information>
    - Altura: {prompt_inputs["height"]}
    - Peso: {prompt_inputs["weight"]}
    - Objetivo: {prompt_inputs["goal"]}
    - Restrições: {prompt_inputs["restrictions"]}
    </athlete_information>
    
    Guidelines:
    1. Inclua total calórico diário
    2. Mostre proteínas, gorduras e carboidratos
    3. Especifique horário de cada refeição
    4. Use apenas alimentos dentro das restrições
    5. Liste porções em gramas
    """
    messages = []
    add_user_message(messages, prompt)
    return chat(messages)

# Executar avaliação
results = evaluator.run_evaluation(
    run_prompt_function=run_prompt,
    dataset_file="dataset.json",
    extra_criteria="""
    O output deve incluir:
    - Total calórico diário
    - Breakdown de macronutrientes
    - Refeições com alimentos, porções e horários
    """,
)
```

Manter `num_cases` baixo (2–3) durante desenvolvimento. Aumentar para validação final.

## Graders manuais

**Code grader para validação de sintaxe:**

```python
import ast, re, json

def validate_json(text):
    try:
        json.loads(text.strip())
        return 10
    except json.JSONDecodeError:
        return 0

def validate_python(text):
    try:
        ast.parse(text.strip())
        return 10
    except SyntaxError:
        return 0

def validate_regex(text):
    try:
        re.compile(text.strip())
        return 10
    except re.error:
        return 0

def grade_syntax(response, test_case):
    format = test_case["format"]
    if format == "json":
        return validate_json(response)
    elif format == "python":
        return validate_python(response)
    else:
        return validate_regex(response)
```

**Score combinado:**

```python
model_score = grade_by_model(test_case, output)["score"]
syntax_score = grade_syntax(output, test_case)
final_score = (model_score + syntax_score) / 2
```

## Tool use — loop manual

```python
import json

def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)

def run_tools(message):
    tool_requests = [block for block in message.content if block.type == "tool_use"]
    tool_result_blocks = []

    for tool_request in tool_requests:
        try:
            tool_output = run_tool(tool_request.name, tool_request.input)
            tool_result_blocks.append({
                "type": "tool_result",
                "tool_use_id": tool_request.id,
                "content": json.dumps(tool_output),
                "is_error": False,
            })
        except Exception as e:
            tool_result_blocks.append({
                "type": "tool_result",
                "tool_use_id": tool_request.id,
                "content": f"Error: {e}",
                "is_error": True,
            })

    return tool_result_blocks

def run_conversation(messages, tools):
    while True:
        response = chat(messages, tools=tools)
        add_assistant_message(messages, response)
        print(text_from_message(response))

        if response.stop_reason != "tool_use":
            break

        tool_results = run_tools(response)
        add_user_message(messages, tool_results)

    return messages
```

Adicionar uma ferramenta = adicionar ao array `tools` + adicionar caso no dispatcher `run_tool`.

## Text editor tool

```python
def run_tool(tool_name, tool_input):
    if tool_name == "str_replace_based_edit_tool":
        command = tool_input["command"]
        if command == "view":
            return text_editor_tool.view(tool_input["path"], tool_input.get("view_range"))
        elif command == "str_replace":
            return text_editor_tool.str_replace(tool_input["path"], tool_input["old_str"], tool_input["new_str"])
        elif command == "create":
            return text_editor_tool.create(tool_input["path"], tool_input["file_text"])
        elif command == "insert":
            return text_editor_tool.insert(tool_input["path"], tool_input["insert_line"], tool_input["new_str"])
        elif command == "undo_edit":
            return text_editor_tool.undo_edit(tool_input["path"])

def get_text_edit_schema(model):
    return {
        "type": "text_editor_20250728",
        "name": "str_replace_based_edit_tool",
    }
```

O dispatcher roteia pelo campo `command` dentro do `tool_input` — diferente do padrão de outras ferramentas onde o nome identifica a função.

## Web search tool

```python
web_search_schema = {
    "type": "web_search_20250305",
    "name": "web_search",
    "max_uses": 5,
    "allowed_domains": ["nih.gov"],  # opcional — restringe a domínios específicos
}

messages = []
add_user_message(messages, "Qual é o melhor exercício para ganho muscular nas pernas?")
response = chat(messages, tools=[web_search_schema])

for block in response.content:
    if block.type == "server_tool_use":
        print(f"Busca: {block.input}")
    elif block.type == "text":
        print(block.text)
```

Web search é server tool — sem agent loop necessário. Requer habilitação no console da Anthropic em Settings → Privacy.

## RAG — implementação completa

**Chunking:**

```python
import re

def chunk_by_char(text, chunk_size=150, chunk_overlap=20):
    chunks = []
    start_idx = 0
    while start_idx < len(text):
        end_idx = min(start_idx + chunk_size, len(text))
        chunks.append(text[start_idx:end_idx])
        start_idx = end_idx - chunk_overlap if end_idx < len(text) else len(text)
    return chunks

def chunk_by_sentence(text, max_sentences_per_chunk=5, overlap_sentences=1):
    sentences = re.split(r"(?<=[.!?])\s+", text)
    chunks = []
    start_idx = 0
    while start_idx < len(sentences):
        end_idx = min(start_idx + max_sentences_per_chunk, len(sentences))
        chunks.append(" ".join(sentences[start_idx:end_idx]))
        start_idx += max_sentences_per_chunk - overlap_sentences
    return chunks

def chunk_by_section(document_text):
    return re.split(r"\n## ", document_text)
```

**Embeddings com VoyageAI:**

```python
import voyageai

voyage_client = voyageai.Client()

def generate_embedding(chunks, model="voyage-3-large", input_type="query"):
    is_list = isinstance(chunks, list)
    input_data = chunks if is_list else [chunks]
    result = voyage_client.embed(input_data, model=model, input_type=input_type)
    return result.embeddings if is_list else result.embeddings[0]
```

**Pipeline completo:**

```python
with open("./report.md", "r") as f:
    text = f.read()

chunks = chunk_by_section(text)
embeddings = generate_embedding(chunks, input_type="document")

store = VectorIndex(embedding_fn=generate_embedding)
store.add_documents([{"content": chunk} for chunk in chunks])

user_query = "O que o departamento de engenharia de software fez este ano?"
results = store.search(user_query, k=2)

context = "\n\n".join([doc["content"] for doc, _ in results])
messages = []
add_user_message(messages, f"""
Responda à pergunta com base no documento fornecido.

<documento>
{context}
</documento>

<pergunta>
{user_query}
</pergunta>
""")
response = chat(messages)
```

**Hybrid search com Retriever:**

```python
vector_index = VectorIndex(embedding_fn=generate_embedding)
bm25_index = BM25Index()
retriever = Retriever(bm25_index, vector_index)

retriever.add_documents([{"content": chunk} for chunk in chunks])
results = retriever.search("INC-2023-Q4-011", k=3)
```

O `Retriever` aplica RRF automaticamente para combinar os rankings dos dois índices.

## Extended thinking

```python
def chat_with_thinking(messages, thinking_budget=1024):
    params = {
        "model": model,
        "max_tokens": max(4000, thinking_budget * 2),
        "messages": messages,
        "thinking": {
            "type": "enabled",
            "budget_tokens": thinking_budget,
        },
    }
    return client.messages.create(**params)

response = chat_with_thinking(messages, thinking_budget=2048)

for block in response.content:
    if block.type == "thinking":
        print("Raciocínio:", block.thinking[:200], "...")
    elif block.type == "redacted_thinking":
        print("Raciocínio redacted — preservar para contexto futuro")
    elif block.type == "text":
        print("Resposta:", block.text)
```

Não usar `temperature` quando thinking estiver ativado — são incompatíveis.

## Imagens

```python
import base64

with open("imagem.png", "rb") as f:
    image_bytes = base64.standard_b64encode(f.read()).decode("utf-8")

messages = []
add_user_message(messages, [
    {
        "type": "image",
        "source": {
            "type": "base64",
            "media_type": "image/png",
            "data": image_bytes,
        }
    },
    {
        "type": "text",
        "text": "Analise esta imagem seguindo os passos: 1. Identifique... 2. Avalie... 3. Classifique..."
    }
])
response = chat(messages)
```

Prompts detalhados com metodologia passo a passo produzem resultados muito melhores que perguntas simples.

## PDFs

```python
with open("documento.pdf", "rb") as f:
    file_bytes = base64.standard_b64encode(f.read()).decode("utf-8")

messages = []
add_user_message(messages, [
    {
        "type": "document",
        "source": {
            "type": "base64",
            "media_type": "application/pdf",
            "data": file_bytes,
        },
    },
    {"type": "text", "text": "Resuma o documento em uma frase."}
])
response = chat(messages)
```

## Citations

```python
add_user_message(messages, [
    {
        "type": "document",
        "source": {
            "type": "text",
            "media_type": "text/plain",
            "data": article_text,
        },
        "title": "Nome do Documento",
        "citations": {"enabled": True},
    },
    {"type": "text", "text": "Como a atmosfera da Terra foi formada?"},
])
response = chat(messages)

for block in response.content:
    if hasattr(block, "citations"):
        for citation in block.citations:
            print(f"Fonte: {citation.document_title}")
            print(f"Trecho: {citation.cited_text}")
```

## Prompt caching

```python
def chat_with_caching(messages, system=None, tools=None):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
    }

    if tools:
        tools_clone = tools.copy()
        last_tool = tools_clone[-1].copy()
        last_tool["cache_control"] = {"type": "ephemeral"}
        tools_clone[-1] = last_tool
        params["tools"] = tools_clone

    if system:
        params["system"] = [
            {
                "type": "text",
                "text": system,
                "cache_control": {"type": "ephemeral"}
            }
        ]

    message = client.messages.create(**params)
    print(f"Cache criado: {message.usage.cache_creation_input_tokens}")
    print(f"Cache lido: {message.usage.cache_read_input_tokens}")
    return message
```

Primeira chamada: `cache_creation_input_tokens > 0`. Chamadas seguintes com mesmo conteúdo: `cache_read_input_tokens > 0`.

## Files API e Code Execution

```python
client_with_beta = Anthropic(
    default_headers={
        "anthropic-beta": "code-execution-2025-08-25, files-api-2025-04-14"
    }
)

from pathlib import Path

def upload(file_path):
    path = Path(file_path)
    mime_types = {
        ".csv": "text/csv",
        ".pdf": "application/pdf",
        ".txt": "text/plain",
        ".png": "image/png",
        ".jpg": "image/jpeg",
    }
    mime_type = mime_types.get(path.suffix.lower())
    with open(file_path, "rb") as file:
        return client_with_beta.beta.files.upload(
            file=(path.name, file, mime_type)
        )

def download_file(file_id, filename=None):
    file_content = client_with_beta.beta.files.download(file_id)
    if not filename:
        metadata = client_with_beta.beta.files.retrieve_metadata(file_id)
        file_content.write_to_file(metadata.filename)
    else:
        file_content.write_to_file(filename)

# Uso
file_metadata = upload("dados.csv")

messages = []
add_user_message(messages, [
    {
        "type": "text",
        "text": """
Faça uma análise detalhada para identificar os principais drivers de churn.
O output final deve incluir pelo menos um gráfico resumindo os achados.

Nota: cada execução de código começa com um ambiente limpo.
Reimporte todas as bibliotecas e redeclare todas as variáveis em cada execução.
        """,
    },
    {"type": "container_upload", "file_id": file_metadata.id},
])

response = client_with_beta.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=10000,
    messages=messages,
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
)
```

## MCP — servidor com Python SDK

**Definindo tools:**

```python
from mcp.server.fastmcp import FastMCP
from pydantic import Field

mcp = FastMCP("DocumentMCP", log_level="ERROR")

docs = {
    "relatorio.md": "Conteúdo do relatório...",
    "spec.txt": "Especificações técnicas...",
}

@mcp.tool(
    name="read_doc_contents",
    description="Lê o conteúdo de um documento e retorna como string."
)
def read_document(
    doc_id: str = Field(description="Id do documento a ser lido")
):
    if doc_id not in docs:
        raise ValueError(f"Documento {doc_id} não encontrado")
    return docs[doc_id]

@mcp.tool(
    name="edit_document",
    description="Edita um documento substituindo um trecho por outro."
)
def edit_document(
    doc_id: str = Field(description="Id do documento a ser editado"),
    old_str: str = Field(description="Texto a substituir. Deve corresponder exatamente."),
    new_str: str = Field(description="Novo texto.")
):
    if doc_id not in docs:
        raise ValueError(f"Documento {doc_id} não encontrado")
    docs[doc_id] = docs[doc_id].replace(old_str, new_str)
```

**Definindo resources:**

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())

@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Documento {doc_id} não encontrado")
    return docs[doc_id]
```

**Definindo prompts:**

```python
from mcp.server.fastmcp import base

@mcp.prompt(
    name="format",
    description="Reformata o documento em Markdown."
)
def format_document(
    doc_id: str = Field(description="Id do documento a formatar")
) -> list[base.Message]:
    prompt = f"""
Reformate o documento {doc_id} usando sintaxe Markdown.
Adicione headers, bullet points e tabelas onde apropriado.
Use a ferramenta 'edit_document' para aplicar as mudanças.
"""
    return [base.UserMessage(prompt)]
```

**Testando com o inspector:**

```
mcp dev mcp_server.py
```

Abre interface browser na porta 6277. Conectar → Tools → List Tools → testar individualmente.

**MCP Client:**

```python
async def list_tools(self) -> list[types.Tool]:
    result = await self.session().list_tools()
    return result.tools

async def call_tool(self, tool_name: str, tool_input: dict):
    return await self.session().call_tool(tool_name, tool_input)

async def read_resource(self, uri: str):
    result = await self.session().read_resource(AnyUrl(uri))
    resource = result.contents[0]
    if isinstance(resource, types.TextResourceContents):
        if resource.mimeType == "application/json":
            return json.loads(resource.text)
        return resource.text

async def list_prompts(self):
    result = await self.session().list_prompts()
    return result.prompts

async def get_prompt(self, prompt_name, args: dict[str, str]):
    result = await self.session().get_prompt(prompt_name, args)
    return result.messages
```

**Adicionando servidor MCP ao Claude Code:**

```
claude mcp add documents uv run mcp_server.py
```

## Workflows e agentes

**Padrão evaluator-optimizer:**

```python
def run_with_evaluation(task, max_iterations=3):
    for i in range(max_iterations):
        output = generate(task)
        grade = evaluate(output, task)
        
        if grade["score"] >= 8:
            return output
        
        task = f"""
{task}

Tentativa anterior:
{output}

Feedback:
{grade["reasoning"]}

Corrija os problemas identificados.
"""
    return output
```

**Padrão parallelização:**

```python
from concurrent.futures import ThreadPoolExecutor

def evaluate_material(image_bytes, material_type, criteria):
    messages = []
    add_user_message(messages, [
        {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": image_bytes}},
        {"type": "text", "text": f"Avalie a adequação desta peça para {material_type}.\n\nCritérios:\n{criteria}"}
    ])
    return chat(messages)

materials = {
    "metal": "Alta resistência, condutividade térmica...",
    "polímero": "Leveza, resistência química...",
    "cerâmica": "Resistência a altas temperaturas...",
}

with ThreadPoolExecutor() as executor:
    futures = {
        material: executor.submit(evaluate_material, image_bytes, material, criteria)
        for material, criteria in materials.items()
    }
    results = {material: future.result() for material, future in futures.items()}
```

**Padrão routing:**

```python
def route_request(user_input, categories):
    messages = []
    add_user_message(messages, f"""
Categorize o seguinte tópico em uma das categorias listadas:

<topic>{user_input}</topic>

<categories>
{chr(10).join(f"- {cat}" for cat in categories)}
</categories>

Responda apenas com o nome da categoria.
""")
    response = chat(messages, temperature=0.0)
    return text_from_message(response).strip()

categories = ["Educacional", "Entretenimento", "Comédia", "Review"]
category = route_request("Funções Python", categories)
specialized_prompt = prompts[category]
```

**Padrão chaining para revisão:**

```python
def generate_and_revise(topic, constraints):
    # Etapa 1: geração inicial
    messages = []
    add_user_message(messages, f"Escreva um artigo técnico sobre {topic}.")
    draft = text_from_message(chat(messages))

    # Etapa 2: revisão focada nas constraints
    messages = []
    add_user_message(messages, f"""
Revise o artigo abaixo seguindo estes passos:
{constraints}

<artigo>
{draft}
</artigo>
""")
    return text_from_message(chat(messages))
```