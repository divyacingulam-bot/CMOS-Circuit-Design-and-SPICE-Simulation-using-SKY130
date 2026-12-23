# Day 1: CMOS Circuit Design and SPICE Simulation using Sky130

## Overview

Day 1 focuses on understanding MOSFET fundamentals and analysing NMOS transistor characteristics through theoretical concepts and practical SPICE simulations.

The study begins with the importance of circuit-level simulation in VLSI design, followed by NMOS transistor structure, threshold voltage, body effect, resistive-region operation, saturation-region operation and drain-current equations.

The theoretical concepts are explored using the **Sky130 PDK and Ngspice simulator**. The practical exercise uses an NMOS transistor netlist and a nested DC sweep to observe the current response for different input-voltage conditions.

## 1. Introduction to Circuit Design and SPICE

Modern digital circuits are designed using CMOS technology, which combines NMOS and PMOS transistors to implement logic gates and other integrated circuit components.

SPICE stands for **Simulation Program with Integrated Circuit Emphasis**.

It is used to simulate electronic circuits and study their electrical behaviour before physical fabrication.

### Why are SPICE simulations important?

- Analyse transistor voltage and current characteristics.
- Study circuit behaviour under different operating conditions.
- Understand propagation delay and transistor performance.
- Evaluate the effect of transistor dimensions (W/L).
- Generate device-level characteristics.
- Support standard-cell characterization and timing analysis.

SPICE simulations are particularly important because transistor behaviour changes with input voltage, output load, process conditions and temperature.

---

## 2. NMOS Transistor Fundamentals

An NMOS transistor is a four-terminal semiconductor device.

Its four terminals are:

- Drain (D)
- Gate (G)
- Source (S)
- Bulk (B)

The gate voltage controls the formation of an inversion channel between the source and drain.

### NMOS Channel Formation

When a positive voltage is applied to the gate, holes near the semiconductor surface are repelled. As the gate voltage increases, electrons accumulate near the surface and form an inversion channel.

When the gate-to-source voltage reaches the threshold voltage, a conducting channel is formed.

### Important Parameters

| Parameter | Description |
|---|---|
| VGS | Gate-to-source voltage |
| VDS | Drain-to-source voltage |
| VSB | Source-to-body voltage |
| VT | Threshold voltage |
| W | Channel width |
| L | Channel length |
| ID | Drain current |

---

## 3. Threshold Voltage and Body Effect

Threshold voltage is the minimum gate-to-source voltage required to form a strong inversion channel in an NMOS transistor.

The threshold voltage changes with the source-to-body voltage due to the body effect.

### Body Effect Equation

\[
V_T = V_{T0} + \gamma \left(\sqrt{2\phi_F + V_{SB}}-\sqrt{2\phi_F}\right)
\]

Where:

- VT0 = Threshold voltage at zero body bias.
- γ = Body-effect coefficient.
- ϕF = Fermi potential.
- VSB = Source-to-body voltage.

### Key Observation

As VSB increases, the reverse bias between the source and body increases. This increases the depletion-region width and raises the threshold voltage.

---

## 4. NMOS Resistive Region of Operation

When the NMOS transistor is ON and the drain-to-source voltage is sufficiently small, it operates in the linear or resistive region.

### Operating Condition

\[
V_{GS} > V_T
\]

\[
V_{DS} < V_{GS} - V_T
\]

In this region, the transistor behaves approximately like a voltage-controlled resistor.

### Channel Voltage

The channel voltage varies from source to drain.

- At the source: V(x) = 0
- At the drain: V(x) = VDS

The effective gate-to-channel voltage is:

\[
V_{GC}(x) = V_{GS} - V(x)
\]

The channel charge decreases from source to drain because the local gate-to-channel voltage decreases.

---

## 5. NMOS Saturation Region of Operation

As VDS increases, the channel becomes narrower near the drain.

When the drain-end gate-to-channel voltage reaches the threshold voltage, pinch-off occurs.

### Saturation Boundary

\[
V_{DS(sat)} = V_{GS} - V_T
\]

### Saturation Condition

\[
V_{DS} \geq V_{GS} - V_T
\]

In the ideal long-channel model, the drain current becomes approximately independent of VDS after the transistor enters saturation. Practical technology models can include channel-length modulation and other non-ideal effects.

---

## 6. Drain Current Derivation

The drain current is related to the inversion charge, carrier mobility and electric field along the channel.

### Channel Charge

\[
Q_i(x) = -C_{ox}\left[V_{GS} - V(x) - V_T\right]
\]

where:

\[
C_{ox} = \frac{\epsilon_{ox}}{t_{ox}}
\]

### Linear Region Drain Current

\[
I_D = \mu_n C_{ox}\frac{W}{L}
\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^{2}}{2}\right]
\]

Valid for:

\[
V_{DS} \leq V_{GS} - V_T
\]

Defining:

\[
k_n = \mu_n C_{ox}\frac{W}{L}
\]

The equation becomes:

\[
I_D = k_n\left[(V_{GS}-V_T)V_{DS}-\frac{V_{DS}^{2}}{2}\right]
\]

### Saturation Region Drain Current

For an ideal long-channel NMOS:

\[
I_{D,sat} = \frac{k_n}{2}(V_{GS}-V_T)^2
\]

Equivalent expression:

\[
I_{D,sat} = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS}-V_T)^2
\]

These equations provide the theoretical foundation for analysing NMOS current-voltage characteristics.

---

## 7. Introduction to SPICE Netlists

A SPICE netlist is a text-based description of an electronic circuit.

It specifies:

- Circuit components.
- Node connections.
- Component values.
- Transistor models.
- Simulation commands.

### MOSFET Netlist Syntax

```spice
Mname Drain Gate Source Bulk Model W=value L=value
```

The MOSFET terminal order is:

**D – G – S – B**

### Other Component Syntax

Resistor:

```spice
Rname Node1 Node2 Resistance
```

Voltage source:

```spice
Vname PositiveNode NegativeNode Voltage
```

In SPICE, node `0` represents ground.

---

## 8. Sky130 PDK and Ngspice

### Sky130 PDK

PDK stands for Process Design Kit.

The Sky130 PDK provides technology-specific information and transistor models required for circuit design and simulation.

The NMOS model used in this lab is:

```spice
sky130_fd_pr__nfet_01v8
```

### Process Corners

| Corner | Description |
|---|---|
| TT | Typical-Typical |
| SS | Slow-Slow |
| FF | Fast-Fast |

These corners represent different transistor performance conditions caused by manufacturing variations.

### Ngspice

Ngspice is an open-source circuit simulator used to perform SPICE-based circuit analysis.

It supports different types of analyses, including:

- Operating point analysis.
- DC sweep analysis.
- Transient analysis.
- AC analysis.

---

## 9. Practical Lab Implementation

### Objective

To simulate an NMOS transistor using the Sky130 technology model and perform a nested DC sweep using Ngspice.

### Step 1: Clone the Workshop Repository

```bash
git clone https://github.com/kunal123/sky130CircuitDesignWorkshop.git
```

### Step 2: Navigate to the Design Directory

```bash
cd sky130CircuitDesignWorkshop/design
```

### Step 3: Explore the Available Files

```bash
ls
```

The directory contains SPICE files used for NMOS and CMOS inverter simulations.

### Step 4: Open the Day 1 SPICE Netlist

```bash
vim day1_nfet_idvds_L2_W5.spice
```

### Netlist

```spice
* Model Description
.param temp=27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc
.end
```

The netlist contains the NMOS transistor declaration, model library, voltage sources and DC simulation commands.

### Step 5: Execute the Simulation

```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

Ngspice reads the netlist and performs the specified circuit simulation.

### Step 6: Display Available Vectors

```spice
display
```

This command displays the available voltage and current vectors.

### Step 7: Plot the Supply Branch Current

```spice
plot -vdd#branch
```

The negative sign reverses the displayed sign of the VDD branch current. It does not change the actual circuit behaviour.

---

## 10. Simulation Results and Observations

### NMOS DC Sweep Characteristics

The DC sweep generates multiple current-response curves for the different values of the swept input source.

### Graph Interpretation

- The horizontal axis represents the swept voltage, displayed as `V-sweep` in the captured plot.
- The vertical axis represents current in microamperes (µA).
- The plotted expression is `-vdd#branch`.
- Multiple curves are visible because the netlist performs a nested DC sweep.
- The current increases as the swept voltage increases.
- Several curves approach flatter regions at higher swept-voltage values.
- Different curves reach different current levels because the second sweep changes the input-source condition.

**Note:** The screenshot plots the VDD source branch current against the voltage sweep. It should not be labelled as a direct ID–VDS plot without verifying the circuit node voltages and current path.

### Experimental Observations

1. Successfully executed the NMOS SPICE netlist using Ngspice.
2. Loaded the Sky130 NMOS transistor model.
3. Performed nested DC sweep analysis.
4. Generated multiple current-response curves.
5. Observed the increase and flattening of current across the sweep.
6. Identified the negative current sign convention of the VDD branch.
7. Used `plot -vdd#branch` to display the branch current with the chosen sign.

### Output Waveform

The following is the original waveform screenshot captured from the Ngspice simulation session.

![Day 1 NMOS DC sweep output](images/day1_nmos_dc_sweep.webp)

**Result:** The DC sweep output was generated successfully and the VDD branch-current response was visualized for multiple input-voltage conditions.

---

## 11. Key Learnings

- Understood the fundamentals of CMOS circuit design and SPICE simulation.
- Studied NMOS transistor structure and channel formation.
- Understood threshold voltage and body effect.
- Analysed resistive and saturation operating regions.
- Studied the NMOS drain-current equations.
- Learned SPICE netlist syntax and component declarations.
- Explored the Sky130 PDK and transistor model files.
- Performed nested DC sweep simulation using Ngspice.
- Generated and interpreted the current-response curves.

---

## 12. Conclusion

Day 1 establishes the fundamentals of CMOS circuit design and transistor-level simulation.

The theoretical study of NMOS operation, threshold voltage, body effect and drain-current equations is complemented by practical simulation using the Sky130 PDK and Ngspice.

The generated DC sweep waveform provides practical experience in preparing a SPICE netlist, running simulation commands, inspecting current vectors and interpreting transistor-level circuit behaviour.

---

## Repository Structure

```text
Day1-CMOS-Circuit-Design-SKY130/
│
├── README.md
│
├── simulation/
│   └── day1_nfet_idvds_L2_W5.spice
│
└── images/
    └── day1_nmos_dc_sweep.webp
```

## References

- [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk)
- [Ngspice Documentation](https://ngspice.sourceforge.io/docs.html)
- [Sky130 Circuit Design Workshop](https://github.com/kunal123/sky130CircuitDesignWorkshop)
