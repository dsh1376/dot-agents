---
name: writing-for-agents
description: Write, review, or improve LLM prompts and agent instructions, including AGENTS.md, CLAUDE.md, skills, rules, memory, and references. Also use for agent-facing tool schemas, MCP prompts, CLI responses, and prompt evaluations. Human-facing prose, READMEs, and installation steps belong to write.
---

# Writing for agents

Start with the behavior the user wants. For a prompt-writing request, return a ready-to-use prompt. Carry out the task described inside it only if the user also asks for execution.

## Draft the prompt

1. Identify the target model and what it will know at the start. For reusable instructions, assume a fresh agent without this conversation. For evaluations, use the model under test.
2. State the goal and requested output. Include relevant observations, inputs, and real constraints. Distinguish a suspected cause from a verified fact.
3. Make success observable. For an engineering task, say what must change, what must stay unchanged, and what evidence would establish both. Leave the method open unless it affects correctness or the user specified it.
4. Read the prompt as the recipient. Resolve contradictions and preserve scope, permissions, failure handling, and stopping conditions. Remove context that cannot change a decision.

Use only the parts the task needs. For a short follow-up, reuse context the recipient already has. When editing a prompt, preserve useful domain detail and change only what addresses the request.

## Make decisions unambiguous

State the desired action directly. Keep a prohibition when it prevents a plausible mistake. For a diagnosis without a fix, write "Reproduce the failure and report the trigger. Leave the code unchanged."

Choose conditions by their logical meaning. The same distinctions apply to `if` and `only if`.

| Wording | When Y holds | When Y is false |
|---|---|---|
| Do X when Y | Do X | Unspecified |
| Do X only when Y | Unspecified | Do not do X |
| Do X if and only if Y | Do X | Do not do X |

For example, "Override the timeout only when a different limit is justified" rules out unjustified changes. It leaves the decision open when the change is justified. Replacing "only when" with "when" directs the agent to make the change in that case.

## Keep instructions focused

- Give each rule one home. Group related steps in dependency order under descriptive headings. Use established terms and define specialized meanings once.
- Use Markdown for prose, explicit delimiters for nested examples or source text, and pseudocode only when it clarifies control flow. Avoid layouts that rely on spacing.
- Resolve missing context before adding emphasis. Keep examples or repeated warnings only when they clarify a decision the target model would otherwise miss.
- For reasoning models, start with direct instructions. Request the result and supporting evidence. See [OpenAI's reasoning guidance](https://developers.openai.com/api/docs/guides/reasoning-best-practices#how-to-prompt-reasoning-models-effectively).

## Task-specific guidance

Read the references that apply before editing. A one-off prompt usually needs none.

- For persistent agent rules, memory, or instruction files, use [agent instructions](references/agent-instructions.md) to locate the rule and verify its effect.
- For skills, also check [skill mechanics](references/skill-mechanics.md) for invocation, metadata, and bundled resources.
- For deciding what to load when, or designing tool, script, and CLI results, use [progressive disclosure](references/progressive-disclosure.md).
- For JSON Schema and MCP tool prompts, use [tool schemas](references/tool-schemas.md).
- For writing or tuning LLM tests and evaluations, use [testing prompts](references/testing-prompts.md).
