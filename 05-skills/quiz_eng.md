Status do 05-skills:

concepts.md ✅
usage.md ✅
insights.md ✅
quiz.md ✅
quiz_eng.md ⬜ Próximo

---

05-skills/quiz_eng.md

# quiz_eng.md — Introduction to Agent Skills

## Instructions

Answer each question before checking the answer key.
The goal is not to get everything right — it is to identify what has not been fully consolidated yet.
Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Skills Fundamentals

**Q1. Multiple choice**

What is a skill in Claude Code?

a) A slash command you explicitly type to activate a feature
b) A folder containing a SKILL.md file with name and description in its frontmatter, which Claude discovers and uses automatically when the task matches
c) An extension installed via marketplace that adds tools to Claude Code
d) A configuration file that replaces CLAUDE.md for specific tasks

---

**Q2. Multiple choice**

How does Claude decide whether to use a skill?

a) The user must mention the skill name explicitly in the prompt
b) Claude loads all available skills and uses them all simultaneously
c) Claude semantically compares the user's request against available skill descriptions and activates the ones that match
d) Skills are activated in alphabetical order until one produces a satisfactory result

---

**Q3. True or false**

When Claude Code starts, it loads the full content of all available skills into context.

---

**Q4. Matching**

Match each skill location to its correct scope:

A. ~/.claude/skills — 1. Shared with the team via Git — anyone who clones the repo gets it
B. .claude/skills — 2. Entire organization — highest priority
C. Enterprise managed settings — 3. Follows the user across all projects
D. Plugins — 4. Broad distribution via marketplace

---

**Q5. Multiple choice** ⭐

A developer uses Claude Code daily and notices they explain the same PR review criteria to Claude at the start of every session. Which statement best describes the situation?

a) This is expected behavior — Claude cannot retain information between sessions without Projects
b) The developer should add the criteria to CLAUDE.md so it loads in every conversation
c) The developer should create a skill — repeating the same instructions to Claude is the clearest signal that a skill is needed
d) The developer should use a hook to inject the criteria before each tool call

---

**Q6. Short answer**

What is the clearest signal that you need to create a skill?

---

## Block 2 — Structure and Frontmatter

**Q7. Multiple choice**

Which fields are required in the SKILL.md frontmatter?

a) name, description, and allowed-tools
b) name and description only
c) name, description, and model
d) Only description — name is inferred from the directory name

---

**Q8. True or false**

The SKILL.md file can be placed directly at the root of the skills folder, without an intermediate named directory.

---

**Q9. Multiple choice**

What is the function of the allowed-tools field in a skill's frontmatter?

a) Defines which users have permission to use the skill
b) Lists external tools the skill can install
c) Restricts which tools Claude can use when the skill is active — without asking permission for the listed tools
d) Specifies which tools Claude should avoid throughout the entire session

---

**Q10. Multiple choice**

A developer wants to create a codebase onboarding skill that can only read files, never modify them. Which frontmatter configuration is most appropriate?

a) model: read-only
b) allowed-tools: Read, Grep, Glob, Bash
c) permissions: readonly
d) It is not possible to restrict tools in skills — that is done only in hooks

---

**Q11. Multiple choice** ⭐

A security-sensitive skill needs to search the codebase for exposed credentials. The skill should be able to read files and run grep commands, but must never write to files or execute arbitrary bash commands. Which frontmatter configuration enforces this correctly?

a) allowed-tools: Read, Grep
b) allowed-tools: Read, Grep, Glob
c) model: haiku and no allowed-tools field
d) A CLAUDE.md rule: "never write files when using this skill"

---

**Q12. Short answer**

What is the practical rule for SKILL.md file size? What should you do when that limit is exceeded?

---

## Block 3 — Matching and Descriptions

**Q13. Multiple choice**

Why is the description the most important field in a skill?

a) Because it is the only field Claude reads — instructions are ignored
b) Because it is the matching criterion — it determines whether the skill activates for a request
c) Because it is displayed to the user before Claude executes any action
d) Because it affects the skill's processing speed

---

**Q14. Multiple choice**

A skill with the description "Reviews pull requests" is not triggering when the user says "can you check my changes before I push?" What is most likely wrong?

a) The skill is installed in the wrong location
b) The description does not have enough semantic overlap with how the user phrases the request — trigger phrases are missing
c) The allowed-tools field is blocking activation
d) Skills do not work with informal English requests

---

**Q15. True or false**

Semantic matching means that any request vaguely related to the skill's topic will automatically activate it.

---

**Q16. Multiple choice**

Which of the following descriptions is written most effectively?

a) "Helps with code review."
b) "Does PR reviews when asked."
c) "Reviews pull requests for code quality, security issues, and test coverage. Use when reviewing PRs, checking code changes, analyzing a diff, or when asked to review code before merging."
d) "IMPORTANT: Use this skill for ALL code review tasks without exception."

---

**Q17. Multiple choice** ⭐

A developer has a skill with the description "Analyzes performance issues in the codebase." The skill is not triggering for requests like "why is this slow?" or "help me profile this function." What is the most effective fix?

a) Rename the skill to "performance" so it matches more broadly
b) Add trigger phrases to the description: "Use when someone asks why something is slow, wants to profile code, or needs to make something faster"
c) Move the skill from personal to project level so it has higher visibility
d) Add model: opus to the frontmatter to improve matching accuracy

---

## Block 4 — Priority Hierarchy

**Q18. Multiple choice**

What is the correct priority order when two skills have the same name?

a) Project → Personal → Enterprise → Plugins
b) Plugins → Project → Personal → Enterprise
c) Enterprise → Personal → Project → Plugins
d) Personal → Enterprise → Project → Plugins

---

**Q19. True or false**

If you have a personal skill named "code-review" and the organization has an enterprise skill with the same name, your personal skill takes priority because you created it.

---

**Q20. Multiple choice**

A developer notices their personal skill is being ignored and the enterprise skill with the same name is being used. What is the simplest solution?

a) Delete the enterprise skill
b) Move the personal skill to the project level
c) Rename the personal skill to something more specific, like "frontend-code-review"
d) Add IMPORTANT to the personal skill description to increase its priority

---

**Q21. Multiple choice** ⭐

An organization wants to enforce a mandatory security review skill that cannot be overridden by individual developers. Which deployment method achieves this?

a) Committing the skill to the project repository in .claude/skills/
b) Distributing the skill via a plugin on the community marketplace
c) Deploying the skill through enterprise managed settings
d) Adding the skill instructions to the project CLAUDE.md

---

## Block 5 — Progressive Disclosure and Scripts

**Q22. Multiple choice**

What is the main benefit of using progressive disclosure in complex skills?

a) Allows multiple users to edit the skill simultaneously
b) Keeps SKILL.md lean with essential instructions while detailed material lives in separate files that Claude reads only when needed
c) Increases semantic matching speed
d) Allows the skill to work without an internet connection

---

**Q23. Multiple choice**

How should scripts in a skill be referenced in SKILL.md?

a) The script content should be copied directly into SKILL.md
b) Claude should be instructed to read the script to understand what it does
c) Claude should be instructed to run the script — not read it — so only the output consumes tokens
d) Scripts cannot be used in skills — only in hooks

---

**Q24. True or false**

Putting all skill content in a single 2,000-line SKILL.md file is equivalent to using progressive disclosure — the end result for Claude is the same.

---

**Q25. Multiple choice** ⭐

A skill for architecture guidance has grown to include detailed system design documentation, API contract references, and validation scripts. The developer wants to keep the skill efficient. Which structure is most appropriate?

a) Keep everything in SKILL.md — splitting files makes the skill harder to maintain
b) Create a single references.md file with all documentation and link to it from SKILL.md
c) Use progressive disclosure: keep SKILL.md under 500 lines with essential instructions, put documentation in references/, and put scripts in scripts/ with instructions to run them, not read them
d) Split the skill into three separate skills — one for each type of content

---

## Block 6 — Skills vs. Other Features

**Q26. Multiple choice**

What is the main difference between Skills and CLAUDE.md?

a) CLAUDE.md is for developers. Skills are for non-technical users
b) CLAUDE.md loads in every conversation. Skills load on demand when the task matches
c) Skills are more powerful than CLAUDE.md and should replace it completely
d) CLAUDE.md supports multiple files. Skills are limited to a single file

---

**Q27. Multiple choice**

A team wants Claude to always use TypeScript strict mode across the entire project. Where should this instruction live?

a) In a skill named "typescript-strict"
b) In a PostToolUse hook
c) In the project CLAUDE.md
d) In a dedicated TypeScript subagent

---

**Q28. Multiple choice**

What is the difference between Skills and Subagents?

a) Skills are for large projects. Subagents are for small projects
b) Skills add knowledge to the current conversation. Subagents run in an isolated, separate context
c) Skills require admin configuration. Subagents can be created by any user
d) There is no practical difference — they are different implementations of the same concept

---

**Q29. Multiple choice**

A developer wants a linter to run automatically every time Claude saves a file. Which feature is most appropriate?

a) A skill with allowed-tools: Bash
b) A PostToolUse hook with a matcher for file write events
c) A dedicated linting subagent
d) A CLAUDE.md entry instructing Claude to always run the linter

---

**Q30. Multiple choice** ⭐

A team is designing their Claude Code setup. They need: (1) TypeScript strict mode always enforced, (2) a PR review checklist that loads only when reviewing PRs, (3) a linter that runs after every file edit, and (4) an isolated context for security audits. Which combination is correct?

a) All four in CLAUDE.md
b) CLAUDE.md for (1), Skill for (2), Hook for (3), Subagent for (4)
c) Skill for (1), CLAUDE.md for (2), Subagent for (3), Hook for (4)
d) Hook for (1), Skill for (2), CLAUDE.md for (3), Subagent for (4)

---

## Block 7 — Sharing and Subagents

**Q31. Multiple choice**

What is the simplest way to share skills with the team?

a) Export skills as a ZIP file and distribute by email
b) Commit .claude/skills/ to the repository — anyone who clones the repo gets the skills automatically
c) Publish the skills to the Anthropic marketplace
d) Manually copy SKILL.md files to each team member's machine

---

**Q32. True or false**

Built-in agents like Explorer, Plan, and Verify can access skills listed in .claude/skills/.

---

**Q33. Multiple choice**

How are skills loaded in custom subagents?

a) Automatically — subagents inherit all skills from the main conversation
b) Only when the user mentions the skill name in the delegation prompt
c) Explicitly listed in the skills field of the agent file's frontmatter — loaded at subagent startup
d) Via the /skills command inside the subagent session

---

**Q34. Short answer**

What is the difference between how skills are loaded in the main conversation versus in subagents?

---

**Q35. Multiple choice** ⭐

A team has a frontend-reviewer custom subagent and wants it to automatically apply their accessibility-audit and performance-check skills on every review. What is the correct implementation?

a) Add the skill names to the subagent's prompt: "Always use the accessibility-audit and performance-check skills"
b) List the skills in the subagent file's frontmatter skills field: skills: accessibility-audit, performance-check
c) Create a hook that loads the skills when the subagent starts
d) Move the skills to the built-in Explorer agent so they are always available

---

## Block 8 — Troubleshooting

**Q36. Multiple choice**

A skill exists and passes structural validation, but Claude is not using it when expected. What is the most likely cause?

a) The skill is installed at the wrong level (personal vs. project)
b) The description does not have enough semantic overlap with how the user phrases requests
c) The SKILL.md file is empty
d) Claude Code needs to be updated to support this skill

---

**Q37. Multiple choice**

A developer updates a skill's description but the behavior does not change. What is most likely wrong?

a) The description exceeds 1,024 characters
b) Claude Code was not restarted after the change — skills are loaded at startup
c) The skill is in conflict with an enterprise skill
d) The model field is incompatible with the new description

---

**Q38. Multiple choice**

A script referenced by a skill fails with "permission denied." What is the solution?

a) Move the script content into SKILL.md
b) Add the script to the allowed-tools field
c) Run chmod +x on the script to grant execute permission
d) Rewrite the script as natural language instructions in SKILL.md

---

**Q39. True or false**

Using forward slashes in paths inside skills is only necessary on Linux and Mac — on Windows, backslashes work normally.

---

**Q40. Multiple choice** ⭐

A developer installs a plugin that includes three skills. After installation, none of the skills appear when asking "what skills are available?" The skills validator shows no structural errors. What should the developer try next?

a) Reinstall Claude Code from scratch
b) Clear the cache, restart Claude Code, and reinstall the plugin
c) Move the plugin skills to the personal skills directory manually
d) Contact the plugin author — the issue cannot be resolved locally

---

**Q41. Short answer**

Describe the recommended troubleshooting process when a skill is not triggering as expected.

---

---

# Answer Key

**Q1 — b)**
A skill is a folder containing a SKILL.md file with name and description in its frontmatter. Claude discovers skills automatically at startup and activates them when the user's request semantically matches the description.

**Q2 — c)**
Claude semantically compares the user's request against the descriptions of all available skills. Semantic matching means that intent overlap is sufficient — the user does not need to use the exact words from the description.

**Q3 — False**
When Claude Code starts, it loads only the name and description of each skill — not the full content. The complete SKILL.md content is only loaded when the skill is activated for a specific task. This keeps context efficient.

**Q4 — Correct associations:**
A. ~/.claude/skills → 3. Follows the user across all projects
B. .claude/skills → 1. Shared with the team via Git
C. Enterprise managed settings → 2. Entire organization — highest priority
D. Plugins → 4. Broad distribution via marketplace

**Q5 — c)**
Repeating the same instructions to Claude is the clearest signal that a skill is needed. While adding to CLAUDE.md would also work, a skill is more appropriate because it loads only when reviewing PRs — not in every conversation. The key insight is recognizing the pattern of repetition as the trigger for skill creation.

**Q6**
The clearest signal is when you find yourself explaining the same thing to Claude repeatedly. Every time you re-describe a process, format, or checklist to Claude, that instruction is a skill waiting to be written.

**Q7 — b)**
name and description are the only required fields. allowed-tools and model are optional but powerful when needed.

**Q8 — False**
SKILL.md must be inside a named directory — not at the root of the skills folder. The correct structure is skills/skill-name/SKILL.md. Placing the file directly at skills/SKILL.md means the skill will not be discovered.

**Q9 — c)**
allowed-tools restricts which tools Claude can use when the skill is active, without asking permission for the listed tools. If omitted, the skill does not restrict anything — Claude uses its normal permission model.

**Q10 — b)**
allowed-tools: Read, Grep, Glob, Bash restricts Claude to only those tools when the skill is active — no editing, no writing. This is the correct way to create a read-only skill.

**Q11 — b)**
allowed-tools: Read, Grep, Glob allows reading files, running grep searches, and using glob patterns — without arbitrary bash execution or file writes. This is the most precise restriction for a credential-scanning skill. Option a omits Glob which may be needed for file discovery. Options c and d do not enforce the restriction technically.

**Q12**
The practical rule is to keep SKILL.md under 500 lines. When that limit is exceeded, content should be split into separate reference files (references/, scripts/, assets/) that Claude reads only when needed — progressive disclosure.

**Q13 — b)**
The description is the matching criterion — it determines whether the skill activates for a request. A skill with perfect instructions and a weak description will never trigger. A skill with a precise description and reasonable instructions will work in most cases.

**Q14 — b)**
The description "Reviews pull requests" does not have enough semantic overlap with "can you check my changes before I push?" Adding trigger phrases that match how the user actually phrases requests resolves the problem.

**Q15 — False**
Semantic matching requires sufficient intent overlap — it is not triggered by any vague mention of the topic. If the overlap is not sufficient, the skill does not trigger. Testing with real request variations is necessary to confirm matching works.

**Q16 — c)**
The third option answers both questions a good description must answer: what the skill does and when Claude should use it. It includes specific trigger phrases that match how users actually make requests. The other options are vague, generic, or rely on emphasis that does not affect matching.

**Q17 — b)**
Adding trigger phrases that match how users actually phrase requests is the most effective fix. "Use when someone asks why something is slow, wants to profile code, or needs to make something faster" gives Claude the semantic overlap needed to match those requests. Renaming or changing the model does not affect matching.

**Q18 — c)**
The correct order is Enterprise → Personal → Project → Plugins. Enterprise has the highest priority, plugins have the lowest.

**Q19 — False**
Enterprise skills have the highest priority and override personal skills with the same name. The hierarchy is Enterprise → Personal → Project → Plugins — regardless of who created the skill.

**Q20 — c)**
Renaming the personal skill to something more specific is the simplest and most practical solution. "frontend-code-review" will not conflict with the enterprise "code-review" and better describes the skill's purpose.

**Q21 — c)**
Enterprise managed settings deploy skills with the highest priority — they override personal, project, and plugin skills with the same name. This is the only deployment method that guarantees the skill cannot be overridden by individual developers.

**Q22 — b)**
Progressive disclosure keeps SKILL.md lean with essential instructions while detailed material lives in separate files. Claude reads those files only when the specific task requires that depth — keeping context efficient and the main file easy to maintain.

**Q23 — c)**
Claude should be instructed to run the script — not read it. When Claude runs a script, only the output consumes tokens. If Claude reads the script, the entire script content is loaded into context.

**Q24 — False**
A 2,000-line SKILL.md loads all content into context when the skill activates. With progressive disclosure, only the lean SKILL.md is loaded initially — reference files are read only when Claude determines they are needed for the specific task.

**Q25 — c)**
Progressive disclosure with SKILL.md under 500 lines, documentation in references/, and scripts in scripts/ with run instructions is the most appropriate structure. It keeps context efficient, separates concerns, and makes each component easy to maintain independently.

**Q26 — b)**
CLAUDE.md loads in every conversation — always present in context regardless of the task. Skills load on demand when the request matches the description. Skills are for task-specific expertise that does not need to be present in every conversation.

**Q27 — c)**
"Always use TypeScript strict mode" is a project-wide standard that applies in every conversation — exactly the use case for CLAUDE.md. A skill would be inappropriate because it would only load when a specific request matched its description.

**Q28 — b)**
Skills add knowledge to the current conversation — when a skill activates, its instructions join the existing context. Subagents run in an isolated, separate context — they receive a task, work independently, and return results.

**Q29 — b)**
A PostToolUse hook with a matcher for file write events is the correct tool for operations that should run automatically on specific events. Hooks are event-driven. Skills are request-driven — they would only activate when explicitly asked.

**Q30 — b)**
CLAUDE.md for always-on standards (TypeScript strict mode), Skill for task-specific expertise that loads on demand (PR review checklist), Hook for event-driven automation (linter after file edits), Subagent for isolated execution context (security audits). Each feature handles its own specialty.

**Q31 — b)**
Committing .claude/skills/ to the repository is sufficient. Anyone who clones the repo gets the skills automatically. Updates arrive on the next pull — no extra installation needed.

**Q32 — False**
Built-in agents like Explorer, Plan, and Verify cannot access skills. Only custom subagents defined in .claude/agents/ can use skills, and only when explicitly listed in the agent file's frontmatter.

**Q33 — c)**
Skills must be explicitly listed in the skills field of the agent file's frontmatter. In subagents, skills are loaded at startup — not on demand like in the main conversation.

**Q34**
In the main conversation, skills load on demand — Claude loads only name and description at startup and reads the full content only when the skill is activated for a task. In subagents, skills listed in the frontmatter are loaded at subagent startup — all at once, before any task is executed.

**Q35 — b)**
Listing the skills in the subagent file's frontmatter skills field is the correct implementation: skills: accessibility-audit, performance-check. Subagents do not inherit skills automatically — they must be explicitly listed. Built-in agents cannot use skills at all.

**Q36 — b)**
When a skill exists and passes validation but does not trigger, the cause is almost always the description. Claude uses semantic matching — if there is not enough overlap between the request and the description, the skill does not activate.

**Q37 — b)**
Skills are loaded at Claude Code startup. Any change to a SKILL.md — including the description — only takes effect after restarting. Forgetting to restart is the most common cause of "why didn't my change work?"

**Q38 — c)**
Scripts need execute permission to run. chmod +x scripts/your-script.sh resolves the "permission denied" error.

**Q39 — False**
Use forward slashes in all paths inside skills, including on Windows. Backslashes cause compatibility issues — forward slashes work across all operating systems.

**Q40 — b)**
Clearing the cache, restarting Claude Code, and reinstalling the plugin is the recommended troubleshooting sequence when plugin skills do not appear after installation and the validator shows no structural errors.

**Q41**
Recommended process: first check the description and test with variations of how you actually phrase requests — add trigger phrases for any variation that fails to trigger. If the skill does not appear in the available skills list, verify the directory structure (SKILL.md inside a named folder, exact file name), restart Claude Code, and run claude --debug to see loading errors. If the wrong skill is being used, make descriptions more distinct from each other. If there is a priority conflict, check the hierarchy and rename to something more specific.