# Fire Bird V — Autonomous White-Line & IoT Digital Twin

A real-time, zero-dependency browser **Digital Twin** modeling the **NEX Robotics Fire Bird V** autonomous platform with a **3-channel IR optical white-line sensor array**, tunable **differential-drive PID controller**, interactive ultrasonic obstacle injection, and live **W3C SSN/SOSA semantic JSON-LD telemetry**.

**Live Demo:** [prajwalkt18.github.io/firebird-v-iot-digital-twin](https://prajwalkt18.github.io/firebird-v-iot-digital-twin/)

## Engineering Highlights
- **3-Channel IR White-Line Array:** Samples Left, Center, and Right optical reflectance probes (`0–255` ADC scale) ahead of the differential axle every 60fps animation frame.
- **Live PID & PWM Kinematics:** Tune $K_p, K_i, K_d$ and base motor PWM live across three track topologies (*Endurance Oval*, *Crossover Figure-8*, and *Hairpin Chicane*).
- **Semantic IoT Telemetry (`JSON-LD`):** Streams structured sensor observations and finite-state machine (`LINE_TRACKING`, `LINE_SEARCH_SWEEP`, `ULTRASONIC_HALT`) telemetry inspired by W3C SSN/SOSA IoT ontologies.

## Author
**Prajwal K Trivedi** — ROBOTHÓN State-Level Robotics Finalist · IIIT-Bangalore IoT Ontology Research Intern · [Portfolio](https://prajwalkt18.github.io/) · [GitHub](https://github.com/prajwalkt18)
