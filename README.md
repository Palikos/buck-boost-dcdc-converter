# buck-boost-dcdc-converter
# 4-Switch Synchronous Buck-Boost CC/CV Battery Charger with Bidirectional Output Isolation

> **Status:** Schematic & LTspice Verification Completed | PCB Layout In Progress

![LTspice Schematic](docs/ltspice_schematic.png)
*(Replace with an exported high-resolution PNG of your LTspice schematic or 3D PCB render)*

## 1. Project Information

| Parameter | Description |
|---|---|
| Author | Kacper Pawlikowski |
| Affiliation | AGH University of Krakow (Student Research Club) |
| System Role | CC/CV Battery Charging Stage with Active Bus Isolation (for Dual Charge/Discharge Cell Testing Systems) |
| Power Topology | 4-Switch Synchronous Buck-Boost (CC/CV Regulation) |
| Main Power Controller | Texas Instruments LM5176 (Wide-$V_{\text{IN}}$ Buck-Boost Controller) |
| Host Digital Control | Texas Instruments Microcontroller (3.3 V logic, I2C / SPI / UART) |
| EDA & Simulation Tools | LTspice (custom symbols built from vendor SPICE netlists), KiCad / Altium Designer |
| Project Status | Simulation Verified (PCB Layout Ongoing) |

## 2. Project Overview

I designed a high-efficiency, digitally supervised **4-switch synchronous buck-boost DC/DC converter** operating as the **Constant-Current / Constant-Voltage (CC/CV) charging stage** in a modular battery/cell testing system. Built around the **Texas Instruments LM5176** controller and supervised by a **Texas Instruments microcontroller** (3.3 V logic via I2C/SPI/UART), the converter operates smoothly across buck, buck-boost, and boost regions for an input voltage range of **5 V – 35.2 V** and a regulated output up to **35.2 V** at **$\ge 80\text{ W}$** continuous power (target current up to **10 A**, minimum acceptable **6 A**).

Because the same cell/battery bus is shared with a **separate controlled discharging section**, the charging stage must be completely isolated whenever the system transitions to discharging or standby mode. I based the initial power-stage and compensation design on the **Texas Instruments LM5176 datasheet typical application**, and then extended it with three key custom features:
- **External CC/CV Regulation Loop:** Added a high-side current-sense amplifier (`LT6105`) and error amplifier (`LT1638`) with diode OR-ing (`1N4148`) into the `FB` pin, enabling seamless switching between Constant Current (CC) and Constant Voltage (CV) charging profiles.
- **Bidirectional Output Isolation Stage:** Integrated back-to-back N-channel MOSFETs (`M5`, `M6`) driven by an isolated photovoltaic driver (`VOM1271`), allowing the microcontroller to physically disconnect the converter from the battery bus during controlled discharging or idle states — preventing reverse current, parasitic cell drain, and interference with the discharging section.
- **Custom LTspice Modeling:** Created custom `.asy` symbols directly from manufacturer SPICE netlists (`.lib`/`.sub` models for `LM5176_TRANS`, `FDB045AN08A0`, `VOM1271`, `T2N7002AK_G0_00`, and `RB218T150NZ`) to perform realistic transient and startup verification.

## 3. Design Requirements & Key Specifications

### Electrical Specifications

| Parameter | Target Requirement | Achieved / Simulated Design | Notes |
|---|---|---|---|
| Input Voltage ($V_{\text{in}}$) | 5 V – 35.2 V | 4.5 V – 35.2 V | UVLO rising threshold set to $\approx 4.48\text{ V}$ |
| Output Voltage ($V_{\text{out}}$) | 0 V – 35.2 V | **0.8 V – 35.2 V** (CV) / **0 V** (isolated) | Hardware CV ceiling set to $36.28\text{ V}$; `0.8 V` minimum due to LM5176 $V_{\text{REF}}$; true `0 V` at bus via output disconnect |
| Output Current ($I_{\text{out}}$) | 0 A – 10 A (6 A min. acceptable) | **0 A** (isolated) / CC up to **10 A** | `0.30 V/A` current sense scaling ($3.0\text{ V}$ at $10\text{ A}$); low-mA CC floor limited by CSA offset |
| Continuous Output Power | $\ge 80\text{ W}$ | $\ge 80\text{ W}$ (up to $\sim 200\text{ W}$ at higher $V_{\text{in}}$) | Peak inductor current limit set to $20\text{ A}$ via $5\text{ m}\Omega$ shunt |
| Efficiency ($\eta$) | $> 80\%$ | $> 85\%\text{–}94\%$ (mode-dependent) | Low-$R_{\text{DS(on)}}$ MOSFETs ($4.5\text{ m}\Omega$) |
| Switching Frequency ($f_{\text{sw}}$) | Fixed frequency | $\approx 300\text{ kHz}$ | Set via $R_4 = 43.1\text{ k}\Omega$ on `RT_SYNC` |
| Digital Control & Logic | I2C / SPI / UART, 3.3 V | 3.3 V GPIO / DAC interface (TI MCU) | Isolated disconnect (`V_GPIO2`) & converter `EN` control |

### Project Milestones

- [x] System specification & power-stage sizing based on the TI LM5176 datasheet typical application.
- [x] Creation of custom LTspice symbols from vendor SPICE netlists (`LM5176`, `VOM1271`, `FDB045AN08A0`, `T2N7002AK`, `RB218T150NZ`).
- [x] Full schematic capture including external CC/CV loop (`LT6105` + `LT1638`) and back-to-back bus isolation (`VOM1271`).
- [x] LTspice transient verification (`startup`, logic enable gating, load step, and isolation switching).
- [ ] 4-layer PCB layout (minimizing switching hot loops, Kelvin sensing for `R11`/`R12`, thermal vias).
- [ ] Hardware bring-up, efficiency sweep, and thermal characterization.

## 4. System Architecture

```mermaid
flowchart LR
    VIN["Input Supply<br/>5 V – 35.2 V"] --> HBRIDGE["4-Switch Buck-Boost Stage<br/>4x FDB045AN08A0 + L1 (6.8 µH)<br/>R11 (5 mΩ Peak Sense)"]
    HBRIDGE --> COUT["Output Filter<br/>3x 15 µF + 180 µF"]
    COUT --> R12["Output Shunt<br/>R12 (5 mΩ)"]
    R12 --> ISO["Bidirectional Disconnect<br/>Back-to-Back M5, M6<br/>(2x FDB045AN08A0)"]
    ISO --> BAT["Shared Cell / Battery Bus<br/>(BAT_PLUS)"]
    DISCH["Separate Controlled<br/>Discharging Section<br/>(External Module)"] -.->|"Active when M5/M6 OPEN"| BAT

    subgraph CTRL["Texas Instruments Power & Digital Control"]
        MCU["TI Microcontroller<br/>3.3 V Logic (I2C/SPI/UART)"]
        LM5176["TI LM5176 Controller<br/>(f_sw ≈ 300 kHz)"]
        VOM["VOM1271<br/>Photovoltaic Driver"]
    end

    subgraph FEEDBACK["CC / CV Feedback Loops"]
        VDIV["CV Divider<br/>RfTOP = 88.7 kΩ<br/>RfBOT = 2 kΩ"]
        CSA["LT6105 High-Side CSA<br/>Gain = 60 V/V (0.30 V/A)"]
        ERR["LT1638 CC Error Amp<br/>+ 1N4148 OR-ing Diode"]
    end

    MCU -->|"3.3 V Enable via T2N7002"| LM5176
    MCU -->|"3.3 V GPIO (Isolate during discharge)"| VOM -->|"Isolated Gate Drive"| ISO
    MCU -->|"I_set Reference"| ERR
    LM5176 -->|"HDRV1/2, LDRV1/2"| HBRIDGE
    R12 --> CSA --> ERR -->|"FB Override (CC Mode)"| LM5176
    COUT --> VDIV -->|"FB Pin (CV Mode)"| LM5176
