100% novamente.

Tenho todo o conteúdo do 07-mcp. Vou gerar os arquivos um por vez.

---

07-mcp/concepts.md

# concepts.md — Introduction to Model Context Protocol

## 1. O que é MCP

MCP (Model Context Protocol) é um padrão aberto para conectar aplicações de IA a sistemas externos — fontes de dados, ferramentas e workflows.

Analogia: MCP é como uma porta USB-C para aplicações de IA. Assim como USB-C fornece uma forma padronizada de conectar dispositivos eletrônicos, MCP fornece uma forma padronizada de conectar aplicações de IA a sistemas externos.

---

## 2. O problema que MCP resolve

Sem MCP, integrar Claude com um serviço externo como GitHub exige:

- Escrever todos os schemas de ferramentas manualmente
- Implementar todas as funções de integração
- Manter esse código ao longo do tempo

GitHub tem funcionalidade massiva — repositórios, pull requests, issues, projetos. Sem MCP, você precisaria criar um número enorme de tool schemas e funções para cobrir tudo isso.

MCP desloca essa responsabilidade: em vez de você implementar as ferramentas, um MCP Server para GitHub já as implementa. Sua aplicação se conecta ao servidor MCP em vez de implementar tudo do zero.

---

## 3. Arquitetura MCP

```
Aplicação (MCP Client)
        ↓
   MCP Server
        ↓
  Serviço externo (GitHub, banco de dados, etc.)
```

| Componente | Função |
|---|---|
| MCP Client | Bridge de comunicação entre sua aplicação e servidores MCP |
| MCP Server | Interface especializada que expõe tools, prompts e resources de forma padronizada |
| Client Session | Conexão real com o servidor — parte do SDK oficial |

---

## 4. Transporte

MCP é transport agnostic — cliente e servidor podem se comunicar por diferentes protocolos:

| Protocolo | Uso típico |
|---|---|
| stdio (stdin/stdout) | Setup mais comum — cliente e servidor na mesma máquina |
| HTTP | Comunicação em rede |
| WebSockets | Comunicação bidirecional em tempo real |

---

## 5. Tipos de mensagem MCP

| Mensagem | Direção | Função |
|---|---|---|
| ListToolsRequest | Client → Server | Solicita lista de ferramentas disponíveis |
| ListToolsResult | Server → Client | Retorna lista de ferramentas |
| CallToolRequest | Client → Server | Solicita execução de uma ferramenta específica |
| CallToolResult | Server → Client | Retorna resultado da execução |
| ReadResourceRequest | Client → Server | Solicita dados de um resource via URI |
| ReadResourceResult | Server → Client | Retorna dados do resource |

---

## 6. Os três primitivos do MCP

MCP expõe três tipos de primitivos que um servidor pode oferecer:

### Tools

Ferramentas que Claude pode chamar para executar ações ou buscar informações.

Equivalente a: POST request em uma API HTTP — executam ações, podem ter efeitos colaterais.

Definição com Python SDK:

```python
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

O decorator @mcp.tool() elimina a necessidade de escrever JSON schemas manualmente. Type hints e Field descriptions geram automaticamente o schema que Claude entende.

---

### Resources

Dados que podem ser expostos a clientes e incluídos diretamente em prompts — sem exigir tool calls.

Equivalente a: GET request em uma API HTTP — buscam informação, sem efeitos colaterais.

**Dois tipos de resources:**

| Tipo | URI | Quando usar |
|---|---|---|
| Direct (estático) | URI fixa — ex: docs://documents | Operações sem parâmetros |
| Templated (dinâmico) | URI com parâmetros — ex: docs://documents/{doc_id} | Operações que precisam de parâmetros |

Definição com Python SDK:

```python
# Direct resource
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())

# Templated resource
@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str:
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

**MIME types comuns:**

| MIME type | Uso |
|---|---|
| application/json | Dados estruturados |
| text/plain | Texto simples |
| application/pdf | Arquivos binários |

O SDK serializa automaticamente os valores de retorno — não é necessário converter manualmente para JSON.

---

### Prompts

Templates de prompts pré-construídos e testados que clientes podem usar em vez de escrever seus próprios.

Vantagem principal: como autor do servidor MCP, você pode gastar tempo criando, testando e avaliando prompts que funcionam consistentemente. Usuários se beneficiam dessa expertise sem precisar se tornar especialistas em prompt engineering.

Definição com Python SDK:

```python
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
Add in headers, bullet points, tables, etc as necessary.
"""
    return [base.UserMessage(prompt)]
```

A função retorna uma lista de mensagens que são enviadas diretamente ao Claude. É possível incluir múltiplas mensagens de usuário e assistente para criar fluxos de conversa mais complexos.

---

## 7. Fluxo completo de uma requisição

Exemplo: usuário pergunta "What repositories do I have?"

```
1. Usuário envia pergunta → sua aplicação
2. Aplicação solicita lista de tools → MCP Client
3. MCP Client envia ListToolsRequest → MCP Server
4. MCP Server retorna ListToolsResult → MCP Client → Aplicação
5. Aplicação envia pergunta + tools disponíveis → Claude
6. Claude decide chamar get_repos() → Aplicação
7. Aplicação solicita execução → MCP Client
8. MCP Client envia CallToolRequest → MCP Server
9. MCP Server chama API do GitHub → retorna dados
10. MCP Server retorna CallToolResult → MCP Client → Aplicação
11. Aplicação envia resultado da tool → Claude
12. Claude formula resposta final → Usuário
```

Cada componente tem responsabilidade clara. O MCP Client abstrai a complexidade da comunicação com o servidor.

---

## 8. Python MCP SDK — FastMCP

O SDK oficial Python simplifica a criação de servidores MCP.

Inicialização:

```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("NomeDoServidor", log_level="ERROR")
```

Benefícios do SDK:

| Sem SDK | Com SDK |
|---|---|
| Escrever JSON schemas manualmente | Decorators geram schemas automaticamente |
| Validação manual de tipos | Type hints fornecem validação automática |
| Registro manual de tools | Registro automático via decorators |
| Serialização manual | SDK serializa automaticamente |

---

## 9. MCP Inspector

Ferramenta de desenvolvimento incluída no Python MCP SDK para testar servidores sem conectar a uma aplicação completa.

Iniciar o inspector:

```bash
mcp dev mcp_server.py
```

Acesse via browser em http://127.0.0.1:6274

Funcionalidades:

| Seção | O que permite |
|---|---|
| Tools | Listar e executar tools individualmente |
| Resources | Testar direct e templated resources |
| Resource Templates | Testar resources com parâmetros |
| Prompts | Visualizar mensagens geradas pelos prompts |

O inspector mantém o estado do servidor entre tool calls — edições persistem e você pode verificar a funcionalidade completa em sequência.

---

## 10. Quem cria MCP Servers

Qualquer pessoa pode criar um MCP server. Frequentemente, os próprios provedores de serviço criam implementações oficiais. Exemplos:

- AWS pode lançar um MCP server oficial com tools para seus serviços
- GitHub pode lançar um MCP server com tools para repositórios, PRs e issues
- Ferramentas de produtividade como Notion, Linear e Slack podem ter servidores MCP

Isso cria um ecossistema onde você pode conectar Claude a dezenas de serviços sem implementar nenhuma integração do zero.

---

## 11. Suporte do ecossistema

MCP é suportado por uma ampla gama de clientes e servidores:

- AI assistants: Claude, ChatGPT
- Development tools: Visual Studio Code, Cursor, MCPJam
- Protocolo aberto: build once, integrate everywhere