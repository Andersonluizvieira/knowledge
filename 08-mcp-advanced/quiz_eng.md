Status do 08-mcp-advanced:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ✅
quiz_eng.md ⬜ Próximo

---

08-mcp-advanced/quiz_eng.md

# quiz_eng.md — Model Context Protocol: Advanced Topics

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Sampling

**Q1. Multiple choice**

What is sampling in MCP?

a) A method for collecting data from multiple sources simultaneously
b) A way for servers to access language models through connected MCP clients — without needing their own API key
c) A process for validating client credentials
d) A technique for optimizing server performance

---

**Q2. Multiple choice**

What is the main benefit of using sampling in a public MCP server?

a) Sampling makes the server faster
b) The server does not need an API key and does not bear the cost of text generation — the client pays for token usage
c) Sampling allows the server to access multiple language models simultaneously
d) The server can generate unlimited text at no additional cost

---

**Q3. True or false**

MCP messages provided by the server during sampling are guaranteed to be compatible with the Anthropic SDK without any conversion.

---

**Q4. Multiple choice**

What is the correct sequence of the sampling flow?

a) Client calls Claude → Server receives result → Server creates prompt
b) Server creates prompt → Server sends sampling request → Client calls Claude → Client returns result to server
c) Client sends sampling request → Server calls Claude → Server returns result
d) Server calls Claude directly → Client receives notification

---

**Q5. Multiple choice**

Where is the sampling_callback configured on the client?

a) In each individual tool call
b) In the server configuration file
c) During ClientSession initialization
d) In the MCP configuration file frontmatter

---

**Q6. Multiple choice** ⭐

A developer is building a public MCP server that researches topics and generates summaries. They want to avoid bearing the AI generation costs. Which implementation is most appropriate?

a) Give the server its own Anthropic API key and call Claude directly
b) Use sampling — the server requests text generation from the client, which already has Claude credentials and pays for the tokens
c) Cache all generated summaries to avoid repeated API calls
d) Limit the server to research only — do not generate summaries

---

**Q7. Short answer**

Why is sampling especially valuable for public MCP servers?

---

## Block 2 — Log and Progress Notifications

**Q8. Multiple choice**

How does the Context object reach a tool function in the Python MCP SDK?

a) The developer must instantiate and pass it manually
b) It is automatically passed by the SDK as a function argument
c) It is imported as a global variable from the mcp module
d) It is returned by the server initialization function

---

**Q9. Matching**

Match each Context method to its purpose:

A. context.info() — 1. Updates progress with current and total values
B. context.report_progress() — 2. Sends log messages to the client

---

**Q10. True or false**

The logging_callback and progress_callback are configured in the same place — both during ClientSession creation.

---

**Q11. Multiple choice**

Implementing progress notifications in an MCP server is:

a) Mandatory — without them the server does not work correctly
b) Mandatory only for tools that take more than 10 seconds
c) Optional — they are UX improvements that you can ignore, show partially, or present however makes sense for your application
d) Mandatory in production, optional in development

---

**Q12. Multiple choice**

A developer configures the logging_callback but not the progress_callback. What is the result?

a) Neither works — both must be configured together
b) The server returns an error when trying to send progress updates
c) Logs appear correctly but progress updates are not displayed
d) Progress updates appear but logs do not work

---

**Q13. Multiple choice** ⭐

A developer is building a web application that uses an MCP server for long-running data processing tasks. Users need to see real-time progress updates in their browser. Which approach is most appropriate for presenting progress notifications?

a) Print progress to the terminal — users can check the server logs
b) Use WebSockets or server-sent events to push progress updates from the application server to the browser
c) Store progress in a database and have the browser poll every 5 seconds
d) Progress notifications cannot be used in web applications — only CLI tools

---

## Block 3 — Roots

**Q14. Multiple choice**

What are roots in MCP?

a) The main configuration files for MCP servers
b) Administrative users with full system access
c) A system that defines which files and folders an MCP server can access
d) The primary communication endpoints between clients and servers

---

**Q15. Multiple choice**

Without roots, what is the problem when a user asks Claude to "convert biking.mp4"?

a) Claude cannot process video files
b) Claude has no way to know where the file is located in the file system
c) The MCP server does not have permission to access local files
d) The MP4 format is not supported by MCP

---

**Q16. True or false**

The Python MCP SDK automatically enforces root restrictions — you do not need to implement any permission checks in your tools.

---

**Q17. Multiple choice**

What is the correct pattern for implementing root verification in a tool?

a) Check roots only when the user explicitly requests it
b) Create an is_path_allowed() helper function that checks if the requested path is within approved roots, and call it in any tool that accesses files
c) Trust the SDK to automatically block access outside roots
d) Implement verification only in tools that modify files — reading is always allowed

---

**Q18. Multiple choice**

What are the two main benefits of roots?

a) Performance and security
b) User-friendly (no need for full paths) and security (limits file system access)
c) Speed and compatibility
d) Implementation simplicity and scalability

---

**Q19. Multiple choice** ⭐

A developer builds an MCP server with a file conversion tool. They implement roots but forget to call is_path_allowed() in the tool function. What is the security implication?

a) The SDK will block unauthorized access automatically
b) The tool will fail with a permission error when accessing files outside roots
c) Roots become purely metadata with no security enforcement — the tool can access any file on the system
d) The MCP Inspector will flag the missing check during testing

---

## Block 4 — JSON Message Types

**Q20. Multiple choice**

What is the difference between Request-Result messages and Notification messages in MCP?

a) Request-Result messages are sent by the client. Notifications are sent by the server
b) Request-Result messages always come in pairs — you send a request and expect a result. Notifications are one-way and do not require a response
c) Request-Result messages are synchronous. Notifications are asynchronous
d) There is no practical difference — they are just different names for the same concept

---

**Q21. Matching**

Classify each message as Request-Result or Notification:

A. Call Tool Request/Result — 1. Notification
B. Progress Notification — 2. Request-Result
C. Read Resource Request/Result — 2. Request-Result
D. Tool List Changed Notification — 1. Notification

---

**Q22. True or false**

In MCP, only clients can initiate communication — servers only respond to requests.

---

**Q23. Multiple choice**

Why are MCP message types written in TypeScript in the official specification?

a) Because MCP runs on a TypeScript runtime
b) Because TypeScript is Anthropic's official language
c) For convenience — TypeScript provides a clear way to describe data structures and types, not because they are executed as TypeScript
d) Because the Python SDK automatically converts from TypeScript to Python

---

**Q24. Multiple choice** ⭐

A developer is building an MCP server that needs to notify clients when new data sources become available. Which message type should they use?

a) A Call Tool Request sent to the client
b) A Resource Updated Notification
c) A Tool List Changed Notification
d) An Initialize Request

---

## Block 5 — STDIO Transport

**Q25. Multiple choice**

How does the STDIO transport work?

a) Client and server communicate via HTTP requests
b) Client launches the server as a subprocess and communicates via stdin/stdout
c) Client and server communicate via WebSockets
d) Client and server share memory directly

---

**Q26. Multiple choice**

What is the correct MCP connection initialization sequence?

a) Initialized Notification → Initialize Request → Initialize Result
b) Initialize Request → Initialized Notification → Initialize Result
c) Initialize Result → Initialize Request → Initialized Notification
d) Initialize Request → Initialize Result → Initialized Notification

---

**Q27. True or false**

With STDIO transport, only the client can initiate communication — the server can only respond.

---

**Q28. Multiple choice**

What is the main limitation of STDIO transport?

a) It does not support progress notifications
b) It only works when client and server are on the same machine
c) It does not support sampling
d) It has a 1MB message size limit

---

**Q29. Short answer**

Why is testing an MCP server directly in the terminal by pasting JSON messages useful during development?

---

**Q30. Multiple choice** ⭐

A developer wants to test their MCP server's initialization sequence before writing any client code. Which approach is most appropriate?

a) Write a minimal client that connects and disconnects immediately
b) Use the MCP Inspector — it handles the initialization sequence automatically
c) Paste the Initialize Request JSON directly into the terminal while the server is running via stdio
d) Skip testing the initialization sequence — it is handled automatically by the SDK

---

## Block 6 — StreamableHTTP Transport

**Q31. Multiple choice**

What fundamental HTTP problem does StreamableHTTP solve?

a) HTTP is too slow for real-time communication
b) HTTP does not natively support JSON
c) HTTP is designed for clients to make requests to servers — servers cannot easily initiate requests to clients
d) HTTP does not support persistent connections

---

**Q32. Multiple choice**

How does StreamableHTTP solve the server-to-client communication problem?

a) Using WebSockets for bidirectional communication
b) Using Server-Sent Events (SSE) — the client establishes a persistent GET connection that the server uses to send messages
c) Using polling — the client periodically checks for messages from the server
d) Using HTTP callbacks that the server calls on the client

---

**Q33. Multiple choice**

During a tool call with stateful StreamableHTTP, how many SSE connections exist?

a) One — the persistent primary connection
b) Three — one per message type
c) Two — one persistent primary and one tool-specific that closes when the result is sent
d) Zero — tool calls use standard HTTP, not SSE

---

**Q34. Multiple choice**

Which header is returned by the server during StreamableHTTP initialization and must be included in all subsequent requests?

a) Authorization
b) mcp-session-id
c) X-MCP-Client-ID
d) Content-Type

---

**Q35. True or false**

With stateful StreamableHTTP, progress notifications are sent through the tool-specific SSE connection.

---

**Q36. Multiple choice** ⭐

A developer is deploying an MCP server that uses sampling and progress notifications. They need to scale to thousands of concurrent users using a load balancer. What is the challenge and what is the trade-off?

a) No challenge — StreamableHTTP handles load balancing automatically
b) The challenge is that stateful connections require session affinity. Using stateless_http=True solves scaling but disables sampling and progress notifications
c) The challenge is that sampling is not supported over HTTP. Switch to STDIO for production
d) The challenge is that load balancers block SSE connections. Use WebSockets instead

---

## Block 7 — Configuration Flags

**Q37. Multiple choice**

What does stateless_http=True disable?

a) Only progress notifications
b) Only sampling
c) Session IDs, server-to-client requests, sampling, progress reports, and subscriptions
d) Only the client initialization requirement

---

**Q38. Multiple choice**

When does it make sense to use stateless_http=True?

a) When you want full MCP functionality in production
b) When you need horizontal scaling with a load balancer and do not need server-to-client communication
c) When you want to improve progress notification performance
d) When the server needs to use sampling

---

**Q39. Multiple choice**

What does json_response=True do?

a) Converts all MCP messages to JSON automatically
b) Disables streaming for POST request responses — the client receives only the final result as plain JSON, without intermediate messages
c) Enables JSON Schema support for tool validation
d) Forces the server to return errors in JSON format

---

**Q40. True or false**

It is safe to develop with STDIO transport and deploy with stateless StreamableHTTP without testing with the production transport first.

---

**Q41. Short answer**

A developer enables stateless_http=True to scale their server. Which features stop working and why?

---

**Q42. Multiple choice** ⭐

A team is building an MCP server for internal use with the following requirements: (1) must support sampling, (2) must send progress notifications, (3) must scale to 500 concurrent users, (4) all users are on the same corporate network. Which transport and configuration is most appropriate?

a) STDIO — it supports all features and is the simplest
b) StreamableHTTP with stateless_http=True — it scales well
c) StreamableHTTP with stateful configuration — it supports sampling and notifications, and 500 concurrent users on a corporate network does not require massive horizontal scaling
d) StreamableHTTP with json_response=True — it provides the best performance

---

---

# Answer Key

**Q1 — b)**
Sampling is a way for servers to access language models through connected MCP clients. The server does not need its own API key — it delegates the Claude call to the client, which already has the credentials and connection needed.

**Q2 — b)**
The main benefit is that the server does not bear the cost of text generation. The client pays for token usage. This is especially valuable for public servers — without sampling, any user could generate unlimited text at the server's expense.

**Q3 — False**
MCP messages are not guaranteed to be compatible with the Anthropic SDK. Conversion logic is required to transform MCP messages into the format the SDK expects. Forgetting this conversion is one of the most common causes of sampling failures.

**Q4 — b)**
The correct sequence is: server completes its work → server creates prompt → server sends sampling request to client → client calls Claude → client returns generated text to server → server uses the text in its response.

**Q5 — c)**
The sampling_callback is configured during ClientSession initialization — not in individual tool calls. It is a session-level configuration that defines how the client will handle all sampling requests for that session.

**Q6 — b)**
Using sampling is the most appropriate approach. The server requests text generation from the client, which already has Claude credentials and pays for the tokens. This keeps the server free of API costs while still providing AI-generated summaries.

**Q7**
In public servers, any user can make requests. Without sampling, the server would need its own API key and would bear all text generation costs — potentially unlimited. With sampling, each client uses its own credentials and pays for its own usage, making the server economically viable even with many users.

**Q8 — b)**
The Context object is automatically passed by the SDK as a function argument. The developer does not need to instantiate or pass it manually — just declare the context: Context parameter in the function signature.

**Q9 — Correct associations:**
A. context.info() → 2. Sends log messages to the client
B. context.report_progress() → 1. Updates progress with current and total values

**Q10 — False**
The two callbacks are configured in different places. logging_callback goes in ClientSession creation. progress_callback goes in each individual tool call. Configuring only one results in partial behavior.

**Q11 — c)**
Implementing progress notifications is completely optional. They are user experience improvements — you can ignore them, show only certain types, or present them however makes sense for your application.

**Q12 — c)**
With logging_callback configured but without progress_callback, logs appear correctly but progress updates are not displayed. The two are independent and must be configured separately to work together.

**Q13 — b)**
Using WebSockets or server-sent events to push progress updates from the application server to the browser is the most appropriate approach for web applications. The MCP progress notifications arrive at the application server, which then forwards them to the browser through a real-time channel.

**Q14 — c)**
Roots are a system that defines which files and folders an MCP server can access — functioning as a permission system for the local file system.

**Q15 — b)**
Without roots, Claude has no way to know where the file is located in the file system. The user knows biking.mp4 is in the Movies folder, but Claude does not have that context. Roots solve this by providing Claude with a list of directories where it can search.

**Q16 — False**
The Python MCP SDK does not automatically enforce root restrictions. The developer must implement the permission check — typically an is_path_allowed() function — and call it in all tools that access files. Without this implementation, roots are just metadata with no security effect.

**Q17 — b)**
The correct pattern is to create an is_path_allowed() helper function that checks if the requested path is within approved roots, and call it in any tool that accesses files before performing the actual file operation.

**Q18 — b)**
The two main benefits are: user-friendly (users do not need to provide full paths — Claude finds files in approved roots) and security (limits file system access to specific directories, preventing accidental access to sensitive files).

**Q19 — c)**
Without calling is_path_allowed() in the tool function, roots become purely metadata with no security enforcement. The tool can access any file on the system regardless of what roots were configured. The SDK does not enforce roots automatically — that is the developer's responsibility.

**Q20 — b)**
Request-Result messages always come in pairs — you send a request and expect a corresponding result. Notification messages are one-way — they inform about events but do not require a response.

**Q21 — Correct classifications:**
A. Call Tool Request/Result → Request-Result
B. Progress Notification → Notification
C. Read Resource Request/Result → Request-Result
D. Tool List Changed Notification → Notification

**Q22 — False**
MCP is a bidirectional protocol — both clients and servers can initiate communication. Servers can send requests to clients (like Create Message requests for sampling and List Roots requests) and notifications (like progress and logging).

**Q23 — c)**
The types are written in TypeScript for convenience — TypeScript provides a clear and expressive way to describe data structures and types. They are not executed as TypeScript and do not mean MCP is a TypeScript technology.

**Q24 — b)**
Resource Updated Notification is the appropriate message type for notifying clients when resources change. Tool List Changed Notification would be used if the available tools changed, not data sources.

**Q25 — b)**
With STDIO transport, the client launches the server as a subprocess and communicates via stdin/stdout. The client sends messages by writing to the server's stdin. The server responds by writing to stdout.

**Q26 — d)**
The correct sequence is: Initialize Request → Initialize Result → Initialized Notification. Any request sent before this handshake completes will fail.

**Q27 — False**
With STDIO transport, either side can initiate communication at any time. Both client and server can send messages — client via the server's stdin, server via stdout.

**Q28 — b)**
The main limitation of STDIO transport is that it only works when client and server are on the same machine. For remote deployments, StreamableHTTP or another network transport is required.

**Q29**
Testing directly in the terminal by pasting JSON messages allows you to see exactly what the server receives and returns without any client abstraction layer. It is especially useful for debugging message format issues, verifying that the initialization handshake works correctly, and validating tool responses before writing any client code.

**Q30 — c)**
Pasting the Initialize Request JSON directly into the terminal while the server is running via stdio is the most direct approach for testing the initialization sequence without writing client code. You can see the exact server response and verify the sequence works correctly.

**Q31 — c)**
The fundamental problem is that HTTP is designed for clients to make requests to servers — servers cannot easily initiate requests to clients because clients do not have known URLs. This limits MCP features that depend on server-to-client communication like sampling and progress notifications.

**Q32 — b)**
StreamableHTTP uses Server-Sent Events (SSE) as a workaround. The client establishes a persistent GET connection and the server uses this channel to send messages to the client at any time — creating effective bidirectional communication over HTTP.

**Q33 — c)**
During a tool call with stateful StreamableHTTP, there are two SSE connections: the persistent primary connection (for server-initiated requests) and a tool-specific connection that closes automatically when the result is sent.

**Q34 — b)**
The mcp-session-id header is returned by the server during initialization and must be included in all subsequent requests. Forgetting this header causes the server to treat each request as a new session.

**Q35 — False**
Progress notifications are sent through the primary SSE connection — the persistent one. The tool-specific SSE connection is used for logging messages and tool results.

**Q36 — b)**
The challenge is that stateful SSE connections require session affinity — the GET SSE connection and POST requests from the same client must reach the same server instance. Using stateless_http=True solves the load balancing problem but disables sampling and progress notifications. This is the fundamental trade-off between scalability and full MCP functionality.

**Q37 — c)**
stateless_http=True disables: session IDs, server-to-client requests (GET SSE pathway), sampling, progress reports, and subscriptions. The only benefit is that client initialization is no longer required.

**Q38 — b)**
stateless_http=True makes sense when you need horizontal scaling with a load balancer and do not need server-to-client communication. It solves the coordination problem between multiple server instances at the cost of important features.

**Q39 — b)**
json_response=True disables streaming for POST request responses. Instead of receiving multiple SSE messages during tool execution, the client receives only the final result as plain JSON — without intermediate progress or log messages.

**Q40 — False**
Developing with STDIO and deploying with stateless StreamableHTTP without testing with the production transport is risky. Features that work perfectly with STDIO — sampling, progress notifications, logging — stop working with stateless_http=True. The course explicitly recommends testing with the same transport that will be used in production.

**Q41**
With stateless_http=True, the following features stop working: sampling (because it depends on server-to-client requests via GET SSE), progress notifications (because they depend on the persistent SSE channel), logging notifications (same reason), and server-initiated requests in general. The cause is that stateless_http eliminates the GET SSE pathway — the mechanism that allows server-to-client communication. Without that channel, any feature that requires the server to initiate communication with the client simply has no way to function.

**Q42 — c)**
StreamableHTTP with stateful configuration is the most appropriate choice. The requirements explicitly include sampling and progress notifications — both of which are disabled by stateless_http=True. 500 concurrent users on a corporate network does not require massive horizontal scaling that would necessitate stateless mode. Stateful StreamableHTTP supports all required features while handling the expected load. STDIO does not support remote connections. json_response=True would disable streaming without solving the scaling concern.