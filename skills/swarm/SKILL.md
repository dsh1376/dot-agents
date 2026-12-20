---
name: swarm
description: Coordinate parallel work, compare independent solutions, and verify results in one report. Use when the user explicitly requests a swarm, multiple agents, parallel coverage, or competing solutions.
disable-model-invocation: true
---

# Swarm

The agent handling the user's request coordinates the work and owns the final verdict. If a coordinator sent you one assignment, complete that brief and return its result. Do not start another swarm.

## 1. Define success

State the deliverable, acceptance checks, and required coverage. Choose a plan based on the question.

- **Partition** the work into independent scopes when every part needs coverage.
- **Race** several attempts on the same brief when the goal is to compare solutions.
- **Mix** both by running a race only for the parts that need alternatives.

Before a race, declare the criteria and selection rule. `first pass` accepts the first verified success. `rank all` orders all eligible results. `best-of` selects the strongest eligible result. For the last two, collect all outcomes before judging. For a model comparison, identify the model for each attempt up front.

## 2. Assign work

Check which delegation tools, models, and concurrency limits the host exposes. Use the host's subagent tool. Without one, follow the single-agent path in step 3. Use the models the user named; otherwise use the host default model. If a required model is unavailable, mark that assignment blocked. Share only the inputs each worker needs and is authorized to access.

Give each assignment a unique ID and a self-contained brief. Include the goal, scope, inputs, constraints, allowed writes, acceptance checks, and evidence to return. Give competing attempts the same starting state. For commit comparisons, specify exact SHAs. For measurements, specify the environment, sample unit, count, and order. Avoid concurrent runs that compete for measured resources.

For read-only tasks, return findings or proposals. For edits, the coordinator applies the selected changes. Delegate writes only when authorized and each writer has a separate output or isolated copy.

## 3. Run and collect

Launch ready assignments together within the host's concurrency limit. Queue the rest and start dependent work only after its inputs are verified. Track each ID until it finishes, fails, or is cancelled.

Without delegation, run the assignments yourself, one at a time. Label the work as single-agent. Parallel tool calls do not provide independent reviews. If the task requires distinct reviewers, specific models, or simultaneous execution, report each unmet requirement and finish the remaining assignments.

Return one result per assignment with its ID, status, findings or artifact, and supporting evidence. Record the actual revision for commit checks, the method for measurements, and the model for model comparisons.

- `PASS` means the evidence satisfies the assigned checks.
- `ISSUES` lists every confirmed defect and how to verify it.
- `BLOCKED` names the missing prerequisite and what remains unchecked.

## 4. Verify and report

Check results against their briefs and inspect the cited evidence. Resolve conflicting claims against the source or a reproducible check. If a worker drops out or omits required evidence, retry the missing work once; after a second miss, record a gap. Record unresolved conflicts and missing results as gaps. Never count a gap as a pass.

Apply the declared rule to verified candidates. If none qualifies, report that outcome. After a first pass, cancel the remaining attempts. If the host cannot cancel, record them as unfinished. Check every required partition, even when one race has a winner. Verify the integrated result against the original acceptance checks.

Return the requested deliverable and one concise report. State how the work ran, the verdict, and the selection rule if used. Summarize each assignment's status and evidence in a table. Include confirmed issues, dropouts, and remaining gaps. Omit raw worker transcripts.
