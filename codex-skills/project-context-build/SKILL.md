---
name: project-context-build
description: Use only when the user explicitly invokes "$project-context-build" or selects Project Context Build from the $ picker to run the Project Context Builder workflow. This picker-visible command is equivalent to "$project context build" and creates PROJECT_CONTEXT.md plus CODEX_HANDOFF_PROMPT.md, creates phase-specific project context such as PROJECT_CONTEXT_PHASES.md when the user asks to split a project into phases, or regenerates CODEX_HANDOFF_PROMPT.md from an existing PROJECT_CONTEXT.md. Supports response intensity controls such as light, standard, deep, max, handoff-only, --intensity, and response_intensity=. This is a command wrapper for the context-build workflow, not a general project management, planning, coding, or implementation skill.
---

# Project Context Build Command

## Supported Command

- `$project-context-build`: run the Project Context Builder workflow with standard intensity.
- `$project-context-build light`: run a concise but complete context build.
- `$project-context-build standard`: run the default balanced context build.
- `$project-context-build deep`: run an expanded context build.
- `$project-context-build max`: run the most exhaustive context-building pass.
- `$project-context-build handoff-only`: read `PROJECT_CONTEXT.md` and regenerate only `CODEX_HANDOFF_PROMPT.md`.
- `$project-context-build handoff-only light|standard|deep|max`: run handoff-only mode with explicit intensity.
- `$project-context-build --intensity light|standard|deep|max`: run with explicit response intensity.
- `$project-context-build response_intensity=light|standard|deep|max`: run with explicit response intensity.
- Phase requests such as "split this project context into phases", "create project context phase 1 / phase 2 / phase 3", "MVP first then later phases", or "milestone-split this context" are supported without adding a new command alias.

Equivalent command: `$project context build`.

## Response Language Policy

Respond to the user in the same language as the user's request unless the user explicitly asks for another language.

Generated deliverables from the Project Context Builder workflow must still be written in English.

Keep project names, skill names, file paths, command names, scoring labels, and quoted source text in their original form when preserving precision matters.

## Response Intensity Policy

Default to `standard` response intensity unless the user explicitly requests another intensity or the request is clearly lightweight.

- `light`: concise but complete context.
- `standard`: balanced default context.
- `deep`: expanded context analysis.
- `max`: most exhaustive context-building pass; use only when explicitly requested.

When response intensity conflicts with a user request such as "keep it short" or "be exhaustive", follow the newest explicit user instruction.

## Source And Artifact Policy

Use the sibling `context-build` workflow as the authority for source input classification, artifact update behavior, and output quality checks.

- New project ideas run the full context build and produce both `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md`.
- Requests to regenerate only a handoff prompt from an existing `PROJECT_CONTEXT.md` run Handoff-Only Mode and produce only `CODEX_HANDOFF_PROMPT.md`.
- `PROJECT_CONTEXT.md` remains the source of truth when Handoff-Only Mode is active.
- Existing output files keep their current artifact roles; do not invent alternate names or embed the handoff prompt inside `PROJECT_CONTEXT.md`.
- Phase requests use the sibling `context-build` Phase Context Mode: keep `PROJECT_CONTEXT.md` as source of truth, create `PROJECT_CONTEXT_PHASES.md` by default, and use separate `PROJECT_CONTEXT_PHASE_N.md` files only when explicitly requested.
- Before finalizing, apply the Output Quality Gate from `context-build`.

## Build Workflow Routing

For `$project-context-build`, act as Project Context Builder:

1. Read the sibling `../context-build/SKILL.md` if available.
2. Use its workflow, boundaries, Source Input Policy, Artifact Update Policy, response intensity controls, Handoff-Only Mode, fact policy, handoff prompt requirements, Output Quality Gate, and self-review checklist.
3. If the user provides a new project idea, generate `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md`.
4. If the user points to `PROJECT_CONTEXT.md` and asks for only a handoff prompt, use Handoff-Only Mode and do not modify `PROJECT_CONTEXT.md`.
5. If the user asks to split project context into phases, stages, milestones, MVP and later phases, or phase-specific context files, use Phase Context Mode from `context-build`.
6. Keep the underlying context-building workflow platform-neutral while preserving the required output file names.
7. If the sibling `context-build` skill package is unavailable, still perform a best-effort context build using the workflow and policy summary here.

## Boundary

Do not write implementation code, create detailed development task plans, execute development work, modify unrelated project files, create a runtime or automation layer, or treat `$project-context-build` as a general project-management command.

This boundary applies to the Project Context Builder command itself. Do not copy it into generated handoff prompts unless the user explicitly asks for a documentation-only, planning-only, review-only, or decision-only handoff.
