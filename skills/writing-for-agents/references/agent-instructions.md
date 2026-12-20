# Agent instructions

Use this workflow for instructions that will outlive the current conversation.

## Locate the change

1. Read the owning instructions and their callers. Inspect relevant references, configuration, scripts, and available tools. Identify the failure or missing capability before adding a rule.
2. Put executable behavior in the tool or check that controls it. Derive commands, versions, paths, and capabilities from their source. Cache expensive lookups only with a refresh condition.
3. Put durable judgment in the narrowest instruction file shared by the affected tasks. Keep user constraints intact. Remove stale or duplicate rules without adding unrelated policies, artifacts, or approval steps.

## Promote lessons from conversations or reviews

When the source is a conversation, project review, scorecard, or diagnostic report, read its summaries and memory entries first. Open raw transcripts only to verify a disputed detail or to find the exact source of a repeated pattern.

Before editing durable guidance, list each candidate with its source project, repeated failure, transferable rule, target layer, evidence count, and redaction risk. Promote a candidate only when more than one source supports it or the same project family repeats the failure. Strip dated line numbers, current scores, private paths, one-machine setup, repo-specific commands, issue or PR numbers, and user names unless the rule serves that same repo. Keep raw conversation text out of the rule.

## Decide what to load

Give each entry point a distinct trigger. Put the triggering task first, then say what the target supplies. Link bundled files with relative Markdown links resolved from the containing document.

Keep prerequisites and completion checks near the actions they govern. Move details needed only for one branch behind a conditional link. If an agent skips a reference, clarify when to read it before copying its contents into the entry point.

A split should save the agent from loading irrelevant detail without making the user remember an extra command. See [progressive disclosure](progressive-disclosure.md) when changing how material is loaded.

## Verify the change

Check metadata, links, script paths, and command behavior from the target workspace. For skills, check [skill mechanics](skill-mechanics.md).

Try a representative task and a nearby case where the instruction should not apply or where a required input is missing. Check which instructions load, which tools are reachable, the output, and where the agent stops. Report what you verified and what remains untested.

If the agent rushes past a required check, make the evidence for completion explicit. If the failure persists, consider separating the stages through a handoff or an authorized subtask. A new heading alone leaves both stages in the same context.
