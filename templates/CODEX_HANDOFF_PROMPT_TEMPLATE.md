# CODEX_HANDOFF_PROMPT.md

## Handoff Prompt

Provide a ready-to-copy prompt for Codex, Claude Code, Gemini CLI, Cursor, another AI agent, or a human collaborator.

Keep the prompt platform-neutral unless the user explicitly says the next implementer is Codex or another specific tool.

Write the entire handoff prompt in English, even when the original user idea was provided in another language.

The prompt should include:

- Which file to read first.
- A source-of-truth rule that says `PROJECT_CONTEXT.md` controls over this summary.
- The next agent's mission.
- The expected output artifact.
- What has already been clarified.
- What the next implementer should produce.
- What must not be assumed.
- Which open questions remain.
- What the immediate next step should be.
- The scope boundary.
- The expected verification or review step.
- When to ask the user instead of proceeding.

Example structure:

```text
Read PROJECT_CONTEXT.md first.

Use it as the source of truth for the project direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, success metrics, and readiness score.

Mission:
[what the next agent should do now]

Expected output:
[the concrete artifact, plan, implementation, review, or decision the next agent should produce]

What has already been clarified:
[brief summary]

Do not assume:
[important assumptions or unknowns that must not be treated as confirmed]

Open questions:
[key open questions]

Immediate next step:
[specific next action for the next AI agent or human implementer]

Scope boundary:
[what not to build, decide, or expand yet]

Verification:
[how the next agent should check or prove the result is correct]

Ask the user only if:
[critical blockers that make useful progress impossible]
```

## Source Context

- Read first: `PROJECT_CONTEXT.md`
- Context status: [brief status]
- Open questions remain: [yes/no + brief note]
