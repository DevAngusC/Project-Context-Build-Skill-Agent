---
name: context-build
description: Build English implementation-ready PROJECT_CONTEXT.md and CODEX_HANDOFF_PROMPT.md documents from rough or clear project ideas, including ideas provided in Traditional Chinese or other non-English languages. Also use when the user asks to read an existing PROJECT_CONTEXT.md and regenerate, rebuild, refresh, rewrite, improve, or create only CODEX_HANDOFF_PROMPT.md from that context. Supports explicit response intensity controls such as light, standard, deep, max, or response_intensity settings. Use when the user asks to turn an idea into project context, clarify or scope a new project, define goals, requirements, constraints, risks, success metrics, readiness score, or create a platform-neutral AI handoff prompt compatible with Codex, Claude Code, Cursor, Gemini CLI, another AI agent, or a human implementer for software, AI, hardware, business workflow, knowledge base, database, design system, plugin, bot, app, automation, or cross-domain concepts. This is the underlying workflow skill behind the $project context build Project Context Build command. Do not use for simple factual questions, translation, small debugging tasks, isolated fixes, casual discussion, or direct implementation work where project context is already complete.
---

# Context Build

## Purpose

Turn an initial project idea into a structured `PROJECT_CONTEXT.md` that future implementers can use before writing code, buying hardware, designing workflows, or delegating work to another AI agent.

Do not implement the project. Clarify, expand, organize, and document it.

## Core Boundary

Keep the workflow focused:

```text
User idea -> clarified project context -> PROJECT_CONTEXT.md -> CODEX_HANDOFF_PROMPT.md
```

Do not turn this into a multi-agent operating system, orchestration framework, runtime tool, CLI, database, app, or automated execution system.

## Platform Compatibility Policy

The Codex skill command and `codex-skills/` packaging are Codex-specific. The context-building workflow and generated handoff prompt must remain usable by Codex, Claude Code, Gemini CLI, Cursor, another AI agent, or a human implementer.

Keep `CODEX_HANDOFF_PROMPT.md` as the required output file name for compatibility with the current package contract. Do not rename it, replace it, or create `AI_HANDOFF_PROMPT.md` / `AGENT_HANDOFF_PROMPT.md` unless the user explicitly requests a new file contract.

Write handoff prompt content in a platform-neutral way unless the user explicitly says the next implementer is Codex or another specific tool.

## Source Input Policy

Before generating output, classify the user's source input and choose the correct mode:

- **New idea or rough brief**: use the full context build workflow and produce both `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md`.
- **Existing `PROJECT_CONTEXT.md` plus a request to regenerate, rebuild, refresh, rewrite, improve, or create only a handoff prompt**: use Handoff-Only Mode and produce only `CODEX_HANDOFF_PROMPT.md`.
- **Existing `PROJECT_CONTEXT.md` plus a request to update, expand, or revise the project context itself**: treat `PROJECT_CONTEXT.md` as the source of truth for existing facts, then update the context only within the user's requested scope and regenerate `CODEX_HANDOFF_PROMPT.md`.
- **Mixed input with an existing context and new notes**: preserve `PROJECT_CONTEXT.md` as the source of truth for confirmed facts; treat new notes as proposed additions unless the user explicitly says they replace the existing context.
- **No usable idea, context, or source material**: ask the user for a project idea or `PROJECT_CONTEXT.md` instead of inventing a project.

Explicit mode language controls the decision. If the user says `handoff-only`, `only handoff prompt`, or `do not modify PROJECT_CONTEXT.md`, Handoff-Only Mode wins unless no useful source context exists. If the user asks for a full context build, use the full workflow.

Do not introduce new command names while resolving source input. Use the existing `$project-context-build` and `$project context build` command surface.

## Required Workflow

If the user asks to regenerate, rebuild, refresh, rewrite, improve, or create `CODEX_HANDOFF_PROMPT.md` from an existing `PROJECT_CONTEXT.md`, use **Handoff-Only Mode** instead of the full workflow.

1. Preserve the meaning of the user's original idea and translate or paraphrase it into English when needed.
2. Analyze the intent, problem, desired outcome, clarity level, and appropriate output depth.
3. Generate project tags.
4. Separate confirmed facts, assumptions, and unknowns.
5. Deepen goals into Must Have, Should Have, and Nice To Have.
6. Identify target users, usage scenarios, user journey, frequency, and operating environment.
7. Extract functional and non-functional requirements.
8. Identify constraints: budget, time, hardware, software, knowledge, legal/compliance, maintenance, team, and data availability.
9. Recommend only useful skills, tools, and technologies. Avoid over-engineering.
10. Define measurable success metrics.
11. List risks, unknowns, assumptions, and open questions.
12. Score readiness from 0 to 100 across requirement clarity, feasibility, technical clarity, constraint clarity, execution readiness, and overall score.
13. Produce a ready-to-copy handoff prompt for the next AI agent or human implementer.
14. Write that prompt into a standalone `CODEX_HANDOFF_PROMPT.md`.
15. Run the self-review checklist before finalizing.

## Handoff-Only Mode

Use this mode when `PROJECT_CONTEXT.md` already exists or the user provides an existing project context and asks for a new handoff prompt.

In this mode:

1. Read the existing `PROJECT_CONTEXT.md` first.
2. Treat `PROJECT_CONTEXT.md` as the source of truth.
3. Do not rewrite, reinterpret, or modify `PROJECT_CONTEXT.md` unless the user explicitly asks.
4. Extract the operationally important details: project direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, readiness score, recommended next actions, and open questions.
5. Read `references/handoff-prompt-quality-guide.md` and `references/codex-handoff-prompt-template.md` if they are not already in context.
6. Generate or update only `CODEX_HANDOFF_PROMPT.md`.
7. Keep the handoff prompt in English.
8. Preserve the distinction between confirmed facts, assumptions, and unknowns.
9. Include clear `Do not assume`, `Scope boundary`, `Verification`, and `Ask the user only if` sections.
10. If `PROJECT_CONTEXT.md` is missing, empty, unreadable, or too incomplete to support a useful handoff prompt, ask for the context file or produce a clearly labeled best-effort prompt only from the provided material.

## Response Intensity Controls

The user can explicitly control output intensity. Explicit intensity always overrides automatic depth selection.

Recognize command-style controls:

- `$project context build light`
- `$project context build standard`
- `$project context build deep`
- `$project context build max`
- `$project context build handoff-only light`
- `$project context build handoff-only standard`
- `$project context build handoff-only deep`
- `$project context build handoff-only max`

Recognize setting-style controls:

```yaml
response_intensity: light
```

```yaml
response_intensity: standard
```

```yaml
response_intensity: deep
```

```yaml
response_intensity: max
```

Intensity meanings:

- **light**: concise but complete. Keep every required section, use shorter bullets, limit speculative expansion, and focus on the minimum useful context.
- **standard**: balanced default. Produce a complete, implementation-ready context with normal detail.
- **deep**: expanded analysis. Add stronger requirement decomposition, risks, constraints, scenarios, open questions, and rationale while still avoiding implementation work.
- **max**: most exhaustive context-building pass. Use only when explicitly requested. Explore edge cases, stakeholder implications, dependency risks, readiness blockers, and future-proofing in more detail.

Intensity does not change the core boundaries:

- Always keep generated deliverables in English.
- Always preserve confirmed facts, assumptions, and unknowns as separate categories.
- Always produce the required files for the active mode.
- Never invent facts to satisfy a higher intensity.
- Never turn the skill into implementation, task execution, or runtime automation.

## Interaction Policy

Do not block on clarification by default.

If information is missing, produce a best-effort draft, clearly mark assumptions, list unknowns, and recommend next actions.

Ask follow-up questions before generating the document only when a useful draft is impossible without the missing information.

## Output Depth Selection

If no explicit response intensity is provided, choose one depth level automatically:

- **Lightweight Context**: small tools, scripts, automations, or personal utilities.
- **Standard Context**: normal software projects, hardware projects, AI apps, business workflows, design systems, plugins, bots, or databases.
- **Deep Context**: multi-domain, high-risk, business-critical, long-term, enterprise, AI, or stakeholder-heavy systems.

Explain the choice in the generated document. If the user provided an explicit intensity, record that intensity instead of claiming it was automatically selected.

## Required Output

Generate two deliverables:

1. A complete `PROJECT_CONTEXT.md` using the exact section structure from `references/project-context-template.md`.
2. A standalone `CODEX_HANDOFF_PROMPT.md` containing the handoff prompt in a copy-friendly format.

In Handoff-Only Mode, generate only `CODEX_HANDOFF_PROMPT.md`.

Before writing the final document, read `references/project-context-template.md` if the structure is not already in context.

Use English for all generated output. If the user writes the project idea in Traditional Chinese or another non-English language, translate or paraphrase the project content into English while preserving the user's meaning.

## Artifact Update Policy

Respect the active mode when creating or updating artifacts:

- **Full Context Build**: create or update `PROJECT_CONTEXT.md` using the exact 23-section structure, then create or update a standalone `CODEX_HANDOFF_PROMPT.md`.
- **Handoff-Only Mode**: read `PROJECT_CONTEXT.md` first and create or update only `CODEX_HANDOFF_PROMPT.md`. Do not modify `PROJECT_CONTEXT.md`, even to clean up formatting, unless the user explicitly asks.
- **Chat-only response**: if files are not being written, show `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md` as clearly separated markdown blocks for full mode, or show only `CODEX_HANDOFF_PROMPT.md` for handoff-only mode.
- **Existing files**: do not silently change the artifact contract or create alternate file names. State which artifacts were created, updated, or intentionally left unchanged.

Never append the handoff prompt as a final section inside `PROJECT_CONTEXT.md`. `PROJECT_CONTEXT.md` must end at `## 23. Recommended Next Actions`; the handoff prompt belongs only in `CODEX_HANDOFF_PROMPT.md`.

Keep `CODEX_HANDOFF_PROMPT.md` as the required handoff file name unless the user explicitly requests a different file contract.

## Fact Policy

Never convert assumptions into confirmed facts.

Use these categories strictly:

- **Confirmed Facts**: only information explicitly provided by the user.
- **Assumptions**: reasonable interpretations made to create a useful draft.
- **Unknowns**: missing information that may affect implementation, cost, risk, scope, design, or success.

If an assumption matters, include it in open questions for confirmation.

## Handoff Prompt Requirements

Before writing `CODEX_HANDOFF_PROMPT.md`, read `references/handoff-prompt-quality-guide.md` if the guide is not already in context.

The standalone `CODEX_HANDOFF_PROMPT.md` must tell the next AI or human:

- What has already been clarified.
- Which file to read first.
- That `PROJECT_CONTEXT.md` is the source of truth.
- What mission the next agent should perform.
- What the next agent should produce.
- What must not be assumed.
- Which open questions remain.
- What the immediate next step should be.
- What scope boundaries must be respected.
- What verification or review should prove the result is correct.
- When to ask the user instead of proceeding.

`CODEX_HANDOFF_PROMPT.md` should be short, standalone, and ready to paste into a fresh AI-agent thread, including Codex when Codex is the next implementer. It should still point the next agent to read `PROJECT_CONTEXT.md` first.

## Output Quality Gate

Before finalizing, the output must pass this gate:

- The selected mode matches the Source Input Policy.
- The Artifact Update Policy was followed.
- Generated deliverables are written in English.
- `PROJECT_CONTEXT.md` uses the exact required 23 sections and ends at `## 23. Recommended Next Actions`.
- `PROJECT_CONTEXT.md` does not contain an embedded handoff prompt section.
- `CODEX_HANDOFF_PROMPT.md` is standalone, concise, copy-friendly, and points the next agent or human to read `PROJECT_CONTEXT.md` first.
- `CODEX_HANDOFF_PROMPT.md` states that `PROJECT_CONTEXT.md` is the source of truth.
- `CODEX_HANDOFF_PROMPT.md` includes mission, expected output, already clarified context, do-not-assume items, open questions, immediate next step, scope boundary, verification, and ask-the-user-only-if conditions.
- Confirmed facts, assumptions, unknowns, inferences, open questions, and recommendations are not mixed.
- Higher intensity did not invent facts or expand into implementation.
- The response did not create new command aliases, runtime automation, implementation code, or unrelated project-management behavior.

If the gate fails, revise the output before finalizing. If a required source is missing, state the limitation clearly and produce only a labeled best-effort artifact when useful.

## Self-Review Checklist

Before finalizing, verify:

- Source input was classified correctly.
- Active mode is correct.
- Artifact update behavior matches the active mode.
- Original idea meaning is preserved in English.
- Interpreted direction is reasonable.
- Assumptions are clearly marked.
- Unknowns are separate from assumptions.
- Open questions are listed.
- Goals are prioritized.
- Requirements are actionable.
- Constraints are realistic.
- Success metrics are measurable.
- Risks are realistic.
- Readiness score is justified.
- Handoff prompt is usable.
- Handoff prompt follows the quality guide.
- Handoff-Only Mode does not modify `PROJECT_CONTEXT.md`.
- `PROJECT_CONTEXT.md` ends at section 23 and does not embed the handoff prompt.
- The next AI can continue without asking the same basic questions.
- The response does not jump into implementation.
- `CODEX_HANDOFF_PROMPT.md` is present when files are being created, or shown as a separate markdown block when responding in chat.

## References

- `references/project-context-template.md`: exact required `PROJECT_CONTEXT.md` output structure. Read this before producing a full project context.
- `references/codex-handoff-prompt-template.md`: standalone handoff prompt structure. Read this when creating `CODEX_HANDOFF_PROMPT.md`.
- `references/handoff-prompt-quality-guide.md`: quality criteria for making the handoff prompt actionable, grounded, and safe for the next agent.
- `references/example-project-contexts.md`: compact examples for software/AI, business knowledge, and hardware/design contexts. Read this when tone, depth, or domain calibration is useful.
