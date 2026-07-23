02-claude-code-101/quiz_eng.md

# quiz_eng.md — Claude Code 101

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Foundations

**Q1. Multiple choice**

What is the main difference between Claude Code and Claude.ai?

a) Claude Code is faster because it uses a different model
b) Claude Code has direct access to files, terminal, and codebase — Claude.ai does not
c) Claude.ai supports more languages than Claude Code
d) Claude Code only works with GitHub repositories

---

**Q2. True or false**

The Claude Code agentic loop always terminates after the first action is executed.

---

**Q3. Multiple choice**

Which best describes the Claude Code agentic loop?

a) Claude receives a prompt and returns a text response
b) Claude executes a command and waits for the next prompt
c) Claude gathers context, takes action, verifies the result, and repeats until the objective is achieved
d) Claude edits files and requests approval for each modified line

---

**Q4. Multiple choice**

Which of the following is NOT a native capability of Claude Code?

a) Reading and editing project files
b) Executing terminal commands
c) Automatically deploying to production without additional configuration
d) Searching for documentation on the web

---

**Q5. Multiple choice** ⭐

Which statement best describes the relationship between the agentic loop and human oversight?

a) Human oversight is unnecessary because Claude Code verifies its own results
b) Human oversight should only happen at the end of a session during code review
c) The agentic loop is designed to run autonomously — interrupting it reduces quality
d) The user can interrupt, redirect, or add context at any point in the loop without breaking the process

---

**Q6. Short answer**

Why is it important to understand that Claude Code can make mistakes? How should this influence the way you work with it?

---

## Block 2 — Context and Context Window

**Q7. Multiple choice**

What happens when the Claude Code context window is exhausted?

a) Claude Code automatically ends the session
b) Claude Code automatically compacts the conversation, summarizing information and removing unnecessary results
c) Claude Code asks the user to restart manually
d) Claude Code ignores older messages and continues normally

---

**Q8. Matching**

Match each command to its correct behavior:

A. /compact — 1. Displays the current context state with a visual breakdown
B. /clear — 2. Compacts the context while retaining memory of previous work
C. /context — 3. Removes all context — completely new session

---

**Q9. Multiple choice**

A developer is working on a new feature and notices Claude has started ignoring instructions given at the beginning of the session. What is the most likely cause and recommended action?

a) Claude Code has a bug — restarting the terminal fixes it
b) The context is overloaded — use /compact to continue or /clear to start a new session
c) The initial prompt was wrong — rewrite it from scratch
d) The feature is too complex for Claude Code

---

**Q10. True or false**

Shorter, vaguer prompts consume less context than longer, more detailed ones.

---

**Q11. Multiple choice** ⭐

A developer is working on a large codebase and notices that /context shows tool definitions consuming 15% of the context window. What is the most appropriate action?

a) Run /clear to free up space immediately
b) Disable MCP servers that are not actively needed for the current task
c) Switch to a smaller Claude model to increase the available context window
d) Ask Claude to summarize all tool definitions into a single entry

---

**Q12. Short answer**

List two strategies to save context window space during a development session.

---

## Block 3 — Operation Modes and Permissions

**Q13. Multiple choice**

In Auto-accept mode, what is the correct behavior of Claude Code?

a) All actions — edits and commands — are executed without approval
b) No action requires approval
c) File edits are automatic, but terminal commands still require approval
d) Only file reading is allowed without approval

---

**Q14. Multiple choice**

Which mode is most appropriate for reviewing a complex implementation before any code is written?

a) Auto-accept
b) Approval
c) Plan Mode
d) Default

---

**Q15. True or false**

Granting unrestricted permission for command execution is a recommended practice to increase productivity.

---

**Q16. Short answer**

What is the practical difference between using Plan Mode and simply asking Claude to "plan before executing" in a message?

---

**Q17. Multiple choice** ⭐

A developer is about to refactor a critical authentication module. Which combination of practices is most appropriate?

a) Auto-accept mode with no test suite — trust Claude to get it right
b) Plan Mode to review the approach, then Default mode during execution with a test suite as success criteria
c) Auto-accept mode with a test suite — speed is the priority
d) Plan Mode for the entire session including execution

---

## Block 4 — Explore → Plan → Code → Commit Workflow

**Q18. Multiple choice**

Why is Plan Mode recommended during the Explore phase?

a) Because it is faster than the default mode
b) Because Claude cannot edit files in Plan Mode — only read and analyze — eliminating the risk of unintended changes
c) Because Plan Mode uses less context than other modes
d) Because Plan Mode is mandatory for projects with more than 10 files

---

**Q19. Multiple choice**

What is the best moment to correct the direction of an implementation?

a) After the commit, during code review
b) During the Code phase, when errors appear
c) During the Plan phase, before any code is written
d) After deployment, based on user feedback

---

**Q20. True or false**

A code review subagent should have permission to edit files during the review in order to fix the issues it finds.

---

**Q21. Multiple choice**

What does the command claude --from-pr do?

a) Creates a new PR from an existing branch
b) Resumes a Claude Code session linked to a specific PR
c) Automatically merges a PR
d) Lists the commits associated with a PR

---

**Q22. Short answer**

Why is it recommended to use a subagent for code review instead of asking the main agent to review its own work?

---

**Q23. Multiple choice** ⭐

A team uses Claude Code to implement a new payment integration. After the implementation, the main agent reports all tests pass. What additional step should be taken before merging?

a) Run /compact and ask Claude to review the code again in the same session
b) Deploy to staging and let users validate the integration
c) Run a read-only subagent reviewer with fresh context to get an unbiased review
d) Ask a different Claude model to review the same code

---

## Block 5 — CLAUDE.md

**Q24. Multiple choice**

What does CLAUDE.md solve that the context window alone does not?

a) Allows Claude Code to execute commands faster
b) Provides persistent context across sessions without repeating information each time
c) Increases the size of the available context window
d) Allows Claude Code to access the internet without additional configuration

---

**Q25. Matching**

Match each CLAUDE.md level to its correct scope:

A. Project (repository root) — 1. Personal — applies to all projects for that user
B. User (configuration folder) — 2. Shared with the entire team via version control

---

**Q26. True or false**

Creating a complete and detailed CLAUDE.md before starting to use Claude Code on a project is the recommended approach.

---

**Q27. Multiple choice**

Which of the following has the MOST value in a CLAUDE.md?

a) "Write clean and well-documented code"
b) "Follow security best practices"
c) "Always use server actions instead of API routes in this project"
d) "Prefer simple code over complex code"

---

**Q28. Multiple choice** ⭐

A developer notices they keep correcting Claude on the same pattern — always using a specific state management approach. What is the most efficient long-term solution?

a) Include the correction in every new prompt at the start of each session
b) Ask Claude to save the rule to CLAUDE.md during the session so it persists automatically
c) Create a new subagent specifically for state management tasks
d) Switch to a different model that better understands the pattern

---

## Block 6 — Subagents, Skills, and MCP

**Q29. Multiple choice**

What is the main advantage of using a subagent for codebase exploration?

a) Subagents are faster than the main agent
b) Subagents operate in isolated context — the exploration process does not pollute the main session context
c) Subagents have access to more tools than the main agent
d) Subagents can edit files without requesting permission

---

**Q30. Multiple choice**

What is the difference between Skills and MCP servers in terms of context consumption?

a) Skills consume more context because they load more tools
b) There is no difference — both load the same volume of data into context
c) MCP servers load all tool definitions by default. Skills load only name and description — full content is loaded on demand
d) MCP does not consume context because it operates externally to Claude Code

---

**Q31. True or false**

MCP servers consume context space even when they are not being actively used.

---

**Q32. Short answer**

A team is setting up Claude Code for a project with Linear, GitHub, and AWS integrations. How do you ensure all team members get the same MCP servers automatically?

---

**Q33. Multiple choice** ⭐

A developer has 8 MCP servers configured. During a session focused on frontend work, they notice context is being consumed faster than usual. What is the most effective immediate action?

a) Run /clear to start a fresh session with all servers still active
b) Disable MCP servers unrelated to the current frontend task using /mcp
c) Switch to Plan Mode to reduce context consumption
d) Ask Claude to ignore tool definitions it is not using

---

## Block 7 — Hooks

**Q34. Multiple choice**

What is the fundamental difference between an instruction in CLAUDE.md and a hook?

a) Hooks are easier to configure than instructions in CLAUDE.md
b) Instructions in CLAUDE.md are deterministic. Hooks are suggestive
c) Hooks always execute — they are deterministic. Instructions in CLAUDE.md can be ignored by Claude depending on context
d) There is no practical difference — both produce the same result

---

**Q35. Matching**

Match each hook event to its correct execution moment:

A. PreToolUse — 1. When Claude finishes responding
B. PostToolUse — 2. Before a tool call
C. Stop — 3. After a tool call completes

---

**Q36. Multiple choice**

A PreToolUse hook returns exit code 2. What happens?

a) Claude Code ends the session
b) The action is blocked and the stderr is sent to Claude as feedback
c) The action proceeds normally with a warning
d) Claude Code asks the user for confirmation before proceeding

---

**Q37. Short answer**

List two use cases where a hook is more appropriate than an instruction in CLAUDE.md.

---

**Q38. Multiple choice** ⭐

A team wants to enforce that Claude Code never commits directly to the main branch. Which is the correct implementation?

a) Add a rule to CLAUDE.md: "never commit directly to main"
b) Configure a PreToolUse hook that intercepts Bash commands containing "git commit" and checks the current branch — blocking with exit code 2 if on main
c) Configure a PostToolUse hook that reverts commits made to main after they happen
d) Ask Claude at the start of every session not to commit to main

---

**Q39. Multiple choice** ⭐

A developer wants all team members to automatically have the same hooks applied when working on a project. What is the correct approach?

a) Share the hooks configuration via email and ask each developer to apply it manually
b) Version the .claude/settings.json file in the repository — all team members get the hooks automatically when they clone or pull
c) Configure hooks at the user level so they apply across all projects
d) Create a CLAUDE.md rule that instructs Claude to apply the same hooks in every session

---

---

# Answer Key

**Q1 — b)**
Claude Code has direct access to the file system, terminal, and codebase. Claude.ai operates only with text — without access to the user's environment. This difference defines what each can do.

**Q2 — False**
The agentic loop continues until the result meets the objective of the prompt. Claude evaluates the result after each action and decides whether to repeat the loop or finish. The user can interrupt or redirect at any point.

**Q3 — c)**
The agentic loop is: gather context → take action → verify result → repeat if necessary. It is a continuous cycle, not a single question-and-answer exchange.

**Q4 — c)**
Claude Code does not automatically deploy to production without additional configuration. Reading and editing files, executing commands, and searching the web are native capabilities. Deployment requires specific integration.

**Q5 — d)**
The agentic loop is designed to be interruptible. The user can add context, redirect, or stop Claude at any point without breaking the process. This is a core design principle — not a limitation. Human oversight is expected and encouraged throughout the loop, not just at the end.

**Q6**
Claude Code can misinterpret intent, introduce bugs, or over-engineer solutions. Knowing this defines the correct posture: maintain active supervision, especially during critical phases. Using Plan Mode before executing and subagents for review are ways to mitigate these risks.

**Q7 — b)**
When the context window is exhausted, Claude Code automatically compacts — summarizing important information and removing unnecessary tool results. This process can lose details, which is why proactive management with /compact is recommended.

**Q8 — Correct associations:**
A. /compact → 2. Compacts the context while retaining memory of previous work
B. /clear → 3. Removes all context — completely new session
C. /context → 1. Displays the current context state with a visual breakdown

**Q9 — b)**
When Claude starts ignoring earlier instructions, the context is overloaded. /compact frees up space while retaining work memory. /clear is more appropriate when the current feature is independent of what was done before.

**Q10 — False**
Vague prompts force Claude to explore the code on its own to infer intent — which consumes far more context than the additional instructions that would have been needed in a specific prompt.

**Q11 — b)**
If MCP tool definitions exceed 10% of the context window, Claude Code automatically switches to on-demand tool search mode. The most effective proactive action is to disable MCP servers not needed for the current task using /mcp.

**Q12**
Any two of the following: be specific in prompts to avoid unnecessary exploration, disable MCP servers unrelated to the current project, use subagents for exploration tasks, use Skills instead of MCP when possible, run /compact before reaching the limit.

**Q13 — c)**
In Auto-accept mode, file edits are approved automatically. Terminal commands still require explicit user approval.

**Q14 — c)**
Plan Mode restricts Claude to read-only tools — Claude analyzes and plans without executing any action. It is the ideal mode for reviewing complex implementations before any code is written.

**Q15 — False**
Unrestricted permission for commands means an error can happen before it is detected. The permission level should be calibrated according to the risk of the task — not maximized by default.

**Q16**
Plan Mode is a technical restriction — Claude physically cannot edit files in this mode. Asking Claude to "plan before executing" is an instruction that Claude may or may not follow. Plan Mode guarantees the behavior. The instruction only suggests it.

**Q17 — b)**
For a critical module, the safest approach is Plan Mode to review the strategy before any changes, then Default mode during execution with explicit success criteria defined through a test suite. This combines safety with control.

**Q18 — b)**
Plan Mode restricts Claude to read-only tools. This eliminates the risk of unintended changes during the exploration and planning phase.

**Q19 — c)**
The Plan phase is the best moment to correct direction because no code has been written yet. Corrections during or after the Code phase are more costly — they require refactoring or reverting changes.

**Q20 — False**
A code review subagent must be configured with read-only tools. A reviewer that can edit files is not reviewing — it is co-developing, which eliminates the benefit of clean, unbiased context.

**Q21 — b)**
claude --from-pr resumes the Claude Code session linked to the specified PR. Useful for resuming work on PRs with review comments or failing builds.

**Q22**
The main agent carries the bias of all decisions made during the development session. It tends to defend the choices it made. A subagent reviewer starts without that bias — it sees the code as someone external to the implementation, which changes what it detects.

**Q23 — c)**
A read-only subagent reviewer with fresh context provides an unbiased second opinion. The main agent's confirmation that tests pass does not eliminate the bias accumulated during the session. A fresh context catches issues the main agent might rationalize away.

**Q24 — b)**
CLAUDE.md provides persistent context across sessions. Without it, Claude starts each session from scratch — re-exploring the project, relearning conventions, potentially making incorrect assumptions.

**Q25 — Correct associations:**
A. Project → 2. Shared with the entire team via version control
B. User → 1. Personal — applies to all projects for that user

**Q26 — False**
The recommended approach is to start without CLAUDE.md and build it from real corrections. This produces a focused and useful file. A CLAUDE.md created from scratch tends to be too generic to make a meaningful difference.

**Q27 — c)**
Project-specific information — that Claude could not infer on its own — is what makes CLAUDE.md valuable. "Always use server actions instead of API routes" is a specific architectural decision. The other options are too generic to meaningfully influence Claude's behavior.

**Q28 — b)**
Asking Claude to save the rule to CLAUDE.md during the session is the most efficient long-term solution. The correction persists automatically across future sessions without requiring the user to repeat it. This is exactly the use case CLAUDE.md is designed for.

**Q29 — b)**
Subagents operate in isolated context. The entire exploration process — file reads, tool calls, intermediate results — happens in the subagent's context window. The main agent receives only the final summary.

**Q30 — c)**
MCP servers load all tool definitions into context by default, even when not in use. Skills load only name and description — the full content is loaded only when Claude determines the Skill is needed.

**Q31 — True**
MCP servers add tool definitions to context permanently while active. In projects with many servers, this overhead can consume a significant fraction of the context window before any real work begins.

**Q32**
Use Project scope with a versioned .mcp.json file in the repository. Any team member who clones the repository will have the same MCP servers configured automatically.

**Q33 — b)**
Disabling MCP servers unrelated to the current task using /mcp is the most targeted and effective action. Running /clear would lose all session context. Switching to Plan Mode does not reduce MCP overhead. Claude cannot selectively ignore tool definitions on its own.

**Q34 — c)**
Hooks are deterministic — they always execute on the configured event, regardless of what Claude decides. Instructions in CLAUDE.md are suggestive — Claude may or may not follow them depending on context.

**Q35 — Correct associations:**
A. PreToolUse → 2. Before a tool call
B. PostToolUse → 3. After a tool call completes
C. Stop → 1. When Claude finishes responding

**Q36 — b)**
Exit code 2 blocks the action and sends the stderr content to Claude as feedback. Claude uses this message to understand why it was blocked and adjust its behavior accordingly.

**Q37**
Any two of the following: auto-formatting after file edits, blocking dangerous commands like rm -rf or commits to main, audit logging of all executed commands for compliance, notifications when Claude finishes a long task.

**Q38 — b)**
A PreToolUse hook that intercepts Bash commands and checks the current branch is the only approach that guarantees the behavior every time. A CLAUDE.md rule is suggestive and can be ignored. A PostToolUse hook that reverts commits acts too late. Asking Claude at the start of each session is not reliable.

**Q39 — b)**
Versioning .claude/settings.json in the repository is the correct approach. All team members get the same hooks automatically when they clone or pull — no manual configuration required. User-level hooks apply across all projects and are not project-specific. CLAUDE.md rules are suggestive, not deterministic.