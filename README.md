# 4-Switch Synchronous Buck-Boost CC/CV Battery Charger with Bidirectional Output Isolation

> **Status:** Schematic & Multi-Mode LTspice Verification Completed | PCB Layout In Progress

## 1. Project Information

| Parameter | Description |
|---|---|
| Author | Kacper Pawlikowski *(developed within a 2-person power electronics sub-team)* |
| Affiliation | Electronics Student Research Club (*Koło Naukowe Elektroników*), Faculty of Computer Science, Electronics and Telecommunications (WIET), AGH University of Krakow |
| Industry Partner | LED Labs (Kraków, Poland) |
| System Role | CC/CV Battery Charging Stage with Active Bus Isolation (for Dual Charge/Discharge Cell Testing Systems) |
| Power Topology | 4-Switch Synchronous Buck-Boost (CC/CV Regulation, DCM / Diode Emulation Mode) |
| Main Power Controller | Texas Instruments LM5176 (Wide-$V_{\text{IN}}$ Buck-Boost Controller) |
| Digital Control Interface | Host Microcontroller (3.3 V logic: DAC for CC limit, I2C multi-stage digital potentiometers for CV `FB` control, 2–3× GPIO for enable & bus isolation) |
| EDA & Simulation Tools | LTspice (custom symbols built from vendor SPICE netlists), KiCad |
| Project Status | Multi-Mode Simulation Verified (PCB Layout Ongoing) |

## 2. Project Overview

Developed in collaboration with **LED Labs (Kraków)** as part of a project at the **Electronics Student Research Club (*Koło Naukowe Elektroników*, WIET, AGH University of Krakow)**, this **4-switch synchronous buck-boost DC/DC converter** serves as the **Constant-Current / Constant-Voltage (CC/CV) charging stage** in a modular battery/cell testing system. Built around the **Texas Instruments LM5176** controller and supervised by an external **host microcontroller** (3.3 V logic), the converter operates smoothly across buck, buck-boost, and boost regions for an input voltage range of **5 V – 35.2 V** and a regulated output up to **35.2 V** and **10 A** (6 A minimum acceptable), rated for **$\ge 80\text{ W}$ continuous output power** at **$> 80\%$ efficiency**.

Because the same cell/battery bus is shared with a **separate controlled discharging section**, the charging stage must be completely isolated whenever the system transitions to discharging or standby mode.

### My Key Contributions *(2-Person Power Electronics Sub-Team)*

While co-developing the converter stage with one teammate from the research club, I was responsible for adapting the **Texas Instruments LM5176 datasheet typical application** to meet the project's industrial requirements and led the following design tasks:
- **External CC/CV Regulation Loop (`COMP` Pull-Down) & Digital Setpoints:** Designed the high-side current-sense amplifier (`LT6105`) and inverting PI error amplifier (`LT1638`, powered from `3.3 V` for fast anti-windup) that **directly pulls the LM5176 `COMP` pin down** via a reverse-oriented clamp diode (`1N4148`) when output current exceeds the **MCU DAC** setpoint. Separating CC control from `FB` eliminates false internal OVP tripping (`0.88 V`) and keeps CC stability independent of the **multi-stage I2C digital potentiometers** used on `RfBOT` to program the wide-range CV voltage.
- **Bidirectional Output Isolation & Reverse-Current Protection:** Integrated back-to-back N-channel MOSFETs (`M5`, `M6`) driven by an isolated photovoltaic driver (`VOM1271`), controlled via **2–3 microcontroller GPIO lines** (final pin allocation pending firmware team confirmation) for converter enable and full bus disconnection during controlled discharging or idle states. Reconfigured the LM5176 `MODE` resistor (`R5`) from FPWM to **DCM (Diode Emulation Mode)** to prevent reverse current from discharging the battery back into the input supply.
- **Custom LTspice Modeling & Multi-Mode Verification:** Created custom `.asy` symbols directly from manufacturer SPICE netlists (`.lib`/`.sub` models for `LM5176_TRANS` and `VOM1271`), refined soft-start (`C9 = 33 nF`) and loop compensation through iterative debugging, and verified continuous $80\text{–}93\text{ W}$ operation across Buck, Buck-Boost, Boost, and isolated-discharge testbenches.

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
- [x] Iterative CC loop & power-stage refinement (`COMP` pull-down architecture, `3.3 V` anti-windup, DCM via `R5`, `C9 = 33 nF` soft-start for Boost startup).
- [x] Multi-mode LTspice verification (Buck, Buck-Boost, Boost, seamless mode transitions, photovoltaic isolation, and zero-leakage discharge).
- [ ] Integration of multi-stage I2C digital potentiometer network on `RfBOT` & 4-layer PCB layout (minimizing switching hot loops, Kelvin sensing for `R11`/`R12`, thermal vias).
- [ ] Firmware startup sequencing (`PGOOD` / ADC output pre-matching before closing `M5`/`M6`), hardware bring-up, efficiency sweep, and thermal characterization.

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
        LM5176["TI LM5176 Controller<br/>(DCM Mode, SS = 33 nF)"]
        VOM["VOM1271<br/>Photovoltaic Driver"]
    end

    subgraph FEEDBACK["Separated CV & CC Feedback Loops"]
        DIGIPOT["Multiple I2C Digital Potentiometers<br/>(Wide-Range Programmable RfBOT)"]
        VDIV["CV Feedback Divider<br/>RfTOP = 88.7 kΩ / RfBOT"]
        CSA["LT6105 High-Side CSA"]
        ERR["LT1638 Inverting CC Error Amp (3.3 V)<br/>+ Reversed 1N4148 Clamp Diode"]
    end

    MCU -->|"GPIO (Enable via T2N7002)"| LM5176
    MCU -->|"GPIO (Disconnect / Isolation)"| VOM -->|"Isolated Gate Drive"| ISO
    MCU -->|"DAC (I_set Reference on In+)"| ERR
    MCU -->|"I2C (Coarse/Fine CV Setpoint)"| DIGIPOT --> VDIV
    LM5176 -->|"HDRV1/2, LDRV1/2"| HBRIDGE
    R12 --> CSA -->|"V_CSA on In- via R17"| ERR -->|"COMP Pull-Down (CC Mode)"| LM5176
    COUT --> VDIV -->|"FB Pin (CV Mode Only)"| LM5176
```

### Key Components & Functional Blocks

| Reference | Component | Key Parameters | Function |
|---|---|---|---|
| `U1` | **TI LM5176** | $4.2\text{ V}\text{–}55\text{ V}$ $V_{\text{IN}}$, $V_{\text{REF}} = 0.8\text{ V}$ | Main 4-switch synchronous buck-boost controller configured in **DCM** (`R5`) with extended soft-start (`C9 = 33 nF`) |
| `M1–M4` | **FDB045AN08A0** | $75\text{ V}$, $80\text{ A}$, $R_{\text{DS(on)}} \approx 4.5\text{ m}\Omega$ | Main buck-boost H-bridge power MOSFETs |
| `L1` | Power Inductor | $6.8\text{ }\mu\text{H}$ (testbench) | Primary energy-transfer inductor |
| `R11`, `R12` | Current Shunts | $5\text{ m}\Omega$ precision shunts | Peak inductor sensing (`R11`) & average charging current sensing (`R12`) |
| `U2` | **LT6105** | High-side current-sense amplifier | Amplifies voltage drop across `R12` into the 3.3 V control domain |
| `U3`, `D4` | **LT1638** + **1N4148** | Inverting PI op-amp (`3.3 V` supply) + reversed clamp diode | Compares `V_CSA` (`In-`) against MCU DAC (`In+`); pulls `LM5176` **`COMP`** down via `D4`/`R19` when $I_{\text{out}} > I_{\text{set}}$ without disturbing `FB` or tripping OVP |
| `RfTOP`/`RfBOT` | Feedback Divider + **Multiple I2C Digipots** | Fixed $R_{\text{fTOP}} = 88.7\text{ k}\Omega$ / programmable bottom branch | Dedicated CV divider setting target voltage on `FB` ($0.8\text{ V}$) across $0.8\text{ V}\text{–}35.2\text{ V}$ with fine resolution |
| `U5`, `M5–M6` | **VOM1271** + 2× **FDB045AN08A0** | Photovoltaic isolated driver + common-source MOSFETs | Bidirectional bus disconnect isolating the charger during discharging & standby |
| `U4` | **T2N7002AK** | Small-signal N-MOSFET | Digital `EN` pull-down / converter gating from 3.3 V MCU GPIO |
| `D1–D3` | **RB218T150NZ** | $150\text{ V}$ Schottky diode | Bootstrap supply (`D1`, `D2`) and input bias path (`D3`) |

## 5. Key Engineering Design Equations

All power-stage and feedback components are sized using the analytical relationships below (based on the TI LM5176 datasheet design methodology).

### 5.1 Output Voltage & Feedback Divider (CV Mode)

The LM5176 regulates the `FB` pin to an internal reference voltage $V_{\text{REF}} = 0.8\text{ V}$. With a fixed upper feedback resistor $R_{\text{fTOP}} = 88.7\text{ k}\Omega$, the regulated CV output voltage and required lower resistance $R_{\text{fBOT}}$ are given by:

$$V_{\text{out}} = V_{\text{REF}} \left(1 + \frac{R_{\text{fTOP}}}{R_{\text{fBOT}}}\right) \quad \Longleftrightarrow \quad R_{\text{fBOT}} = \frac{R_{\text{fTOP}}}{\frac{V_{\text{out}}}{V_{\text{REF}}} - 1}$$

Because $V_{\text{out}}$ depends hyperbolically on $R_{\text{fBOT}}$, spanning $0.8\text{ V}\text{–}35.2\text{ V}$ requires a wide dynamic range of $R_{\text{fBOT}}$ with high sensitivity near $35.2\text{ V}$. Using **multiple I2C digital potentiometers** (coarse/fine network on the low-voltage `FB` node) preserves fine voltage resolution across the entire span. Standard resistive feedback limits minimum regulated CV output to $V_{\text{out,min}} = V_{\text{REF}} = 0.8\text{ V}$, while true **$0\text{ V}$ / $0\text{ A}$ bus isolation** is achieved by opening `M5`/`M6` via `VOM1271`.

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

### 5.5 Output Current Sensing & DAC-Controlled CC Loop (`COMP` Pull-Down)

The `LT6105` high-side current-sense amplifier gain ($G_{\text{CSA}}$), current-to-voltage sensitivity ($S_I$), and resulting DAC-controlled CC limit ($I_{\text{limit}}$) are given by:

$$G_{\text{CSA}} = \frac{R_{\text{out}}}{R_{\text{in}}}, \qquad S_I = R_{\text{shunt}} \cdot G_{\text{CSA}}, \qquad I_{\text{limit}} = \frac{V_{\text{DAC}}}{S_I}$$

In CC regulation, the inverting PI error amplifier (`U3`) forces $V_{\text{In-}} = V_{\text{In+}} = V_{\text{DAC}}$, so zero DC current flows through `R17` (no DC loading error on `LT6105`). Because `U3` pulls the LM5176 `COMP` pin down directly (overriding the internal $300\text{ }\mu\text{A}$ transconductance amplifier), the CC setpoint and loop dynamics are completely independent of `RfBOT`.

### 5.6 Soft-Start Capacitor Sizing (`C9`)

The LM5176 charges the `SS` capacitor (`C9`) with an internal constant current $I_{\text{SS}} = 5\text{ }\mu\text{A}$ up to $V_{\text{REF}} = 0.8\text{ V}$, setting the output ramp time $t_{\text{SS}}$ and the output capacitor bank pre-charge current $I_{\text{cap}}$:

$$t_{\text{SS}} = \frac{C_9 \cdot V_{\text{REF}}}{I_{\text{SS}}}, \qquad I_{\text{cap}} = C_{\text{out}} \cdot \frac{V_{\text{out}}}{t_{\text{SS}}}$$

### 5.7 Back-to-Back Isolation Switch Conduction Loss

Because two MOSFETs (`M5`, `M6`) conduct in series during charging, total conduction loss in the isolation stage is:

$$P_{\text{cond,iso}} = 2 \cdot I_{\text{out}}^2 \cdot R_{\text{DS(on)}}$$

## 6. Simulation and Verification (LTspice)

### 6.1 Simulation Schematic & Custom SPICE Models

Because the core controller and isolated photovoltaic driver were unavailable in the default LTspice library, I imported vendor `.lib`/`.sub` netlists and created custom `.asy` symbols for **`LM5176_TRANS`** (Texas Instruments) and **`VOM1271`** (Vishay).

![LTspice Verification Schematic](docs/ltspice_schematic.png)

To ensure accurate convergence without introducing artificial high-frequency oscillations into the micropower `LT1638` macromodel (which occurred when `cshunt=1e-13` added parasitic capacitance to its high-impedance internal nodes), the SPICE directives were set to:
```spice
.tran 14m startup   ; 9m for Buck and Boost mode checks
.options reltol=0.005 abstol=1e-9 vntol=1e-5 gmin=1e-10 method=gear
```

**Final Verified Testbench Parameters:**
`L1 = 6.8 µH`, `C_out = 3×15 µF + 180 µF` (`225 µF` total), `R11 = R12 = 5 mΩ` ($I_{L,\text{peak,max}} = 20\text{ A}$), `R4 = 43.1 kΩ` ($f_{\text{sw}} \approx 300\text{ kHz}$), `R5` configured for **DCM** (`< 65 kΩ` / GND), `R7/R8 = 249 kΩ / 93.1 kΩ` ($V_{\text{IN,UVLO}} \approx 4.48\text{ V}$), **`C9 = 33 nF`** ($t_{\text{SS}} \approx 5.3\text{ ms}$), `RfTOP = 88.7 kΩ`, `R14 = R16 = 100 Ω`, `R15 = 6 kΩ` ($G_{\text{CSA}} = 60\text{ V/V}$, $S_I = 0.30\text{ V/A}$), `C18 = 4.7 nF`, `R17 = 4.7 kΩ`, `C17 = 15 nF`, `R18 = 1.5 kΩ`, `R19 = 220 Ω` (to `COMP` via reversed `D4`), `U3` supply = `3.3 V`, `V_BAT` series resistance $R_{\text{ser}} = 50\text{ m}\Omega$.

### 6.2 Key Architectural Refinements Validated Through Simulation

Iterative multi-mode testing exposed three subtle hardware issues that were resolved directly in the schematic before finalizing the verification runs:

1. **CC Loop Moved from `FB` Injection to Direct `COMP` Pull-Down:**
   - *Initial issue:* Injecting current from `LT1638` into the `FB` pin worked only at low `RfBOT` values. When `RfBOT` increased to program lower CV voltages (e.g., `2.7 kΩ` or `5.1 kΩ`), the higher `FB` node impedance allowed transient CC spikes to push `V(fb)` to `2.0–2.7 V`, repeatedly tripping the `LM5176` internal **OVP comparator (`0.88 V`)**.
   - *Solution:* Reconfigured `U3` (`LT1638`) as an **inverting PI amplifier** (`V1` DAC reference on `In+`, `LT6105` via `R17` on `In-`), reversed `D4` (`1N4148`), and routed `R19 = 220 Ω` directly to the **`COMP`** pin. Powering `U3` from **`3.3 V`** (matching the internal `3.3 V` `COMP` clamp) minimizes integrator windup so `U3` takes over current control before cycle-by-cycle hiccup can trip, while keeping `V(fb)` safely below `0.80 V` across all `RfBOT` settings.
2. **Mode Reconfiguration (`R5`) from FPWM to DCM (Diode Emulation Mode):**
   - *Initial issue:* The baseline `R5 = 93.1 kΩ` selected Forced PWM (CCM), which allowed synchronous reverse current to flow from the battery back into the converter whenever `V(out)` dipped below `V_BAT`.
   - *Solution:* Reconfigured `R5` on the `MODE` pin for **DCM**, hardware-blocking reverse inductor current during startup, light-load, and CC/CV transitions.
3. **Extended Soft-Start (`C9 = 33 nF` vs. `4.7 nF`) for Boost Startup:**
   - *Initial issue:* With the datasheet baseline `C9 = 4.7 nF` ($t_{\text{SS}} \approx 0.75\text{ ms}$), charging the $225\text{ }\mu\text{F}$ output bank to `30.4 V` in Boost mode from a low input voltage ($12\text{ V}$) demanded $> 9\text{ A}$ average output current ($> 23\text{ A}$ input current), exceeding the `20 A` peak inductor limit and stalling output startup in hiccup protection near `8 V`.
   - *Solution:* Increased **`C9` to `33 nF`** ($t_{\text{SS}} \approx 5.3\text{ ms}$), reducing capacitor charging current to $\sim 1.3\text{ A}$ so Boost startup ramps smoothly without tripping current limit — while also providing gentler startup in Buck and Buck-Boost modes.

### 6.3 Multi-Mode Verification Matrix

All three operating regions were verified under continuous $80\text{–}93\text{ W}$ charging loads using shared control timing (`V_GPIO2` active `4–10 ms` to close `M5`/`M6` at `~6.3 ms`; `V_GPIO1` disabling `LM5176` at `9.5 ms`; external `2 A` discharge `I1` starting at `11 ms`):

| Test Case | $V_{\text{in}}$ | $V_{\text{BAT}}$ | `RfBOT` ($V_{\text{CV}}$) | `V1` ($I_{\text{CC}}$) | Charging Power | `.tran` Window |
|---|---|---|---|---|---|---|
| **Test 1: Buck** *(step-down)* | $32\text{ V}$ | $12\text{ V}$ | $5.1\text{ k}\Omega$ ($14.7\text{ V}$) | $2.0\text{ V}$ ($6.67\text{ A}$) | **$80\text{ W}$** | `0 – 9 ms` |
| **Test 2: Buck-Boost + Isolation** | $24\text{ V}$ | $24\text{ V}$ | $2.7\text{ k}\Omega$ ($27.1\text{ V}$) | $1.0\text{ V}$ ($3.33\text{ A}$) | **$80\text{ W}$** | `0 – 14 ms` |
| **Test 3: Boost** *(step-up)* | $12\text{ V}$ | $28\text{ V}$ | $2.4\text{ k}\Omega$ ($30.4\text{ V}$) | $1.0\text{ V}$ ($3.33\text{ A}$) | **$93\text{ W}$** | `0 – 9 ms` |

### 6.4 Signal Legend for Simulation Plots

| Plot Trace | Circuit Node / Engineering Meaning |
|---|---|
| `V(out)` / `V(bat_plus)` | Converter output voltage (before `M5`/`M6`) / Shared battery bus voltage |
| `V(sw1)` / `V(sw2)` | Buck half-bridge switching node (`M3`/`M1`) / Boost half-bridge switching node (`M4`/`M2`) |
| `V(fb)` | `LM5176` feedback pin ($0.80\text{ V}$ nominal CV reference; stays $< 0.80\text{ V}$ during CC mode, preventing $0.88\text{ V}$ OVP) |
| `V(n002)` | `LM5176` **`COMP` pin** (internal current-control voltage, clamped at $3.3\text{ V}$ max) |
| `V(n009)` | **`U3` (`LT1638`) CC error-amplifier output** ($3.3\text{ V}$ idle in CV mode; pulls `COMP` down via `D4` in CC mode, sitting $\approx 0.65\text{ V}$ below `V(n002)`) |
| `-I(R12)` / `-I(L1)` | Output charging current across shunt `R12` / Inductor current *(positive = forward charging into `BAT_PLUS`)* |
| `I(I1)` | Simulated external discharging section load (`2 A` step at `11 ms`) |
| `V(gpio_iso)` / `V(gpio_dis)` | MCU 3.3 V isolation drive (`V_GPIO2`, `4–10 ms`) / Converter disable signal (`V_GPIO1` via `U4`, active from `9.5 ms`) |
| `V(N005,N012)` | Isolated differential gate-source voltage ($V_{\text{GS}}$) across back-to-back MOSFETs `M5`/`M6` (`VOM1271` `OUTP`–`OUTM`) |

### 6.5 Simulation Results (Plots A, B & C)

#### Test 1: Buck Mode ($32\text{ V} \to 12\text{ V}$, $I_{\text{CC}} = 6.67\text{ A}$, $80\text{ W}$)

- **Plot A — Startup & CC/CV Regulation (`0 – 9 ms`):**
  ![Buck Mode Overview](docs/sim_buck_overview.png)
  `V(out)` ramps linearly under `C9 = 33 nF` soft-start to the unloaded CV setpoint ($14.7\text{ V}$, `V(fb) = 0.80 V`). Once `M5`/`M6` close (`~6.3 ms`), `U3` (`V(n009)`) drops from `3.3 V` to `~0.67 V`, pulling `COMP` (`V(n002)`) to `~1.22 V` and locking charging current `-I(R12)` cleanly at the exact **`6.67 A`** target (`6.7 – 9.0 ms`) with `V(fb)` steady at `~0.67 V` (zero OVP tripping).

- **Plot B — Zoomed Switching Waveforms (`7.55 – 8.15 ms`):**
  ![Buck Mode Switching](docs/sim_buck_switching.png)
  Confirms textbook step-down operation: `V(sw1)` switches cleanly at `~300 kHz`, `V(sw2)` remains a flat DC rail at `~12.5 V` (`M4` continuously ON), and `-I(L1)` exhibits a uniform triangular waveform centered on `6.67 A`.

#### Test 2: Buck-Boost Mode ($24\text{ V} \to 24\text{ V}$, $I_{\text{CC}} = 3.33\text{ A}$, $80\text{ W}$) & Bidirectional Isolation

- **Plot A — Full Charge, Shutdown & Isolated-Discharge Sequence (`0 – 14 ms`):**
  ![Buck-Boost Overview](docs/sim_buckboost_overview.png)
  `V(out)` regulates to $27.1\text{ V}$ before bus connection, then settles into flat **`3.33 A`** CC charging (`6.75 – 9.5 ms`) with `V(fb) < 0.80 V`. Asserting `V(gpio_dis)` at `9.5 ms` cleanly disables `LM5176` (`-I(R12) -> 0 A`), followed by opening `M5`/`M6` (`V(gpio_iso)` low at `10 ms`) and applying the external `2 A` discharge pulse (`I(I1)`) at `11 ms`.

- **Plot B — 4-Switch Buck-Boost Switching Nodes (`7.42 – 8.26 ms`):**
  ![Buck-Boost Switching](docs/sim_buckboost_switching.png)
  Confirms active 4-switch Buck-Boost operation with both `V(sw1)` and `V(sw2)` switching simultaneously at `~300 kHz` and stable periodic inductor current `-I(L1)`.

- **Plot C — Photovoltaic Isolation (`VOM1271`) & Zero-Leakage Verification (`0 – 14 ms`):**
  ![Buck-Boost Isolation and Discharge](docs/sim_buckboost_isolation.png)
  `V(N005,N012)` shows realistic `VOM1271` isolated gate drive across `M5`/`M6`: smooth charging through the $\approx 3.8\text{ V}$ Miller plateau up to $\approx 8.7\text{ V}$, followed by fast active turn-off to `0 V` at `10 ms`. During the `2 A` battery discharge (`11 – 14 ms`), current through `R12` remains **strictly `0 A`**, verifying complete bidirectional isolation from the charging stage.

#### Test 3: Boost Mode ($12\text{ V} \to 28\text{ V}$, $I_{\text{CC}} = 3.33\text{ A}$, $93\text{ W}$)

- **Plot A — Boost Startup & CC Regulation (`0 – 9 ms`):**
  ![Boost Mode Overview](docs/sim_boost_overview.png)
  With `C9 = 33 nF`, `V(out)` ramps smoothly all the way to $31.2\text{ V}$ without hitting current limit or hiccup. After bus connection (`~6.3 ms`), `U3` (`V(n009) ≈ 1.95 V`) smoothly clamps `COMP` (`V(n002) ≈ 2.45 V`), keeping `V(fb)` flat at `~0.74 V` and regulating average charging current `-I(R12)` to **`~3.35 A`** (`~94 W`). *(The steady-state ripple band on `-I(R12)` is normal $300\text{ kHz}$ Boost switching ripple shared between `C_out` and the low-ESR `50 mΩ` battery model.)*

- **Plot B — Automatic Buck $\to$ Buck-Boost $\to$ Boost Transition (`0 – 9 ms`):**
  ![Boost Mode Switching Transitions](docs/sim_boost_switching.png)
  Captures all three operating regions seamlessly during a single Boost startup as `V(out)` rises from `0 V` to `31.2 V` with $V_{\text{in}} = 12\text{ V}$:
  1. **`0.55 – 1.8 ms` ($V_{\text{out}} < V_{\text{in}}$):** starts in **Buck** mode (`V(sw1)` switching, `V(sw2)` tracking `V(out)`).
  2. **`1.8 – 2.4 ms` ($V_{\text{out}} \approx V_{\text{in}}$):** transitions smoothly through 4-switch **Buck-Boost** (both `SW1` and `SW2` switching).
  3. **`2.4 – 9.0 ms` ($V_{\text{out}} > V_{\text{in}}$):** enters pure **Boost** mode (`V(sw1)` locked flat at `12 V` with `M3` continuously ON, while `V(sw2)` switches `0 – 28 V` with inductor current `-I(L1)` centered near `~8 A`).

### 6.6 Engineering Conclusions & Firmware Integration Guidelines

- **Turn-On Inrush Mitigation:** Closing `M5`/`M6` while `V(out)` is pre-charged `2.4–3.1 V` above `V_BAT` still produces a brief (`< 0.3 ms`) capacitive/inductive surge (`~11–20 A`). In the final system, the host MCU will eliminate this by pre-matching `V(out)` closely to the measured cell voltage via the I2C digipots before closing `M5`/`M6` (or by closing `M5`/`M6` first and ramping up via `EN` soft-start).
- **Dynamic Startup Timing for Firmware:** Because output capacitor pre-charge time depends on both $V_{\text{in}}$ and target $V_{\text{out}}$ (longest during deep Boost startup), the firmware should **not** rely on a short fixed delay before closing `M5`/`M6`. Instead, the MCU should scale the wait window based on $V_{\text{in}}$/$V_{\text{out}}$ and verify **`PGOOD`** (or ADC `V(out)`) before engaging the `VOM1271` isolation switch.

## 7. References

- **Texas Instruments** – *LM5176 42-V Wide-$V_{\text{IN}}$ 4-Switch Synchronous Buck-Boost Controller Datasheet* (baseline topology, compensation, and power-stage sizing)
- **Analog Devices** – *LT6105 Precision, Extended Input Range Current Sense Amplifier Datasheet*
- **Analog Devices** – *LT1638 Dual Micropower Over-The-Top Rail-to-Rail Op-Amp Datasheet*
- **Vishay** – *VOM1271 Photovoltaic MOSFET Driver with Integrated Fast Turn-Off Datasheet*
- **onsemi** – *FDB045AN08A0 75V N-Channel PowerTrench MOSFET Datasheet*
