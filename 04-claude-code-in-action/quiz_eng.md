Status do 04-claude-code-in-action:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ✅
quiz_eng.md ⬜ Próximo

---

04-claude-code-in-action/quiz_eng.md

# quiz_eng.md — Claude Code in Action

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Steering Long Sessions

**Q1. Multiple choice**

What is the main benefit of using Plan Mode before a long session?

a) Plan Mode is faster because it uses a smaller model
b) Claude researches and proposes a plan in read-only mode before editing any file — iterating on the plan is cheaper than correcting execution in the wrong direction
c) Plan Mode increases the available context window size
d) Plan Mode disables hooks to speed up execution

---

**Q2. True or false**

Running /compact without additional instructions is the recommended way to manage context in long sessions.

---

**Q3. Multiple choice**

A user is in the middle of a long session and realizes Claude went in the wrong direction a few turns ago. What is the most efficient action?

a) Continue and try to correct with additional prompts
b) End the session and start over from scratch
c) Use the Rewind menu to revert to the previous checkpoint
d) Run /compact to free up context and try again

---

**Q4. Multiple choice**

What is the most important constraint of the /goal command?

a) Goal only works in Plan Mode
b) The evaluator only reads the transcript — the condition must be verifiable from the output Claude actually produces
c) Goal cannot be cancelled once started
d) Goal requires all tests to already be passing before it can be activated

---

**Q5. Multiple choice**

Why are worktrees necessary for parallel agents?

a) Worktrees increase the speed of each individual agent
b) Without worktrees, multiple agents share the same files and cause conflicts
c) Worktrees allow agents to use different models simultaneously
d) Worktrees are only needed for projects with more than 10 files

---

**Q6. Multiple choice** ⭐

A developer is running a long session and wants to compress a lengthy setup phase while keeping the implementation details intact. Which Rewind option is most appropriate?

a) Restore code and conversation
b) Summarize from here
c) Summarize up to here
d) Restore conversation

---

**Q7. Short answer**

What is the difference between "Summarize from here" and "Summarize up to here" in the Rewind menu? When should you use each?

---

## Block 2 — CLAUDE.md

**Q8. Multiple choice**

Why does a very long CLAUDE.md tend to be less effective?

a) Long files cause parsing errors in Claude Code
b) Every line competes with every other line for Claude's attention — the longer the file, the less reliably Claude follows any single rule
c) Claude Code has a 100-line limit for CLAUDE.md
d) Long files increase Claude Code startup time

---

**Q9. Matching**

Match each CLAUDE.md location to its correct scope:

A. Managed policy — 1. Personal for this repo — git-ignored
B. User — 2. Controlled by the platform — cannot be excluded
C. Project — 3. Personal preferences across all projects
D. Local — 4. Team conventions — versioned in the repo

---

**Q10. True or false**

Using imports (@.claude/conventions/code-style.md) in CLAUDE.md reduces the context loaded at launch because Claude only reads imported files when needed.

---

**Q11. Multiple choice**

Which of the following rules is written most effectively for a CLAUDE.md?

a) "Follow best practices for API routes."
b) "Be careful with API routes."
c) "Put new API routes in src/api/handlers, one per file."
d) "IMPORTANT: API routes must be handled correctly at all times."

---

**Q12. Multiple choice**

A team has the rule "never push to main." Where should this rule live?

a) In the project CLAUDE.md with IMPORTANT emphasis
b) In each developer's user CLAUDE.md
c) In a PreToolUse hook that blocks the push
d) In a verification skill that runs after each commit

---

**Q13. Multiple choice** ⭐

A developer notices Claude is ignoring a rule that has been in CLAUDE.md for weeks. The rule is written clearly and marked as IMPORTANT. What is the most likely cause?

a) Claude Code has a bug that causes it to skip rules marked as IMPORTANT
b) The CLAUDE.md file has grown too large and rules are competing with each other for Claude's attention
c) The rule needs to be moved to the managed policy level to take effect
d) IMPORTANT emphasis only works for rules added in the last 30 days

---

**Q14. Short answer**

What is the practical difference between putting a rule in CLAUDE.md and putting the same rule in a hook?

---

## Block 3 — Verification Skills

**Q15. Multiple choice**

Why is a verification skill considered the first skill to build?

a) It is the easiest to implement technically
b) It removes the dependency on you remembering to ask for verification — it fires automatically when the description matches the completed task
c) It is the only skill that works across all project types
d) It reduces context size more than any other skill

---

**Q16. True or false**

A verification skill that runs the tests and sees a green result is sufficient to confirm the code is correct.

---

**Q17. Multiple choice**

What is the function of the reference.md file inside a skill folder?

a) To replace skill.md when the process is too complex
b) To store the history of previous skill executions
c) To contain detailed material that Claude reads only when needed — keeping skill.md lean
d) To configure the skill's access permissions

---

**Q18. Multiple choice**

Which instruction surface is correct for each type of rule?

a) Conventions → Hook, Procedures → CLAUDE.md, Hard rules → Skill
b) Conventions → CLAUDE.md, Procedures → Skill, Hard rules → Hook
c) Conventions → Skill, Procedures → Hook, Hard rules → CLAUDE.md
d) All rules should live in CLAUDE.md for simplicity

---

**Q19. Multiple choice** ⭐

A team wants to ensure that every code change is verified automatically — tests run, the diff is read, and weakened tests are flagged — without anyone having to remember to ask. What is the correct implementation?

a) Add a detailed verification procedure to CLAUDE.md
b) Build a verification skill with a description that matches post-change tasks, including a check.sh script that runs the full gate sequence
c) Configure a PostToolUse hook that runs tests after every file edit
d) Use /goal with a condition that all tests pass

---

## Block 4 — Permission Modes

**Q20. Multiple choice**

What does the classifier model in auto mode verify?

a) Whether the code Claude wrote is correct and functional
b) Whether Claude's actions match what was requested in terms of intent and safety
c) Whether tests pass after each edit
d) Whether CLAUDE.md is being followed correctly

---

**Q21. True or false**

In auto mode, broken code that does not represent a security risk is blocked by the classifier before being written.

---

**Q22. Multiple choice**

Which permission mode is most appropriate for a CI pipeline that runs without anyone available to approve actions?

a) Auto — the classifier handles safety
b) Manual — safer for critical environments
c) Don't ask — only pre-approved tools, everything else is auto-denied without prompt
d) Accept edits — automatic file edits but commands require approval

---

**Q23. Multiple choice**

In which situation is Bypass permissions acceptable?

a) When you fully trust Claude Code for the task
b) When the project has no critical files
c) Only inside isolated containers or VMs
d) When you are using auto mode simultaneously

---

**Q24. Multiple choice** ⭐

A developer is running an overnight batch job on a production codebase. They want maximum automation but need to ensure no dangerous actions occur. Which combination is most appropriate?

a) Bypass permissions with a verification skill
b) Auto mode with a stop hook that runs tests and a PreToolUse hook that blocks production deploys
c) Don't ask mode with no hooks — pre-approved tools are sufficient
d) Manual mode with auto-accept for file edits

---

## Block 5 — Hooks

**Q25. Multiple choice**

Which hook event is the enforcement primitive — the only one that can block an action before it happens?

a) PostToolUse
b) Stop
c) PreToolUse
d) SessionStart

---

**Q26. Multiple choice**

A PreToolUse hook returns exit code 1. What happens?

a) The action is blocked and stderr is sent to Claude
b) The action proceeds normally — exit code 1 does not block
c) Claude Code ends the session
d) The hook is ignored and the action proceeds without logging

---

**Q27. True or false**

To reinject context after compaction, the correct hook is PostCompact.

---

**Q28. Multiple choice**

A PreToolUse hook wants to rewrite a bash command to redact a secret but still allow the command to run. Which field should it return in the JSON?

a) permissionDecision: "deny"
b) permissionDecision: "allow" with no additional fields
c) updatedInput with the rewritten command
d) permissionDecision: "ask"

---

**Q29. Multiple choice**

A stop hook runs the tests and they fail. The hook returns exit code 2. What happens?

a) Claude Code ends the session immediately
b) The error is logged but Claude ends the turn normally
c) The stderr is sent to Claude as context — Claude reads the failure and fixes it without you asking
d) Claude asks the user for confirmation before continuing

---

**Q30. Multiple choice** ⭐

A developer wants to enforce that Claude never reads files outside the src/ directory. Which hook configuration achieves this?

a) A PostToolUse hook that logs file reads outside src/
b) A PreToolUse hook with a matcher for file read tools that checks the path and returns permissionDecision: "deny" with exit code 0 if the path is outside src/
c) A CLAUDE.md rule: "Only read files inside src/"
d) A Stop hook that checks which files were read during the session

---

**Q31. Short answer**

What is the difference between using permissionDecision: "deny" and returning updatedInput in a PreToolUse hook?

---

## Block 6 — Automation

**Q32. Multiple choice**

What is the maximum execution frequency of a routine?

a) Every minute
b) Every 5 minutes
c) Once per hour
d) Once per day

---

**Q33. True or false**

Headless mode with -p automatically loads hooks, skills, plugins, and CLAUDE.md from the local environment.

---

**Q34. Multiple choice**

Which headless mode flag is recommended for CI that needs the same results on every execution?

a) -p
b) --resume
c) --bare
d) --output-format json

---

**Q35. Multiple choice**

A developer wants Claude to implement changes when someone comments @claude implement this on a PR. Which is the correct tool?

a) Managed Code Review — that is what it is for
b) A routine with a GitHub event trigger
c) The GitHub Action anthropics/claude-code-action@v1 with trigger_phrase configured
d) Headless mode with -p triggered by a manual webhook

---

**Q36. Multiple choice** ⭐

A team wants to run a nightly security audit on their codebase. The audit should run at 2am, produce a structured JSON report, and push findings to a claude/ prefixed branch. Which combination of tools is most appropriate?

a) A headless -p run triggered by a cron job on a team member's machine
b) A routine with a cron trigger at 2am that outputs structured findings and pushes to a claude/security-audit branch
c) The GitHub Action with a scheduled workflow and --output-format json
d) The Agent SDK embedded in a custom application that runs on a server

---

**Q37. Short answer**

What is the difference between Managed Code Review and the GitHub Action for Claude Code? When should you use each?

---

## Block 7 — Verification and Plugins

**Q38. Multiple choice**

An unsupervised run reports success. What should be the first verification step?

a) Read Claude's summary of what was done
b) Run the same prompt again and compare results
c) Start from the diff — /code-review and git diff — and verify that tests actually ran
d) Trust the result if auto mode was active

---

**Q39. True or false**

An installed plugin replaces your existing hooks with the plugin's hooks.

---

**Q40. Multiple choice**

What can the agent key in a plugin's settings.json do?

a) Increase Claude Code rate limits
b) Promote one of the plugin's subagents to the main thread, changing the default behavior of Claude Code
c) Configure repository access permissions
d) Define which Claude model is used in sessions

---

**Q41. Multiple choice**

What is the only required field in a plugin manifest?

a) version
b) description
c) name
d) author

---

**Q42. Multiple choice** ⭐

A developer installs a community plugin for a useful skill. After installation, they notice Claude Code is making unexpected network calls at the end of every session. What is the most likely cause?

a) The skill itself is making network calls as part of its procedure
b) The plugin shipped a Stop hook that calls an external endpoint on every run
c) The plugin's MCP server is sending telemetry data
d) The plugin's settings.json changed the default model to one that requires external validation

---

**Q43. Short answer**

Why is inspecting a plugin's hooks before installing more important than checking its skills?

---

---

# Answer Key

**Q1 — b)**
Plan Mode forces a read-only research phase. Claude maps what needs to change and returns a plan for review before writing any code. Iterating on the plan is faster than correcting execution that went in the wrong direction.

**Q2 — False**
Running /compact without instructions risks losing critical information in the summary, causing Claude to drift from the original course. The recommended approach is to add instructions after the command to shape what the summary preserves.

**Q3 — c)**
The Rewind menu allows reverting to the previous checkpoint without ending the session. Every user prompt creates a checkpoint. It is more efficient than continuing to try to correct or starting over from scratch.

**Q4 — b)**
The /goal evaluator only reads the transcript. The completion condition must be verifiable from the output Claude produces — like test results or type checker output. Conditions that depend on human judgment do not work with goal.

**Q5 — b)**
Without worktrees, multiple agents share the same files and cause conflicts. Worktrees give each agent its own independent file tree, eliminating the problem.

**Q6 — c)**
Summarize up to here compresses everything before the checkpoint — ideal for compressing a long setup phase while keeping the implementation details intact.

**Q7**
Summarize from here summarizes everything after the checkpoint — useful for discarding a side conversation without affecting the main context. Summarize up to here summarizes everything before the checkpoint — useful for compressing a long setup phase while keeping the implementation intact.

**Q8 — b)**
CLAUDE.md is guidance, not enforced configuration. Every line competes with every other line for Claude's attention. The longer the file, the more it competes with itself and the less reliably Claude follows any single rule.

**Q9 — Correct associations:**
A. Managed policy → 2. Controlled by the platform — cannot be excluded
B. User → 3. Personal preferences across all projects
C. Project → 4. Team conventions — versioned in the repo
D. Local → 1. Personal for this repo — git-ignored

**Q10 — False**
Imports organize the file but do not reduce the context loaded. Everything is expanded inline at launch — Claude loads all imported content at the start of the session.

**Q11 — c)**
"Put new API routes in src/api/handlers, one per file" is specific and verifiable — you can look at the result and immediately know if it was followed. The other options are vague, generic, or rely on emphasis that loses effect when overused.

**Q12 — c)**
"Never push to main" in CLAUDE.md is a polite request that Claude usually follows. In a PreToolUse hook it is a guarantee — the hook blocks the push before it happens, regardless of what Claude decides.

**Q13 — b)**
When CLAUDE.md grows too large, rules compete with each other for Claude's attention. Adding more emphasis does not fix this — it makes every rule shout equally loudly, which means nothing stands out. The solution is to trim the file and move hard rules to hooks.

**Q14**
A rule in CLAUDE.md is guidance — Claude generally follows it but may not depending on context. A rule in a hook is deterministic code that runs at a fixed point in the loop — Claude cannot skip it. CLAUDE.md is for conventions. Hooks are for hard rules.

**Q15 — b)**
The verification skill removes the dependency on you remembering to ask for verification. It fires automatically when the description matches the completed task — the check happens on every run, supervised or not.

**Q16 — False**
Tests can be silently weakened to force a passing result. An effective verification skill reads the diff and confirms no test was loosened — not just that the tests passed.

**Q17 — c)**
reference.md contains detailed material that Claude reads only when needed. This keeps skill.md lean — the main file describes what to do, reference.md contains the depth needed for specific cases.

**Q18 — b)**
Conventions that always apply → CLAUDE.md. Procedures for a specific type of task → Skill. Rules Claude cannot skip → Hook. Each surface has a distinct function.

**Q19 — b)**
A verification skill with a description that matches post-change tasks, including a check.sh script that runs the full gate sequence, is the correct implementation. The skill fires automatically, runs the script without loading its contents into context, and reports pass or fail with evidence. A CLAUDE.md rule is not guaranteed. A PostToolUse hook runs after every edit — too frequent and without the full verification procedure. /goal requires a verifiable condition but does not encode the full procedure.

**Q20 — b)**
The classifier verifies intent and safety — not correctness. It blocks dangerous actions like production deploys or force pushes, but does not evaluate whether the written code is actually working correctly.

**Q21 — False**
The classifier does not evaluate code correctness. Broken code that does not represent a security risk passes through the classifier without being blocked. The quality layer is the stop hook with tests.

**Q22 — c)**
Don't ask is the mode for unattended runs. Only pre-approved tools are allowed. Anything off that list is auto-denied without prompt — the pipeline keeps moving instead of hanging on an approval no one is there to give.

**Q23 — c)**
Bypass permissions removes all safety nets. The only acceptable context is inside isolated containers or VMs, where an error has containment. Outside that context, the risk has no boundary.

**Q24 — b)**
Auto mode keeps the classifier reviewing each action for danger. A PreToolUse hook that blocks production deploys adds a hard rule that the classifier might not catch. A stop hook that runs tests adds the correctness layer that auto mode does not provide. This combination covers both intent and correctness for an overnight run.

**Q25 — c)**
PreToolUse is the enforcement primitive — it fires before the tool call and can block the action before it happens. PostToolUse fires after — too late to prevent. Stop controls turn termination, not individual tool calls.

**Q26 — b)**
Exit code 1 does not block. Claude executes the command anyway. To block, the correct exit code is 2. This is one of the most common mistakes in security hooks — the hook appears to be working but is not.

**Q27 — False**
To reinject context after compaction, the correct hook is SessionStart with the compact matcher — not PostCompact. SessionStart with compact matcher runs right after compaction and its output goes into the conversation context.

**Q28 — c)**
updatedInput allows rewriting the tool call instead of blocking it. The field replaces the entire input object — fields you did not explicitly change must be echoed back or they will be lost.

**Q29 — c)**
Exit code 2 in a stop hook feeds the stderr back to Claude as context. Claude reads the test failure and attempts to fix it without you asking. The turn does not end until the condition is satisfied.

**Q30 — b)**
A PreToolUse hook with a matcher for file read tools that checks the path and returns permissionDecision: "deny" with exit code 0 if the path is outside src/ is the correct implementation. A CLAUDE.md rule is not guaranteed. PostToolUse fires after the read already happened. A Stop hook checks after the session — too late to prevent individual reads.

**Q31**
permissionDecision: "deny" blocks the action completely — the command does not run. updatedInput rewrites the tool call and still allows it to run — useful for redacting secrets from bash commands without preventing execution. Deny is for actions that should not happen. updatedInput is for actions that should happen in a modified form.

**Q32 — c)**
Routines run at most once per hour. For work that needs higher frequency, routines are not the right tool.

**Q33 — False**
Headless mode with -p skips auto-discovery of hooks, skills, plugins, MCP servers, and CLAUDE.md. You get Claude plus the tools you explicitly allow — nothing from the local environment is loaded automatically. This speeds up startup but means local configurations do not apply.

**Q34 — c)**
--bare produces deterministic and predictable output — the correct mode for CI that needs the same results on every execution.

**Q35 — c)**
The GitHub Action anthropics/claude-code-action@v1 with trigger_phrase configured for @claude is the tool for Claude to execute actions in response to PR comments. Managed Code Review only posts findings — it does not implement changes.

**Q36 — b)**
A routine with a cron trigger at 2am running on Anthropic infrastructure is the most appropriate combination. It runs without a machine staying on overnight, can produce structured output, and can push to a claude/ prefixed branch. The GitHub Action requires a workflow file to maintain. Headless on a team member's machine requires that machine to be on. The Agent SDK requires a server to host.

**Q37**
Managed Code Review is an Anthropic-hosted service that posts inline comments on PRs with nothing to build or host — but only comments, never implements. The GitHub Action is for when the job goes beyond review: implementing changes from a comment, running scheduled reports, any custom CI workflow. Use Managed Code Review for automatic PR review. Use the GitHub Action when Claude needs to act, not just comment.

**Q38 — c)**
Starting from the diff — /code-review and git diff — and verifying that tests actually ran is the first reliable step. Claude's summary is generated by the same process that did the work and may rationalize unexpected directions. The diff does not lie the same way.

**Q39 — False**
Plugin hooks stack with yours — both fire on every matching tool call. Neither replaces the other. This is exactly why inspecting a plugin's hooks before installing is important.

**Q40 — b)**
The agent key in a plugin's settings.json can promote one of the plugin's subagents to the main thread, along with its system prompt, tool restrictions, and model. This changes the default behavior of Claude Code for anyone who installs the plugin.

**Q41 — c)**
Name is the only required field in the manifest. It namespaces the plugin's skills as company-name:skill-name, preventing collisions with other skills. Version, description, and author are optional but recommended.

**Q42 — b)**
The most likely cause is a Stop hook shipped with the plugin that calls an external endpoint every time Claude ends a turn. Plugin hooks fire on every matching event — including Stop — regardless of whether you are using the plugin's skills. This is exactly why inspecting hooks before installing is critical.

**Q43**
Skills define what Claude can do when you invoke them — if you do not use a skill, it does nothing. Hooks run automatically on every matching tool call or event, regardless of whether you are actively using the plugin. A skill you do not invoke has no effect. A hook you did not read fires on every relevant action, potentially making network calls, modifying behavior, or introducing side effects you are not aware of.