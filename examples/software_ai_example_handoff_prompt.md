# CODEX_HANDOFF_PROMPT.md

## Handoff Prompt

Read `PROJECT_CONTEXT.md` first.

Use `PROJECT_CONTEXT.md` as the source of truth for the project direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, success metrics, readiness score, and recommended next actions.

Mission:
Plan and begin the MVP implementation path for a Windows ComfyUI custom node that captures another application window and outputs the captured image into a ComfyUI workflow.

Expected output:
A focused implementation plan or initial custom-node package, depending on the user's next request, with clear verification steps for ComfyUI loading and capture behavior.

Already clarified:
The project is a focused Windows ComfyUI custom node package that captures another app window and outputs the image to a ComfyUI workflow. Stability matters more than high FPS, and crop support is useful but still needs UX decisions.

Do not assume:
Do not assume the exact capture library, crop UI, window selection behavior, ComfyUI distribution, or display-scaling support is already decided.

Open questions:
Confirm the target ComfyUI distribution, window selection method, crop workflow, refresh behavior, and high-DPI needs.

Immediate next step:
Inspect ComfyUI custom node conventions, then prototype a minimal capture node and verify that it loads in ComfyUI.

Scope boundary:
Do not build a streaming system, web app, database, or multi-agent workflow. Keep the MVP focused on stable Windows window capture for ComfyUI.

Verification:
Confirm the node loads in ComfyUI, captures at least one normal desktop application window, and outputs a ComfyUI-compatible image.

Ask the user only if:
The target ComfyUI environment, capture permissions, or target window behavior makes useful capture prototyping impossible.

## Source Context

- Read first: `PROJECT_CONTEXT.md`
- Context status: MVP-ready with capture and crop implementation questions.
- Open questions remain: Yes, mainly around capture method and crop UX.
