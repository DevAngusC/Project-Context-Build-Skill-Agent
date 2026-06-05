# Example Project Context Patterns

Use these examples only for calibration. Do not copy their details into unrelated projects.

## Software / AI Example

Input:

```text
I want a ComfyUI custom node that captures another Windows app window and sends the image into a workflow. It should be stable, easy to install, and maybe support cropping. I do not need high FPS.
```

Expected interpretation:

- Tags: `software`, `ai_system`, `comfyui`, `custom_node`, `windows`, `image_processing`, `design_workflow`.
- Concept clarity: Partial.
- Output depth: Standard Context.
- Must-have goals: ComfyUI node loading, stable window capture, ComfyUI-compatible image output, clear Windows installation guidance.
- Key assumptions: polling-based capture is acceptable; crop can start as numeric or preview-assisted calibration.
- Key unknowns: ComfyUI distribution, capture library, crop UX, window selection behavior, display scaling.
- Immediate next action: prototype a minimal capture node and verify it loads in ComfyUI.

## Business / Knowledge Management Example

Input:

```text
Our company has too many SOPs, policies, onboarding docs, and shared-drive files. People keep asking the same questions. I want an internal AI assistant or knowledge base, but not a huge enterprise rollout yet.
```

Expected interpretation:

- Tags: `business`, `knowledge_base`, `ai_system`, `internal_tool`, `documentation`, `search`, `security`.
- Concept clarity: Partial.
- Output depth: Deep Context.
- Must-have goals: scoped document ingestion, grounded answers, source links, low-confidence behavior, small pilot scope.
- Key assumptions: source citation matters; access control is needed; unanswered questions should reveal content gaps.
- Key unknowns: document sources, permissions, pilot users, sensitive data, platform.
- Immediate next action: define pilot scope, document inventory, evaluation questions, and permission risks.

## Hardware / Design / Automation Example

Input:

```text
I want an ESP32-based workshop device that tracks temperature, humidity, and whether a ventilation fan is running. It should show status locally and maybe send alerts. Later I might want a dashboard.
```

Expected interpretation:

- Tags: `hardware`, `esp32`, `iot`, `sensors`, `workshop`, `environmental_monitoring`, `firmware`, `alerts`.
- Concept clarity: Partial.
- Output depth: Standard Context.
- Must-have goals: measure temperature and humidity, detect fan status, show local status, select safe hardware before firmware.
- Key assumptions: monitoring comes before control; fan detection should be non-invasive unless confirmed; wall power is likely.
- Key unknowns: fan type, detection method, accuracy needs, alert channel, enclosure, Wi-Fi, budget.
- Immediate next action: choose a safe fan detection approach and create a parts-selection plan.

