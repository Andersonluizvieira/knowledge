# usage.md — Model Context Protocol: Advanced Topics

## 1. Implementando Sampling

### Server side — solicitando geração de texto

```python
from mcp.server.fastmcp import FastMCP, Context
from mcp.types import SamplingMessage, TextContent

mcp = FastMCP("ResearchMCP", log_level="ERROR")

@mcp.tool()
async def summarize(text_to_summarize: str, ctx: Context):
    prompt = f"""
    Please summarize the following text:
    {text_to_summarize}
    """

    result = await ctx.session.create_message(
        messages=[
            SamplingMessage(
                role="user",
                content=TextContent(
                    type="text",
                    text=prompt
                )
            )
        ],
        max_tokens=4000,
        system_prompt="You are a helpful research assistant",
    )

    if result.content.type == "text":
        return result.content.text
    else:
        raise ValueError("Sampling failed")
```

### Client side — handling sampling requests

```python
from mcp import ClientSession
from mcp.types import (
    CreateMessageRequestParams,
    CreateMessageResult,
    TextContent
)
from mcp.shared.context import RequestContext

async def sampling_callback(
    context: RequestContext,
    params: CreateMessageRequestParams
):
    # Converter mensagens MCP para formato compatível com Anthropic SDK
    text = await chat(params.messages)

    return CreateMessageResult(
        role="assistant",
        model=model,
        content=TextContent(type="text", text=text),
    )

# Passar callback na inicialização da sessão
async with ClientSession(
    read,
    write,
    sampling_callback=sampling_callback
) as session:
    await session.initialize()
```

### Conversão de formato de mensagens

As mensagens fornecidas pelo servidor são formatadas para comunicação MCP. Elas não são garantidamente compatíveis com o SDK que você está usando.

Se estiver usando o Anthropic SDK, escreva lógica de conversão para transformar mensagens MCP no formato compatível:

```python
def convert_mcp_messages_to_anthropic(mcp_messages):
    anthropic_messages = []
    for msg in mcp_messages:
        anthropic_messages.append({
            "role": msg.role,
            "content": msg.content.text
        })
    return anthropic_messages
```

---

## 2. Implementando Log e Progress Notifications

### Server side — enviando notificações

```python
from mcp.server.fastmcp import FastMCP, Context
from pydantic import Field

mcp = FastMCP(name="Demo Server")

@mcp.tool(
    name="research",
    description="Research a given topic"
)
async def research(
    topic: str = Field(description="Topic to research"),
    *,
    context: Context
):
    await context.info("About to do research...")
    await context.report_progress(20, 100)

    sources = await do_research(topic)

    await context.info("Writing report...")
    await context.report_progress(70, 100)

    results = await generate_report(sources)

    await context.report_progress(100, 100)
    return results
```

### Client side — recebendo notificações

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
from mcp.types import LoggingMessageNotificationParams

async def logging_callback(params: LoggingMessageNotificationParams):
    print(params.data)

async def print_progress_callback(
    progress: float,
    total: float | None,
    message: str | None
):
    if total is not None:
        percentage = (progress / total) * 100
        print(f"Progress: {progress}/{total} ({percentage:.1f}%)")
    else:
        print(f"Progress: {progress}")

async def run():
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(
            read,
            write,
            logging_callback=logging_callback    # ← logging na sessão
        ) as session:
            await session.initialize()

            await session.call_tool(
                name="research",
                arguments={"topic": "quantum computing"},
                progress_callback=print_progress_callback,  # ← progress na tool call
            )
```

### Onde configurar cada callback

| Callback | Onde configurar |
|---|---|
| logging_callback | Na criação da ClientSession |
| progress_callback | Em cada chamada individual de tool |

---

## 3. Implementando Roots

### Definindo roots no cliente

```python
import sys
from mcp.types import Root
from pydantic import AnyUrl

# Aceitar paths como argumentos CLI
root_paths = sys.argv[1:]

# Criar objetos Root
roots = [
    Root(uri=AnyUrl(f"file://{path}"), name=path)
    for path in root_paths
]
```

### Roots callback

```python
async def roots_callback():
    return roots
```

### Verificando se um path é permitido

```python
import os
from pathlib import Path

def is_path_allowed(requested_path: str, allowed_roots: list) -> bool:
    requested = Path(requested_path).resolve()

    for root in allowed_roots:
        root_path = Path(root.uri.path).resolve()
        try:
            requested.relative_to(root_path)
            return True
        except ValueError:
            continue

    return False
```

### Usando a verificação em uma tool

```python
@mcp.tool()
async def convert_video(
    filename: str = Field(description="Name of the video file to convert"),
    ctx: Context
):
    # Obter roots disponíveis
    roots_result = await ctx.session.list_roots()

    # Encontrar o arquivo nos roots
    full_path = None
    for root in roots_result.roots:
        candidate = os.path.join(root.uri.path, filename)
        if os.path.exists(candidate):
            if is_path_allowed(candidate, roots_result.roots):
                full_path = candidate
                break

    if not full_path:
        raise ValueError(f"File {filename} not found in accessible roots")

    # Executar conversão com o caminho completo
    return await do_conversion(full_path)
```

### Executando com roots via CLI

```bash
uv run main.py /path/to/videos /another/path
```

---

## 4. Testando STDIO no terminal

Para testar um servidor MCP diretamente sem escrever um cliente:

```bash
uv run server.py
```

Cole mensagens JSON no terminal. Exemplo de sequência de inicialização:

**Initialize Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {"name": "test-client", "version": "1.0"}
  }
}
```

**Initialized Notification (após receber o Initialize Result):**
```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

**Call Tool Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "nome_da_tool",
    "arguments": {"param": "valor"}
  }
}
```

---

## 5. Configurando StreamableHTTP

### Setup básico do servidor

```python
from mcp.server.fastmcp import FastMCP

# Configuração padrão — stateful, com streaming
mcp = FastMCP("MeuServidor")

# Para scaling horizontal com load balancer
mcp = FastMCP(
    "MeuServidor",
    stateless_http=True
)

# Para respostas JSON simples sem streaming
mcp = FastMCP(
    "MeuServidor",
    json_response=True
)
```

### Iniciando o servidor HTTP

```bash
uv run server.py --transport streamable-http
```

### Configuração do cliente para StreamableHTTP

```python
from mcp.client.streamable_http import streamablehttp_client

async with streamablehttp_client("http://localhost:8000/mcp") as (read, write, _):
    async with ClientSession(read, write) as session:
        await session.initialize()
        # session ID é gerenciado automaticamente
```

---

## 6. Decisões de arquitetura — guia rápido

### Qual transport usar?

| Situação | Transport |
|---|---|
| Desenvolvimento e testes locais | STDIO |
| Produção — cliente e servidor na mesma máquina | STDIO |
| Produção — servidor remoto, funcionalidade completa | StreamableHTTP (stateful) |
| Produção — servidor remoto, escala massiva | StreamableHTTP (stateless_http=True) |
| Integração com sistemas que esperam JSON simples | StreamableHTTP (json_response=True) |

### Quando usar sampling?

| Situação | Usar sampling? |
|---|---|
| Servidor público que não quer arcar com custos de AI | ✅ Sim |
| Servidor interno com orçamento controlado | ✅ Sim |
| Servidor privado com controle total dos custos | ❌ Não necessário |

### Quando implementar roots?

| Situação | Usar roots? |
|---|---|
| Tools que acessam arquivos do sistema | ✅ Sim |
| Servidor que precisa limitar acesso a diretórios específicos | ✅ Sim |
| Servidor que não acessa o sistema de arquivos | ❌ Não necessário |

### Quando implementar progress notifications?

| Situação | Usar notifications? |
|---|---|
| Tools com execução longa (>2 segundos) | ✅ Sim |
| Operações onde usuário pode se perguntar se travou | ✅ Sim |
| Tools simples e rápidas | ❌ Opcional |

---

## 7. Testando funcionalidades avançadas

### Verificando sampling

1. Implemente o sampling_callback no cliente
2. Crie uma tool que chama ctx.session.create_message()
3. Chame a tool e verifique se o texto gerado retorna corretamente
4. Confirme que o cliente está pagando pelos tokens, não o servidor

### Verificando progress notifications

1. Implemente logging_callback e progress_callback no cliente
2. Chame uma tool com report_progress()
3. Confirme que as atualizações aparecem em tempo real durante a execução

### Verificando roots

1. Inicie o cliente com paths específicos como argumentos
2. Peça para Claude encontrar um arquivo pelo nome (sem caminho completo)
3. Confirme que Claude encontra o arquivo apenas nos roots permitidos
4. Tente acessar um arquivo fora dos roots e confirme que recebe erro

### Verificando StreamableHTTP stateless

1. Configure stateless_http=True no servidor
2. Tente usar sampling — deve falhar
3. Tente usar progress notifications — deve falhar
4. Confirme que tool calls básicas ainda funcionam
5. Confirme que não há session ID nas respostas