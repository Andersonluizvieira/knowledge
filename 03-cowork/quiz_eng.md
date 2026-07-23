03-cowork/quiz_eng.md

# quiz_eng.md — Introduction to Claude Cowork

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Cowork Fundamentals

**Q1. Multiple choice**

What is the main difference between Chat and Cowork?

a) Chat is faster because it uses a smaller model
b) Chat is turn-by-turn. Cowork is a working session where Claude plans, executes, and delivers a concrete result
c) Cowork only works with Microsoft 365 files
d) Chat does not have access to external tools

---

**Q2. Multiple choice**

Which of the three modes is correct for a developer who wants to build software inside a repository?

a) Chat
b) Cowork
c) Code
d) Any of the three — they are equivalent

---

**Q3. True or false**

Cowork can be used on the free Claude plan.

---

**Q4. Multiple choice**

What are the three patterns of work that indicate a task is a good candidate for Cowork?

a) Fast, simple, and text-based
b) Multi-step, file-based, and multi-tool
c) Creative, exploratory, and conversational
d) Automated, scheduled, and unsupervised

---

**Q5. Multiple choice** ⭐

A knowledge worker needs to produce a competitive analysis memo. The inputs are analyst call PDFs, last quarter's memo, and recent Slack threads from the strategy team. Which mode is most appropriate?

a) Chat — because the output is a document
b) Code — because it involves processing multiple files
c) Cowork — because the task is multi-step, file-based, and spans multiple tools
d) Chat with file uploads — because Claude can read PDFs in Chat

---

**Q6. Short answer**

What is the practical difference between using Chat and using Cowork to produce a document?

---

## Block 2 — Setup and Configuration

**Q7. Multiple choice**

Why is the choice of working folder the most important setup decision in Cowork?

a) Because Claude can only read .docx and .xlsx files
b) Because the folder defines the boundary of what Claude can read, write, and delete
c) Because Claude needs a folder to store its conversation history
d) Because larger folders increase processing speed

---

**Q8. True or false**

Claude can log into tools and portals on your behalf when Claude in Chrome is active.

---

**Q9. Multiple choice**

What is the correct behavior of Ask before acting mode?

a) Claude executes all actions without pausing
b) Claude pauses and requests approval before each action that touches the outside world — sending, posting, sharing
c) Claude requests approval before reading any file
d) Claude never executes commands — it only suggests

---

**Q10. Multiple choice**

In which situation does Claude always ask for confirmation, regardless of the permission mode configured?

a) Before reading a PDF file
b) Before accessing a connector
c) Before permanently deleting a file
d) Before creating a new document

---

**Q11. Multiple choice** ⭐

A user is setting up Cowork for the first time and wants to give Claude access to all their work files for maximum flexibility. What is the most appropriate recommendation?

a) Point Claude at the Documents folder — it can filter what it needs
b) Create a dedicated folder for each task or project and point Claude there
c) Use cloud storage connectors instead of local folders for better security
d) Grant access to the entire home directory and use permission modes to control actions

---

**Q12. Short answer**

List two best practices for choosing and configuring the working folder in Cowork.

---

## Block 3 — Prompts and Task Execution

**Q13. Multiple choice**

What are the three elements of a good Cowork prompt?

a) Tone, style, and length
b) Deliverable, inputs, and nuances
c) Model, temperature, and context
d) Question, expected answer, and format

---

**Q14. True or false**

In Cowork, the best strategy is to start with a short prompt and iterate with follow-ups, just like in Chat.

---

**Q15. Multiple choice**

What is the purpose of the clarifying questions Claude asks before starting a task?

a) To test whether the user understood the prompt
b) To close context gaps before Claude begins — preventing errors during execution
c) To confirm connector access permissions
d) To choose which model will be used for the task

---

**Q16. Multiple choice**

A user notices Claude is using the wrong data source in the middle of a task. What is the recommended action?

a) Wait for Claude to finish and ask it to redo from scratch
b) Cancel the task, completely rewrite the prompt, and restart
c) Use Queue to redirect Claude while the task is still running
d) Accept the result and fix it manually afterward

---

**Q17. Multiple choice** ⭐

A user submits a Cowork task and Claude asks: "I see two versions of the memo — Q2-board-memo.docx and Q2-board-memo-FINAL.docx. Which should I use as the format reference?" The user replies: "Either one is fine — they're close enough." What is the risk of this response?

a) No risk — Claude will pick the most recent file automatically
b) Claude may use the wrong version as the format reference, producing output that does not match the expected standard
c) Claude will ask the same question again until a specific answer is given
d) The task will fail because Claude requires an exact file name

---

**Q18. Short answer**

How should you review a deliverable produced by Cowork? List three things to verify.

---

## Block 4 — The Four Building Blocks

**Q19. Matching**

Match each building block to what it teaches Claude:

A. Global instructions — 1. The context of a specific stream of work
B. Projects — 2. How a specific process should be executed
C. Skills — 3. Who you are and how you work
D. Plugins — 4. The expertise of your role or field

---

**Q20. True or false**

Global instructions apply only to tasks inside a specific project.

---

**Q21. Multiple choice**

What is the difference between a skill and a plugin?

a) A skill is for personal use. A plugin is for enterprise use
b) A skill is a playbook for a specific process. A plugin bundles multiple skills around a job or function
c) Skills are created by Anthropic. Plugins are created by users
d) There is no practical difference — they are different names for the same concept

---

**Q22. Multiple choice**

What is the recommended progression for building and sharing workflows in Cowork?

a) Plugin → Skill → Global instructions
b) Global instructions → Projects → Skills → Plugins
c) Skills → Plugin → Global instructions → Projects
d) Any order — the building blocks are independent

---

**Q23. Multiple choice** ⭐

A team lead wants to give their team a consistent way to run weekly status reports in Cowork. What is the most appropriate approach?

a) Write a detailed global instruction that covers the status report process
b) Create a project for status reports and add instructions inside it
c) Build a skill for the status report process, validate it with evals, then bundle it into a team plugin
d) Ask each team member to write their own prompt for status reports

---

**Q24. Short answer**

Why is it recommended to start using Cowork without Skills and build them from real corrections?

---

## Block 5 — Skills

**Q25. Multiple choice**

What is the SKILL.md file inside a skill?

a) A code script that Claude executes automatically
b) The skill's runbook — describes what it does, when to use it, and how to execute it
c) A permissions configuration file
d) The history of previous skill executions

---

**Q26. True or false**

To create an effective skill, it is mandatory to include code scripts in addition to the SKILL.md file.

---

**Q27. Multiple choice**

How does Claude decide when to use an installed skill?

a) The user must always invoke the skill by name
b) Claude automatically identifies when a task matches an installed skill and loads it
c) Skills are loaded for all tasks regardless of relevance
d) The user manually configures which skills are activated for each task

---

**Q28. Multiple choice**

Which of the following has the MOST value as a reference inside a skill?

a) A generic description of what a good output should look like
b) Real examples of previous outputs that represent the expected standard
c) Links to external documentation about the process
d) A list of keywords Claude should use

---

**Q29. Multiple choice** ⭐

A user is building a skill for drafting client proposals. They have three strong examples of past proposals that were well received. What is the most effective way to use these examples in the skill?

a) Paste the full text of all three proposals into the SKILL.md file
b) Include the three proposals as reference files in the skill folder so Claude can learn what good output looks like
c) Summarize the key characteristics of the proposals in the SKILL.md file
d) Upload the proposals to a project and reference the project from the skill

---

## Block 6 — Plugins and Evals

**Q30. Multiple choice**

What are the two shapes of plugins?

a) Personal and enterprise
b) End-to-end process and function toolkit
c) Automatic and manual
d) Local and cloud

---

**Q31. True or false**

When installing a plugin from the Anthropic marketplace, the user can edit the skills inside the plugin to fit their team's needs.

---

**Q32. Multiple choice**

What is an eval in the context of Cowork skills?

a) A technical performance test that measures skill execution speed
b) A side-by-side comparison between output with the skill active and without it, evaluated in plain language
c) A certification process that Anthropic runs before publishing a skill
d) An automatic report generated by Cowork after each skill execution

---

**Q33. Multiple choice**

What is the correct criterion for considering a skill ready to share?

a) Perfect evals across all tested cases
b) Approval from an organization administrator
c) The cases that matter pass meaningfully better than the baseline
d) The skill has been used at least 10 times by its creator

---

**Q34. Multiple choice** ⭐

A team member runs a skill for the first time and gets an output that is clearly wrong. The skill creator says it always works for them. What is the most likely explanation?

a) The skill is broken and needs to be rebuilt from scratch
b) The team member used the wrong connector
c) The skill was not validated with evals — it works for the creator's specific inputs but fails on slightly different inputs or edge cases
d) The team member needs a higher permission level to use the skill correctly

---

**Q35. Short answer**

Why is sharing a skill with the team without running evals first a problem?

---

## Block 7 — Scheduled Tasks, Dispatch, and Extensions

**Q36. Multiple choice**

What happens if the computer is off at the time of a scheduled task?

a) The task is permanently cancelled
b) Claude executes the task on a remote server and saves the result when you return
c) Claude waits until the computer is on and executes as soon as possible, notifying the delay
d) The task is automatically rescheduled for the next available time

---

**Q37. True or false**

Dispatch allows you to start Cowork tasks from your phone even when your computer is off.

---

**Q38. Multiple choice**

For what type of tool is Claude in Chrome the recommended solution?

a) Tools with an official connector configured
b) Tools that have a public API available
c) Tools that live in the browser and have no connector — internal dashboards, portals with login
d) Microsoft 365 tools

---

**Q39. Multiple choice**

What is the correct heuristic for deciding between Cowork and Claude inside an M365 app?

a) Use Cowork for Word documents. Use M365 for Excel spreadsheets
b) Use Cowork when the work pulls from many sources and ends in a deliverable. Use M365 when you are refining a file that already exists
c) Use M365 for simple tasks. Use Cowork for complex tasks
d) There is no difference — choose whichever is more convenient

---

**Q40. Multiple choice** ⭐

A user wants to set up a Monday morning briefing that pulls from their calendar, recent email threads, and Slack channels, and saves a summary to their working folder. Which Cowork feature is most appropriate?

a) Dispatch — send the task from the phone every Monday morning
b) A scheduled task set to run every Monday morning automatically
c) A plugin with a briefing skill triggered manually each Monday
d) A project with global instructions that generate the briefing on demand

---

**Q41. Short answer**

Describe a real workflow that uses both Cowork and Claude in M365 in a complementary way.

---

## Block 8 — Safety and Sharing

**Q42. Multiple choice**

What is the highest-impact action for working safely in Cowork?

a) Always use Ask before acting mode
b) Use a dedicated working folder scoped to each task
c) Never connect more than two connectors simultaneously
d) Review the plan for every action before approving

---

**Q43. True or false**

Cowork is appropriate for regulated workflows that require a complete audit trail.

---

**Q44. Multiple choice**

A user writes the prompt: "Clean up the old files in the client folder and let the team know in Slack." What is the problem with this prompt from a safety perspective?

a) The prompt is too long
b) "Clean up" and "let the team know" are destructive and external action verbs without scope definition — Claude may interpret them in unintended ways
c) Slack is not a supported connector
d) Claude cannot access client folders

---

**Q45. Multiple choice**

How are plugins distributed in an Enterprise organization?

a) Each user installs manually from a shared link
b) An admin publishes to the organization's private marketplace and sets the installation level — available, default, required, or hidden
c) Plugins are automatically installed for everyone when created by any user
d) Plugins must be approved by Anthropic before being distributed internally

---

**Q46. Matching**

Match each plugin installation level to its correct behavior:

A. Available — 1. Installed and permanent — cannot be disabled
B. Installed by default — 2. Appears in the Directory — optional installation
C. Required — 3. Already installed — can be disabled
D. Hidden — 4. In the marketplace but not visible in the Directory

---

**Q47. Multiple choice** ⭐

A team has built a plugin for their monthly close process. The plugin includes skills for pulling actuals, building the variance table, and drafting the board memo. After three months, the variance table skill starts producing incorrect outputs because the finance team changed their spreadsheet structure. What is the correct response?

a) Rebuild the entire plugin from scratch
b) The named plugin owner updates the variance table skill, runs evals to validate, and publishes the update
c) Ask each team member to manually adjust the skill output after each run
d) Retire the plugin and return to manual processes until a fix is available

---

**Q48. Short answer**

List three best practices for keeping a shared plugin healthy over time.

---

---

# Answer Key

**Q1 — b)**
Chat is turn-by-turn — you ask, Claude responds, you ask again. Cowork is a working session where Claude receives a delegation, plans, executes multiple steps, and delivers a concrete result saved to your computer.

**Q2 — c)**
Code is the mode for work inside a repository — editing source files, running tests, making commits. Chat is for conversation and exploration. Cowork is for knowledge workers who work with documents, emails, and productivity tools.

**Q3 — False**
Cowork requires a paid plan — Pro, Max, Team, or Enterprise. On the free plan, the mode selector does not show Cowork.

**Q4 — b)**
The three patterns are: multi-step (several chained steps), file-based (inputs and outputs are concrete files), and multi-tool (spans multiple apps and systems). Tasks that match one or more of these patterns are good candidates for Cowork.

**Q5 — c)**
The task is multi-step (gather, compare, draft, format), file-based (inputs are PDFs and a memo, output is a memo), and multi-tool (spans analyst PDFs, last quarter's memo, and Slack). This is exactly the shape of work Cowork is designed for. Chat with file uploads could handle parts of it, but would require the user to stitch the steps together manually.

**Q6**
In Chat, Claude produces text in the conversation window — you copy, format, and save manually. In Cowork, Claude reads existing files in the working folder, produces the document in the correct format, and saves it back to the folder. The deliverable is the file, not the chat response.

**Q7 — b)**
The working folder is the perimeter of Claude's access — what it can read, edit, create, and delete. Choosing a broad folder is the equivalent of giving unrestricted access to your entire file system.

**Q8 — False**
Claude cannot log into tools on your behalf. You need to be authenticated on the site first — Claude operates within the browser session you already have open.

**Q9 — b)**
In Ask before acting mode, Claude pauses and requests approval before actions that affect the outside world — sending email, posting a message, sharing a file. Reading files and planning do not require approval.

**Q10 — c)**
Claude always asks for confirmation before permanently deleting files, regardless of the permission mode configured. This prompt cannot be skipped.

**Q11 — b)**
Creating a dedicated folder for each task or project is the recommended approach. It limits Claude's reach to what is actually needed for the task. Pointing Claude at a broad folder like Documents gives it access to files that are not relevant and should not be reachable.

**Q12**
Any two of the following: create a dedicated folder for the task instead of using a generic folder, include only the files the task needs, back up irreplaceable files before starting, test new workflows on copies of the data before pointing at production data.

**Q13 — b)**
The three elements are: deliverable (what should be produced — specific format and length), inputs (where the context is — folder, channel, date range, application), and nuances (what Claude could not infer on its own — audience, tone, specific constraints).

**Q14 — False**
In Chat, iterating with follow-ups works because the conversation is the product. In Cowork, the deliverable is the product — each correction round after Claude has already worked is more expensive than specifying it in the initial prompt. More work in the prompt means less back-and-forth afterward.

**Q15 — b)**
Clarifying questions close context gaps before Claude begins. In Cowork, Claude executes a sequence of steps autonomously — unresolved ambiguities before the start become errors in the middle of execution.

**Q16 — c)**
Using Queue to redirect Claude during execution is more efficient than waiting for it to finish and restarting. The cost of a mid-task redirect is lower than the cost of redoing a complete deliverable.

**Q17 — b)**
Vague answers to clarifying questions give Claude permission to make an arbitrary choice. If Claude uses the wrong version as the format reference, the output may not match the expected standard — and the user will only discover this after the task is complete. Specific answers to clarifying questions are where you recover control before Claude begins.

**Q18**
Three things to verify: whether the deliverable meets the actual objective of the prompt (Claude may produce something subtly different from what was asked), whether the facts are correct (ask Claude to identify the source documents and verify them yourself), and whether anything appears invented (dates, names, or quotes that cannot be traced to an input are warning signs).

**Q19 — Correct associations:**
A. Global instructions → 3. Who you are and how you work
B. Projects → 1. The context of a specific stream of work
C. Skills → 2. How a specific process should be executed
D. Plugins → 4. The expertise of your role or field

**Q20 — False**
Global instructions apply to all Cowork tasks — inside and outside of projects. They are the base context that calibrates every interaction to your role and preferences.

**Q21 — b)**
A skill is a playbook for a specific process. A plugin bundles multiple skills around a job or function — including the connectors and subagents they depend on.

**Q22 — b)**
The recommended progression is: Global instructions (base context) → Projects (stream of work context) → Skills (specific processes) → Plugins (bundled expertise to share). Each layer builds on the previous one.

**Q23 — c)**
Building a skill for the process, validating it with evals, and bundling it into a team plugin is the correct approach for consistent, repeatable team workflows. Global instructions are too broad for a specific process. A project alone does not encode the process steps. Asking each team member to write their own prompt produces inconsistent results.

**Q24**
Starting without a skill and observing where you repeatedly correct Claude produces a SKILL.md focused on what actually matters — not what you think should matter. Skills created from scratch tend to be too generic to make a real difference.

**Q25 — b)**
SKILL.md is the skill's runbook — it describes what the skill does, when it should be activated, and how to execute the process. It is the only mandatory component. The others (assets, references, scripts) are included based on the needs of the process.

**Q26 — False**
Scripts are optional. Many skills work well with just a SKILL.md. Scripts are included only when parts of the process need to run exactly the same way every time — calculations, formatting, structured comparisons.

**Q27 — b)**
Claude automatically identifies when a task matches an installed skill and loads it. The user can also invoke it explicitly by name when they want to ensure a specific skill is used.

**Q28 — b)**
Real examples of previous outputs are what teaches Claude what good means for that specific process. Generic descriptions do not have the same effect — Claude already tries to produce good outputs by default. What references add is the specific standard of your team.

**Q29 — b)**
Including the three proposals as reference files in the skill folder is the most effective approach. References show Claude what good output looks like for that specific process — not just describe it. Full text pasted into SKILL.md makes the file unwieldy. A summary loses the nuance that makes the examples valuable.

**Q30 — b)**
The two shapes are: end-to-end process (sequential skills that cover a complete workflow) and function toolkit (the team's most-used skills bundled together, without dependency between them).

**Q31 — True**
After installing a plugin from the marketplace, the user can customize it via Customize → Plugins → [Plugin name] → Customize. Claude adapts the plugin's skills to the team's specific context.

**Q32 — b)**
An eval is a side-by-side comparison between output with the skill active and output without it, evaluated in plain language. The second output is the baseline — it shows what Claude would have done without the skill. No technical skill is required — only judgment about which output you would actually send.

**Q33 — c)**
The correct criterion is that the cases that matter pass meaningfully better than the baseline. Perfect evals are not the goal — and waiting for them would delay sharing skills that are already ready for use.

**Q34 — c)**
The most likely explanation is that the skill was not validated with evals before sharing. Skills that work for the creator's specific inputs and phrasing can fail for a teammate who phrases the request slightly differently, provides different inputs, or hits an edge case the creator never encountered.

**Q35**
A skill that works well for its creator can fail for a teammate who phrases the same request slightly differently, provides different inputs, or hits an edge case that was never tested. The person using the skill for the first time does not have the context to work around failures — and will not know why the skill failed.

**Q36 — c)**
Claude waits until the computer is on and Claude is open, executes the task as soon as possible, and notifies that there was a delay. The task is not cancelled and is not executed remotely.

**Q37 — False**
Dispatch requires the desktop to be on, unlocked, and with Cowork open. If the computer is off when the task is sent from the phone, Claude waits until the desktop is available.

**Q38 — c)**
Claude in Chrome is the solution for tools that live in the browser and have no connector — internal dashboards, vendor portals, systems with login. For tools with an official connector, the connector is the recommended integration method.

**Q39 — b)**
Use Cowork when the work pulls from many sources and ends in a new deliverable. Use Claude inside M365 when you are refining a file that already exists — editing in place and carrying context between apps.

**Q40 — b)**
A scheduled task set to run every Monday morning is the most appropriate feature. It runs automatically on a cadence without requiring manual initiation. Dispatch requires manual initiation from the phone each time. A plugin with a manual trigger still requires the user to start it each Monday. A project with global instructions does not run autonomously.

**Q41**
Valid example: Cowork pulls data from Slack, email, and Drive to build the first draft of a monthly report and saves it as a Word file in the working folder. You open the file in Word, use Claude inside the app to refine the executive summary and adjust the tone, then ask Claude to build the supporting charts in Excel with the data from the report.

**Q42 — b)**
The dedicated working folder is the highest-impact action because it defines the perimeter of everything Claude can reach. Without it, any scope error can affect files that should not have been touched.

**Q43 — False**
Cowork does not capture activity in audit logs, the Compliance API, or data exports. For regulated workflows that require complete traceability, Cowork is not the appropriate tool.

**Q44 — b)**
"Clean up" can be interpreted as archive, move, or delete. "Let the team know" can mean draft or send. Destructive and external action verbs without defined scope leave room for Claude to take unintended actions. The correct prompt specifies: "move to the Archive folder" and "draft a Slack message — do not send."

**Q45 — b)**
In Enterprise organizations, an admin publishes the plugin to the organization's private marketplace and defines how it reaches users — available (optional), installed by default (already installed, can disable), required (permanent), or hidden (staging or restricted access).

**Q46 — Correct associations:**
A. Available → 2. Appears in the Directory — optional installation
B. Installed by default → 3. Already installed — can be disabled
C. Required → 1. Installed and permanent — cannot be disabled
D. Hidden → 4. In the marketplace but not visible in the Directory

**Q47 — b)**
The named plugin owner updates the affected skill, runs evals to validate that the cases that matter still pass, and publishes the update. Rebuilding the entire plugin is unnecessary — only the affected skill needs to be updated. Asking team members to adjust manually defeats the purpose of having a shared plugin. Retiring the plugin is an overreaction to a fixable issue.

**Q48**
Any three of the following: have a named owner for every shared plugin, run evals before every published update, use specific names to avoid collisions in the Directory, conduct quarterly reviews of what is installed and actively used, retire skills and plugins that nobody runs.