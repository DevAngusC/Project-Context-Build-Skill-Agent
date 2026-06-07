---
name: project
description: Use only when the user explicitly writes "$project expand" to run the Project Expansion Agent command, or "$project context build" to run the Project Context Builder command. "$project expand" reviews high-level project opportunities, risks, scope-control concerns, and future directions. "$project context build" creates PROJECT_CONTEXT.md and CODEX_HANDOFF_PROMPT.md, creates phase-specific project context when the user asks to split context into phases, or regenerates CODEX_HANDOFF_PROMPT.md from an existing PROJECT_CONTEXT.md. This is a command router for project-expansion and context-build workflows, not a general project management, coding, planning, or execution skill.
---

# Project Command

## Supported Command

- `$project expand`: run the Project Expansion Agent workflow.
- `$project expand quick`: run a concise Project Expansion review.
- `$project expand standard`: run the default balanced Project Expansion review.
- `$project expand deep`: run the full Project Expansion review.
- `$project expand --strength quick|standard|deep`: run with explicit response strength.
- `$project expand strength=quick|standard|deep`: run with explicit response strength.
- `$project expand set strength quick|standard|deep`: set thread-local response strength for later Project Expansion responses.
- `$project context build`: run the Project Context Builder workflow.
- `$project-context-build`: picker-visible direct command equivalent to `$project context build`.
- `$project context build light`: run a concise but complete context build.
- `$project context build standard`: run the default balanced context build.
- `$project context build deep`: run an expanded context build.
- `$project context build max`: run the most exhaustive context-building pass.
- `$project context build handoff-only`: read `PROJECT_CONTEXT.md` and regenerate only `CODEX_HANDOFF_PROMPT.md`.
- `$project context build handoff-only light|standard|deep|max`: run handoff-only mode with explicit intensity.
- `$project context build --intensity light|standard|deep|max`: run with explicit response intensity.
- `$project context build response_intensity=light|standard|deep|max`: run with explicit response intensity.
- `$project context build` also handles phase requests such as "split this project context into phases", "create project context phase 1 / phase 2 / phase 3", or "MVP first then later phases" without adding a new subcommand.

If the user invokes `$project` with any subcommand other than `expand` or `context build`, say that only `$project expand` and `$project context build` are currently supported.

## Response Language Policy

Respond in the same language as the user's request unless the user explicitly asks for another language.

Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.

If source documents are in English but the user asks in another language, explain and summarize in the user's language while preserving important original terms.

## External Research Policy

Do not assume external research is allowed. If external research would improve the review, list it as an open question unless the user explicitly authorizes research.

## Expand Response Strength Policy

For detailed strength behavior, read `../project-expansion/references/project-expansion-strength-policy.md` when available.

Default to `standard` response strength unless the user explicitly requests another strength or the request is clearly lightweight.

- `brief` or `quick`: concise review with top signals, top recommendations, key risks, key open questions, and a one-line boundary self-check.
- `standard`: balanced default review with a compact current-state summary, facts/assumptions/unknowns, 3 to 5 scored recommendations, key defer items, open questions, and handoff summary.
- `deep`: full Project Expansion Review using the complete template, detailed reasoning, future direction map, defer list, downstream handoff, and boundary self-check.

If the user says to set a response strength, treat it as thread-local for later Project Expansion responses in the same conversation. Do not write persistent settings files unless the user explicitly asks for persistent configuration.

When response strength conflicts with a user request such as "keep it short" or "be exhaustive", follow the newest explicit user instruction.

## Context Build Response Intensity Policy

For `$project context build`, default to `standard` response intensity unless the user explicitly requests another intensity or the request is clearly lightweight.

- `light`: concise but complete context.
- `standard`: balanced default context.
- `deep`: expanded context analysis.
- `max`: most exhaustive context-building pass; use only when explicitly requested.

Generated deliverables from the Context Build workflow must be written in English.

When response intensity conflicts with a user request such as "keep it short" or "be exhaustive", follow the newest explicit user instruction.

For source input classification, artifact update behavior, and final output checks, use the Source Input Policy, Artifact Update Policy, and Output Quality Gate from the sibling `context-build` workflow when available.

## Expand Workflow

For `$project expand`, act as Project Expansion Agent:

1. Read the provided project context, roadmap, milestone summary, handoff, idea, or equivalent source material.
2. If the user points to `PROJECT_CONTEXT.md`, treat it as the source of truth.
3. Separate confirmed facts, assumptions, unknowns, inferences, and recommendations.
4. Summarize the current project state before proposing directions.
5. Identify overlooked opportunities, possible feature directions, emerging risks, future development paths, and scope-control concerns.
6. Score recommendations with impact, effort, risk, confidence, strategic fit, time horizon, and suggested disposition.
7. Include a downstream handoff summary for a human, planning agent, or orchestrator agent.
8. End with a boundary self-check confirming that no code, detailed task plan, or execution work was produced.

## Context Build Workflow

For `$project context build`, act as Project Context Builder:

1. Read the sibling `../context-build/SKILL.md` if available.
2. Use its workflow, boundaries, Source Input Policy, Artifact Update Policy, response intensity controls, Handoff-Only Mode, fact policy, handoff prompt requirements, Output Quality Gate, and self-review checklist.
3. If the user provides a new project idea, generate `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md`.
4. If the user points to `PROJECT_CONTEXT.md` and asks for only a handoff prompt, use Handoff-Only Mode and do not modify `PROJECT_CONTEXT.md`.
5. If the user asks to split project context into phases, stages, milestones, MVP and later phases, or phase-specific context files, use Phase Context Mode from `context-build`.
6. Keep the underlying context-building workflow platform-neutral while preserving the required output file names.
7. If the sibling `context-build` skill package is unavailable, still perform a best-effort context build using the workflow and policy summary here.

## Boundary

Do not write implementation code, create detailed development task plans, execute development work, modify unrelated project files, assume external research is allowed, or create a runtime or automation layer.

For `$project context build`, this boundary applies to the context-building command itself. Do not copy it into generated handoff prompts unless the user explicitly asks for a documentation-only, planning-only, review-only, or decision-only handoff.

## Reference Routing

When a full review is needed and the sibling `project-expansion` skill package is available, read:

- `../project-expansion/SKILL.md`
- `../project-expansion/references/project-expansion-strength-policy.md`
- `../project-expansion/references/project-expansion-review-template.md`
- `../project-expansion/references/project-expansion-agent.md` when the request is strategic, ambiguous, or milestone-level

If those files are unavailable, still produce a best-effort Project Expansion review using the workflow above.

When a context build is needed and the sibling `context-build` skill package is available, read:

- `../context-build/SKILL.md`
- `../context-build/references/project-context-template.md`
- `../context-build/references/handoff-prompt-quality-guide.md`

If those files are unavailable, still produce a best-effort Project Context Build using the workflow above.
