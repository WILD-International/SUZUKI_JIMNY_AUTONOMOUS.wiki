# Suzuki Jimny Autonomous Vehicle — Technical Wiki

Welcome to the technical documentation for the autonomous Suzuki Jimny control system.

This Wiki brings together the **system architecture, Jetson/ROS 2 software, Arduino control boards, actuator modules, operating procedures, and current robustness TODOs** in one place.

The documentation is organized so that this page gives the overview, while the individual pages contain the detailed implementation notes.

---

## Start Here

If this is your first time working with the vehicle, read the documentation in this order:

1. **[System Architecture](System-Architecture)** — understand how the Jetson, USB links, CAN network and Arduino boards work together.
2. **[Jetson Setup & Operation](Jetson)** — learn how to connect, boot, access and start the vehicle computer.
3. **[ROS 2 Nodes](ROS2-Nodes)** — understand the ROS 2 / MAVLink / serial-control software and the current two-USB architecture.
4. Read the individual board/module pages as required.
5. Check **[Robustness, Known Issues & TODOs](RobustnessTODO)** before modifying or testing the system.

---

## System at a Glance

```mermaid
flowchart LR

    HOST["Jetson / ROS 2 Host"]

    SB["SteerfBoard<br/>Supervisor + CAN Gateway"]
    AX["AxelBrake<br/>Longitudinal Controller"]
    BR["Brake Board<br/>Brake Actuator"]
    ST["Steering Board<br/>Steering Controller"]

    CAN["500 kbit/s CAN Bus"]

    TH["Accelerator"]
    BK["Brake Pedal"]
    STR["Jimny EPS / Steering"]

    HOST <-->|"USB0"| SB
    HOST <-->|"USB1"| ST

    SB <--> CAN
    AX <--> CAN
    BR <--> CAN
    ST --> CAN

    AX --> TH
    AX -->|"Brake %"| BR
    BR --> BK
    ST --> STR
```

The current system uses a **hybrid 2-USB + CAN architecture**:

```text
USB0:
Jetson ↔ SteerfBoard

USB1:
Jetson ↔ Steering Board

CAN:
SteerfBoard ↔ AxelBrake ↔ Brake Board
          ↘ Steering telemetry
```

For the complete communication, heartbeat and mode logic, see **[System Architecture](System-Architecture)**.

---

## Vehicle Computer & Software

### [Jetson Setup & Operation](Jetson)

Hardware connections, SSH access, boot procedure, USB-port verification, ROS startup commands and safe shutdown.

### [ROS 2 Nodes](ROS2-Nodes)

Detailed documentation of the ROS 2 / MAVLink software stack and the transition from the original single-channel architecture to the current two-USB design.

---

## Arduino Boards & Actuator Modules

### [SteerfBoard](SteerfBoard)

Central supervisory board responsible for:

- host ↔ CAN communication;
- MANUAL / AUTO / EMERGENCY state;
- emergency input;
- board heartbeat supervision;
- relay logic;
- velocity and GPS forwarding.

### [Accelerator / AxelBrake Module](Accelerator-Module)

Longitudinal velocity controller responsible for:

- vehicle-speed PID;
- accelerator PWM;
- brake-demand generation;
- parking-brake logic;
- longitudinal safety behavior.

### [Brake Module](Brake-Module)

Dedicated autonomous brake actuator documentation, including:

- NEMA-34 stepper system;
- mechanical installation;
- DQ860HA driver;
- wiring;
- automatic homing;
- CAN brake-percentage control;
- safety and watchdog behavior.

### [Steering Board](Steering-Board)

Steering development history and current low-level controller, including:

- Jimny EPS signal spoofing;
- encoder feedback;
- MCP4728 DAC;
- local steering PID;
- USB serial steering control;
- CAN telemetry.

---

## Development Status

### [Robustness, Known Issues & TODOs](RobustnessTODO)

Current work still required to improve the system, including:

- steering behavior during EMERGENCY and recovery;
- restart/recovery handling;
- Steering Board I2C isolation;
- physical mode-switching buttons;
- temporary sensor-ground workaround.

This page should be checked before making hardware or safety-related changes.

---

## Documentation Map

```text
Home
│
├── System Architecture
│
├── Jetson / Vehicle Computer
│   ├── Jetson Setup & Operation
│   └── ROS 2 Nodes
│
├── Arduino / Vehicle Control
│   ├── SteerfBoard
│   ├── Accelerator / AxelBrake
│   ├── Brake Module
│   └── Steering Board
│
└── Development
    └── Robustness, Known Issues & TODOs
```

Use the sidebar to move between pages at any time.
