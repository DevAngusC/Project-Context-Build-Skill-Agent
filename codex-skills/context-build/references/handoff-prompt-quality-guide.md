# Handoff Prompt Quality Guide

Use this guide when creating `CODEX_HANDOFF_PROMPT.md`.

The goal is to help the next Codex, Claude Code, Cursor, Gemini CLI, AI agent, or human implementer correctly understand the prepared context and produce the right next artifact without re-asking basic questions or inventing requirements.

Keep the generated handoff prompt platform-neutral unless the user explicitly targets Codex or another specific tool. The `CODEX_HANDOFF_PROMPT.md` file name is retained for package compatibility and should not be renamed unless the user asks for a new file contract.

## Required Contract

A high-quality handoff prompt must include:

1. **Read-first instruction**: Tell the next agent to read `PROJECT_CONTEXT.md` first.
2. **Source-of-truth rule**: State that `PROJECT_CONTEXT.md` controls over the handoff prompt summary.
3. **Mission**: State what the next agent is being asked to do now.
4. **Expected artifact**: Name the concrete output the next agent should produce.
5. **Clarified context summary**: Briefly summarize what has already been clarified.
6. **Do-not-assume list**: Explicitly list assumptions, unknowns, and open questions that must not be treated as confirmed.
7. **Open-question handling**: Tell the next agent whether to proceed best-effort or ask questions first.
8. **Immediate next step**: Give one concrete first action.
9. **Scope boundary**: State what should not be built or expanded yet.
10. **Verification expectation**: Tell the next agent what kind of check, review, or evidence should confirm the result.
11. **Language rule**: Use English for the handoff prompt.

## Quality Bar

The handoff prompt should be:

- Standalone enough to paste into a fresh thread.
- Short enough to be easy to scan.
- Specific enough to prevent the next agent from choosing the wrong task.
- Grounded only in `PROJECT_CONTEXT.md`.
- Clear about facts, assumptions, unknowns, and open questions.
- Actionable, with a concrete next deliverable.
- Conservative about scope.

Do not copy the full `PROJECT_CONTEXT.md` into the handoff prompt. The prompt should point to it and summarize only the operationally important parts.

## Handoff Output Gate

Before finalizing `CODEX_HANDOFF_PROMPT.md`, verify:

- It is a standalone file or standalone markdown block.
- It tells the next agent or human to read `PROJECT_CONTEXT.md` first.
- It states that `PROJECT_CONTEXT.md` is the source of truth.
- It does not copy the full `PROJECT_CONTEXT.md`.
- It includes mission, expected output, already clarified context, do-not-assume items, open questions, immediate next step, scope boundary, verification, and ask-the-user-only-if conditions.
- It preserves the distinction between confirmed facts, assumptions, and unknowns.
- It is written in English.
- It does not ask the next agent to implement before reading the context.

## Canonical Structure

```text
Read PROJECT_CONTEXT.md first.

Use PROJECT_CONTEXT.md as the source of truth for project direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, success metrics, readiness score, and recommended next actions.

Mission:
[What the next agent should do now.]

Expected output:
[The concrete artifact, plan, implementation, review, or decision the next agent should produce.]

Already clarified:
[Brief summary of settled direction, goals, requirements, or constraints.]

Do not assume:
[Important assumptions, unknowns, or open questions that must not be treated as confirmed.]

Open questions:
[Key open questions and whether they block progress.]

Immediate next step:
[One concrete first action.]

Scope boundary:
[What not to build, decide, or expand yet.]

Verification:
[How the next agent should check or prove the result is correct.]

Ask the user only if:
[Critical blockers that make useful progress impossible.]
```

## Anti-Patterns

Avoid:

- "Continue this project" without a concrete mission.
- Telling the next agent to implement before it has read `PROJECT_CONTEXT.md`.
- Treating assumptions as confirmed requirements.
- Repeating the entire project context inside the handoff prompt.
- Omitting open questions.
- Omitting the expected output artifact.
- Omitting scope boundaries.
- Omitting verification expectations.
- Asking all open questions before attempting useful best-effort progress.
