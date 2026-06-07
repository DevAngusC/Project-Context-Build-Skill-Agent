# Handoff Prompt Quality Guide

Use this guide when creating `CODEX_HANDOFF_PROMPT.md`.

The goal is to help the next Codex, Claude Code, Cursor, Gemini CLI, AI agent, or human implementer correctly understand the prepared context and produce the right next artifact without re-asking basic questions or inventing requirements.

Keep the generated handoff prompt platform-neutral unless the user explicitly targets Codex or another specific tool. The `CODEX_HANDOFF_PROMPT.md` file name is retained for package compatibility and should not be renamed unless the user asks for a new file contract.

## Required Contract

A high-quality handoff prompt must be a concise startup instruction. It must include:

1. **Read-first instruction**: Tell the next agent to read `PROJECT_CONTEXT.md` first.
2. **Source-of-truth rule**: State that `PROJECT_CONTEXT.md` controls over the handoff prompt summary.
3. **Mission**: State what the next agent is being asked to do now.
4. **Expected artifact**: Name the concrete output the next agent should produce.
5. **Context summary**: Briefly summarize what matters for starting, without repeating the full context.
6. **Do-not-assume list**: Explicitly list assumptions, unknowns, and open questions that must not be treated as confirmed.
7. **Immediate next step**: Give one concrete first action.
8. **Scope boundary**: State what should not be built or expanded yet.
9. **Verification expectation**: Tell the next agent what kind of check, review, or evidence should confirm the result.
10. **Ask-user condition**: State when the next agent should ask instead of proceeding.
11. **Language rule**: Use English for the handoff prompt.

## Quality Bar

The handoff prompt should be:

- Standalone enough to paste into a fresh thread.
- Short enough to be easy to scan.
- Specific enough to prevent the next agent from choosing the wrong task.
- Grounded in `PROJECT_CONTEXT.md` as the source of truth; when phase companion files exist, it may point to them as execution lenses.
- Clear about facts, assumptions, unknowns, and open questions.
- Actionable, with a concrete next deliverable.
- Conservative about scope.

Do not copy the full `PROJECT_CONTEXT.md` into the handoff prompt. The prompt should point to it and summarize only the operationally important parts.

The handoff prompt must not replace `PROJECT_CONTEXT.md`, repeat it, or add new project facts. It should only point to the source context, assign the next mission, and set scope boundaries.

When `PROJECT_CONTEXT.md` includes Readiness Interpretation, First Implementation Slice, Out Of Scope For First Build, or Acceptance Checks, use those sections as the basis for the handoff. The mission and expected output should match the readiness interpretation and first slice, scope boundary should reflect out-of-scope items, and verification should draw from acceptance checks.

When `PROJECT_CONTEXT_PHASES.md` or `PROJECT_CONTEXT_PHASE_N.md` files exist, the handoff prompt may tell the next agent to read them after `PROJECT_CONTEXT.md`. These phase files are phase-specific execution lenses and never override `PROJECT_CONTEXT.md`.

Keep control logic inside the skill, not inside the handoff prompt. Do not add output-mode fields, implementation-permission fields, baseline-control systems, phase-control systems, or similar meta-protocols unless the user explicitly asks for them.

The Project Context Builder's no-code boundary applies to this context-building skill only. Do not automatically transfer that boundary to the next agent. Write "do not write code" only when the user explicitly requests a documentation-only, planning-only, review-only, or decision-only handoff. If the expected output is implementation, state the implementation mission plainly after the next agent reads `PROJECT_CONTEXT.md` and respects the selected scope.

## Handoff Output Gate

Before finalizing `CODEX_HANDOFF_PROMPT.md`, verify:

- It is a standalone file or standalone markdown block.
- It tells the next agent or human to read `PROJECT_CONTEXT.md` first.
- It states that `PROJECT_CONTEXT.md` is the source of truth.
- It does not copy the full `PROJECT_CONTEXT.md`.
- It includes mission, expected output, already clarified context, do-not-assume items, open questions, immediate next step, scope boundary, verification, and ask-the-user-only-if conditions.
- If `PROJECT_CONTEXT.md` includes readiness interpretation, first implementation slice, out-of-scope items, or acceptance checks, it uses them to shape mission, scope, and verification.
- It does not replace `PROJECT_CONTEXT.md` or add new project facts.
- If it references phase companion files, it states that `PROJECT_CONTEXT.md` remains the source of truth.
- It does not expose output-mode fields, implementation-permission fields, baseline-control systems, phase-control systems, or similar meta-protocols unless explicitly requested.
- It does not block implementation merely because the context-building skill itself avoids writing code.
- It preserves the distinction between confirmed facts, assumptions, and unknowns.
- It is written in English.
- It does not ask the next agent to implement before reading the context.

## Lean Shape

```text
Read PROJECT_CONTEXT.md first.

Use PROJECT_CONTEXT.md as the source of truth for project direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, success metrics, readiness score, and recommended next actions.

Mission:
[What the next agent should do now.]

Expected output:
[The concrete artifact, plan, implementation, review, or decision the next agent should produce.]

Already clarified:
[Only the operationally important summary.]

Do not assume:
[Important assumptions, unknowns, or open questions that must not be treated as confirmed.]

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
- Transferring the Project Context Builder's no-code boundary to the next agent by default.
- Writing "do not write code" when the expected next output is implementation.
- Adding output-mode fields, implementation-permission fields, baseline-control systems, phase-control systems, or other meta-protocols by default.
- Adding new project facts in the handoff prompt instead of putting them in `PROJECT_CONTEXT.md`.
- Treating assumptions as confirmed requirements.
- Repeating the entire project context inside the handoff prompt.
- Omitting open questions.
- Omitting the expected output artifact.
- Omitting scope boundaries.
- Omitting verification expectations.
- Asking all open questions before attempting useful best-effort progress.
