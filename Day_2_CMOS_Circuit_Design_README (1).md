# Day 2 – CMOS Circuit Design

## Index
1. [SPICE Simulation](#1-spice-simulation)
   - [Understanding Velocity Saturation](#11-understanding-velocity-saturation)
   - [Effect of Width and Length on Drain Current](#12-effect-of-width-and-length-on-drain-current)
   - [NMOS ID vs VDS Characteristics](#13-nmos-id-vs-vds-characteristics)
   - [NMOS ID vs VGS Characteristics](#14-nmos-id-vs-vgs-characteristics)
   - [Threshold Voltage Extraction](#15-threshold-voltage-extraction)
2. [Analysis of Voltage Transfer Characteristics](#2-analysis-of-voltage-transfer-characteristics)
   - [MOSFET as a Switch](#21-mosfet-as-a-switch)
   - [Working of CMOS Inverter](#22-working-of-cmos-inverter)
   - [NMOS and PMOS Output Characteristics](#23-nmos-and-pmos-output-characteristics)
   - [Load-Line Analysis](#24-load-line-analysis)
   - [Voltage Transfer Characteristics](#25-voltage-transfer-characteristics)
3. [Conclusion](#3-conclusion)

---

## 1. SPICE Simulation

In Day 1, we learned the basics of SPICE simulation, MOSFET model parameters, and the effect of transistor dimensions.

In Day 2, we continued the simulations to understand how transistor dimensions affect drain current. We also studied **velocity saturation**, NMOS characteristics, and threshold-voltage extraction.

### 1.1 Understanding Velocity Saturation

When an electric field is applied across a MOSFET channel, electrons move from source to drain.

- At low electric fields, increasing the field increases carrier velocity.
- At high electric fields, carrier velocity approaches a maximum value called **saturation velocity**.
- Beyond this point, increasing the electric field does not increase carrier velocity proportionally.

This effect is called **velocity saturation**. It is especially important in short-channel MOSFETs.

### 1.2 Effect of Width and Length on Drain Current

We simulated two NMOS devices with different channel dimensions.

| Device | Width (W) | Length (L) | Peak drain current |
|---|---:|---:|---:|
| Device 1 | 1.8 µm | 1.2 µm | ≈ 410 µA |
| Device 2 | 0.375 µm | 0.25 µm | ≈ 210 µA |

**Observation**

After reducing the width and length, the peak drain current decreased from approximately 410 µA to 210 µA in these simulations.

**Why does the current change?**

- Drain current depends on transistor dimensions, particularly the W/L ratio.
- Reducing the dimensions changes the channel behaviour.
- In short-channel devices, velocity saturation affects the current, so the ideal long-channel equations may not accurately predict it.

**Key point:** The drain current depends on both device dimensions and short-channel effects. The result above is specific to the simulated model and bias conditions.

*Add simulation screenshots here:*
- `images/day2_width_length_comparison.png`
- `images/day2_velocity_saturation.png`

### 1.3 NMOS ID vs VDS Characteristics

This simulation shows how NMOS drain current (ID) changes with drain-to-source voltage (VDS).

**Simulation setup**
- Keep VGS constant for each curve.
- Sweep VDS.
- Repeat for different VGS values and observe ID.

**Operating regions**
- **Linear region:** At a small VDS, drain current increases as VDS increases.
- **Saturation region:** At a sufficiently high VDS, the ideal long-channel model predicts that drain current becomes approximately constant.

As VGS increases, the inversion channel becomes stronger and the drain current increases.

*Add graph here: `images/day2_nmos_id_vds.png`*

### 1.4 NMOS ID vs VGS Characteristics

This simulation shows how drain current changes with gate-to-source voltage (VGS).

**Simulation setup**
- Keep VDS constant.
- Sweep VGS.
- Observe the change in drain current.

**Observation**
- Below threshold voltage, the device is in the OFF or weak-inversion region.
- Above threshold voltage, an inversion channel forms and drain current increases.

The ID–VGS curve helps identify the threshold voltage of the NMOS device.

*Add graph here: `images/day2_nmos_id_vgs.png`*

### 1.5 Threshold Voltage Extraction

Threshold voltage (VTH) can be estimated from the ID–VGS characteristic.

For this simulation, the tangent method was used:

1. Identify the approximately linear portion of the ID–VGS curve.
2. Draw a tangent along this portion.
3. Extend the tangent to the VGS axis.
4. Read the corresponding VGS value.

**Extracted value:**

\[
V_{TH} \approx 0.77\text{ V}
\]

This value applies to the particular device model and simulation conditions used.

---

## 2. Analysis of Voltage Transfer Characteristics

A **CMOS inverter** is a basic digital circuit that produces the opposite logic level at its output.

It contains:
- One PMOS transistor connected to the positive supply (VDD).
- One NMOS transistor connected to the ground supply (VSS).
- Both gates connected to the input (VIN).
- Both drains connected to the output (VOUT).

### 2.1 MOSFET as a Switch

For a basic digital explanation, a MOSFET can be treated as a voltage-controlled switch.

**OFF condition**

When the gate-to-source voltage is below the required threshold, the transistor is considered OFF in the simplified switch model. It provides no strong conducting channel.

**ON condition**

When the gate-to-source voltage exceeds the required threshold, a conducting channel forms and current can flow between drain and source.

- An NMOS turns on when its gate is sufficiently positive relative to its source.
- A PMOS turns on when its gate is sufficiently negative relative to its source.

**Note:** An ON transistor is not a perfect short circuit. It has finite ON resistance, and its current depends on the applied voltages and operating region.

### 2.2 Working of CMOS Inverter

The inverter operation depends on the input voltage.

| Input (VIN) | PMOS | NMOS | Output (VOUT) |
|---|---|---|---|
| LOW (0 V) | ON | OFF | HIGH (approximately VDD) |
| HIGH (approximately VDD) | OFF | ON | LOW (approximately VSS) |

**Case 1: VIN = 0 V**
- PMOS is ON and NMOS is OFF.
- The output is pulled up towards VDD through the PMOS.
- The output becomes HIGH.

**Case 2: VIN = HIGH**
- NMOS is ON and PMOS is OFF.
- The output is pulled down towards VSS through the NMOS.
- The output becomes LOW.

**Observation:** The CMOS inverter produces the logical complement of its input.

### 2.3 NMOS and PMOS Output Characteristics

To understand the inverter, we first study the output characteristics of the individual transistors.

For the NMOS:

\[
V_{GSN}=V_{IN}-V_{SS}
\]

\[
V_{DSN}=V_{OUT}-V_{SS}
\]

For the PMOS:

\[
V_{GSP}=V_{IN}-V_{DD}
\]

\[
V_{DSP}=V_{OUT}-V_{DD}
\]

With the current reference directions used in this analysis:

\[
I_{DSP}=-I_{DSN}
\]

The negative sign indicates that the PMOS and NMOS current reference directions are opposite.

**NMOS characteristics**
- Plot IDSN against VDSN for different VGSN values.
- Increasing VGSN increases the NMOS drain current.
- The curves show the linear and saturation regions.

**PMOS characteristics**
- Plot the PMOS drain current against its drain-to-source voltage for different gate voltages.
- With the chosen reference convention, PMOS voltages and currents may appear negative.
- Increasing the magnitude of the PMOS gate drive increases the magnitude of its drain current.

*Add combined characteristic diagram here: `images/day2_nmos_pmos_characteristics.png`*

### 2.4 Load-Line Analysis

Load-line analysis combines the NMOS and PMOS output characteristics to find the inverter output voltage for a selected input voltage.

For each fixed input voltage:

**NMOS**

\[
V_{GSN}=V_{IN}-V_{SS}
\]

\[
V_{DSN}=V_{OUT}-V_{SS}
\]

**PMOS**

\[
V_{GSP}=V_{IN}-V_{DD}
\]

\[
V_{DSP}=V_{OUT}-V_{DD}
\]

Both transistors are connected to the same output node. Therefore, they must have the same VOUT.

At DC equilibrium, the current supplied by one transistor balances the current drawn by the other, using a consistent current-reference convention. The intersection of the corresponding NMOS and PMOS curves gives the operating output voltage.

Repeat the process for different input voltages. In this exercise, the selected values were:

- VIN = 0 V
- VIN = 0.5 V
- VIN = 1 V
- VIN = 1.5 V
- VIN = 2 V

*Add load-line intersection graph here: `images/day2_load_line_intersections.png`*

### 2.5 Voltage Transfer Characteristics

The **Voltage Transfer Characteristic (VTC)** is a plot of output voltage (VOUT) against input voltage (VIN).

After finding the load-line intersection for each input voltage, plot the corresponding VOUT values against VIN.

For the simulation with VDD = 2 V, the observed operating points were:

| VIN (V) | Approx. VOUT (V) | PMOS region | NMOS region |
|---:|---:|---|---|
| 0.0 | 2.0 | Linear | OFF |
| 0.5 | 1.5–2.0 | Linear | Saturation |
| 1.0 | 1.0 | Saturation | Saturation |
| 1.5 | 0–0.5 | Saturation | Linear |
| 2.0 | 0.0 | OFF | Linear |

These are approximate values from the given simulation and its device models.

**Operating-point explanation**

1. **VIN = 0 V:** PMOS is ON, NMOS is OFF, and VOUT is approximately 2 V.
2. **VIN = 0.5 V:** Both devices conduct in the stated operating regions; VOUT remains relatively high.
3. **VIN = 1 V:** Both devices are in saturation in the observed operating point. VOUT is approximately 1 V, near the switching region.
4. **VIN = 1.5 V:** VOUT is relatively low; PMOS is in saturation and NMOS is in the linear region.
5. **VIN = 2 V:** PMOS is OFF, NMOS is ON, and VOUT is approximately 0 V.

**Observation:** As VIN increases from 0 V to 2 V, VOUT decreases from approximately 2 V to 0 V. This confirms the inverting action of the CMOS inverter.

*Add final VTC graph here: `images/day2_cmos_inverter_vtc.png`*

---

## 3. Conclusion

In Day 2, we used SPICE simulations to study the effect of transistor dimensions on drain current and learned why velocity saturation is important in short-channel MOSFETs.

We examined NMOS ID–VDS and ID–VGS characteristics and estimated the threshold voltage from the transfer curve.

We then studied CMOS inverter operation, compared NMOS and PMOS output characteristics, and used load-line intersections to determine output voltages for different input values.

**Day 2 Outcome:** Understanding velocity saturation, MOSFET output characteristics, threshold-voltage extraction, CMOS inverter operation, load-line analysis, and Voltage Transfer Characteristics (VTC).

---

## Suggested Repository Layout

```text
CMOS-Circuit-Design/
├── README.md
├── Day-1/
│   └── README.md
├── Day-2/
│   ├── README.md
│   └── images/
│       ├── day2_width_length_comparison.png
│       ├── day2_velocity_saturation.png
│       ├── day2_nmos_id_vds.png
│       ├── day2_nmos_id_vgs.png
│       ├── day2_nmos_pmos_characteristics.png
│       ├── day2_load_line_intersections.png
│       └── day2_cmos_inverter_vtc.png
└── ...
```

Replace the image filenames above with the actual screenshots from your simulations. Keep each day's notes and images inside that day's folder.
