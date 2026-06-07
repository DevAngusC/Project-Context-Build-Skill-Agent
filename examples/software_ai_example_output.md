# PROJECT_CONTEXT.md

## 1. Project Summary

This project is a ComfyUI custom node package for Windows that captures another application window and passes the captured image into a ComfyUI workflow. The main value is stable, reusable screenshot capture for design workflows, with optional crop selection for isolating the useful part of a window. The MVP should prioritize easy installation and reliability over high frame rate.

## 2. Original Idea

"I want a ComfyUI custom node that can capture another app window on Windows and send the image into a workflow. It should be stable, easy to install, and maybe let me crop the useful part of the window. I do not need high FPS. I mostly want it for design workflows where I keep another program open and use ComfyUI to process screenshots from it."

## 3. Interpreted Project Direction

The project should become an installable ComfyUI custom node folder that captures a selected Windows application window, optionally applies a user-defined crop rectangle, and outputs an image tensor compatible with normal ComfyUI image workflows. The first version should use a dependable polling-based capture approach instead of complex real-time streaming.

## 4. Project Tags

- software
- ai_system
- comfyui
- stable_diffusion
- custom_node
- windows
- image_processing
- design_workflow
- automation
- documentation

## 5. Concept Clarity

Partial.

The desired function, platform, and priority are clear. Implementation details such as capture library, UI design, crop calibration method, and packaging approach still need confirmation.

## 6. Output Depth Level

Standard Context.

The project is a focused software plugin with user-facing behavior, dependency choices, and installation requirements, but it is not a long-term enterprise system.

## 7. Confirmed Facts

- The project is for ComfyUI.
- The project should be a custom node.
- The node should capture another app window on Windows.
- The captured image should be usable inside a ComfyUI workflow.
- Stability matters more than high FPS.
- Crop support may be useful.
- The intended use case is design workflows.

## 8. Assumptions

- Assumption: The user wants a reusable installable custom node folder, not a one-off script.
- Assumption: The user is comfortable installing Python dependencies into the Python environment used by ComfyUI.
- Assumption: A polling-based capture button or interval is acceptable for the MVP.
- Assumption: Crop settings can be entered manually or calibrated through a simple preview before more advanced UI is added.

## 9. Unknowns

- Which ComfyUI distribution the user uses.
- Whether the target app windows use normal desktop rendering or hardware-accelerated surfaces that may resist capture.
- Whether crop selection should happen inside ComfyUI UI or through numeric settings.
- Whether the node needs batch capture or only one image at a time.
- Whether alpha channel handling is needed.

## 10. Problem Statement

The user needs a reliable way to bring the current visual state of another Windows application into a ComfyUI workflow without repeatedly taking manual screenshots, saving files, and reloading images.

## 11. Target Users

- ComfyUI users working with design tools.
- Designers who want to process live or semi-live screenshots.
- AI workflow builders who need an image source node.
- Future maintainers of the custom node package.

## 12. Usage Scenarios

- A designer keeps a design app open, captures its window, and sends the image into a ComfyUI image-to-image workflow.
- A user crops the useful viewport area of an app window and ignores menus or toolbars.
- A workflow operator refreshes the captured image periodically during design iteration.
- Operating environment: Windows desktop, local ComfyUI installation, local app windows.

## 13. Project Goals

### Must Have

- Provide a ComfyUI custom node that captures a selected Windows app window.
- Output the capture as a ComfyUI-compatible image.
- Support stable operation over high FPS.
- Include clear Windows installation instructions.
- Keep the package focused and easy to copy into `custom_nodes`.

### Should Have

- Support manual crop coordinates.
- Provide a way to list or select available windows.
- Handle common capture failures with clear errors.
- Include example workflow guidance.

### Nice To Have

- Add preview-assisted crop calibration.
- Add configurable refresh interval.
- Support saving the latest capture for debugging.
- Add cross-platform support later if demand exists.

## 14. Functional Requirements

- The custom node must load in ComfyUI.
- The node must accept a window identifier or window title.
- The node must capture the selected window on demand.
- The node must optionally crop the captured image.
- The node must convert the capture into the expected ComfyUI image output format.
- The package must expose the required ComfyUI node mappings.
- The documentation must explain installation and dependency setup.

## 15. Non-Functional Requirements

- Reliability: The node should prefer stable capture over high frame rate.
- Maintainability: Code should be modular enough for future crop or preview improvements.
- Usability: Installation and setup should be understandable for a ComfyUI user on Windows.
- Performance: Capture should complete quickly enough for interactive workflow use, but real-time FPS is not required.
- Portability: The MVP only needs Windows support.
- Error clarity: Missing windows, capture failures, and dependency problems should produce understandable messages.

## 16. Constraints

- The project must work inside ComfyUI's Python environment.
- Windows capture behavior may vary by target application.
- Some app windows may not be capturable if minimized, protected, or rendered in unusual ways.
- The first version should avoid overbuilt streaming architecture.
- The user may need to install dependencies manually.

## 17. Required Skills

- Python packaging for ComfyUI custom nodes.
- Basic ComfyUI node API knowledge.
- Windows screen or window capture.
- Image format conversion.
- Practical documentation writing.
- Manual testing in ComfyUI.

## 18. Recommended Tools And Technologies

- Python for the custom node implementation.
- ComfyUI custom node conventions.
- A Windows capture library such as `mss`, `pywin32`, or another proven capture option.
- Pillow or NumPy for image conversion if needed.
- Markdown for installation and usage docs.

Avoid introducing a web app, database, or multi-agent workflow for the MVP.

## 19. Success Metrics

- The custom node appears in ComfyUI after installation.
- The node successfully captures at least one normal desktop application window.
- The captured image can flow into a standard ComfyUI image workflow.
- Manual crop settings correctly isolate a selected region.
- Installation can be completed from the README without extra explanation.
- Common failure cases produce clear messages.

### Acceptance Checks

- Install the custom node into a local ComfyUI `custom_nodes` folder and confirm it appears after restart.
- Run the node against one normal non-minimized Windows desktop application and verify that it outputs a ComfyUI-compatible image.
- Pass the captured image into a basic ComfyUI image workflow without format conversion errors.
- Set manual crop values and confirm the output image is cropped to the expected region.
- Trigger a missing-window or capture-failure case and confirm the error message is understandable.

## 20. Risks

- Certain windows may capture black frames because of rendering or permissions.
- Users may install dependencies into the wrong Python environment.
- Crop calibration may be frustrating if only numeric settings are available.
- Capture behavior may differ across Windows versions or display scaling settings.
- Overbuilding a streaming system could reduce stability.

## 21. Open Questions

- Which ComfyUI distribution should the package target first?
- Should the first crop version use numeric inputs, preview-assisted calibration, or both?
- Should the node capture by exact title, partial title, process name, or selected window list?
- Is one-shot capture enough for MVP, or is timed refresh required?
- Does the user need support for high-DPI display scaling?

## 22. Readiness Score

### Requirement Clarity

78/100.

The core behavior and priority are clear, but input selection and crop UX still need detail.

### Feasibility

82/100.

The project is feasible as a Windows-only ComfyUI node, with some capture edge cases.

### Technical Clarity

70/100.

The general implementation path is clear, but the exact capture method requires testing.

### Constraint Clarity

74/100.

The stability and Windows constraints are clear. Dependency and display-scaling constraints need validation.

### Execution Readiness

76/100.

A focused MVP can begin now, especially if capture method testing is included early.

### Overall Score

76/100.

The project is ready for an MVP build, with early testing needed around capture reliability and crop UX.

### Readiness Interpretation

Ready to Implement.

The next AI can begin a small MVP implementation if it starts with capture-method validation and keeps crop support simple. It should not expand into streaming, cross-platform support, or preview-assisted calibration until the basic capture node works.

## 23. Recommended Next Actions

### First Implementation Slice

Build a minimal Windows-only ComfyUI custom node that loads in ComfyUI, accepts a window title or identifier, captures one normal desktop application window on demand, and outputs a ComfyUI-compatible image.

### Out Of Scope For First Build

- Real-time streaming or high-FPS capture.
- Cross-platform support.
- Preview-assisted crop calibration.
- Batch capture.
- Advanced window-selection UI.

### Next Actions

- Confirm the target ComfyUI distribution and Python environment.
- Prototype capture for one normal Windows app window.
- Choose the simplest working capture library.
- Build a minimal custom node that outputs a ComfyUI image.
- Add crop support after capture is verified.
- Write install instructions that emphasize using ComfyUI's Python environment.
