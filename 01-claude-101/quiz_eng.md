# quiz.md — Claude 101 (English)

---

## Instructions

Answer each question before checking the answer key.

The goal is not to get everything right — it is to identify what has not been fully consolidated yet.

Questions marked with ⭐ go beyond the course material and are included to deepen understanding for certification preparation.

---

## Block 1 — Foundations

**Q1. Multiple choice**

Which statement correctly describes the relationship between Claude and Claude.ai?

a) Claude and Claude.ai are different names for the same product
b) Claude is the AI model. Claude.ai is the platform built on top of that model
c) Claude.ai is the model. Claude is the web interface
d) Claude is an API. Claude.ai is a language model

---

**Q2. True or false**

Artifacts, Skills, and Connectors are intrinsic capabilities of the Claude model, available regardless of how it is accessed.

---

**Q3. Multiple choice**

Which best describes how Claude generates responses?

a) It retrieves information stored in an internal database
b) It accesses the internet in real time to find the most accurate answer
c) It generates text token by token based on learned patterns and the provided context
d) It runs logical algorithms to deduce the correct answer

---

**Q4. Multiple choice** ⭐

Which of the following best describes what a token is in the context of language models?

a) A unit of currency used to pay for API usage
b) A unit of text — roughly a word or part of a word — used to measure input and output length
c) A security credential required to authenticate API requests
d) A single character in the input text

---

**Q5. Short answer**

What is the practical difference between Claude not having access to a user's Google Drive and Claude not remembering a previous conversation?

---

**Q6. Multiple choice** ⭐

Anthropic describes Claude as a model trained to be helpful, harmless, and honest. Which of the following behaviors is most consistent with that principle?

a) Claude refuses to answer any question that could be interpreted as sensitive
b) Claude answers all questions without restriction to maximize helpfulness
c) Claude declines requests that could cause harm while remaining as helpful as possible within safe boundaries
d) Claude always asks for user confirmation before generating any response

---

## Block 2 — Prompt and Context

**Q7. Multiple choice**

A user sends the following prompt: *"Tell me about leadership."* What is the main problem?

a) The topic is too complex for Claude
b) The prompt does not specify audience, objective, format, or constraints
c) Claude does not have enough knowledge about leadership
d) The prompt is too short to be processed correctly

---

**Q8. Multiple choice**

Which of the following is NOT part of the anatomy of an effective prompt?

a) Instruction
b) Format
c) Document version history
d) Constraint

---

**Q9. True or false**

A longer prompt is always more effective than a shorter one.

---

**Q10. Multiple choice**

What is the context window?

a) The visual interface where the user types the prompt
b) The limit of information Claude can process in a single interaction
c) The conversation history saved between sessions
d) The maximum time Claude takes to generate a response

---

**Q11. Multiple choice** ⭐

A user is working with a very long document and notices that Claude's responses become less accurate toward the end. What is the most likely explanation?

a) Claude gets tired after processing large amounts of text
b) The document contains too many technical terms
c) Information at the beginning of the context window loses relevance as the window fills up
d) Claude deprioritizes content that appears in the middle or beginning of long contexts

---

**Q12. Short answer**

A user is in a long conversation with Claude. Responses started precise, but Claude now seems to ignore instructions given at the beginning of the conversation. What is likely happening and what should the user do?

---

## Block 3 — Structural Limitations

**Q13. Multiple choice**

A user asks Claude about an event that happened two weeks ago. Claude responds with plausible-sounding but incorrect details. What is the most likely cause?

a) Claude is intentionally providing false information
b) The event occurred after the model's knowledge cutoff
c) Claude cannot process information about recent events
d) The prompt was poorly structured

---

**Q14. True or false**

By default, Claude retains information from previous conversations and uses it automatically in new sessions.

---

**Q15. Multiple choice**

Which statement about hallucination is most accurate?

a) Hallucination is when Claude refuses to answer a question
b) Hallucination is when Claude accesses incorrect sources on the internet
c) Hallucination is when Claude generates incorrect information with an appearance of certainty
d) Hallucination is a formatting error in the model's response

---

**Q16. Multiple choice** ⭐

Which category of information carries the highest risk of hallucination?

a) General explanations of well-established concepts
b) Summaries of long documents provided in the prompt
c) Specific statistics, dates, citations, and names of lesser-known entities
d) Translations between major languages

---

**Q17. Short answer**

A colleague says: *"I don't trust anything Claude says because it hallucinates."* Another says: *"I trust everything Claude says because it's very accurate."* Which position is more appropriate and why?

---

**Q18. Multiple choice** ⭐

What is the most effective mitigation strategy when using Claude for tasks that require factual precision?

a) Ask Claude to search the internet for every fact it mentions
b) Instruct Claude to explicitly flag uncertainty and verify critical data in external sources
c) Use a longer prompt to reduce the chance of errors
d) Ask Claude to repeat the answer twice to confirm consistency

---

## Block 4 — Iterative Mindset

**Q19. Multiple choice**

Which sequence correctly describes the iterative cycle of using Claude?

a) Request → Publish → Archive
b) Request → Review → Correct → Refine → Consolidate
c) Plan → Execute → Validate → Document
d) Research → Compare → Select → Apply

---

**Q20. True or false**

Restarting a conversation with Claude represents a loss of work and should be avoided whenever possible.

---

**Q21. Multiple choice**

A user receives a partially correct response. What is the most effective approach?

a) Discard the response and rewrite the prompt from scratch
b) Accept the response and manually fix what is wrong
c) Identify specifically what is incorrect and request an incremental adjustment
d) Start a new conversation and repeat the original prompt

---

**Q22. Multiple choice**

Which corrective feedback is most effective?

a) *"I didn't like it, redo it"*
b) *"This is wrong"*
c) *"The tone is too informal. Rewrite in executive language, without contractions"*
d) *"Make it better"*

---

**Q23. Multiple choice** ⭐

A user needs Claude to produce a complex multi-step analysis. Which approach is most likely to produce the best result?

a) Send all instructions in a single detailed prompt
b) Break the task into sequential steps, each building on the previous one
c) Ask Claude to decide how to structure the analysis without guidance
d) Run separate conversations for each step without connecting them

---

## Block 5 — Common Problems

**Q24. Matching**

Match each problem to its correct cause:

| Problem | Cause |
|---|---|
| A. Generic response | 1. Format not specified |
| B. Inadequate length | 2. Prompt lacks sufficient context |
| C. Incorrect format | 3. Tone not specified |
| D. Inappropriate tone | 4. Claude estimates the expected length |

---

**Q25. Multiple choice**

A user needs Claude to return data in JSON format. Which approach produces the most consistent result?

a) Ask for *"structured format"*
b) Ask for *"JSON"* and include an example of the expected format in the prompt
c) Ask for *"organized output"*
d) Not specify the format and correct it afterward if needed

---

**Q26. Short answer**

Claude returned a specific statistic in an analysis. The user is not sure if the data is correct. What are the two recommended steps?

---

**Q27. Multiple choice** ⭐

A user instructs Claude: *"If you are not sure about any information, say so explicitly. Do not present unverified data as fact."* What effect does this instruction have?

a) It causes Claude to refuse answering questions where it lacks complete certainty
b) It significantly reduces undetected hallucination by prompting Claude to signal uncertainty
c) It has no practical effect because Claude always signals uncertainty automatically
d) It makes Claude's responses longer without improving accuracy

---

## Block 6 — Artifacts

**Q28. Multiple choice**

What distinguishes an Artifact from a regular Claude response?

a) Artifacts are longer responses displayed in the same chat window
b) Artifacts are content with independent value, displayed in a separate panel and editable
c) Artifacts are responses generated only for premium plan users
d) Artifacts are files sent by the user for Claude to process

---

**Q29. True or false**

Claude always generates an Artifact automatically when the content is extensive, without requiring an explicit request.

---

**Q30. Multiple choice**

Which situation best justifies explicitly requesting an Artifact?

a) The user wants a quick answer to a simple question
b) The user needs a document that will be edited and shared afterward
c) The user wants Claude to explain a concept
d) The user is testing whether Claude knows a topic

---

**Q31. Short answer**

What is the advantage of iterating over an existing Artifact rather than requesting a full rewrite with each adjustment?

---

**Q32. Multiple choice** ⭐

Which of the following Artifact types would be most appropriate for creating an interactive data visualization?

a) Markdown document
b) SVG
c) React component
d) Mermaid diagram

---

## Block 7 — Real Usage Patterns

**Q33. True or false**

The instruction *"improve this text"* is sufficient for Claude to produce an adequate revision.

---

**Q34. Multiple choice**

When does traditional search make more sense than Claude?

a) To analyze and synthesize a set of documents
b) To draft a report based on provided data
c) To locate a specific, verifiable fact in real time
d) To reason through a complex problem with no single answer

---

**Q35. Short answer**

What is the difference between Claude *making an error* and Claude *interpreting differently than expected*? Why does this distinction matter in practice?

---

**Q36. Multiple choice** ⭐

A user has been working with Claude on a document for several exchanges. Claude starts producing responses that contradict earlier instructions. What is the most appropriate action?

a) Continue the conversation and repeat the original instructions in the next message
b) Ask Claude to summarize what it understood so far before continuing
c) Restart the conversation with a clean context, carrying over only the relevant information
d) Switch to a different Claude model to reset the behavior

---

**Q37. Multiple choice** ⭐

Which of the following represents the most effective use of Claude in a professional workflow?

a) Using Claude as the sole source of factual information for reports
b) Using Claude to draft, analyze, and synthesize content while validating critical facts externally
c) Using Claude only for creative tasks and avoiding analytical use cases
d) Using Claude to replace all search-based research tasks

---

**Q38. Short answer** ⭐

A team is considering using Claude to generate customer-facing content without human review. What are the main risks and what safeguards would you recommend?

---

---

# Answer Key

---

**Q1 — b)**
Claude is the language model developed by Anthropic. Claude.ai is the platform — the web interface with additional features built on top of the model. This distinction matters because features like Artifacts and Projects exist at the platform level, not in the model itself.

---

**Q2 — False**
Artifacts, Skills, and Connectors are features of the Claude.ai platform. When accessing Claude via API, for example, these features are not available by default. The model in its base state processes text — additional features depend on the platform layer.

---

**Q3 — c)**
Claude generates responses token by token based on patterns learned during training and the context provided in the conversation. It does not retrieve data from a database, does not access the internet by default, and does not deduce answers logically like an expert system.

---

**Q4 — b)**
A token is a unit of text — roughly a word or part of a word — used to measure input and output length. Tokens are the basic unit of processing for language models. Understanding tokens matters for estimating costs in API usage and for understanding context window limits.

---

**Q5**
These are problems of different natures with different solutions. Not having access to Google Drive is a platform configuration limitation — solved by installing the appropriate Connector. Not remembering a previous conversation is an architectural limitation of the model — solved by providing the context again or using Projects. Confusing the two leads to wrong diagnoses and wrong solutions.

---

**Q6 — c)**
Claude is designed to be helpful within safe boundaries. This means declining requests that could cause harm while remaining as helpful as possible in all other cases. Neither blanket refusal nor unrestricted compliance reflects the intended behavior.

---

**Q7 — b)**
The prompt *"Tell me about leadership"* does not specify audience, objective, format, or constraints. Claude will respond with something — but the interpretation will be arbitrary. The result will likely be generic and of limited use for any specific purpose.

---

**Q8 — c)**
Document version history is not a prompt component. The relevant components are: instruction, context, format, constraint, persona, and example. Each one reduces ambiguity and guides the response.

---

**Q9 — False**
Length does not determine quality. A long prompt with irrelevant or contradictory information produces worse responses than a short, precise prompt. The relevant question is whether the prompt is clear — not whether it is long.

---

**Q10 — b)**
The context window is the limit of information Claude can process in a single interaction, measured in tokens. When this limit is reached or overloaded, response quality tends to decrease — especially regarding instructions provided early in the conversation.

---

**Q11 — d)**
Research on large language models has shown that models tend to underweight information in the middle of long contexts — a phenomenon sometimes called the *lost in the middle* effect. Content at the very beginning and very end of the context tends to receive more attention. For long documents, this means critical information should be positioned strategically.

---

**Q12**
The conversation context is degraded. With many accumulated exchanges, Claude loses adherence to the original instructions. The most efficient solution is to restart the conversation with selected context — copy only what is relevant to the new chat and discard the rest.

---

**Q13 — b)**
The event occurred after the model's knowledge cutoff. Claude does not have access to information after the training cutoff date. For recent events, the user needs to provide the information directly in the prompt.

---

**Q14 — False**
By default, Claude does not retain memory between sessions. Each conversation starts with a clean context. To reuse context across sessions, it must be provided again or platform features like Projects must be used.

---

**Q15 — c)**
Hallucination is when Claude generates incorrect information with an appearance of certainty. It is not intentional, does not involve internet access, and is not a formatting error. It is a characteristic of how the model works — generating the most probable text, even when that text is factually wrong.

---

**Q16 — c)**
Specific statistics, dates, citations, and names of lesser-known entities carry the highest hallucination risk. General explanations of well-established concepts and summaries of documents provided directly in the prompt are significantly safer, as Claude is working with information already present in the context.

---

**Q17**
Neither position is appropriate. The correct position is calibrated: Claude is reliable for many tasks — analysis, synthesis, writing, reasoning — but is not a verifiable source for specific facts, numerical data, or recent events. The right practice is to use Claude with awareness of where external verification is necessary.

---

**Q18 — b)**
Instructing Claude to explicitly flag uncertainty and verifying critical data in external sources is the most effective mitigation strategy. Longer prompts do not reduce hallucination risk. Asking Claude to repeat an answer does not improve factual accuracy — a model that hallucinates once will likely hallucinate consistently on the same claim.

---

**Q19 — b)**
The correct cycle is: Request → Review → Correct → Refine → Consolidate. Each step has a distinct function. Skipping steps — especially review and refinement — is the primary cause of results below potential.

---

**Q20 — False**
Restarting is a strategic decision, not a failure. When context is degraded or contradictory, restarting with selected context produces better results than continuing a compromised conversation. Relevant work can be carried over to the new context in a few lines.

---

**Q21 — c)**
When a response is partially correct, the most efficient path is to identify specifically what needs to change and request an incremental adjustment. Discarding everything wastes what is already correct. Manually fixing without involving Claude misses the opportunity to refine the result.

---

**Q22 — c)**
Effective feedback is specific and actionable. *"The tone is too informal. Rewrite in executive language, without contractions"* states exactly what is wrong and how to fix it. The other options provide no correction criterion — Claude will try something different, but without clear direction.

---

**Q23 — b)**
Breaking complex tasks into sequential steps produces deeper and more controllable results. Each step builds on the previous one, allowing verification and correction before moving forward. A single prompt with many simultaneous instructions frequently produces superficial results.

---

**Q24 — Correct associations:**

| Problem | Cause |
|---|---|
| A. Generic response | 2. Prompt lacks sufficient context |
| B. Inadequate length | 4. Claude estimates the expected length |
| C. Incorrect format | 1. Format not specified |
| D. Inappropriate tone | 3. Tone not specified |

---

**Q25 — b)**
Specifying the format and including an example produces significantly higher adherence than a textual description alone. When format is critical, showing is more effective than describing.

---

**Q26**
First: ask Claude to indicate the source or basis for the information. Second: verify the data in an external source before using it. Specific numerical data is one of the categories with the highest hallucination risk.

---

**Q27 — b)**
Explicitly instructing Claude to flag uncertainty significantly reduces undetected hallucination. Claude does not automatically signal uncertainty by default — it tends to respond with confidence even when it should not. This simple instruction changes that behavior meaningfully.

---

**Q28 — b)**
Artifacts are content with independent value — displayed in a separate panel, editable, and reusable. They are not just long responses, do not require a paid plan, and are not files sent by the user.

---

**Q29 — False**
Claude tends to generate Artifacts when content is extensive and reusable, but does not always do so automatically. When an Artifact is needed, requesting it explicitly ensures the expected behavior.

---

**Q30 — b)**
When the output will be edited and shared, an Artifact is the appropriate format — separate from the conversation, editable, and with independent value. For quick answers, explanations, or tests, an inline response is sufficient.

---

**Q31**
Iterating over an existing Artifact preserves work already done and allows surgical adjustments. Requesting a full rewrite with each adjustment increases the risk of losing parts that were already correct and makes the process slower and less controllable.

---

**Q32 — c)**
A React component is the most appropriate Artifact type for interactive data visualizations — it supports dynamic rendering, user interaction, and state management. SVG is suitable for static vector graphics. Mermaid is suited for diagrams. Markdown documents are for structured text.

---

**Q33 — False**
*"Improve this text"* does not specify what to improve or along which dimension. Claude will change something — but not necessarily what needs to be improved. Effective revision instructions specify the dimension: clarity, tone, length, structure.

---

**Q34 — c)**
Traditional search is more appropriate for locating specific, verifiable facts in real time. Claude is more appropriate for analyzing, synthesizing, drafting, and reasoning. The two are complementary — not substitutes.

---

**Q35**
When Claude makes an error, the generated information is factually incorrect — the problem is with the content. When Claude interprets differently, the response is correct for a different version of the question — the problem is with communication. The distinction matters because the solutions are different: a factual error requires content verification and correction; a divergent interpretation requires rephrasing the prompt to make the intent clearer.

---

**Q36 — c)**
Restarting the conversation with a clean context and carrying over only the relevant information is the most effective action. Repeating instructions in a degraded context rarely resolves the underlying problem. Asking Claude to summarize can help diagnose the issue but does not fix a fundamentally compromised context. Switching models does not reset conversational context.

---

**Q37 — b)**
The most effective professional use of Claude combines its strengths — drafting, analysis, synthesis — with human oversight for factual validation. Using Claude as the sole source of factual information introduces unacceptable risk. Restricting Claude to creative tasks underutilizes its analytical capabilities.

---

**Q38** ⭐
**Main risks:**
- Hallucinated facts presented as accurate information to customers
- Inconsistent tone or brand voice without review
- Responses that are technically correct but contextually inappropriate
- Absence of human judgment for edge cases and sensitive topics

**Recommended safeguards:**
- Human review before publication for any customer-facing content
- Clear instructions in the prompt defining tone, constraints, and prohibited content
- Fact-checking workflow for any specific claims, data, or references
- Defined escalation criteria for content that requires human judgment
- Periodic audits of Claude-generated content to identify systematic issues

---

*This quiz covers Claude 101 foundations. Advanced topics — including MCP, subagents, Skills architecture, and API integration — are addressed in subsequent module quizzes.*