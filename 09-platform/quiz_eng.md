09-platform/quiz_eng.md

# Quiz — Claude Developer Platform (English)

## Multiple Choice

**1. Which three parameters does the messages.create call itself require?**

a) A model, a system prompt, and an API key
b) A model, a max tokens limit, and a list of messages
c) A system prompt, a temperature, and a list of messages
d) An API key, a workspace, and a max tokens limit

**2. When Claude decides to use a tool, who actually executes it?**

a) Claude runs it inside the model during the response
b) Anthropic runs it on their servers automatically
c) Your code runs it and sends the result back
d) The SDK blocks the request until a human approves it

**3. What value of `stop_reason` signals that Claude is done and the final response is ready?**

a) `tool_done`
b) `complete`
c) `end_turn`
d) `finished`

**4. Why are vague tool descriptions problematic?**

a) They cause a validation error in the API
b) They are the leading cause of agents that ignore available tools or call them incorrectly
c) They increase token costs unnecessarily
d) They prevent the use of multiple tools simultaneously

**5. Which model tier is best suited for high-volume classification at the lowest cost?**

a) Claude Fable
b) Claude Opus
c) Claude Sonnet
d) Claude Haiku

**6. What distinguishes server tools from custom tools?**

a) Server tools are faster because they use automatic caching
b) Server tools are executed by Anthropic — the result comes back in the same response, no agent loop required
c) Server tools only work with managed agents
d) Server tools do not appear in the tools array of the request

**7. What is the correct order when building a managed agent?**

a) Session → Agent → Environment → Events
b) Environment → Session → Agent → Events
c) Agent → Environment → Session → Events
d) Agent → Session → Environment → Events

**8. Why must the event stream be opened before sending the kickoff message in managed agents?**

a) Authentication requirement — the token is only valid after the stream opens
b) To reserve server capacity before execution begins
c) The stream only delivers events that occur after it opens — earlier events are lost
d) The SDK does not allow sending messages before the stream is established

**9. What is the primary advantage of MCP over custom tools for third-party service integrations?**

a) MCP connections are faster than custom HTTP calls
b) MCP servers support more tool types than the tools array
c) The service provider maintains the integration — when their API changes, you change nothing
d) MCP eliminates the need for authentication tokens

**10. Which context management pattern requires no special API feature — only a design decision?**

a) Server-side compaction
b) Prompt caching
c) Memory tool
d) Just-in-time context

---

## True or False

**11. `response.content` is a string containing Claude's text response.**

**12. Extended thinking should be enabled on all tasks to ensure maximum quality.**

**13. MCP is more advantageous for third-party service integrations than for internal systems.**

**14. The Agent primitive in managed agents is reusable across multiple sessions.**

**15. Prompt caching is most impactful when the system prompt is short and changes frequently.**

---

## Matching

**16. Match each resource to the problem it solves:**

| Resource | Problem |
|---|---|
| A. Prompt caching | 1. Context does not survive between sessions |
| B. Server-side compaction | 2. High cost of repeated tokens in long system prompts |
| C. Memory tool | 3. Conversation history grows until it exceeds the context window |
| D. Just-in-time context | 4. Loading unnecessary information at session start |

---

## Short Answer

**17. What is the fundamental difference between tools and skills? Give one example of when to use each.**

**18. What critical sequencing error can make a managed agent appear to hang with no apparent reason?**

**19. Why is it recommended to evaluate models starting from Haiku and moving up, rather than starting from Opus?**

**20. ⭐ A production agent makes 500 calls per hour. Each call includes a 5,000-token system prompt that never changes. Which context management pattern has the most direct impact on cost, and why?**

**21. ⭐ You are building an agent that needs to read from Slack and post to a project management tool your company built internally. Which integration approach would you use for each, and why?**

---

## 🎓 Official Course Quiz Questions

**Q1. Which three parameters does the messages.create call itself require?**

a) A model, a system prompt, and an API key
b) A model, a max tokens limit, and a list of messages ✓
c) A system prompt, a temperature, and a list of messages
d) An API key, a workspace, and a max tokens limit

**Explanation:** `messages.create` requires `model`, `max_tokens`, and `messages`. The system prompt is optional — it shapes behavior but is not required for the call to work. The API key is configured on the client, not passed per call.

---

**Q2. When Claude decides to use a tool, who actually executes it?**

a) Claude runs it inside the model during the response
b) Anthropic runs it on their servers automatically
c) Your code runs it and sends the result back ✓
d) The SDK blocks the request until a human approves it

**Explanation:** Claude requests tool execution — your code runs the function and returns the result as a `tool_result`. Claude does not execute code. Anthropic only executes server tools (web search, code execution), not custom tools.

---

**Q3. Why does context management matter for long-running agents?**

a) Claude refuses requests that use more than half the window
b) Old messages are deleted automatically after ten turns
c) The window is finite and you pay for what's in it — so the goal is fitting the right things in ✓
d) Bigger contexts always improve quality, so you want them full

**Explanation:** The context window has a hard limit and a financial cost. When it fills, the request fails. Larger contexts do not guarantee better quality — they guarantee higher cost. The goal is fitting the right information in, not all information.

---

**Q4. Which jobs are the best fit for a managed agent?**

a) Single questions that need one fast answer
b) Long-running, sandboxed, or background work ✓
c) High-volume classification at the lowest cost
d) Anything where you need to inspect every tool call yourself

**Explanation:** Managed agents are designed for long loops, file-intensive work, tasks that need to survive network failures, and parallel execution. For single questions, the overhead is not justified. For high-volume classification, direct Haiku calls are more efficient. For per-step inspection, a manual loop gives more control.

---

**Q5. In Claude Code, which slash command invokes the built-in skill for working with the Claude API?**

a) /anthropic-api
b) /claude-sdk
c) /claude-api ✓
d) /api-tools

**Explanation:** `/claude-api` invokes the Claude API skill directly. Claude Code also detects the TypeScript SDK automatically and invokes the skill without the explicit command. To add the skill via marketplace: `/plugin marketplace add AnthropicsSkills`.

---

## Answer Key

**Multiple Choice:** 1-b, 2-c, 3-c, 4-b, 5-d, 6-b, 7-c, 8-c, 9-c, 10-d

**True or False:**
- 11 — False. `response.content` is an array of typed blocks. Always iterate and check `block.type`.
- 12 — False. Extended thinking adds latency and cost with no benefit on simple tasks. Use it only when the task involves multi-step reasoning or trade-offs.
- 13 — True. For internal systems you control, custom tools are more straightforward. MCP pays off when the service provider maintains the integration.
- 14 — True. The Agent defines model, system prompt, and tools — created once and reused across multiple Sessions.
- 15 — False. Prompt caching is most impactful when the system prompt is long and stable across many calls. Short or frequently changing prompts benefit little from caching.

**Matching:** A-2, B-3, C-1, D-4

**Short Answer:**

17. Tools connect Claude to data and actions — your code executes the function. Skills teach a procedure — Claude follows the instructions in SKILL.md. Example: a tool to fetch a ticket from the database; a skill to format the status report in the team's standard template.

18. Sending the kickoff message before opening the event stream. The stream only delivers events that occur after it opens — the agent's response is lost and the session appears to hang.

19. Because the cheapest model that produces acceptable output is the correct choice. Starting from Opus introduces confirmation bias — the tendency to accept Opus-level quality as necessary when Haiku would have been sufficient.

20. ⭐ Prompt caching. A 5,000-token system prompt called 500 times per hour means 2,500,000 input tokens per hour from the system prompt alone. Marking it as cacheable means subsequent calls reuse the cached version at a fraction of the cost. The system prompt never changes, which is exactly the condition where caching delivers maximum impact.

21. ⭐ For Slack (third-party service): MCP. Slack publishes and maintains an MCP server. When Slack's API changes, the MCP server is updated by Slack — you change nothing. For the internal project management tool: a custom tool. You own the code and the API, so you also own the maintenance. There is no MCP server to connect to, and writing a custom tool is more direct than building an MCP server for an internal system.