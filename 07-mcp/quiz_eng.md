Status do 07-mcp:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ✅
quiz_eng.md ⬜ Próximo

---

07-mcp/quiz_eng.md

# quiz_eng.md — Introduction to Model Context Protocol

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — MCP Fundamentals

**Q1. Multiple choice**

What is the Model Context Protocol (MCP)?

a) A programming language for creating AI tools
b) An open standard for connecting AI applications to external systems — data sources, tools, and workflows
c) A specialized language model for system integration
d) A proprietary Anthropic API for connecting Claude to external services

---

**Q2. Multiple choice**

Which analogy best describes MCP?

a) A database for storing conversations with Claude
b) A compiler that transforms Python code into API calls
c) A USB-C port for AI applications — provides a standardized way to connect to external systems
d) A reverse proxy that intercepts HTTP requests

---

**Q3. Multiple choice**

Without MCP, what is the main problem when integrating Claude with a service like GitHub?

a) Claude cannot process GitHub data
b) The developer must write and maintain all tool schemas and integration functions manually
c) GitHub does not allow API access
d) Claude can only connect to Anthropic-approved services

---

**Q4. True or false**

MCP is a proprietary Anthropic protocol that works exclusively with Claude.

---

**Q5. Multiple choice** ⭐

A company wants to build an MCP server that exposes their internal knowledge base to AI applications. Which statement best describes the benefit of using MCP over a custom API integration?

a) MCP servers are faster than custom API integrations
b) The MCP server can be built once and used by any MCP-compatible client — Claude, ChatGPT, VS Code, Cursor — without additional integration work
c) MCP servers automatically handle authentication and security
d) MCP servers are cheaper to operate than custom API integrations

---

**Q6. Short answer**

What is the fundamental difference between using MCP and calling APIs directly?

---

## Block 2 — Architecture and Transport

**Q7. Multiple choice**

What are the two main components of an MCP client?

a) A frontend and a backend
b) A database and a web server
c) A REST API and a GraphQL endpoint
d) An MCP Client class and a Client Session

---

**Q8. Multiple choice**

What is the most common transport setup for MCP?

a) HTTP over a local network
b) WebSockets for bidirectional communication
c) stdio (stdin/stdout) — client and server on the same machine
d) gRPC for high-performance communication

---

**Q9. True or false**

MCP is transport agnostic — client and server can communicate over different protocols depending on the setup.

---

**Q10. Multiple choice**

What message does the MCP client send to discover which tools are available on the server?

a) GetToolsMessage
b) ToolDiscoveryRequest
c) ListToolsRequest
d) FetchCapabilitiesRequest

---

**Q11. Multiple choice**

In the complete request flow, at which step does the MCP Server make the actual call to the external API (like GitHub)?

a) When the user sends the question
b) When Claude decides it needs a tool
c) When the MCP Client sends a CallToolRequest to the MCP Server
d) When your application receives Claude's final response

---

**Q12. Multiple choice** ⭐

A developer is building an application where Claude answers questions about a company's Salesforce data. They want to minimize the integration code they need to maintain. Which approach is most appropriate?

a) Write custom tool schemas for every Salesforce endpoint Claude might need
b) Connect to an existing Salesforce MCP server that already implements the tool schemas and functions
c) Use the Claude API directly with a system prompt describing the Salesforce data structure
d) Build a REST API wrapper around Salesforce and have Claude call it directly

---

## Block 3 — The Three Primitives

**Q13. Matching**

Match each primitive to its correct control model:

A. Tools — 1. User-controlled — triggered by UI interactions
B. Resources — 2. Model-controlled — Claude decides when to use
C. Prompts — 3. App-controlled — your code decides when to fetch

---

**Q14. Multiple choice**

A developer wants to give Claude the ability to calculate square roots by executing JavaScript code. Which primitive is most appropriate?

a) Resource — because it involves fetching a result
b) Prompt — because it is an instruction for Claude
c) Tool — because Claude needs a new capability that it decides when to use
d) None — Claude can already calculate square roots without tools

---

**Q15. Multiple choice**

An application needs to show a list of available documents in an autocomplete menu when the user types @. Which primitive is most appropriate?

a) Tool — because Claude needs to fetch the documents
b) Resource — because the application controls when to fetch the data for the UI
c) Prompt — because it is a user-initiated interaction
d) None — using a REST API directly is simpler

---

**Q16. Multiple choice**

A user clicks a "Format Document" button that triggers a predefined, tested workflow. Which primitive is most appropriate?

a) Tool — because it involves modifying a document
b) Resource — because it needs to fetch the document content
c) Prompt — because it is a user-triggered workflow
d) None of the three — a REST endpoint is more appropriate

---

**Q17. Multiple choice** ⭐

A team is building a document management MCP server. They need to implement three features: (1) Claude automatically summarizes documents when asked, (2) the app shows document previews in a sidebar, (3) users can trigger a "Generate Report" workflow from a menu. Which primitive combination is correct?

a) All three as Tools
b) Tool for (1), Resource for (2), Prompt for (3)
c) Resource for (1), Tool for (2), Prompt for (3)
d) Prompt for (1), Resource for (2), Tool for (3)

---

**Q18. Short answer**

Why does choosing the wrong primitive cause problems beyond technical complexity?

---

## Block 4 — Tools

**Q19. Multiple choice**

What is the main advantage of using the @mcp.tool() decorator from the Python SDK instead of writing JSON schemas manually?

a) Tools defined with a decorator execute faster
b) The SDK automatically generates the correct schema from type hints and Field descriptions — no manual JSON writing required
c) Decorators allow tools to be shared between multiple servers
d) Tools with decorators have access to more MCP features

---

**Q20. Multiple choice**

A tool receives a doc_id that does not exist in the documents dictionary. What is the correct way to communicate this error?

a) Return None
b) Return an empty string
c) Raise ValueError with a descriptive message
d) Return False

---

**Q21. True or false**

The description field of a tool only affects documentation — it does not influence when Claude decides to call it.

---

**Q22. Multiple choice**

Which of the following is NOT automatically generated by the Python MCP SDK when defining a tool with a decorator?

a) The tool's JSON schema
b) Type validation for parameters
c) Tool registration on the server
d) The business logic of the function

---

**Q23. Multiple choice** ⭐

A developer is writing a tool description for a document search function. Which description is most effective?

a) "Searches documents."
b) "A powerful search tool for finding information in documents."
c) "Searches documents by keyword and returns matching document IDs and excerpts. Use when the user asks to find, search, or look for information across documents."
d) "IMPORTANT: Use this tool whenever the user mentions documents."

---

## Block 5 — Resources

**Q24. Multiple choice**

What is the difference between a direct resource and a templated resource?

a) Direct resources are faster. Templated resources are more secure
b) Direct resources have a static URI. Templated resources have parameters in the URI that are parsed and passed as arguments to the function
c) Direct resources return JSON. Templated resources return text
d) Direct resources are created by Anthropic. Templated resources are created by developers

---

**Q25. Multiple choice**

Which MIME type is most appropriate for a resource that returns a list of document IDs?

a) text/plain
b) application/pdf
c) application/json
d) text/html

---

**Q26. True or false**

When defining a resource with the Python MCP SDK, you need to manually convert return values to JSON before returning them.

---

**Q27. Multiple choice**

What is the main advantage of using resources instead of tools to inject document content into a prompt?

a) Resources are more secure because they do not allow modifications
b) Resources eliminate the need for tool calls — content is injected directly into the initial context, reducing latency and token usage
c) Resources have a larger size limit than tools
d) Resources are processed faster by the model

---

**Q28. Multiple choice**

A templated resource has the URI docs://projects/{project_id}/documents/{doc_id}. How does the SDK pass the parameters to the function?

a) As a list in the order they appear in the URI
b) As a dictionary with the key "params"
c) As keyword arguments — project_id and doc_id are passed by name
d) As a JSON string that the function needs to parse

---

**Q29. Multiple choice** ⭐

A developer is building a resource that returns user profile data. The data should be fetched differently based on the user ID. Which resource type and URI pattern is most appropriate?

a) Direct resource with URI users://profiles
b) Templated resource with URI users://profiles/{user_id}
c) Tool instead of resource — user data requires authentication
d) Direct resource with URI users://all-profiles

---

## Block 6 — Prompts

**Q30. Multiple choice**

What is the main benefit of defining prompts in an MCP server instead of letting users write their own?

a) Server prompts execute faster
b) As the server author, you can create, test, and refine prompts that work consistently — users benefit from this expertise without needing to become prompt engineering experts
c) Server prompts have access to more tools
d) Server prompts are automatically updated by Anthropic

---

**Q31. Multiple choice**

What must a prompt function return in the Python MCP SDK?

a) A string with instructions for Claude
b) A dictionary with "system" and "user" fields
c) A list of messages (list[base.Message])
d) A JSON object with the prompt schema

---

**Q32. True or false**

An MCP prompt can only return a single UserMessage — multiple messages are not supported.

---

**Q33. Multiple choice**

In the MCP Inspector, what do you see when testing a prompt?

a) The final result Claude would return
b) The exact messages that will be sent to Claude, including how variables are interpolated into the template
c) The JSON schema of the prompt
d) The history of previous prompt executions

---

**Q34. Multiple choice** ⭐

A developer wants to create a prompt that guides Claude through a multi-step document analysis workflow. The prompt should first establish the analysis framework, then ask Claude to apply it. Which implementation is most appropriate?

a) Return a single UserMessage with all instructions combined
b) Return a list with a UserMessage establishing the framework, an AssistantMessage acknowledging it, and a UserMessage asking Claude to apply it to the document
c) Use a tool instead — multi-step workflows should not be prompts
d) Create multiple separate prompts and chain them in the application code

---

## Block 7 — MCP Inspector and Development

**Q35. Multiple choice**

How do you start the MCP Inspector to test your server?

a) python mcp_server.py --inspect
b) mcp dev mcp_server.py
c) uv run inspector mcp_server.py
d) mcp start --debug mcp_server.py

---

**Q36. True or false**

The MCP Inspector discards server state between tool calls — each test starts from scratch.

---

**Q37. Multiple choice**

What is the correct sequence for testing an edit-and-verify workflow in the MCP Inspector?

a) Test the read tool, then the edit tool, then the read tool again
b) Test the edit tool, then the read tool to confirm the changes
c) Test both tools simultaneously
d) Order does not matter — the inspector does not maintain state

---

**Q38. Short answer**

Why use the MCP Inspector during development instead of testing directly in the full application?

---

**Q39. Multiple choice** ⭐

A developer has built an MCP server with a tool that reads files. During testing with the MCP Inspector, the tool returns an error for a valid file path. Which debugging approach is most appropriate?

a) Restart the MCP Inspector and try again
b) Check the tool's Field descriptions — they may be causing the path to be misinterpreted
c) Use the inspector to verify the exact input being passed to the tool, check the error message, and trace the issue to the specific validation or file access logic
d) Switch to testing in the full application — the inspector may have a bug

---

---

# Answer Key

**Q1 — b)**
MCP is an open standard for connecting AI applications to external systems. It is not a programming language, not a model, and not proprietary to Anthropic — it is an open protocol supported by multiple clients and servers.

**Q2 — c)**
The USB-C analogy captures the essence of MCP: just as USB-C provides a standardized way to connect electronic devices regardless of manufacturer, MCP provides a standardized way to connect AI applications to external systems regardless of provider.

**Q3 — b)**
Without MCP, the developer must write all tool schemas, implement all integration functions, and maintain that code over time. GitHub has massive functionality — this represents an enormous volume of implementation and maintenance work.

**Q4 — False**
MCP is an open protocol supported by multiple clients — Claude, ChatGPT, VS Code, Cursor, and others. An MCP server built once can be used by any application that supports the protocol.

**Q5 — b)**
The key benefit of MCP is build once, integrate everywhere. An MCP server built for one client works with any MCP-compatible client without additional integration work. A custom API integration would need to be adapted for each client separately.

**Q6**
With MCP, tool schemas and execution functions are already defined in the MCP server — you do not need to implement them. Calling APIs directly requires writing all tool schemas manually, implementing all integration functions, and maintaining that code. MCP shifts the implementation responsibility to the MCP server author.

**Q7 — d)**
The two main components are the MCP Client class — a custom class that makes using the session easier — and the Client Session — the actual connection to the server, part of the Python MCP SDK.

**Q8 — c)**
The most common setup runs client and server on the same machine communicating via stdio (stdin/stdout). MCP also supports HTTP and WebSockets for network setups.

**Q9 — True**
MCP is transport agnostic — client and server can communicate via stdio, HTTP, WebSockets, or other protocols depending on the setup.

**Q10 — c)**
ListToolsRequest is the message the client sends to ask the server "what tools do you provide?" The server responds with ListToolsResult containing the list of available tools.

**Q11 — c)**
The actual call to the external API happens when the MCP Client sends a CallToolRequest to the MCP Server. The server processes the request, calls the external API (GitHub, for example), and returns the result as CallToolResult.

**Q12 — b)**
Connecting to an existing Salesforce MCP server is the most appropriate approach. The MCP server already implements the tool schemas and functions — the developer benefits from that work without writing or maintaining any integration code.

**Q13 — Correct associations:**
A. Tools → 2. Model-controlled — Claude decides when to use
B. Resources → 3. App-controlled — your code decides when to fetch
C. Prompts → 1. User-controlled — triggered by UI interactions

**Q14 — c)**
Tool is the correct primitive because Claude needs a new action capability — executing JavaScript code — and Claude decides when to use that capability. Resources are for fetching data. Prompts are for user-triggered workflows.

**Q15 — b)**
Resource is the correct primitive because the application controls when to fetch the data to populate the autocomplete menu. It is not Claude that decides to fetch the list — it is the application code reacting to the user typing @.

**Q16 — c)**
Prompt is the correct primitive because it is a predefined, tested workflow that the user triggers explicitly by clicking the button. The user controls when the workflow starts.

**Q17 — b)**
Tool for (1) — Claude autonomously decides to summarize when asked. Resource for (2) — the application controls when to fetch document previews for the sidebar. Prompt for (3) — the user triggers the report generation workflow from a menu.

**Q18**
Choosing the wrong primitive changes who controls the behavior — and that fundamentally affects the user experience. A user-triggered workflow implemented as a tool will be triggered by Claude at unexpected moments. Data that should be input context implemented as a tool adds unnecessary latency and token usage. The primitive choice is not just technical — it is a product design decision.

**Q19 — b)**
The @mcp.tool() decorator automatically generates the correct JSON schema from Python type hints and Field descriptions. Without the SDK, you would need to write those JSON schemas manually — a tedious and error-prone process.

**Q20 — c)**
Raising ValueError with a descriptive message is the correct approach. The SDK captures the exception and formats it as an error response that Claude can interpret and communicate to the user meaningfully. Returning None or an empty string does not communicate the error in a way Claude can process adequately.

**Q21 — False**
The description directly affects when Claude decides to call the tool. Claude uses the description to determine whether the tool is relevant to the current task. A vague or imprecise description results in tool calls at the wrong moments or missing tool calls when they should happen.

**Q22 — d)**
The business logic of the function is the developer's responsibility — the SDK does not generate this automatically. The SDK generates the JSON schema, provides type validation, and registers the tool automatically via the decorator.

**Q23 — c)**
Option c answers both questions a good tool description must answer: what the tool does and when Claude should use it. It includes specific trigger phrases that match how users actually make requests. The other options are vague, generic, or rely on emphasis that does not affect matching.

**Q24 — b)**
Direct resources have a static URI that never changes — appropriate for operations without parameters. Templated resources have parameters in the URI (like {doc_id}) that the SDK parses automatically and passes as keyword arguments to the function.

**Q25 — c)**
application/json is the correct MIME type for structured data like a list of IDs. This tells the client how to process the returned content — the client will parse the text as JSON.

**Q26 — False**
The Python MCP SDK automatically serializes return values. You can return lists, dictionaries, and other Python types directly — the SDK converts them to the correct format.

**Q27 — b)**
Resources eliminate the need for tool calls to fetch content that would be injected into the prompt anyway. The content is included directly in the initial context — Claude already has the information available without making an additional tool call, reducing latency and token consumption.

**Q28 — c)**
The SDK parses URI parameters and passes them as keyword arguments by name. For docs://projects/{project_id}/documents/{doc_id}, the function receives project_id and doc_id as named arguments.

**Q29 — b)**
A templated resource with URI users://profiles/{user_id} is the most appropriate choice. The application controls when to fetch user profiles (resource, not tool), and the user_id parameter allows fetching different profiles based on the ID. A direct resource cannot handle per-user data without parameters.

**Q30 — b)**
As the server author, you can invest time creating, testing, and refining prompts that work consistently across different scenarios. Users benefit from this expertise without needing to become prompt engineering experts themselves.

**Q31 — c)**
A prompt function must return list[base.Message] — a list of messages that will be sent directly to Claude. This allows creating both simple prompts with a single UserMessage and complex workflows with multiple messages.

**Q32 — False**
Prompts can return multiple messages — including UserMessages and AssistantMessages — to create more complex conversation flows and establish context before the main question.

**Q33 — b)**
The MCP Inspector shows the exact messages that will be sent to Claude, including how variables are interpolated into the prompt template. This allows verifying the prompt is correct before users start relying on it.

**Q34 — b)**
Returning a list with a UserMessage establishing the framework, an AssistantMessage acknowledging it, and a UserMessage asking Claude to apply it creates a richer conversation context. This guides Claude through the multi-step process more effectively than a single combined message.

**Q35 — b)**
The correct command is mcp dev mcp_server.py. This starts the development server and provides a local URL to access the inspector in the browser.

**Q36 — False**
The MCP Inspector maintains server state between tool calls. Edits made by one tool persist and can be verified with another tool in sequence — allowing testing of complete workflows.

**Q37 — b)**
The correct sequence is: use the edit tool to modify the document, then use the read tool to confirm the changes were applied. The inspector maintains state, so the read will reflect the edits made.

**Q38**
The MCP Inspector allows testing tools individually, verifying schemas, confirming resources return the correct data, and validating that prompts generate the expected messages — all without a complete application running. Testing directly in the application means each iteration cycle involves starting the full application, navigating to the test point, and interpreting the result in context. The inspector eliminates that overhead and provides immediate feedback.

**Q39 — c)**
Using the inspector to verify the exact input being passed to the tool, checking the error message, and tracing the issue to the specific validation or file access logic is the systematic debugging approach. The inspector shows exactly what input the tool receives — which often reveals mismatches between what you expect to be passed and what is actually being sent.