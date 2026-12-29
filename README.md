# 4-Switch Synchronous Buck-Boost CC/CV Battery Charger with Bidirectional Output Isolation

> **Status:** Schematic & LTspice Verification Completed | PCB Layout In Progress

![LTspice Schematic](docs/ltspice_schematic.png)

## 1. Project Information

| Parameter | Description |
|---|---|
| Author | Kacper Pawlikowski *(developed within a 2-person power electronics sub-team)* |
| Affiliation | Electronics Student Research Club (*Koło Naukowe Elektroników*), Faculty of Computer Science, Electronics and Telecommunications (WIET), AGH University of Krakow |
| Industry Partner | LED Labs (Kraków, Poland) |
| System Role | CC/CV Battery Charging Stage with Active Bus Isolation (for Dual Charge/Discharge Cell Testing Systems) |
| Power Topology | 4-Switch Synchronous Buck-Boost (CC/CV Regulation) |
| Main Power Controller | Texas Instruments LM5176 (Wide-$V_{\text{IN}}$ Buck-Boost Controller) |
| Digital Control Interface | Host Microcontroller (3.3 V logic: DAC for CC limit, I2C multi-stage digital potentiometers for CV `FB` control, 2–3× GPIO for enable & bus isolation) |
| EDA & Simulation Tools | LTspice (custom symbols built from vendor SPICE netlists), KiCad |
| Project Status | Simulation Verified (PCB Layout Ongoing) |

## 2. Project Overview

Developed in collaboration with **LED Labs (Kraków)** as part of a project at the **Electronics Student Research Club (*Koło Naukowe Elektroników*, WIET, AGH University of Krakow)**, this **4-switch synchronous buck-boost DC/DC converter** serves as the **Constant-Current / Constant-Voltage (CC/CV) charging stage** in a modular battery/cell testing system. Built around the **Texas Instruments LM5176** controller and supervised by an external **host microcontroller** (3.3 V logic), the converter operates smoothly across buck, buck-boost, and boost regions for an input voltage range of **5 V – 35.2 V** and a regulated output up to **35.2 V** and **10 A** (6 A minimum acceptable), rated for **$\ge 80\text{ W}$ continuous output power** at **$> 80\%$ efficiency**.

Because the same cell/battery bus is shared with a **separate controlled discharging section**, the charging stage must be completely isolated whenever the system transitions to discharging or standby mode.

### My Key Contributions *(2-Person Power Electronics Sub-Team)*

While co-developing the converter stage with one teammate from the research club, I was responsible for adapting the **Texas Instruments LM5176 datasheet typical application** to meet the project's industrial requirements and led the following design tasks:
- **External CC/CV Regulation Loop & Digital Setpoints:** Designed the high-side current-sense amplifier (`LT6105`) and error amplifier (`LT1638`) circuit with diode OR-ing (`1N4148`) into the `FB` pin, where the **CC current limit is set via the MCU DAC**, and the **CV target voltage is adjusted via multiple I2C digital potentiometers** on the low-voltage `RfBOT` divider branch to achieve both wide dynamic range and fine output voltage resolution.
- **Bidirectional Output Isolation Stage:** Integrated back-to-back N-channel MOSFETs (`M5`, `M6`) driven by an isolated photovoltaic driver (`VOM1271`), controlled via **2–3 microcontroller GPIO lines** (final pin allocation pending firmware team confirmation) for converter enable and full bus disconnection during controlled discharging or idle states — preventing reverse current, parasitic cell drain, and interference with the discharging section.
- **Custom LTspice Modeling & Verification:** Created custom `.asy` symbols directly from manufacturer SPICE netlists (`.lib`/`.sub` models for `LM5176_TRANS` and `VOM1271`) and ran transient startup, isolation, and isolated-discharge simulations.

## 3. Design Requirements & Key Specifications

### Electrical Specifications

| Parameter | Target Requirement | Design Approach / Capability | Notes |
|---|---|---|---|
| Input Voltage ($V_{\text{in}}$) | 5 V – 35.2 V | 4.5 V – 35.2 V | UVLO rising threshold configured just below $5\text{ V}$ |
| Output Voltage ($V_{\text{out}}$) | 0 V – 35.2 V | **0.8 V – 35.2 V** (CV) / **0 V** (isolated) | Fixed $R_{\text{fTOP}} = 88.7\text{ k}\Omega$ + programmable I2C digipots on `RfBOT`; `0.8 V` minimum due to LM5176 $V_{\text{REF}}$; true `0 V` at bus via output disconnect |
| Output Current ($I_{\text{out}}$) | 0 A – 10 A (6 A min. acceptable) | **0 A** (isolated) / CC up to **10 A** | High-side CSA scaled to fit 3.3 V MCU DAC range; low-mA CC floor limited by CSA offset |
| Continuous Output Power | $\ge 80\text{ W}$ | $\ge 80\text{ W}$ | Peak inductor current limit sized for full power down to $V_{\text{in,min}} = 5\text{ V}$ |
| Efficiency ($\eta$) | $> 80\%$ | $> 85\%\text{–}94\%$ (mode-dependent) | Low-$R_{\text{DS(on)}}$ MOSFETs ($4.5\text{ m}\Omega$) |
| Switching Frequency ($f_{\text{sw}}$) | Fixed frequency | Set via `RT_SYNC` resistor | Tunable per LM5176 datasheet ($\sim 300\text{ kHz}$ in testbench) |
| Digital Control & Logic | 3.3 V MCU interface | **DAC** (CC limit), **I2C** (multi-digipot `RfBOT` network), **2–3× GPIO** (`EN` & isolation) | Exact GPIO count (2–3 lines) to be finalized with the firmware team |

### Project Milestones

- [x] System specification & power-stage sizing based on the TI LM5176 datasheet typical application.
- [x] Creation of custom LTspice symbols from vendor SPICE netlists (`LM5176_TRANS`, `VOM1271`).
- [x] Full schematic capture including external CC/CV loop (`LT6105` + `LT1638`) and back-to-back bus isolation (`VOM1271`).
- [x] LTspice transient verification (`startup`, logic enable gating, isolation switching, and isolated discharge).
- [ ] Fine-tuning CC loop compensation (`C18`/`R18`) & startup sequencing to suppress turn-on inrush.
- [ ] Integration of multi-stage I2C digital potentiometer network on `RfBOT` & 4-layer PCB layout (minimizing switching hot loops, Kelvin sensing for `R11`/`R12`, thermal vias).
- [ ] Hardware bring-up, efficiency sweep, and thermal characterization.

## 4. System Architecture

```mermaid
flowchart LR
    VIN["Input Supply<br/>5 V – 35.2 V"] --> HBRIDGE["4-Switch Buck-Boost Stage<br/>4x FDB045AN08A0 + L1<br/>R11 (Peak Current Sense)"]
    HBRIDGE --> COUT["Output Filter<br/>Ceramic + Bulk Capacitors"]
    COUT --> R12["Output Shunt<br/>(R12)"]
    R12 --> ISO["Bidirectional Disconnect<br/>Back-to-Back M5, M6<br/>(2x FDB045AN08A0)"]
    ISO --> BAT["Shared Cell / Battery Bus<br/>(BAT_PLUS)"]
    DISCH["Separate Controlled<br/>Discharging Section<br/>(External Module)"] -.->|"Active when M5/M6 OPEN"| BAT

    subgraph CTRL["Power & Digital Control Interface"]
        MCU["Host Microcontroller<br/>3.3 V Logic (DAC, I2C, 2–3× GPIO)"]
        LM5176["TI LM5176 Controller"]
        VOM["VOM1271<br/>Photovoltaic Driver"]
    end

    subgraph FEEDBACK["CC / CV Feedback Loops"]
        DIGIPOT["Multiple I2C Digital Potentiometers<br/>(Wide-Range Programmable RfBOT)"]
        VDIV["CV Feedback Divider<br/>RfTOP = 88.7 kΩ / RfBOT"]
        CSA["LT6105 High-Side CSA"]
        ERR["LT1638 CC Error Amp<br/>+ 1N4148 OR-ing Diode"]
    end

    MCU -->|"GPIO (Enable via T2N7002)"| LM5176
    MCU -->|"GPIO (Disconnect / Isolation)"| VOM -->|"Isolated Gate Drive"| ISO
    MCU -->|"DAC (I_set Current Limit)"| ERR
    MCU -->|"I2C (Coarse/Fine CV Setpoint)"| DIGIPOT --> VDIV
    LM5176 -->|"HDRV1/2, LDRV1/2"| HBRIDGE
    R12 --> CSA --> ERR -->|"FB Override (CC Mode)"| LM5176
    COUT --> VDIV -->|"FB Pin (CV Mode)"| LM5176
```

### Key Components & Functional Blocks

| Reference | Component | Key Parameters | Function |
|---|---|---|---|
| `U1` | **TI LM5176** | $4.2\text{ V}\text{–}55\text{ V}$ $V_{\text{IN}}$, $V_{\text{REF}} = 0.8\text{ V}$ | Main 4-switch synchronous buck-boost controller |
| `M1–M4` | **FDB045AN08A0** | $75\text{ V}$, $80\text{ A}$, $R_{\text{DS(on)}} \approx 4.5\text{ m}\Omega$ | Main buck-boost H-bridge power MOSFETs |
| `L1` | Power Inductor | Sized for target $\Delta I_L$ & $I_{\text{sat}}$ | Primary energy-transfer inductor |
| `R11`, `R12` | Current Shunts | Low-ohm precision shunts | Peak inductor sensing (`R11`) & average charging current sensing (`R12`) |
| `U2` | **LT6105** | High-side current-sense amplifier | Amplifies voltage drop across `R12` into the 3.3 V control domain |
| `U3`, `D4` | **LT1638** + **1N4148** | Rail-to-rail op-amp + diode OR-ing | Constant-current error amplifier driven by MCU DAC, overriding `FB` when $I_{\text{out}} > I_{\text{set}}$ |
| `RfTOP`/`RfBOT` | Feedback Divider + **Multiple I2C Digipots** | Fixed $R_{\text{fTOP}} = 88.7\text{ k}\Omega$ / programmable bottom branch | Adjusts target CV voltage on `FB` safely at $0.8\text{ V}$ across the wide $0.8\text{ V}\text{–}35.2\text{ V}$ range with fine resolution |
| `U5`, `M5–M6` | **VOM1271** + 2× **FDB045AN08A0** | Photovoltaic isolated driver + common-source MOSFETs | Bidirectional bus disconnect isolating the charger during discharging & standby |
| `U4` | **T2N7002AK** | Small-signal N-MOSFET | Digital `EN` pull-down / converter gating from 3.3 V MCU GPIO |
| `D1–D3` | **RB218T150NZ** | $150\text{ V}$ Schottky diode | Bootstrap supply (`D1`, `D2`) and input bias path (`D3`) |

## 5. Key Engineering Design Equations

All power-stage and feedback components are sized using the analytical relationships below (based on the TI LM5176 datasheet design methodology).

### 5.1 Output Voltage & Feedback Divider (CV Mode)

The LM5176 regulates the `FB` pin to an internal reference voltage $V_{\text{REF}} = 0.8\text{ V}$. With a fixed upper feedback resistor $R_{\text{fTOP}} = 88.7\text{ k}\Omega$, the regulated CV output voltage and required lower resistance $R_{\text{fBOT}}$ are given by:

$$V_{\text{out}} = V_{\text{REF}} \left(1 + \frac{R_{\text{fTOP}}}{R_{\text{fBOT}}}\right) \quad \Longleftrightarrow \quad R_{\text{fBOT}} = \frac{R_{\text{fTOP}}}{\frac{V_{\text{out}}}{V_{\text{REF}}} - 1}$$

Because $V_{\text{out}}$ depends hyperbolically on $R_{\text{fBOT}}$, spanning $0.8\text{ V}\text{–}35.2\text{ V}$ requires a very wide dynamic range of $R_{\text{fBOT}}$ with high sensitivity near $35.2\text{ V}$. Using **multiple I2C digital potentiometers** (coarse/fine network on the low-voltage `FB` node) preserves fine voltage resolution across the entire span. Standard resistive feedback limits minimum regulated CV output to $V_{\text{out,min}} = V_{\text{REF}} = 0.8\text{ V}$, while true **$0\text{ V}$ / $0\text{ A}$ bus isolation** is achieved by opening `M5`/`M6` via `VOM1271`.

### 5.2 Input UVLO Threshold

The rising input under-voltage lockout threshold is determined by the LM5176 `EN/UVLO` threshold ($V_{\text{EN,th}} \approx 1.22\text{ V}$) and the input divider ($R_{\text{UVLO,top}}$, $R_{\text{UVLO,bot}}$):

$$V_{\text{IN,UVLO}} = V_{\text{EN,th}} \left(1 + \frac{R_{\text{UVLO,top}}}{R_{\text{UVLO,bot}}}\right)$$

### 5.3 Inductor Sizing & Ripple Current

For a chosen switching frequency $f_{\text{sw}}$ and inductance $L$, the peak-to-peak inductor ripple current in Buck and Boost modes is governed by:

$$\Delta I_{L,\text{buck}} = \frac{V_{\text{out}} \cdot (V_{\text{in}} - V_{\text{out}})}{V_{\text{in}} \cdot f_{\text{sw}} \cdot L}, \qquad \Delta I_{L,\text{boost}} = \frac{V_{\text{in}} \cdot \left(1 - \frac{V_{\text{in}}}{V_{\text{out}}}\right)}{f_{\text{sw}} \cdot L}$$

The worst-case ripple occurs at a $50\%$ duty cycle ($D = 0.5$), yielding the minimum inductance criterion for a target maximum ripple $\Delta I_{L,\text{max}}$:

$$L \ge \frac{V_{\max}}{4 \cdot f_{\text{sw}} \cdot \Delta I_{L,\text{max}}}$$

### 5.4 Cycle-by-Cycle Peak Current Limit

To sustain full rated power $P_{\text{out}}$ down to the minimum input voltage $V_{\text{in,min}}$ at efficiency $\eta$, the worst-case average input current and cycle-by-cycle current-limit shunt $R_{\text{CS}}$ (`R11`) must satisfy:

$$I_{\text{in,max}} = \frac{P_{\text{out}}}{\eta \cdot V_{\text{in,min}}}, \qquad I_{L,\text{peak,max}} = \frac{V_{\text{CS,th}}}{R_{\text{CS}}} > I_{\text{in,max}} + \frac{\Delta I_L}{2}$$

where $V_{\text{CS,th}} \approx 100\text{ mV}$ is the LM5176 current-sense threshold.

### 5.5 Output Current Sensing & DAC-Controlled CC Loop

The `LT6105` high-side current-sense amplifier gain ($G_{\text{CSA}}$), current-to-voltage sensitivity ($S_I$), and resulting DAC-controlled CC limit ($I_{\text{limit}}$) are given by:

$$G_{\text{CSA}} = \frac{R_{\text{out}}}{R_{\text{in}}}, \qquad S_I = R_{\text{shunt}} \cdot G_{\text{CSA}}, \qquad I_{\text{limit}} = \frac{V_{\text{DAC}}}{S_I}$$

The gain is selected so that the maximum output current maps safely within the $0\text{–}3.3\text{ V}$ DAC/ADC range of the host microcontroller.

### 5.6 Back-to-Back Isolation Switch Conduction Loss

Because two MOSFETs (`M5`, `M6`) conduct in series during charging, total conduction loss in the isolation stage is:

$$P_{\text{cond,iso}} = 2 \cdot I_{\text{out}}^2 \cdot R_{\text{DS(on)}}$$

## 6. Simulation and Verification (LTspice)

### Custom SPICE Model Integration

Because the core controller and isolated driver were unavailable in the default LTspice library, I imported vendor `.lib`/`.sub` netlists and created custom `.asy` symbols for:
- `LM5176_TRANS` (Texas Instruments transient model)
- `VOM1271` (Vishay isolated photovoltaic driver)

To ensure numerical convergence with the switching controller and photovoltaic driver models, I configured the SPICE solver directives as follows:
```spice
.tran 12m startup
.options reltol=0.01 abstol=1e-9 vntol=1e-4 gmin=1e-10 cshunt=1e-13 method=gear
```

### LTspice Testbench Configuration *(Values Used for Verification Plots)*

The table below documents the exact component values and digital setpoint equivalents configured in the LTspice testbench for the simulation waveforms below:

| Parameter / Component | Testbench Value | Resulting Operating Point |
|---|---|---|
| Input Supply (`Vin`) / Battery Bus (`V_BAT`) | $24\text{ V}$ / $20\text{ V}$ ($R_{\text{ser}} = 50\text{ m}\Omega$) | Buck/Boost transition & charging test |
| Feedback Divider (`RfTOP` / `RfBOT`) | $88.7\text{ k}\Omega$ / $2\text{ k}\Omega$ | CV ceiling $V_{\text{out,CV}} = 36.28\text{ V}$ |
| CC Reference (`V1`, emulating MCU DAC) | $1.0\text{ V}$ | CC current limit $I_{\text{limit}} \approx 3.33\text{ A}$ |
| Current-Sense Stage (`R12`, `R14`/`R16`, `R15`) | $5\text{ m}\Omega$, $100\text{ }\Omega$, $6\text{ k}\Omega$ | $G_{\text{CSA}} = 60\text{ V/V}$, $S_I = 0.30\text{ V/A}$ ($3.0\text{ V}$ at $10\text{ A}$) |
| Power Inductor (`L1`) & Peak Shunt (`R11`) | $6.8\text{ }\mu\text{H}$ / $5\text{ m}\Omega$ | Peak current limit $I_{L,\text{peak,max}} = 20\text{ A}$ |
| Switching Frequency (`R4` on `RT_SYNC`) | $43.1\text{ k}\Omega$ | $f_{\text{sw}} \approx 300\text{ kHz}$ |
| Input UVLO Divider (`R7` / `R8`) | $249\text{ k}\Omega$ / $93.1\text{ k}\Omega$ | $V_{\text{IN,UVLO}} \approx 4.48\text{ V}$ |
| Simulated External Discharge Load (`I1`) | $0\text{ A} \to 2\text{ A}$ pulse at `8.5 ms` | Verifies zero reverse leakage when `M5`/`M6` are open |

### Signal Legend for Simulation Plots

To clarify auto-generated LTspice node labels and probe polarities shown in the waveforms below:

| Plot Trace | Circuit Signal / Meaning |
|---|---|
| `V(out)` / `V(bat_plus)` | Converter output rail (before isolation switch) / Shared battery bus (`20 V` nominal) |
| `V(fb)` | `LM5176` feedback pin (regulated at $0.80\text{ V}$ during both CV and CC operation) |
| `I(R12)` & `I(L1)` | Output charging current & inductor current *(plotted with negative sign due to right-to-left component orientation in LTspice; e.g., $-4\text{ A}$ corresponds to $+4\text{ A}$ flowing into `BAT_PLUS`)* |
| `I(I1)` | External controlled discharging section current (`2 A` pulse starting at `8.5 ms`) |
| `V(n026)` | Logic disable signal `Vin1` driving `U4` (`T2N7002AK`), pulling `LM5176` `EN` low at `7.0 ms` (`0 V` $\to$ `5 V`) |
| `V(n001)` | Anode (`A`) voltage of the `VOM1271` internal IR LED (after `R20 = 100 Ω`), showing $V_F \approx 1.3\text{ V}$ while `V_GPIO2 = 3.3 V` is active (`1.5 ms` – `7.5 ms`) |
| `V(N004,N011)` | Isolated differential gate-source voltage ($V_{\text{GS}}$) across back-to-back MOSFETs `M5`/`M6` (`VOM1271` `OUTP`–`OUTM`) |

### Verified Simulation Results & Waveforms

#### 1. Full Operating Sequence: Startup $\to$ Charging $\to$ Disable $\to$ Isolated Discharge (`0 – 12 ms`)
![Full Operating Sequence](docs/sim_full_sequence.png)
- **0 – 1.5 ms:** Soft-start ramp of `V(out)` to the unloaded CV ceiling ($\approx 36.3\text{ V}$), isolated from the `20 V` battery bus.
- **1.5 – 7.0 ms:** `V_GPIO2` activates `VOM1271` (`V(n001) ≈ 1.3 V`). Once `M5`/`M6` cross their gate threshold around `3.4 ms`, `V(out)` matches `V(bat_plus)` (`20 V`) and the CC loop regulates charging current (`I(R12)`).
- **7.0 – 12 ms:** `Vin1` (`V(n026)`) disables `LM5176` at `7.0 ms` (`I(R12)` drops cleanly to `0 A`), `VOM1271` opens the bus at `7.5 ms`, and the external `2 A` discharge pulse (`I(I1)`) at `8.5 ms` draws current solely from `V_BAT`.

#### 2. Feedback Regulation (`V(fb)`), Inductor Current (`I(L1)`), and CC Loop Behavior
![Feedback and Inductor Waveforms](docs/sim_loop_and_inductor.png)
- `V(fb)` locks cleanly to **$0.80\text{ V}$** during both unloaded CV operation (`0.8 – 3.4 ms`) and active CC charging (`4.0 – 7.0 ms`), confirming proper diode OR-ing handover from the `LT1638` error amplifier.
- After `LM5176` is disabled at `7.0 ms`, `V(fb)` settles to the passive divider value ($20\text{ V} \cdot \frac{2\text{ k}\Omega}{90.7\text{ k}\Omega} \approx 0.44\text{ V}$) with `I(L1) = 0 A`.

#### 3. Bidirectional Isolation Gate Drive (`VOM1271`) & Zero-Leakage Discharge Verification
![Isolation Switching and Discharge Verification](docs/sim_isolation_discharge.png)
- `V(N004,N011)` demonstrates realistic photovoltaic gate charging of `M5`/`M6`: a gradual ramp through the $\approx 4.5\text{ V}$ Miller plateau (`3.4 – 4.0 ms`) up to $\approx 8.7\text{ V}$ full enhancement, followed by rapid integrated turn-off back to `0 V` at `7.5 ms`.
- During the `2 A` external discharge pulse (`8.5 – 12 ms`), `I(R12)` remains strictly at **`0 A`**, verifying complete galvanic/bidirectional isolation of the charging stage.

### Key Engineering Observations & Planned Improvements

- **Turn-On Inrush Mitigation:** Closing `M5`/`M6` while `V(out)` is pre-charged to `36.3 V` against a `20 V` battery causes a brief `~19.5 A` capacitive spike (`3.5 – 3.9 ms`). In the target system, the MCU will avoid this by pre-matching `V(out)` to the measured battery voltage via the I2C digipots prior to closing `M5`/`M6`, or by closing `M5`/`M6` first and then starting `LM5176` via `EN` soft-start.
- **CC Loop Compensation Tuning:** In the baseline testbench (`4.0 – 7.0 ms`), `I(R12)` settles gradually toward the `3.33 A` limit with mild low-frequency ripple due to phase lag between the `LT6105` output RC filter (`C18 = 47 nF`) and the `LT1638` integrator (`R17`/`C17`). Reducing `C18` and increasing `R18` will improve phase margin and transient settling speed prior to PCB freeze.

## 7. References

- **Texas Instruments** – *LM5176 42-V Wide-$V_{\text{IN}}$ 4-Switch Synchronous Buck-Boost Controller Datasheet* (baseline topology, compensation, and power-stage sizing)
- **Analog Devices** – *LT6105 Precision, Extended Input Range Current Sense Amplifier Datasheet*
- **Analog Devices** – *LT1638 Dual Micropower Over-The-Top Rail-to-Rail Op-Amp Datasheet*
- **Vishay** – *VOM1271 Photovoltaic MOSFET Driver with Integrated Fast Turn-Off Datasheet*
- **onsemi** – *FDB045AN08A0 75V N-Channel PowerTrench MOSFET Datasheet*
