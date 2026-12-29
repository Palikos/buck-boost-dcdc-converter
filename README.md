# 4-Switch Synchronous Buck-Boost CC/CV Battery Charger with Bidirectional Output Isolation

> **Status:** Schematic & LTspice Verification Completed | PCB Layout In Progress

![LTspice Schematic](docs/ltspice_schematic.png)
*(Replace with an exported high-resolution PNG of your LTspice schematic or 3D PCB render)*

## 1. Project Information

| Parameter | Description |
|---|---|
| Author | Kacper Pawlikowski *(developed within a 2-person power electronics sub-team)* |
| Affiliation | Electronics Student Research Club (*Koło Naukowe Elektroników*), Faculty of Computer Science, Electronics and Telecommunications (WIET), AGH University of Krakow |
| Industry Partner | LED Labs (Kraków, Poland) |
| System Role | CC/CV Battery Charging Stage with Active Bus Isolation (for Dual Charge/Discharge Cell Testing Systems) |
| Power Topology | 4-Switch Synchronous Buck-Boost (CC/CV Regulation) |
| Main Power Controller | Texas Instruments LM5176 (Wide-IN Buck-Boost Controller) |
| Digital Control Interface | Host Microcontroller (3.3 V logic: DAC for CC limit, I2C multi-stage digital potentiometers for CV `FB` control, 2–3× GPIO for enable & bus isolation) |
| EDA & Simulation Tools | LTspice (custom symbols built from vendor SPICE netlists), KiCad |
| Project Status | Simulation Verified (PCB Layout Ongoing) |

## 2. Project Overview

Developed in collaboration with **LED Labs (Kraków)** as part of a project at the **Electronics Student Research Club (*Koło Naukowe Elektroników*, WIET, AGH University of Krakow)**, this **4-switch synchronous buck-boost DC/DC converter** serves as the **Constant-Current / Constant-Voltage (CC/CV) charging stage** in a modular battery/cell testing system. Built around the **Texas Instruments LM5176** controller and supervised by an external **host microcontroller** (3.3 V logic), the converter operates smoothly across buck, buck-boost, and boost regions for an input voltage range of **5 V – 35.2 V** and a regulated output up to **35.2 V** at **$\ge 80\text{ W}$** continuous power (target current up to **10 A**, minimum acceptable **6 A**).

Because the same cell/battery bus is shared with a **separate controlled discharging section**, the charging stage must be completely isolated whenever the system transitions to discharging or standby mode.

### My Key Contributions *(2-Person Power Electronics Sub-Team)*

While co-developing the converter stage with one teammate from the research club, I was responsible for adapting the **Texas Instruments LM5176 datasheet typical application** to meet the project's industrial requirements and led the following design tasks:
- **External CC/CV Regulation Loop & Digital Setpoints:** Designed the high-side current-sense amplifier (`LT6105`) and error amplifier (`LT1638`) circuit with diode OR-ing (`1N4148`) into the `FB` pin, where the **CC current limit is set via the MCU DAC**, and the **CV target voltage is adjusted via multiple I2C digital potentiometers** on the low-voltage `RfBOT` divider branch to achieve both wide dynamic range and fine output voltage resolution.
- **Bidirectional Output Isolation Stage:** Integrated back-to-back N-channel MOSFETs (`M5`, `M6`) driven by an isolated photovoltaic driver (`VOM1271`), controlled via **2–3 microcontroller GPIO lines** (final pin allocation pending firmware team confirmation) for converter enable and full bus disconnection during controlled discharging or idle states — preventing reverse current, parasitic cell drain, and interference with the discharging section.
- **Custom LTspice Modeling & Verification:** Created custom `.asy` symbols directly from manufacturer SPICE netlists (`.lib`/`.sub` models for `LM5176_TRANS` and `VOM1271`) and ran transient startup, isolation, and isolated-discharge simulations.

## 3. Design Requirements & Key Specifications

### Electrical Specifications

| Parameter | Target Requirement | Achieved / Simulated Design | Notes |
|---|---|---|---|
| Input Voltage ($V_{\text{in}}$) | 5 V – 35.2 V | 4.5 V – 35.2 V | UVLO rising threshold set to $\approx 4.48\text{ V}$ |
| Output Voltage ($V_{\text{out}}$) | 0 V – 35.2 V | **0.8 V – 35.2 V** (CV) / **0 V** (isolated) | Hardware CV ceiling set to $36.28\text{ V}$ (programmable via multiple I2C digipots on `RfBOT`); `0.8 V` minimum due to LM5176 $V_{\text{REF}}$; true `0 V` at bus via output disconnect |
| Output Current ($I_{\text{out}}$) | 0 A – 10 A (6 A min. acceptable) | **0 A** (isolated) / CC up to **10 A** | `0.30 V/A` current sense scaling ($3.0\text{ V}$ at $10\text{ A}$), set via MCU DAC; low-mA CC floor limited by CSA offset |
| Continuous Output Power | $\ge 80\text{ W}$ | $\ge 80\text{ W}$ (up to $\sim 200\text{ W}$ at higher $V_{\text{in}}$) | Peak inductor current limit set to $20\text{ A}$ via $5\text{ m}\Omega$ shunt |
| Efficiency ($\eta$) | $> 80\%$ | $> 85\%\text{–}94\%$ (mode-dependent) | Low-$R_{\text{DS(on)}}$ MOSFETs ($4.5\text{ m}\Omega$) |
| Switching Frequency ($f_{\text{sw}}$) | Fixed frequency | $\approx 300\text{ kHz}$ | Set via $R_4 = 43.1\text{ k}\Omega$ on `RT_SYNC` |
| Digital Control & Logic | 3.3 V MCU interface | **DAC** (CC limit), **I2C** (multi-digipot `RfBOT` network), **2–3× GPIO** (`EN` & isolation) | Exact GPIO count (2–3 lines) to be finalized with the firmware team |

### Project Milestones

- [x] System specification & power-stage sizing based on the TI LM5176 datasheet typical application.
- [x] Creation of custom LTspice symbols from vendor SPICE netlists (`LM5176`, `VOM1271`, `FDB045AN08A0`, `T2N7002AK`, `RB218T150NZ`).
- [x] Full schematic capture including external CC/CV loop (`LT6105` + `LT1638`) and back-to-back bus isolation (`VOM1271`).
- [x] LTspice transient verification (`startup`, logic enable gating, isolation switching, and isolated discharge).
- [ ] Integration of multi-stage I2C digital potentiometer network on `RfBOT` & 4-layer PCB layout (minimizing switching hot loops, Kelvin sensing for `R11`/`R12`, thermal vias).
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

    subgraph CTRL["Power & Digital Control Interface"]
        MCU["Host Microcontroller<br/>3.3 V Logic (DAC, I2C, 2–3× GPIO)"]
        LM5176["TI LM5176 Controller<br/>(f_sw ≈ 300 kHz)"]
        VOM["VOM1271<br/>Photovoltaic Driver"]
    end

    subgraph FEEDBACK["CC / CV Feedback Loops"]
        DIGIPOT["Multiple I2C Digital Potentiometers<br/>(Wide-Range Programmable RfBOT)"]
        VDIV["CV Feedback Divider<br/>RfTOP = 88.7 kΩ / RfBOT"]
        CSA["LT6105 High-Side CSA<br/>Gain = 60 V/V (0.30 V/A)"]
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
| `L1` | Power Inductor | $6.8\text{ }\mu\text{H}$ | Primary energy-transfer inductor |
| `R11`, `R12` | Current Shunts | $5\text{ m}\Omega$ | Peak inductor sensing (`R11`) & average charging current sensing (`R12`) |
| `U2` | **LT6105** | High-side CSA, $R_{14}=R_{16}=100\text{ }\Omega$, $R_{15}=6\text{ k}\Omega$ | Amplifies voltage across `R12` with gain $60\text{ V/V}$ ($0.30\text{ V/A}$) |
| `U3`, `D4` | **LT1638** + **1N4148** | Rail-to-rail op-amp + diode OR-ing | Constant-current error amplifier driven by MCU DAC, overriding `FB` when $I_{\text{out}} > I_{\text{set}}$ |
| `RfTOP`/`RfBOT` | Feedback Divider + **Multiple I2C Digipots** | $88.7\text{ k}\Omega$ top / multi-stage programmable bottom branch | Adjusts target CV voltage on `FB` safely at $0.8\text{ V}$ across the wide $0.8\text{ V}\text{–}35.2\text{ V}$ range with fine resolution |
| `U5`, `M5–M6` | **VOM1271** + 2× **FDB045AN08A0** | Photovoltaic isolated driver + common-source MOSFETs | Bidirectional bus disconnect isolating the charger during discharging & standby |
| `U4` | **T2N7002AK** | Small-signal N-MOSFET | Digital `EN` pull-down / converter gating from 3.3 V MCU GPIO |
| `D1–D3` | **RB218T150NZ** | $150\text{ V}$ Schottky diode | Bootstrap supply (`D1`, `D2`) and input bias path (`D3`) |

## 5. Key Engineering Calculations

### 5.1 Output Voltage Range & Feedback Divider (CV Mode)

The LM5176 regulates the `FB` pin to an internal reference voltage $V_{\text{REF}} = 0.8\text{ V}$. In the LTspice baseline with fixed $R_{\text{fTOP}} = 88.7\text{ k}\Omega$ and $R_{\text{fBOT}} = 2\text{ k}\Omega$, the maximum regulated CV ceiling is:

$$V_{\text{out,max}} = V_{\text{REF}} \left(1 + \frac{R_{\text{fTOP}}}{R_{\text{fBOT}}}\right) = 0.8\text{ V} \left(1 + \frac{88.7\text{ k}\Omega}{2\text{ k}\Omega}\right) = 36.28\text{ V}$$

Because $V_{\text{out}}$ depends hyperbolically on $R_{\text{fBOT}}$, spanning the wide $0.8\text{ V}\text{–}35.2\text{ V}$ range requires varying $R_{\text{fBOT}}$ from $\approx 2\text{ k}\Omega$ (high sensitivity at $35.2\text{ V}$) up to $>100\text{ k}\Omega$ (at low output voltages). Therefore, in the target PCB implementation, **multiple I2C digital potentiometers** (combined in a coarse/fine network safely referenced near the $0.8\text{ V}$ `FB` node) are used to maintain fine voltage step resolution across the entire output span. Because standard resistive feedback cannot regulate below the internal reference, the minimum regulated CV output is $V_{\text{out,min}} = V_{\text{REF}} = 0.8\text{ V}$, while true **$0\text{ V}$ / $0\text{ A}$ bus isolation** is achieved by turning off `VOM1271` (`M5`/`M6` open).

### 5.2 Input UVLO Threshold

Using the LM5176 rising enable threshold $V_{\text{EN,th}} \approx 1.22\text{ V}$ with $R_7 = 249\text{ k}\Omega$ and $R_8 = 93.1\text{ k}\Omega$:

$$V_{\text{IN,UVLO}} = V_{\text{EN,th}} \left(1 + \frac{R_7}{R_8}\right) = 1.22\text{ V} \left(1 + \frac{249\text{ k}\Omega}{93.1\text{ k}\Omega}\right) \approx 4.48\text{ V}$$

This guarantees reliable startup right below the $5\text{ V}$ minimum input specification while preventing operation during severe under-voltage conditions.

### 5.3 Inductor Sizing & Ripple Current ($L_1 = 6.8\text{ }\mu\text{H}$)

With timing resistor $R_4 = 43.1\text{ k}\Omega$ setting the switching frequency to $f_{\text{sw}} \approx 300\text{ kHz}$, the inductor peak-to-peak ripple current is governed by:

$$\Delta I_{L,\text{buck}} = \frac{V_{\text{out}} \cdot (V_{\text{in}} - V_{\text{out}})}{V_{\text{in}} \cdot f_{\text{sw}} \cdot L_1}, \qquad \Delta I_{L,\text{boost}} = \frac{V_{\text{in}} \cdot \left(1 - \frac{V_{\text{in}}}{V_{\text{out}}}\right)}{f_{\text{sw}} \cdot L_1}$$

- **Worst-case ripple** (occurs at $D = 0.5$, i.e., $35.2\text{ V} \to 17.6\text{ V}$ in Buck or $17.6\text{ V} \to 35.2\text{ V}$ in Boost):

$$\Delta I_{L,\text{max}} = \frac{35.2\text{ V}}{4 \cdot 300\text{ kHz} \cdot 6.8\text{ }\mu\text{H}} \approx 4.31\text{ A}$$

- **Nominal boost operating point** ($V_{\text{in}} = 24\text{ V} \to V_{\text{out}} = 35.2\text{ V}$): $\Delta I_L \approx 3.74\text{ A}$.
- **Deep boost operating point** ($V_{\text{in}} = 5\text{ V} \to V_{\text{out}} = 35.2\text{ V}$, $D \approx 0.858$): $\Delta I_L \approx 2.10\text{ A}$.

### 5.4 Cycle-by-Cycle Peak Current Limit

Using the LM5176 current-sense threshold ($V_{\text{CS,th}} \approx 100\text{ mV}$) and shunt $R_{11} = 5\text{ m}\Omega$:

$$I_{L,\text{peak,max}} = \frac{V_{\text{CS,th}}}{R_{11}} = \frac{100\text{ mV}}{5\text{ m}\Omega} = 20\text{ A}$$

This provides sufficient margin for $\ge 80\text{ W}$ continuous operation even at low input voltage ($I_{\text{in}} \approx \frac{80\text{ W}}{5\text{ V} \cdot 0.85} \approx 18.8\text{ A}$).

### 5.5 Output Current Sensing & DAC-Controlled CC Loop Scaling

The `LT6105` high-side amplifier senses voltage across $R_{12} = 5\text{ m}\Omega$ with $R_{14} = R_{16} = 100\text{ }\Omega$ and $R_{15} = 6\text{ k}\Omega$:

$$G_{\text{CSA}} = \frac{R_{15}}{R_{14}} = \frac{6\text{ k}\Omega}{100\text{ }\Omega} = 60\text{ V/V}$$

$$S_I = R_{12} \cdot G_{\text{CSA}} = 5\text{ m}\Omega \cdot 60 = 0.30\text{ V/A}$$

At full scale ($I_{\text{out}} = 10\text{ A}$), $V_{\text{CSA}} = 3.0\text{ V}$, which maps cleanly into the **3.3 V DAC dynamic range** of the host microcontroller. In the LTspice testbench, a DAC reference voltage of $V_1 = 1.0\text{ V}$ configures the regulated CC limit to:

$$I_{\text{limit}} = \frac{V_1}{S_I} = \frac{1.0\text{ V}}{0.30\text{ V/A}} \approx 3.33\text{ A}$$

### 5.6 MOSFET Conduction Loss Estimation

With `FDB045AN08A0` ($R_{\text{DS(on)}} \approx 4.5\text{ m}\Omega$), two MOSFETs conduct continuously in the back-to-back isolation stage (`M5`, `M6`):

$$P_{\text{cond,iso}} = 2 \cdot I_{\text{out}}^2 \cdot R_{\text{DS(on)}}$$

At $I_{\text{out}} = 6\text{ A}$, $P_{\text{cond,iso}} \approx 0.32\text{ W}$; at $I_{\text{out}} = 10\text{ A}$, $P_{\text{cond,iso}} \approx 0.90\text{ W}$, keeping thermal dissipation low without requiring bulky heatsinks.

## 6. Simulation and Verification (LTspice)

### Custom SPICE Model Integration

Because several key components were unavailable in the default LTspice library, I imported vendor `.lib`/`.sub` netlists and created custom `.asy` symbols for:
- `LM5176_TRANS` (Texas Instruments transient model)
- `FDB045AN08A0` (onsemi power MOSFET)
- `VOM1271` (Vishay isolated photovoltaic driver)
- `T2N7002AK_G0_00` & `RB218T150NZ`

To ensure numerical convergence with the switching controller and photovoltaic driver models, I configured the SPICE solver directives as follows:
```spice
.tran 12m startup
.options reltol=0.01 abstol=1e-9 vntol=1e-4 gmin=1e-10 cshunt=1e-13 method=gear
```

### Verified Simulation Scenarios

1. **Converter Startup & Soft-Start (`C9 = 4.7 nF`):** Verified controlled output ramp-up from $V_{\text{in}} = 24\text{ V}$ without excessive inrush current.
2. **Bidirectional Isolation Switching (`V_GPIO2`):** Toggled `VOM1271` using a $3.3\text{ V}$ pulse (`1.5 ms` delay, `6 ms` pulse width) to confirm clean connection/disconnection of the $20\text{ V}$ battery bus (`V_BAT`, $R_{\text{ser}} = 50\text{ m}\Omega$) with zero reverse leakage during simulated discharge/idle intervals.
3. **Logic Enable Gating (`Vin1` via `U4`):** Verified deterministic shutdown and restart of `LM5176` via the `EN` pin (`7 ms` delay).
4. **Isolated Battery Discharging Verification (`I1`):** Applied a $2\text{ A}$ discharge current pulse on `BAT_PLUS` at `8.5 ms` (after disabling `LM5176` at `7 ms` and opening `M5`/`M6` at `7.5 ms`) to verify that an external discharging section can draw current from `V_BAT` while the charging converter remains completely isolated with zero reverse leakage.

*(Add 2–3 white-background LTspice waveform PNGs here showing $V_{\text{out}}$, $I_{L1}$, $I(R_{12})$, and `VOM1271` isolation switching)*

## 7. References

- **Texas Instruments** – *LM5176 42-V Wide-$V_{\text{IN}}$ 4-Switch Synchronous Buck-Boost Controller Datasheet* (baseline topology, compensation, and power-stage sizing)
- **Analog Devices** – *LT6105 Precision, Extended Input Range Current Sense Amplifier Datasheet*
- **Analog Devices** – *LT1638 Dual Micropower Over-The-Top Rail-to-Rail Op-Amp Datasheet*
- **Vishay** – *VOM1271 Photovoltaic MOSFET Driver with Integrated Fast Turn-Off Datasheet*
- **onsemi** – *FDB045AN08A0 75V N-Channel PowerTrench MOSFET Datasheet*
