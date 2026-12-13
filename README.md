# MonoCruize: Self-Balancing One-Wheeled Electric Commute Device

An embedded closed-loop attitude control and propulsion system for a compact, one-wheeled personal electric vehicle (PEV). Developed as a B.Tech Capstone Project in Electronics and Telecommunication Engineering at Rajarambapu Institute of Technology (2025–26).

**Publication:** Published in *International Journal of Scientific Research in Engineering and Management (IJSREM)*, Vol. 09, Issue 12, Dec 2025 — DOI: `10.55041/IJSREM55067`

---

### System Architecture & Specifications

| Subsystem | Component / Specification |
| :--- | :--- |
| **Microcontroller** | ESP32 (Dual-Core Tensilica LX6, up to 240 MHz) |
| **Inertial Sensor** | MPU6050 6-DOF IMU (3-Axis Accelerometer + 3-Axis Gyroscope via I2C) |
| **Propulsion** | 350 W, 36 V Brushless DC (BLDC) Hub Motor with Electronic Speed Controller (ESC) |
| **Power System** | 36 V, 7.8 Ah (~281 Wh) Lithium-Ion Battery Pack with Integrated BMS |
| **Wheel & Chassis** | Custom 3D-printed two-piece rim, polyurethane-filled 10x5.5-6 tire, metal-wood hybrid frame |
| **Estimated Range** | Up to 20 km per charge |

---

### Control & Firmware Overview
- **Sensor Fusion:** Acquires 6-axis motion data over I2C (`GPIO 32 / GPIO 33`) and applies complementary filtering to fuse short-term gyroscope angular rate with long-term accelerometer gravity reference, minimizing drift and vibration noise.
- **Closed-Loop Attitude Control:** Computes tilt error relative to the vertical equilibrium setpoint ($0^\circ$) and executes a continuous PID control loop with ramp-scaled motor output (`500–1000 Hz` target loop rate) to drive the BLDC ESC without overshoot.
- **Dynamic Performance:** Stabilizes tilt within a $\pm 2^\circ$ operating band and recovers from external step disturbances in under `200 ms`.
- **Prototyping Progression:** Validated initial threshold-based balancing (`> 20°` tilt trigger) on a NodeMCU + MPU6050 proof-of-concept before migrating to continuous ESP32 PID control.

---

### Repository Structure
```text
monocruize-self-balancing-ev/
├── firmware/           # ESP32 sensor acquisition, tilt estimation, and motor control code
├── docs/               # Published IJSREM paper (DOI: 10.55041/IJSREM55067) and block diagrams
├── hardware/           # Custom 3D-printed rim CAD renders and prototype build photos
├── LICENSE             # MIT License
└── README.md
