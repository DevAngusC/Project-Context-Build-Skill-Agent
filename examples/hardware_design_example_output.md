# PROJECT_CONTEXT.md

## 1. Project Summary

This project is an ESP32-based workshop monitoring device that tracks temperature, humidity, and ventilation fan status. The MVP should provide local status visibility and optionally send alerts when conditions are outside acceptable ranges. The immediate need is a clear project context before selecting parts or writing firmware.

## 2. Original Idea

"I want to make a small ESP32-based device for a workshop that tracks temperature, humidity, and whether a ventilation fan is running. It should show the status locally and maybe send alerts. Later I might want a simple dashboard, but I mainly need a clear plan before I start buying parts or writing firmware."

## 3. Interpreted Project Direction

The project should begin as a small local IoT monitoring device with sensors, local display or indicator output, and a basic alert path. A dashboard can remain a later enhancement unless remote visibility is required for the MVP.

## 4. Project Tags

- hardware
- esp32
- iot
- sensors
- workshop
- environmental_monitoring
- automation
- firmware
- local_display
- alerts

## 5. Concept Clarity

Partial.

The monitored conditions and platform are clear, but exact sensor types, alert method, power source, enclosure, safety constraints, and dashboard expectations are not yet defined.

## 6. Output Depth Level

Standard Context.

The project combines hardware, firmware, local environment constraints, and optional networking, but it is still a focused MVP.

## 7. Confirmed Facts

- The device should use ESP32.
- The device is for a workshop.
- It should track temperature.
- It should track humidity.
- It should detect whether a ventilation fan is running.
- It should show status locally.
- Alerts may be useful.
- A dashboard may be added later.
- The user wants a clear plan before buying parts or writing firmware.

## 8. Assumptions

- Assumption: The workshop has Wi-Fi available if alerts or dashboard features are needed.
- Assumption: Local status could be shown with a small screen, LEDs, or both.
- Assumption: Fan status can be detected non-invasively, such as through current sensing, vibration sensing, or airflow sensing.
- Assumption: The first version should avoid controlling the fan unless explicitly required.
- Assumption: The device will be powered from a wall adapter rather than battery for reliability.

## 9. Unknowns

- Temperature and humidity accuracy requirements.
- Acceptable alert channels.
- Whether the fan is AC mains, DC, or another type.
- Whether fan detection may require electrical work.
- Power source and mounting location.
- Workshop dust, heat, vibration, or enclosure requirements.
- Whether data logging is needed.
- Whether remote access is required for MVP.

## 10. Problem Statement

The user needs a practical way to monitor workshop environmental conditions and ventilation status so they can see whether the space is safe, comfortable, or operating as expected without manually checking multiple devices.

## 11. Target Users

- Workshop owner or operator.
- People working in the workshop.
- Maintainer responsible for ventilation or safety checks.
- Future dashboard users if remote monitoring is added.

## 12. Usage Scenarios

- A workshop user glances at the device to see current temperature, humidity, and fan status.
- The device sends an alert if humidity rises above a defined threshold.
- The device warns if ventilation appears off while workshop conditions require airflow.
- A future dashboard shows recent readings and fan status history.
- Operating environment: workshop, local hardware device, possible local network, possible dusty or warm conditions.

## 13. Project Goals

### Must Have

- Measure workshop temperature.
- Measure workshop humidity.
- Detect ventilation fan running status.
- Show current status locally.
- Use ESP32 as the controller.
- Define a safe and realistic hardware plan before buying parts.

### Should Have

- Send alerts for defined threshold conditions.
- Log recent readings for troubleshooting.
- Use a simple enclosure suitable for a workshop.
- Keep wiring and maintenance straightforward.

### Nice To Have

- Add a simple dashboard.
- Add historical charts.
- Add multiple sensor nodes.
- Add fan control if safety and wiring requirements are later confirmed.

## 14. Functional Requirements

- The device must read temperature and humidity from a sensor.
- The device must detect whether the fan is running.
- The device must display or indicate current status locally.
- The device should compare readings against configurable thresholds.
- The device should send an alert when thresholds are exceeded if an alert channel is selected.
- The device should recover gracefully after power loss.
- The device should expose a path for future dashboard integration.

## 15. Non-Functional Requirements

- Reliability: The device should run unattended for long periods.
- Safety: Fan detection must avoid unsafe electrical work unless performed correctly.
- Maintainability: Sensors and wiring should be easy to inspect and replace.
- Usability: Local status should be understandable at a glance.
- Portability: The design should use commonly available ESP32-compatible components.
- Robustness: The enclosure and mounting should tolerate workshop conditions.
- Simplicity: The MVP should monitor before attempting control.

## 16. Constraints

- Hardware purchases should wait until detection method and accuracy needs are clarified.
- Fan status detection may be constrained by fan type and safety requirements.
- Wi-Fi availability affects alert and dashboard options.
- Workshop environment may require a dust-resistant enclosure.
- Time and budget are not yet specified.
- Dashboard work should remain later-stage unless remote visibility is required.

## 17. Required Skills

- ESP32 firmware development.
- Sensor selection and wiring.
- Basic electronics safety.
- Environmental sensing.
- Local display or LED status design.
- Alert integration if networking is used.
- Enclosure and mounting planning.

## 18. Recommended Tools And Technologies

- ESP32 development board.
- Temperature and humidity sensor such as SHT31, BME280, or DHT22 depending on accuracy and budget.
- Fan detection method selected after fan type is known.
- Small OLED display or status LEDs for local indication.
- Arduino IDE, PlatformIO, or ESP-IDF depending on developer preference.
- MQTT, webhook, email, or chat alert integration if alerts are needed.
- Simple web dashboard only after MVP monitoring works.

Avoid adding fan control, cloud storage, or a complex dashboard before validating sensor readings and fan detection.

## 19. Success Metrics

- Temperature and humidity readings update at a defined interval.
- Fan running status is detected correctly in repeated tests.
- Local display or indicators are readable in the workshop.
- Alerts are sent within a defined time when threshold conditions occur.
- The device restarts after power loss and resumes monitoring.
- Hardware cost stays within the user's chosen budget.
- The design can be assembled and maintained without unnecessary complexity.

### Acceptance Checks

- The fan type and safe detection method are identified before buying parts.
- The selected temperature and humidity sensor meets the user's required accuracy.
- The local status format is chosen and can show temperature, humidity, and fan status clearly.
- The power source, enclosure needs, and workshop mounting constraints are documented.
- A bench-test plan verifies readings, fan-status detection, restart behavior, and alert behavior if alerts are included.

## 20. Risks

- Fan detection may be unreliable if the sensing method is poorly matched to the fan.
- Electrical safety risk may exist if detecting AC fan status through wiring.
- Low-cost humidity sensors may drift or fail in workshop conditions.
- Dust or heat may reduce device reliability.
- Wi-Fi outages may prevent alerts.
- Adding a dashboard too early may distract from validating hardware.

## 21. Open Questions

- What type of ventilation fan is being monitored?
- Is non-invasive fan detection required?
- What temperature and humidity accuracy is acceptable?
- What local status format is preferred: screen, LEDs, buzzer, or a combination?
- What alert channel should be used?
- Is Wi-Fi reliable in the workshop?
- What is the target budget?
- Does the device need data logging from the first version?

## 22. Readiness Score

### Requirement Clarity

72/100.

The main monitoring goals are clear, but thresholds, display format, and alert behavior need detail.

### Feasibility

80/100.

An ESP32 monitoring device is feasible, assuming fan detection is selected safely.

### Technical Clarity

66/100.

Sensor readings are straightforward, but fan status detection depends heavily on fan type.

### Constraint Clarity

60/100.

Workshop environment is known, but budget, power, enclosure, Wi-Fi, and safety constraints need confirmation.

### Execution Readiness

68/100.

The next step should be parts and architecture planning, not firmware implementation yet.

### Overall Score

69/100.

The project is feasible and well suited for an MVP, but fan detection, safety, and hardware constraints must be clarified before buying parts.

### Readiness Interpretation

Clarify Before Implementation.

The next AI should not write firmware or finalize purchases yet. It should first produce a safe parts-selection and architecture plan that resolves fan type, detection method, sensor accuracy, power, enclosure, and alert decisions.

## 23. Recommended Next Actions

### First Implementation Slice

Create a safe MVP hardware architecture and parts-selection plan for ESP32 temperature, humidity, local status, and fan-status detection, including non-invasive detection options and a bench-test path.

### Out Of Scope For First Build

- Direct fan control.
- Unsafe or unverified AC wiring.
- Cloud dashboard implementation.
- Multi-node monitoring.
- Final enclosure fabrication before mounting and environment constraints are confirmed.

### Next Actions

- Identify the fan type and safe detection options.
- Define acceptable temperature and humidity accuracy.
- Choose local status display style.
- Decide whether alerts are required for MVP.
- Confirm workshop Wi-Fi and power availability.
- Create a parts shortlist and wiring plan.
- Build a bench prototype before installing in the workshop.
