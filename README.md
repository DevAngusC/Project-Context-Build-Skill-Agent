# Project Context Build Skill Agent

Project Context Build Skill Agent is a documentation-first Codex skill package that turns a rough project idea into a structured project context and a standalone AI handoff prompt.

It is designed for moments when an idea is promising but still incomplete. Instead of jumping straight into implementation, the skill clarifies the idea, separates facts from assumptions, identifies requirements and risks, and produces reusable documents that a future AI agent or human collaborator can read before building.

This package is intentionally focused:

```text
Idea -> clarified project context -> PROJECT_CONTEXT.md -> CODEX_HANDOFF_PROMPT.md
```

It is not a runtime, orchestrator, bot, CLI app, database, or multi-agent operating system.

## Canonical Behavior Source

The canonical runtime specification is:

```text
codex-skills/context-build/SKILL.md
```

The wrapper skills, router skill, README, and agent overview should route to or mirror that file. If behavior ever conflicts, update `codex-skills/context-build/SKILL.md` first and then synchronize the wrappers and installed Codex skill folders.

## What This Skill Produces

The skill produces two primary artifacts, plus optional phase companion context when the user asks to split the project into phases.

### PROJECT_CONTEXT.md

`PROJECT_CONTEXT.md` is the complete project design context. It captures the interpreted project direction and the information needed before implementation begins.

It always uses a fixed 23-section structure:

1. Project Summary
2. Original Idea
3. Interpreted Project Direction
4. Project Tags
5. Concept Clarity
6. Output Depth Level
7. Confirmed Facts
8. Assumptions
9. Unknowns
10. Problem Statement
11. Target Users
12. Usage Scenarios
13. Project Goals
14. Functional Requirements
15. Non-Functional Requirements
16. Constraints
17. Required Skills
18. Recommended Tools And Technologies
19. Success Metrics
20. Risks
21. Open Questions
22. Readiness Score
23. Recommended Next Actions

The document must end at section 23. The handoff prompt is not embedded inside `PROJECT_CONTEXT.md`.

To make the context more useful for downstream implementation, the fixed structure also includes:

- `Acceptance Checks` under section 19, so success metrics can become concrete implementation verification.
- `Readiness Interpretation` under section 22, using `Ready to Implement`, `Prototype Only`, or `Clarify Before Implementation`.
- `First Implementation Slice`, `Out Of Scope For First Build`, and `Next Actions` under section 23.

### CODEX_HANDOFF_PROMPT.md

`CODEX_HANDOFF_PROMPT.md` is a standalone prompt for the next AI agent or human implementer.

Despite the file name, the prompt content is platform-neutral by default. It can be used with Codex, Claude Code, Gemini CLI, Cursor, another AI agent, or a human collaborator.

The handoff prompt tells the next implementer:

- Read `PROJECT_CONTEXT.md` first.
- Treat `PROJECT_CONTEXT.md` as the source of truth.
- What mission to perform next.
- What concrete output to produce.
- What has already been clarified.
- What must not be assumed.
- Which open questions remain.
- What immediate next step to take.
- What scope boundaries to respect.
- How to verify or review the result.
- When to ask the user instead of proceeding.

The handoff prompt is a concise startup instruction. It does not replace `PROJECT_CONTEXT.md`, repeat the full context, or add new project facts. Its job is to point to the source context, name the next mission, and set scope boundaries.

The Project Context Builder's no-code boundary applies to the skill itself. It should not automatically become a no-code boundary for the next agent. If the next expected output is implementation, the mission and expected output should simply say so after the next agent reads `PROJECT_CONTEXT.md` and respects the selected scope.

If phase companion files exist, the handoff prompt may point to them as phase-specific execution lenses. `PROJECT_CONTEXT.md` remains the source of truth and phase files do not override it.

When `PROJECT_CONTEXT.md` includes Readiness Interpretation, First Implementation Slice, Out Of Scope For First Build, or Acceptance Checks, the handoff prompt should use them to shape the next mission, scope boundary, and verification expectations.

### Optional PROJECT_CONTEXT_PHASES.md

When the user asks to split a project context into phases, stages, milestones, MVP-first delivery, or `phase 1 / phase 2 / phase 3`, the skill can also produce `PROJECT_CONTEXT_PHASES.md`.

`PROJECT_CONTEXT_PHASES.md` is a companion context file. It is not a replacement for `PROJECT_CONTEXT.md`.

It should:

- Point back to `PROJECT_CONTEXT.md` as the source of truth.
- Organize the context into phase-specific slices.
- Include phase purpose, relevant facts, assumptions, unknowns, included goals, deferred goals, dependencies, risks, exit criteria, and handoff notes.
- Avoid detailed implementation tasks, tickets, estimates, owners, or timelines unless the user explicitly asks for a separate planning workflow.

If the user explicitly requests separate phase files, the skill can create predictable files such as `PROJECT_CONTEXT_PHASE_1.md`, `PROJECT_CONTEXT_PHASE_2.md`, and `PROJECT_CONTEXT_PHASE_3.md`.

## Primary Codex Commands

The picker-visible command is:

```text
$project-context-build
```

The shared router form is also supported:

```text
$project context build
```

Both forms use the same underlying workflow.

## Command Examples

Full project context build:

```text
Use $project-context-build standard to turn this project idea into PROJECT_CONTEXT.md and CODEX_HANDOFF_PROMPT.md:

[your project idea]
```

Concise but complete build:

```text
$project-context-build light
```

Expanded build:

```text
$project-context-build deep
```

Most exhaustive build:

```text
$project-context-build max
```

Regenerate only the handoff prompt from an existing context:

```text
$project-context-build handoff-only
Read PROJECT_CONTEXT.md and regenerate CODEX_HANDOFF_PROMPT.md only.
Do not modify PROJECT_CONTEXT.md.
```

Equivalent shared router examples:

```text
$project context build standard
$project context build handoff-only deep
$project context build --intensity max
$project context build response_intensity=deep
```

Phase context example:

```text
$project-context-build standard
Split this project context into Phase 1, Phase 2, and Phase 3 companion context.
```

## Response Intensity Controls

The skill supports explicit response intensity levels:

- `light`: concise but complete. Keeps every required section while limiting speculative detail.
- `standard`: balanced default. Suitable for most software, AI, hardware, workflow, plugin, bot, database, or design-system ideas.
- `deep`: expanded analysis. Adds stronger decomposition of requirements, risks, constraints, scenarios, and open questions.
- `max`: most exhaustive context-building pass. Use only when explicitly requested.

Intensity changes output depth only. It does not change the artifact contract, language rule, or implementation boundary.

## Source Input Policy

The skill first classifies the user's source material.

- New idea or rough brief: use the full context build workflow and produce both `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md`.
- Existing `PROJECT_CONTEXT.md` plus a request to regenerate, rebuild, refresh, rewrite, improve, or create only a handoff prompt: use Handoff-Only Mode and produce only `CODEX_HANDOFF_PROMPT.md`.
- Existing `PROJECT_CONTEXT.md` plus a request to update or revise the project context itself: treat `PROJECT_CONTEXT.md` as the source of truth for existing facts, update only the requested context scope, and regenerate `CODEX_HANDOFF_PROMPT.md`.
- New idea or existing context plus a request to split project context into phases, stages, milestones, MVP-first delivery, or phase-specific context files: use Phase Context Mode and create phase companion context while preserving `PROJECT_CONTEXT.md` as the source of truth.
- Mixed input with an existing context and new notes: preserve `PROJECT_CONTEXT.md` as the source of truth for confirmed facts and treat new notes as proposed additions unless the user explicitly says they replace the context.
- No usable idea or context: ask the user for source material instead of inventing a project.

If the user says `handoff-only`, `only handoff prompt`, or `do not modify PROJECT_CONTEXT.md`, Handoff-Only Mode wins unless no useful source context exists.

## Artifact Update Policy

The output contract is strict.

- Full Context Build creates or updates `PROJECT_CONTEXT.md`, then creates or updates a standalone `CODEX_HANDOFF_PROMPT.md`.
- Handoff-Only Mode reads `PROJECT_CONTEXT.md` first and creates or updates only `CODEX_HANDOFF_PROMPT.md`.
- Handoff-Only Mode must not modify `PROJECT_CONTEXT.md`.
- Phase Context Mode creates `PROJECT_CONTEXT_PHASES.md` by default, or separate `PROJECT_CONTEXT_PHASE_N.md` files only when explicitly requested.
- Phase Context Mode must not modify an existing `PROJECT_CONTEXT.md` unless the user explicitly asks to update the source context.
- Phase Context Mode from an existing context does not regenerate `CODEX_HANDOFF_PROMPT.md` unless the user asks for a handoff or full context build output. If the handoff is intentionally left unchanged, the final response must say so and recommend a handoff-only refresh when the existing handoff may now be stale.
- The handoff prompt must not be appended to `PROJECT_CONTEXT.md`.
- `CODEX_HANDOFF_PROMPT.md` remains the required handoff file name unless the user explicitly requests a different file contract.
- The final response should state which artifacts were created, updated, or intentionally left unchanged.

## Output Quality Gate

Before finalizing, the skill verifies that:

- The selected mode matches the source input.
- The artifact update policy was followed.
- Generated deliverables are written in English.
- `PROJECT_CONTEXT.md` uses the exact 23-section structure.
- `PROJECT_CONTEXT.md` ends at `## 23. Recommended Next Actions`.
- `PROJECT_CONTEXT.md` does not contain an embedded handoff prompt.
- `PROJECT_CONTEXT.md` includes Acceptance Checks under Success Metrics.
- `PROJECT_CONTEXT.md` includes Readiness Interpretation under Readiness Score.
- `PROJECT_CONTEXT.md` includes First Implementation Slice, Out Of Scope For First Build, and Next Actions under Recommended Next Actions.
- `CODEX_HANDOFF_PROMPT.md` is standalone and points to `PROJECT_CONTEXT.md`.
- `CODEX_HANDOFF_PROMPT.md` states that `PROJECT_CONTEXT.md` is the source of truth.
- `CODEX_HANDOFF_PROMPT.md` does not repeat, replace, or silently extend `PROJECT_CONTEXT.md`.
- `CODEX_HANDOFF_PROMPT.md` does not expose output-mode fields, implementation-permission fields, baseline-control systems, phase-control systems, or similar meta-protocols unless explicitly requested.
- `CODEX_HANDOFF_PROMPT.md` does not block implementation by default merely because the context-building skill itself avoids writing code.
- Confirmed facts, assumptions, unknowns, inferences, open questions, and recommendations are not mixed.
- Higher intensity did not invent facts or expand into implementation.
- Phase companion context, when requested, points back to `PROJECT_CONTEXT.md`, avoids contradiction, and does not become a detailed implementation task plan.
- The response did not create new command aliases, runtime automation, implementation code, or unrelated project-management behavior.

## Language Policy

Generated deliverables are written in English by default.

If the user writes the original idea in Traditional Chinese or another non-English language, the skill translates or paraphrases the project content into English while preserving the user's meaning.

The assistant can still respond conversationally in the user's language outside the generated deliverables.

## Platform Compatibility

The Codex skill command and `codex-skills/` packaging are Codex-specific.

The workflow and generated documents are platform-neutral. `PROJECT_CONTEXT.md` and `CODEX_HANDOFF_PROMPT.md` can be handed to:

- Codex
- Claude Code
- Gemini CLI
- Cursor
- Another AI agent
- A human implementer

The file name `CODEX_HANDOFF_PROMPT.md` is retained as the current package contract for compatibility.

## When To Use This Skill

Use this skill for:

- New project ideas
- Vague product concepts
- Software tools
- AI applications
- Business workflows
- Knowledge bases
- Databases
- Hardware projects
- Design automation
- Plugins
- Bots
- Internal tools
- Cross-domain project concepts

## When Not To Use This Skill

Do not use this skill for:

- Simple factual questions
- Translation-only requests
- Small debugging tasks
- Single isolated fixes
- Casual discussion
- Direct implementation work where project context is already complete
- Runtime orchestration or multi-agent framework construction

## Repository Structure

```text
project-context-builder-agent/
  README.md
  PROJECT_CONTEXT_BUILDER_AGENT.md
  templates/
    PROJECT_CONTEXT_TEMPLATE.md
  examples/
    software_ai_example_input.md
    software_ai_example_output.md
    software_ai_example_handoff_prompt.md
    business_knowledge_example_input.md
    business_knowledge_example_output.md
    business_knowledge_example_handoff_prompt.md
    hardware_design_example_input.md
    hardware_design_example_output.md
    hardware_design_example_handoff_prompt.md
    regenerate_handoff_from_context_input.md
  codex-skills/
    project-context-build/
      SKILL.md
      agents/
        openai.yaml
    project/
      SKILL.md
      agents/
        openai.yaml
    context-build/
      SKILL.md
      agents/
        openai.yaml
      references/
        project-context-template.md
        handoff-prompt-quality-guide.md
        example-project-contexts.md
```

## Install In Codex

Copy these folders into your Codex skills directory:

```text
codex-skills/project-context-build -> C:\Users\<you>\.codex\skills\project-context-build
codex-skills/context-build -> C:\Users\<you>\.codex\skills\context-build
codex-skills/project -> C:\Users\<you>\.codex\skills\project
```

After installation, open Codex and search the `$` picker for:

```text
Project Context Build
```

The direct command is:

```text
$project-context-build
```

## Included Skill Packages

### project-context-build

Picker-visible command wrapper.

Use this when you want a clear `$` picker entry named `Project Context Build`.

### context-build

Underlying workflow package.

This contains the full Project Context Builder workflow, source input policy, artifact update policy, response intensity controls, fact policy, handoff prompt requirements, and output quality gate.

### project

Shared command router.

This supports:

```text
$project context build
```

It may also coexist with other `$project ...` command workflows.

## Handoff-Only Mode

Handoff-Only Mode is useful when `PROJECT_CONTEXT.md` already exists and only the prompt for the next AI or human needs to be rebuilt.

In this mode:

- `PROJECT_CONTEXT.md` is read first.
- `PROJECT_CONTEXT.md` is treated as the source of truth.
- `PROJECT_CONTEXT.md` is not modified.
- Only `CODEX_HANDOFF_PROMPT.md` is created or updated.

## Design Philosophy

This skill exists to prevent premature implementation.

It helps future implementers start from a clearer brief by making the project context explicit:

- What is confirmed
- What is assumed
- What is unknown
- What should be built first
- What should not be assumed
- What risks and constraints matter
- What success should look like

The skill stays intentionally small and documentation-first. Add templates, examples, or checklists only when they improve context quality. Avoid turning it into an execution system unless that becomes a separate, explicit project.

## Version

Initial public release: `v1.0`

Current local updates refine phase-context behavior, lean handoff prompt behavior, and installed Codex skill synchronization beyond the initial `v1.0` release.
