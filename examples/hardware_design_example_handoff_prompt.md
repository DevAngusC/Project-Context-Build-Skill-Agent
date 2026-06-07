# CODEX_HANDOFF_PROMPT.md

## Handoff Prompt

Read `PROJECT_CONTEXT.md` first.

Use `PROJECT_CONTEXT.md` as the source of truth for the project direction, confirmed facts, assumptions, unknowns, requirements, constraints, risks, success metrics, readiness score, and recommended next actions.

Mission:
Plan the safe MVP architecture for an ESP32 workshop monitoring device that tracks temperature, humidity, and ventilation fan status.

Expected output:
A parts-selection and architecture plan that compares safe fan detection options and identifies what must be confirmed before firmware or purchasing.

Already clarified:
The project is an ESP32 workshop monitoring MVP for temperature, humidity, and ventilation fan status. The first phase should plan safe hardware and monitoring before buying parts or writing firmware.

Do not assume:
Do not assume the fan can be wired into directly, the fan can be controlled, the alert channel is chosen, the display style is chosen, or the power and enclosure constraints are known.

Open questions:
Confirm fan type, safe fan detection method, sensor accuracy, local status format, alert channel, Wi-Fi reliability, budget, and data logging needs.

Immediate next step:
Create a safe parts-selection and architecture plan, including fan detection options and tradeoffs, before writing firmware or buying components.

Scope boundary:
Do not assume direct fan wiring, fan control, cloud dashboards, or complex automation until fan type, safety constraints, and MVP needs are confirmed.

Verification:
Confirm the plan includes sensor choices, fan detection tradeoffs, safety notes, local status options, alert options, and a bench-test path.

Ask the user only if:
The fan type, safety requirements, or power constraints are too unclear to propose safe non-invasive detection options.

## Source Context

- Read first: `PROJECT_CONTEXT.md`
- Context status: Feasible but hardware constraints need confirmation.
- Open questions remain: Yes, especially fan detection, safety, power, enclosure, and alert behavior.
