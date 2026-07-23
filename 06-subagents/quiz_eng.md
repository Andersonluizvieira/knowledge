Status do 06-subagents:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ✅
quiz_eng.md ⬜ Próximo

---

06-subagents/quiz_eng.md

# quiz_eng.md — Introduction to Subagents

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Subagents Fundamentals

**Q1. Multiple choice**

What is a subagent in Claude Code?

a) A different Claude model that runs in parallel with the main model
b) A specialized assistant that runs in its own isolated context window, executes a task, and returns only a summary to the main thread
c) A skill with expanded permissions that can modify files
d) A hook that fires automatically when the main context is full

---

**Q2. Multiple choice**

What happens to the subagent's context when it finishes?

a) It is saved in .claude/agents/ for future reference
b) It is merged into the main thread's context
c) It is discarded — only the summary returns to the main thread
d) It is compacted and stored for the next session

---

**Q3. True or false**

Subagents are primarily useful because they have more specialized knowledge than the main Claude Code thread.

---

**Q4. Multiple choice**

What two inputs does a subagent receive when it is launched?

a) The full conversation history and a list of project files
b) A system prompt from the configuration file and a task description written by the parent agent
c) The project CLAUDE.md and the user's original prompt
d) A list of available tools and the compacted context of the current session

---

**Q5. Multiple choice** ⭐

A developer is working on a long Claude Code session investigating a bug. They need to understand how the payment processing module works before implementing a fix. Which approach is most appropriate?

a) Ask the main thread to read all payment-related files and explain the module
b) Delegate the investigation to an Explore subagent — it will read the files in its own context and return only the relevant summary, keeping the main thread clean for the fix
c) Create a new Claude Code session dedicated to understanding the payment module
d) Use /compact before investigating so the main thread has more space

---

**Q6. Short answer**

What is the main tradeoff when using subagents instead of keeping work in the main thread?

---

## Block 2 — Built-in and Custom Subagents

**Q7. Multiple choice**

Which built-in subagent is most appropriate for quickly investigating how authentication works in an unfamiliar codebase?

a) General purpose
b) Plan
c) Explore
d) There is no built-in subagent for this — a custom one is required

---

**Q8. Multiple choice**

Where does the configuration file for a project-level custom subagent live?

a) ~/.claude/agents/
b) .claude/skills/
c) .claude/agents/
d) .claude/settings/

---

**Q9. True or false**

When creating a subagent via /agents, you can let Claude generate the name, description, and system prompt based on a description of what you want the subagent to do.

---

**Q10. Multiple choice**

Which frontmatter field controls when Claude automatically decides to launch a subagent?

a) name
b) tools
c) model
d) description

---

**Q11. Multiple choice**

A developer wants the code review subagent to be suggested automatically after major code changes. Which modification to the description achieves this?

a) Adding "automatic: true" to the frontmatter
b) Adding "proactively" to the description: "Proactively suggest running this agent after major code changes"
c) Moving the subagent from project-level to user-level
d) Adding a PostToolUse hook that launches the subagent after file edits

---

**Q12. Multiple choice** ⭐

A team wants a subagent that reviews database migrations before they are applied. The subagent should be available to all team members automatically when they clone the repository. Where should the subagent configuration file be placed?

a) ~/.claude/agents/ on each developer's machine
b) .claude/agents/ in the repository root, committed to Git
c) .claude/skills/ in the repository root
d) The managed enterprise settings directory

---

## Block 3 — Descriptions and Input Prompts

**Q13. Multiple choice**

Besides controlling when the subagent is activated, what is the second role of the description?

a) Defines the Claude model the subagent uses
b) Shapes the input prompt that the parent agent writes for the subagent when launching it
c) Determines which tools the subagent can access
d) Specifies the output format the subagent must follow

---

**Q14. Multiple choice**

A subagent description says: "You must tell the agent precisely which files you want it to review." What is the effect of this instruction?

a) Restricts the subagent to only the files mentioned by the user
b) Makes the parent agent write a more specific input prompt, listing the actual files to review
c) Adds a confirmation step before the subagent starts
d) Has no effect — the description is only used for triggering, not for shaping input

---

**Q15. True or false**

A subagent description can include example conversations to help Claude understand when to delegate work to that subagent.

---

**Q16. Multiple choice** ⭐

A developer has a code review subagent with the description: "Reviews code for quality and security." The subagent is being launched but producing vague reviews that don't focus on the right files. What is the most effective fix?

a) Change the model from sonnet to opus for better analysis
b) Update the description to include: "You must tell the agent precisely which files were modified and what type of changes were made"
c) Add more detailed instructions to the system prompt about what to look for
d) Restrict the tools to Read and Grep so the subagent focuses on reading

---

**Q17. Short answer**

Why is the subagent description more important than it appears at first?

---

## Block 4 — Output Format and Obstacle Reporting

**Q18. Multiple choice**

What is the main benefit of defining a structured output format in the subagent's system prompt?

a) Allows the subagent to use additional tools not listed in the frontmatter
b) Creates natural stopping points and prevents runs that go too long — the subagent knows it is done when every section is filled
c) Increases subagent execution speed
d) Allows the subagent to communicate directly with other subagents

---

**Q19. True or false**

A subagent without a defined output format always finishes when it completes the main task, regardless of how much context it has accumulated.

---

**Q20. Multiple choice**

Why is including an "Obstacles Encountered" section in the subagent's output format important?

a) It is required by Anthropic for all production subagents
b) It ensures that workarounds, special configurations, and problems discovered by the subagent appear in the summary — preventing the main thread from rediscovering the same issues
c) It allows the subagent to request additional tools during execution
d) It is only needed for subagents that modify files

---

**Q21. Multiple choice**

A research subagent discovers that a command requires a special flag to work correctly but does not include this in its summary. What happens?

a) Claude Code automatically documents this in CLAUDE.md
b) The main thread will rediscover the same problem on its own, wasting time and tokens
c) The next launched subagent automatically receives this information
d) The PostToolUse hook captures and saves this information

---

**Q22. Multiple choice** ⭐

A developer is designing the output format for a security audit subagent. The subagent needs to report vulnerabilities, but also needs to surface any environment issues it encountered while scanning. Which output format structure is most complete?

a) 1. Vulnerabilities Found 2. Risk Assessment 3. Recommendations
b) 1. Summary 2. Critical Vulnerabilities 3. Medium Vulnerabilities 4. Low Vulnerabilities 5. Recommendations
c) 1. Summary 2. Critical Vulnerabilities 3. Medium Vulnerabilities 4. Low Vulnerabilities 5. Recommendations 6. Obstacles Encountered
d) 1. Files Scanned 2. Vulnerabilities Found 3. Fix Suggestions

---

## Block 5 — Tool Access

**Q23. Matching**

Match each subagent type to its correct tool set:

A. Research / read-only — 1. Bash, Edit, Glob, Grep, Read, Write
B. Code reviewer — 2. Glob, Grep, Read
C. Styling / code modification — 3. Bash, Glob, Grep, Read

---

**Q24. True or false**

Giving a subagent access to all tools by default is a recommended practice — the subagent will only use what it needs.

---

**Q25. Multiple choice**

Why does a code reviewer subagent need Bash access?

a) To compile the code and check for build errors
b) To run git diff and see recent changes
c) To execute tests and verify they pass
d) To install dependencies needed for the review

---

**Q26. Multiple choice** ⭐

A team is creating a documentation generator subagent. Its job is to read source files and generate markdown documentation — it should never modify existing files. Which tool configuration is most appropriate?

a) tools: Bash, Glob, Grep, Read, Write
b) tools: Glob, Grep, Read, Write
c) tools: Glob, Grep, Read
d) tools: Bash, Edit, Glob, Grep, Read, Write

---

## Block 6 — When to Use and When Not to Use

**Q27. Multiple choice**

What is the central decision rule for using a subagent?

a) Use a subagent when the task takes more than 5 minutes to complete
b) Use a subagent when the intermediate work does NOT matter to the main thread — you only need the final result
c) Use a subagent whenever the main context is above 50% usage
d) Use a subagent when the task involves more than 3 different files

---

**Q28. Multiple choice**

Why does code review work better with a subagent than with the main thread?

a) The subagent has access to a more advanced model for code analysis
b) The subagent sees the code in a separate context — without the history of how it was built — applying review criteria with a more impartial perspective
c) The subagent can modify the code directly during the review
d) The subagent has access to security vulnerability databases

---

**Q29. True or false**

A subagent described as "you are a Python expert" has significantly greater capabilities than the main thread for Python tasks.

---

**Q30. Multiple choice**

Why do sequential subagent pipelines frequently fail?

a) Claude Code has a limit of 3 subagents per session
b) Each subagent in sequence has access to fewer tools than the previous one
c) When each step depends on discoveries from the previous step, critical information is lost in the handoffs between subagents
d) Sequential subagents consume twice the tokens per step

---

**Q31. Multiple choice**

Why is using a subagent as a test runner an anti-pattern?

a) Subagents do not have Bash access to run tests
b) When tests fail, you need the full output to diagnose issues — a subagent that returns "tests failed" hides the information you need
c) Tests run more slowly inside subagents
d) Subagents cannot access test files

---

**Q32. Multiple choice** ⭐

A developer is building a feature that requires: (1) understanding how the existing payment module works, (2) implementing the new payment method, and (3) running tests to verify the implementation. Which approach is most appropriate?

a) Use three sequential subagents — one for each step
b) Use an Explore subagent for step 1, implement in the main thread for step 2, and run tests in the main thread for step 3
c) Use an Explore subagent for step 1, a coding subagent for step 2, and a test runner subagent for step 3
d) Keep everything in the main thread — subagents are not appropriate for implementation tasks

---

**Q33. Short answer**

Describe a scenario where using a subagent clearly helps and a scenario where it clearly hurts. Explain the reasoning for each.

---

## Block 7 — Advanced Use Cases

**Q34. Multiple choice**

Why does a copywriting subagent with a custom system prompt produce better results than asking the main thread?

a) The subagent has access to a marketing copy database
b) Claude Code's default system prompt is optimized for concise technical code — a custom system prompt for copywriting removes those instructions and replaces them with focus on tone, audience, and style
c) The copywriting subagent automatically uses the Opus model
d) The main thread cannot generate marketing text due to safety restrictions

---

**Q35. Multiple choice**

A styling subagent is configured to read design system files at the start of every session. What is the advantage of this approach?

a) Reduces the number of tool calls needed during execution
b) The subagent already has access to tokens, variables, and design system patterns before any task — without needing explicit instruction on each request
c) Allows the subagent to automatically modify design system files
d) Increases semantic matching speed with related skills

---

**Q36. Short answer**

What is the difference between a project-level and a user-level subagent? When should you use each?

---

**Q37. Multiple choice** ⭐

A team has built the following subagent setup: (1) a research subagent that explores the codebase, (2) a coding subagent that implements changes, and (3) a review subagent that checks the implementation. They notice the review subagent consistently misses issues that the coding subagent introduced. What is the most likely cause?

a) The review subagent is using the wrong model
b) The review subagent's tools are too restricted
c) The coding subagent's output summary is not detailed enough for the review subagent to know which files were modified and what changed
d) Subagents cannot review code written by other subagents

---

---

# Answer Key

**Q1 — b)**
A subagent is a specialized assistant that runs in its own isolated context window. It executes a task independently and returns only a summary to the main thread. All intermediate work stays isolated and is discarded when the subagent finishes.

**Q2 — c)**
When a subagent finishes, the entire conversation is discarded. Only the summary returns to the main thread. This is intentional — it is what keeps the main context clean.

**Q3 — False**
Subagents do not have more specialized knowledge than the main thread. Claude already has the knowledge. The value of subagents is context isolation — not specialization. Creating subagents based on "expertise" without considering context isolation is the most common anti-pattern.

**Q4 — b)**
The subagent receives a system prompt from the configuration file (which defines its role and behavior) and a task description written by the parent agent based on what you asked for.

**Q5 — b)**
Delegating the investigation to an Explore subagent is the most appropriate approach. The main thread needs to know how the payment module works, but does not need to see every file read along the way. The subagent does the exploration in its own context and returns only the relevant summary — keeping the main thread clean for the implementation work.

**Q6**
The main tradeoff is loss of visibility. When a subagent finishes, the entire conversation is discarded — you cannot see the files read, the searches made, or the paths explored. You gain a clean main context, but lose the ability to understand how the subagent reached its conclusions.

**Q7 — c)**
The Explore subagent is optimized for fast searching and codebase navigation — exactly the use case for investigating how authentication works in unfamiliar code.

**Q8 — c)**
Project-level subagents live in .claude/agents/ inside the repository. User-level subagents live in ~/.claude/agents/ and are available across all projects.

**Q9 — True**
When creating a subagent via /agents and selecting Create new agent, you can describe what you want the subagent to do and Claude generates the name, description, and system prompt automatically.

**Q10 — d)**
The description is the field that controls when Claude automatically decides to launch a subagent. The names and descriptions of all available subagents are included in the parent agent's system prompt — that is how it decides which subagent to use and when.

**Q11 — b)**
Adding "proactively" to the description makes Claude suggest the subagent more frequently. "Proactively suggest running this agent after major code changes" is specific enough to be useful without being intrusive.

**Q12 — b)**
Placing the configuration file in .claude/agents/ in the repository root and committing it to Git is the correct approach. Anyone who clones the repository gets the subagent automatically — no manual installation needed. User-level placement would require each developer to set it up manually.

**Q13 — b)**
The description shapes the input prompt that the parent agent writes for the subagent when launching it. The description does not just control when the subagent runs — it influences what the subagent receives as its initial instruction.

**Q14 — b)**
Including "You must tell the agent precisely which files you want it to review" in the description makes the parent agent write a more specific input prompt, listing the actual files to review. This significantly improves the quality of the subagent's work.

**Q15 — True**
The description can include example conversations to help Claude understand specific scenarios where the subagent should be used. Concrete examples improve matching precision.

**Q16 — b)**
The vague reviews are caused by the parent agent writing a vague input prompt — because the description does not tell it to be specific. Updating the description to include "You must tell the agent precisely which files were modified and what type of changes were made" will cause the parent agent to write a much more specific input prompt, leading to more focused reviews.

**Q17**
The description does two jobs: it controls when the subagent is activated (trigger) and it shapes the input prompt that the parent agent writes for the subagent (input quality). Improving the description is not just about when the subagent runs — it is about the quality of the instructions it receives, which directly affects the quality of the result.

**Q18 — b)**
A structured output format creates natural stopping points — the subagent knows it is done when every section is filled. Without a defined format, subagents tend to keep researching indefinitely without knowing when they are ready to stop.

**Q19 — False**
Without a defined output format, subagents tend to continue beyond what is necessary — without a clear criterion for when they are done. The output format is what creates that criterion.

**Q20 — b)**
The "Obstacles Encountered" section ensures that workarounds, special configurations, and problems discovered by the subagent appear in the summary. Without it, the main thread will rediscover the same problems on its own, wasting time and tokens.

**Q21 — b)**
If the subagent does not include the information about the special flag in its summary, the main thread will rediscover the same problem on its own. This is exactly the type of information the "Obstacles Encountered" section should capture.

**Q22 — c)**
Option c is the most complete — it includes all severity levels of vulnerabilities, recommendations, and critically, an "Obstacles Encountered" section that surfaces any environment issues encountered during scanning. The other options are missing either severity granularity or obstacle reporting.

**Q23 — Correct associations:**
A. Research / read-only → 2. Glob, Grep, Read
B. Code reviewer → 3. Bash, Glob, Grep, Read
C. Styling / code modification → 1. Bash, Edit, Glob, Grep, Read, Write

**Q24 — False**
Giving a subagent access to all tools by default eliminates two important benefits: prevention of unintended side effects and clarity of role. A research subagent with Edit and Write access can accidentally modify files. Defining tools carefully is what makes the subagent's role predictable.

**Q25 — b)**
The code reviewer needs Bash to run git diff and see recent changes. Without it, it cannot identify which files were modified to review.

**Q26 — c)**
tools: Glob, Grep, Read is the most appropriate configuration. The subagent needs to find and read source files (Glob, Grep, Read) but should never write files — Write access is explicitly excluded. Bash is not needed since the subagent only reads and generates documentation.

**Q27 — b)**
The central decision rule is: does the intermediate work matter to the main thread? If no — you only need the final result — delegate to a subagent. If yes — you need to see and react to what is happening — keep it in the main thread.

**Q28 — b)**
The subagent sees the code in a separate context — without the history of how it was built. The main thread participated in the implementation decisions and tends to defend the choices it made. The reviewer subagent applies review criteria with a more impartial perspective.

**Q29 — False**
Subagents that claim expertise add no real capability. Claude already has Python knowledge — or knowledge of any other technology. An "expert Python" subagent cannot do anything the main thread cannot do directly.

**Q30 — c)**
Sequential pipelines fail when each step depends on discoveries from the previous step. Critical information is lost in the handoffs between subagents. Bug fixing is the classic example — what the second subagent needs to do depends on what the first discovered, and that information does not survive the transfer.

**Q31 — b)**
When tests fail, you need the full output to diagnose the problem. A subagent that returns "tests failed" hides exactly the information you need, forcing you to create additional debug scripts to get details that would have been visible in direct output.

**Q32 — b)**
Using an Explore subagent for understanding the payment module (step 1) keeps the main thread clean. Implementing in the main thread (step 2) is correct because implementation requires reacting to discoveries in real time. Running tests in the main thread (step 3) is correct because you need the full test output to diagnose any failures — a test runner subagent would hide that information.

**Q33**
Scenario that helps: investigating where JWT validation happens in an unfamiliar codebase. The main thread needs the answer, not a replay of the 15 files read along the way. The Explore subagent does the exploration in its own context and returns only the relevant location — main context stays clean for the implementation work.

Scenario that hurts: a three-subagent pipeline to reproduce, debug, and fix a bug. Bug fixing is sequentially dependent by nature — what the second subagent needs to do depends on what the first discovered. That information is lost in the transfer, and the result is worse than keeping everything in the main thread.

**Q34 — b)**
Claude Code's default system prompt is optimized for concise technical code — which works against copywriting. A subagent with a system prompt focused on tone, audience, and style removes the coding instructions and replaces them with persuasive writing focus. It is not just about what you ask — it is about the base context in which the request is processed.

**Q35 — b)**
A subagent that reads design system files at the start of every session already has access to tokens, variables, and patterns before any task. This is more reliable than instructing Claude to read those files on each request — the subagent loads them automatically as part of its initialization.

**Q36**
Project-level subagents live in .claude/agents/ in the repository and are available only in the current project. They are shared with the team via Git — anyone who clones the repo gets them. Use for project-specific subagents: code reviewer with team standards, documentation generator with company format.

User-level subagents live in ~/.claude/agents/ and are available across all projects on the machine. Use for personal subagents you want in any project: your preferred commit message style, your PR description format, your personal review checklist.

**Q37 — c)**
The most likely cause is that the coding subagent's output summary is not detailed enough. The review subagent does not know which files were modified or what specifically changed — so it cannot focus its review effectively. The fix is to improve the coding subagent's output format to explicitly list modified files and describe the changes made, so the review subagent receives the specific context it needs.