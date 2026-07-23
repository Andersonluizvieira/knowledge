Recebido. Tenho todo o conteúdo do 07-mcp agora. Vou gerar os arquivos um por vez.

---

07-mcp/concepts.md já foi gerado. Próximo: 07-mcp/usage.md

---

07-mcp/usage.md

# usage.md — Introduction to Model Context Protocol

## 1. Setup do ambiente

### Instalando uv

macOS e Linux:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows:
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verificar instalação:
```bash
uv --version
```

### Estrutura do projeto

O curso fornece dois arquivos zip em 07-mcp/examples/:

- cli_project.zip — projeto inicial para implementar
- cli_project_COMPLETE.zip — projeto finalizado para referência

Descompacte o cli_project.zip e siga o README para ativar o ambiente Python.

---

## 2. Criando um MCP Server

### Inicialização básica

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("NomeDoServidor", log_level="ERROR")
```

### Estrutura de dados de exemplo

```python
docs = {
    "deposition.md": "This deposition covers the testimony of Angela Smith, P.E.",
    "report.pdf": "The report details the state of a 20m condenser tower.",
    "financials.docx": "These financials outline the project's budget and expenditures",
}
```

---

## 3. Definindo Tools

Tools são definidas com o decorator @mcp.tool(). Type hints e Field descriptions geram o schema automaticamente.

### Tool de leitura

```python
from pydantic import Field

@mcp.tool(
    name="read_doc_contents",
    description="Read the contents of a document and return it as a string."
)
def read_document(
    doc_id: str = Field(description="Id of the document to read")
):
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

### Tool de edição

```python
@mcp.tool(
    name="edit_document",
    description="Edit a document by replacing a string in the document's content with a new string."
)
def edit_document(
    doc_id: str = Field(description="Id of the document that will be edited"),
    old_str: str = Field(description="The text to replace. Must match exactly, including whitespace."),
    new_str: str = Field(description="The new text to insert in place of the old text.")
):
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    docs[doc_id] = docs[doc_id].replace(old_str, new_str)
```

### Boas práticas para tools

- Nome descritivo e específico
- Description clara — Claude usa para decidir quando chamar a tool
- Validação de inputs com ValueError para casos de erro
- Field descriptions precisas para cada parâmetro

---

## 4. Definindo Resources

### Direct resource (URI estática)

```python
@mcp.resource(
    "docs://documents",
    mime_type="application/json"
)
def list_docs() -> list[str]:
    return list(docs.keys())
```

### Templated resource (URI com parâmetros)

```python
@mcp.resource(
    "docs://documents/{doc_id}",
    mime_type="text/plain"
)
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

O SDK parseia automaticamente os parâmetros da URI e os passa como keyword arguments para a função.

### MIME types

| Tipo de dado | MIME type |
|---|---|
| Dados estruturados | application/json |
| Texto simples | text/plain |
| Arquivos binários | application/pdf |

---

## 5. Definindo Prompts

```python
from mcp.server import base

@mcp.prompt(
    name="format",
    description="Rewrites the contents of the document in Markdown format."
)
def format_document(
    doc_id: str = Field(description="Id of the document to format")
) -> list[base.Message]:
    prompt = f"""
Your goal is to reformat a document to be written with markdown syntax.

The id of the document you need to reformat is:
<document_id>
{doc_id}
</document_id>

Add in headers, bullet points, tables, etc as necessary. Feel free to add in structure.
Use the 'edit_document' tool to edit the document after reformatting.
"""
    return [base.UserMessage(prompt)]
```

Para workflows mais complexos, retorne múltiplas mensagens:

```python
return [
    base.UserMessage("Analyze this document..."),
    base.AssistantMessage("I'll analyze it now."),
    base.UserMessage("Focus especially on the financial sections.")
]
```

---

## 6. Testando com o MCP Inspector

### Iniciando o inspector

```bash
mcp dev mcp_server.py
```

Acesse http://127.0.0.1:6274 no browser.

### Fluxo de teste

1. Clique em Connect para inicializar o servidor
2. Aguarde o status mudar de Disconnected para Connected

### Testando tools

1. Navegue para a aba Tools
2. Clique em List Tools para ver todas as tools disponíveis
3. Selecione uma tool
4. Preencha os campos de input
5. Clique em Run Tool
6. Verifique o resultado — success status e dados retornados

### Testando resources

1. Navegue para a aba Resources — lista direct resources
2. Navegue para Resource Templates — lista templated resources
3. Clique em um resource para testá-lo
4. Para templated resources, forneça valores para os parâmetros
5. Verifique a estrutura de resposta — MIME type e dados serializados

### Testando sequências

O inspector mantém estado entre tool calls. Para verificar um workflow completo:

1. Use a edit tool para modificar um documento
2. Use a read tool imediatamente após
3. Confirme que as mudanças foram aplicadas

---

## 7. Implementando o MCP Client

### Estrutura do client

```python
from mcp import types
from pydantic import AnyUrl
import json

class MCPClient:
    def __init__(self, session):
        self._session = session
    
    def session(self):
        return self._session
```

### Listando tools disponíveis

```python
async def list_tools(self) -> list[types.Tool]:
    result = await self.session().list_tools()
    return result.tools
```

### Chamando uma tool

```python
async def call_tool(
    self, tool_name: str, tool_input: dict
) -> types.CallToolResult | None:
    return await self.session().call_tool(tool_name, tool_input)
```

### Lendo um resource

```python
async def read_resource(self, uri: str) -> Any:
    result = await self.session().read_resource(AnyUrl(uri))
    resource = result.contents[0]
    
    if isinstance(resource, types.TextResourceContents):
        if resource.mimeType == "application/json":
            return json.loads(resource.text)
    
    return resource.text
```

### Listando prompts

```python
async def list_prompts(self) -> list[types.Prompt]:
    result = await self.session().list_prompts()
    return result.prompts
```

### Obtendo um prompt com argumentos

```python
async def get_prompt(self, prompt_name: str, args: dict[str, str]):
    result = await self.session().get_prompt(prompt_name, args)
    return result.messages
```

Exemplo de uso:

```python
# Obtém o prompt "format" com o documento "plan.md"
messages = await client.get_prompt("format", {"doc_id": "plan.md"})
```

---

## 8. Testando o client

### Verificando tools disponíveis

```bash
uv run mcp_client.py
```

Deve exibir as tool definitions incluindo descriptions e input schemas.

### Testando a aplicação completa

```bash
uv run main.py
```

Teste com: "What is the contents of the report.pdf document?"

Fluxo esperado:
1. Aplicação usa o client para obter tools disponíveis
2. Tools são enviadas ao Claude junto com a pergunta
3. Claude decide usar read_doc_contents
4. Aplicação usa o client para executar a tool
5. Resultado retorna ao Claude
6. Claude formula resposta final

---

## 9. Escolhendo o primitivo correto

| Necessidade | Primitivo | Controlado por |
|---|---|---|
| Dar ao Claude nova capacidade de ação | Tool | Modelo (Claude decide quando chamar) |
| Buscar dados para UI ou contexto | Resource | Aplicação (seu código decide quando buscar) |
| Criar workflow que usuário aciona | Prompt | Usuário (clique, comando, seleção) |

### Exemplos práticos

Tool — Claude executa código JavaScript para calcular raiz quadrada
Resource — aplicação busca documentos do Google Drive para mostrar em autocomplete
Prompt — usuário clica em botão "Format Document" para acionar workflow pré-definido

---

## 10. Padrão de uso de resources no cliente

### Autocomplete com resources

Quando usuário digita @, sua aplicação:

1. Chama read_resource("docs://documents") para obter lista de documentos
2. Exibe lista em autocomplete
3. Usuário seleciona um documento
4. Aplicação chama read_resource("docs://documents/report.pdf")
5. Conteúdo é injetado diretamente no prompt enviado ao Claude

Vantagem: Claude recebe o conteúdo como contexto inicial — sem precisar de tool calls adicionais para buscar a informação.