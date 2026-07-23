10-api/quiz_eng.md

# Quiz — Building with the Claude API (English)

## Multiple Choice

**1. Why should you never make calls to the Anthropic API directly from client-side code?**

a) Because browsers don't support HTTP requests
b) Because the API key would be exposed and anyone could extract it and make unauthorized requests
c) Because client-side calls are slower than server-side calls
d) Because the API only accepts requests from servers

**2. What is the correct sequence of steps the model executes when processing a request?**

a) Generation → Tokenization → Embedding → Contextualization
b) Contextualization → Tokenization → Embedding → Generation
c) Tokenization → Embedding → Contextualization → Generation
d) Embedding → Tokenization → Generation → Contextualization

**3. You want Claude to generate creative and unpredictable stories. Which temperature setting should you use?**

a) 0.0
b) 0.3
c) 0.5
d) 1.0

**4. Which technique combination produces clean JSON with no surrounding explanatory text?**

a) System prompt + stop sequences
b) Assistant prefilling + stop sequences
c) Low temperature + high max_tokens
d) Streaming + JSON parsing

**5. Why is testing a prompt once or twice before going to production insufficient?**

a) Because Claude changes behavior frequently
b) Because real users provide unexpected inputs that break prompts that seemed solid in limited testing
c) Because the API has rate limits that affect testing
d) Because prompts need to be tested across multiple models

**6. What is the primary difference between a code grader and a model grader?**

a) Code graders are more expensive; model graders are cheaper
b) Code graders validate objective criteria programmatically; model graders assess subjective quality using another model
c) Code graders only work with Python; model graders work with any language
d) Code graders are slower; model graders are faster

**7. What is the leading cause of agents that ignore available tools or call them incorrectly?**

a) Poorly formatted JSON schemas
b) Temperature set too high
c) Vague or imprecise tool descriptions
d) Too many tools available simultaneously

**8. Which chunking strategy is most suitable for production when you have no guarantees about document structure?**

a) Semantic-based chunking
b) Structure-based chunking
c) Size-based chunking with overlap
d) Sentence-based chunking

**9. What is cosine distance and how should its values be interpreted?**

a) A measure of vector length; larger values indicate longer vectors
b) 1 minus cosine similarity; smaller values indicate greater similarity
c) The dot product of two vectors; negative values indicate opposition
d) The average of two embedding values; values near 0 indicate difference

**10. Why does BM25 complement semantic search rather than replace it?**

a) BM25 is faster than semantic search
b) BM25 finds exact term matches; semantic search finds conceptually related content
c) BM25 works without embeddings; semantic search requires a GPU
d) BM25 is more accurate for long texts; semantic search for short texts

**11. What is the minimum content size required for prompt caching to work?**

a) 512 tokens
b) 1024 tokens
c) 2048 tokens
d) 4096 tokens

**12. Extended thinking is incompatible with which parameter?**

a) `max_tokens`
b) `tools`
c) `temperature`
d) `system`

**13. What happens to variables and imports between code executions in the Code Execution tool?**

a) They are automatically preserved between executions
b) They are cached for 5 minutes
c) Each execution starts with a completely clean environment
d) It depends on the size of the code being executed

**14. What is the fundamental difference between workflows and agents?**

a) Workflows use Claude; agents use other models
b) Workflows have predefined steps; agents decide steps based on available tools
c) Workflows are more expensive; agents are cheaper
d) Workflows work offline; agents require a constant connection

**15. Which workflow pattern is most appropriate when Claude ignores some constraints in long prompts?**

a) Parallelization
b) Routing
c) Chaining
d) Evaluator-Optimizer

**16. ⭐ You are building a production system that processes 500 API calls per hour, each with the same 8,000-token system prompt. Which combination of features would most reduce cost and latency?**

a) Extended thinking + streaming
b) Prompt caching + Haiku model
c) Citations + PDF support
d) BM25 search + vector embeddings

**17. ⭐ An agent needs to handle requests like "What is the weather?" (single tool) and "Set a reminder for 3 weeks from next Tuesday" (multiple sequential tools). What design principle should guide your tool definitions?**

a) Create one specialized tool for each possible user request
b) Create abstract, combinable tools that Claude can chain in unexpected ways
c) Create a single tool that handles all possible requests
d) Create tools with detailed step-by-step instructions embedded in their schemas

**18. ⭐ You are building a RAG system for a legal document repository. Users frequently search for specific case numbers, statute references, and legal codes alongside conceptual queries. What search architecture should you use?**

a) Semantic search only — it handles both exact and conceptual queries
b) BM25 only — legal documents require exact term matching
c) Hybrid search with RRF combining BM25 and semantic search
d) Full-text search with keyword filtering

---

## True or False

**19. `response.content` can be treated as a string when the response contains only text.**

**20. The prompt cache is invalidated if any character of the cached content changes.**

**21. Abstract, generic tools produce more flexible agents than hyper-specialized tools.**

**22. In MCP, resources are used to execute actions; tools are used to expose data.**

**23. Environment inspection is optional for agents that only perform read operations.**

**24. The PromptEvaluator class from the course notebooks is a complete, reusable evaluation system.**

---

## Matching

**25. Match each workflow pattern to the problem it solves:**

| Pattern | Problem |
|---|---|
| A. Evaluator-Optimizer | 1. Different request types need different approaches |
| B. Parallelization | 2. Output needs iterative refinement until it meets a quality criterion |
| C. Chaining | 3. A complex decision involves multiple independent criteria |
| D. Routing | 4. A long prompt with many constraints produces inconsistent results |

---

## Short Answer

**26. Explain why a tool's description matters more than its implementation from the agent's behavioral perspective.**

**27. What is the practical difference between using BM25 alone and using a Retriever with RRF combining BM25 and semantic search? Give an example of when each approach would fail.**

**28. Why should workflows be preferred over agents for most production applications?**

---

## 🎓 Official Course Quiz Questions

**Q1 — Quiz on accessing Claude with the API**

You want to send a request to Claude's API. What's the minimum information you must include?

a) Only the API key and your question
b) Just your message text
c) API key, model name, messages, and max tokens ✓
d) Your name, email, and message

**Explanation:** `messages.create` requires `model`, `max_tokens`, and `messages`. The API key is configured on the client, not passed per call. System prompt, temperature, and tools are optional.

---

**Q2 — Quiz on accessing Claude with the API**

You ask Claude "What is pizza?" and it answers. Then you ask "What toppings are popular?" but Claude doesn't understand what you're referring to. What's the problem?

a) Your internet connection is slow
b) Claude is broken
c) You asked too quickly
d) Claude doesn't remember previous messages ✓

**Explanation:** Claude stores no history between calls. Each request is independent. To maintain context, you must send the complete message history with every call.

---

**Q3 — Quiz on accessing Claude with the API**

Users complain your chat app feels slow because they wait 20 seconds staring at a loading spinner. What can fix this?

a) Asking shorter questions
b) Using a faster internet connection
c) Enabling response streaming ✓
d) Using a different web browser

**Explanation:** Streaming sends tokens incrementally as they are generated. Users see text appear progressively instead of waiting for the complete response.

---

**Q4 — Quiz on accessing Claude with the API**

You're building a web app that talks to Claude. Where should you store your API key?

a) In your mobile app that users install
b) In a text file on the user's computer
c) On your server that users can't access ✓
d) In your JavaScript code that users download

**Explanation:** An API key in client-side code is accessible to anyone who inspects the code. The key must stay on the server, which makes API calls on behalf of the client.

---

**Q5 — Quiz on accessing Claude with the API**

You want Claude to give very predictable, consistent answers for a factual Q&A app. What temperature setting should you use?

a) Temperature doesn't matter for facts
b) Low temperature (near 0.0) ✓
c) Medium temperature (around 0.5)
d) High temperature (near 1.0)

**Explanation:** Low temperature makes Claude almost always choose the highest-probability token, producing more deterministic and consistent responses.

---

**Q6 — Quiz on accessing Claude with the API**

You're building an app that needs clean JSON from Claude with no extra text or formatting. How do you get just the raw JSON?

a) Send the request multiple times and pick the best one
b) Ask Claude very nicely to only return JSON
c) Combine prefilled messages and stop sequences ✓
d) Use a very high temperature setting

**Explanation:** Prefilling with ` ```json` forces Claude to continue with JSON content. The stop sequence ` ``` ` ends generation when Claude tries to close the code block. Result: pure JSON without markdown.

---

**Q7 — Quiz on prompt evaluation**

You wrote a prompt and tested it once. It worked fine, so you deployed it to production. What's the main risk?

a) Users will provide unexpected inputs that break it ✓
b) The prompt will become too expensive
c) The prompt will work too slowly
d) Other developers won't understand it

**Explanation:** A prompt tested with a few controlled examples frequently fails with real user inputs. Systematic evaluation with a representative dataset is required before production.

---

**Q8 — Quiz on prompt evaluation**

You need test cases for your prompt evaluation. Which model should you use for generation?

a) The most expensive model available
b) Multiple models combined
c) A faster model like Haiku ✓
d) The same model you're testing

**Explanation:** Dataset generation is a simple task that doesn't require the most capable model. Haiku is faster and cheaper, reducing the cost of the evaluation pipeline.

---

**Q9 — Quiz on prompt engineering techniques**

What is the main purpose of using XML tags in prompts?

a) To reduce the token count of prompts
b) To increase the processing speed of AI models
c) To add structure and clarity, especially when including large amounts of content ✓
d) To make prompts look more professional

**Explanation:** XML tags create clear delimiters between prompt sections, especially useful when there are large volumes of data or a mix of different content types.

---

**Q10 — Quiz on tool use with Claude**

When Claude decides to use a tool, who actually executes it?

a) Claude runs it inside the model during the response
b) Anthropic runs it on their servers automatically
c) Your code runs it and sends the result back ✓
d) The SDK blocks the request until a human approves it

**Explanation:** Claude requests execution — your code runs the function and returns the result as a `tool_result`. Claude does not execute code. Anthropic only executes server tools like web search and code execution.

---

**Q11 — Quiz on features of Claude**

You're making many requests with the same large system prompt. What feature would make your requests faster and cheaper?

a) PDF processing
b) Citations
c) Extended thinking
d) Prompt caching ✓

**Explanation:** Prompt caching stores preprocessing work for static parts. Large, stable system prompts are the ideal candidates — the gain is proportional to size and frequency of use.

---

**Q12 — Quiz on features of Claude**

What is a key limitation of Claude's Code Execution tool?

a) It can only run JavaScript code
b) It has no network access and runs in an isolated Docker container ✓
c) It requires users to provide their own execution environment
d) It can only process text files

**Explanation:** Code execution runs in an isolated Docker container with no network access. That is why the Files API is the mechanism for getting data in and out of the execution environment.

---

**Q13 — Quiz on Model Context Protocol**

You're building a document system where users can type @document_name to reference files. What MCP feature is best for exposing the document contents?

a) Tools
b) Clients
c) Prompts
d) Resources ✓

**Explanation:** Resources expose data for reading — exactly the use case for document references. Tools are for actions; prompts are for instruction templates.

---

**Q14 — Quiz on Agents and Workflows**

You need to choose between a workflow and an agent. Reliability and predictable results are most important. Which should you pick?

a) Always use an agent for maximum flexibility
b) Use a workflow since it's more reliable and testable ✓
c) Combine both approaches equally
d) Use whichever is easier to code

**Explanation:** Workflows have predefined steps, are easier to test, and produce more predictable behavior. Agents offer flexibility but with lower success rates and harder evaluation.

---

**Final Assessment questions (selected)**

**FA-Q1.** What is a tool function in the context of Claude's tool use system?

a) A special API endpoint provided by Anthropic
b) A configuration file that defines Claude's behavior
c) A database query that retrieves user preferences
d) A plain function that gets executed when Claude needs additional information or needs to perform an action ✓

**Explanation:** Tool functions are plain functions in your code. Claude requests their execution; your code runs them and returns the result.

---

**FA-Q2.** What is the primary purpose of tool use in Claude?

a) To automatically save conversation history
b) To allow Claude to access real-time information and external systems beyond its training data ✓
c) To make Claude respond faster to user queries
d) To reduce the number of tokens Claude uses in responses

**Explanation:** Claude's training data has a cutoff date and no access to external systems. Tools bridge that gap by letting Claude request real-time data and trigger actions in external systems.

---

**FA-Q3.** Which of the following best describes why environment inspection is crucial for AI agents?

a) It helps agents run faster and more efficiently
b) It allows agents to observe and understand the results of their actions ✓
c) It simplifies the agent's tool requirements
d) It reduces the cost of running AI operations

**Explanation:** Without observing results, an agent operates blindly. Claude Code reads files before modifying them. Computer Use receives a screenshot after each action. Agents need feedback to know whether actions succeeded and how to proceed.

---

## Answer Key

**Multiple Choice:** 1-b, 2-c, 3-d, 4-b, 5-b, 6-b, 7-c, 8-c, 9-b, 10-b, 11-b, 12-c, 13-c, 14-b, 15-c, 16-b, 17-b, 18-c

**True or False:**
- 19 — False. `response.content` is always an array of typed blocks. Even with only text, iterating and checking `block.type` is the correct API contract.
- 20 — True. Any change — one character, one comma — invalidates the cache for that component.
- 21 — True. Generic tools allow Claude to combine them in unanticipated ways. Claude Code demonstrates this with `bash`, `read`, `write`, `edit`.
- 22 — False. It is the opposite: tools execute actions; resources expose data for reading.
- 23 — False. Environment inspection is necessary even for read operations — Claude needs to verify what it read to correctly decide the next step.
- 24 — True. The `PromptEvaluator` class includes two-step dataset generation, grading with mandatory criteria, concurrency via `ThreadPoolExecutor`, and HTML reporting.

**Matching:** A-2, B-3, C-4, D-1

**Short Answer:**

26. Claude reads the description to decide when and how to call the tool — not the code. A perfect implementation with a vague description produces incorrect or absent tool use. The description is the interface between Claude and the tool; the code is the implementation Claude never sees.

27. BM25 alone fails for conceptual queries where the user does not use the exact terms from the document. Semantic search alone fails for IDs, error codes, and rare technical terms that appear in semantically different contexts. The Retriever with RRF combines both: BM25 ensures `INC-2023-Q4-011` is found where it appears; semantic search ensures "stability issues" finds the software engineering section even without using that exact phrase.

28. Workflows have predefined steps, are easier to test (you know exactly what each step should produce), have predictable behavior, and higher success rates. Agents offer flexibility but with lower reliability, harder evaluation, and less predictable behavior. For production, reliability outweighs flexibility in most cases. The recommendation is to use agents only when you genuinely cannot anticipate the steps needed to complete the task.

**⭐ Extended answers:**

16. ⭐ B — Prompt caching + Haiku model. Prompt caching eliminates the cost of reprocessing the 8,000-token system prompt on every call. Haiku is the fastest and cheapest model tier. Together they address both cost and latency directly. Extended thinking adds cost and latency. Citations and BM25 are unrelated to this scenario.

17. ⭐ B — Create abstract, combinable tools that Claude can chain in unexpected ways. Abstract tools like `get_current_datetime`, `add_duration_to_datetime`, and `set_reminder` allow Claude to handle both simple and complex requests by combining them. Specialized tools like `set_reminder_for_three_weeks_from_next_tuesday` cannot generalize. Claude Code demonstrates this principle — it uses `bash`, `read`, `write`, `edit` to handle countless scenarios never explicitly planned.

18. ⭐ C — Hybrid search with RRF combining BM25 and semantic search. Legal documents require both: BM25 for exact case numbers, statute references, and legal codes; semantic search for conceptual queries about legal principles and precedents. Neither alone covers both needs. RRF normalizes the rankings from both systems into a unified result set without requiring manual score calibration.