# LTspice — 30-Day Circuit Design & Simulation Portfolio

**A Practical Electronics Engineering Portfolio | 30 Circuits | 30 Engineering Exercises**

A structured electronics engineering learning and simulation portfolio developed using **LTspice**.

This repository documents 30 electronic circuit design and simulation exercises, progressing from fundamental circuit analysis to advanced analog electronics, switching circuits, power converters, protection systems, and practical power management applications.

The objective is to strengthen circuit design fundamentals, simulation skills, theoretical analysis, engineering verification, and technical documentation through practical circuit development.

---

## Project Overview

| Attribute | Details |
|---|---|
| Project | LTspice Circuit Design & Simulation |
| Duration | 30 Days |
| Total Circuits | 30 |
| Primary Software | LTspice |
| Engineering Domain | Electronics Engineering |
| Main Focus | Circuit Design, Simulation and Verification |
| Documentation | GitHub |
| Learning Approach | Theory + Design + Simulation + Analysis |

---

## Technical Domains Covered

- DC and AC Circuit Analysis
- Electrical Network Analysis
- Passive Electronic Components
- Semiconductor Device Characterization
- Diode and Rectifier Circuits
- BJT and MOSFET Circuit Design
- Analog Amplifiers
- Operational Amplifier Applications
- Active and Passive Filters
- Signal Conditioning
- Comparator and Control Circuits
- Regulated Power Supplies
- MOSFET Switching and Gate Drivers
- PWM Control
- DC-DC Power Converters
- Motor Drive Electronics
- Feedback and Control Systems
- Battery Charging Systems
- Electronic Protection Circuits
- Voltage and Current Sensing
- Automotive Electronics
- Component Tolerance and Reliability Analysis
- Power Management Systems

---

# 30-Day Circuit Design Roadmap

## Level 01 — Foundation Circuits

**Days 01–07 | Fundamental Electrical and Electronic Circuit Analysis**

Develop an understanding of circuit behaviour, electrical laws, passive components, transient response, resonance, and rectification.

### Day 01 — DC Voltage Divider Circuit

**Concepts:**
- Ohm's Law
- Voltage Divider Rule
- Series Resistor Networks
- Kirchhoff's Voltage Law
- Kirchhoff's Current Law
- DC Operating Point Analysis

**Simulation:** `.op`

**Engineering Objective:** Design a DC voltage divider, calculate its output voltage, verify current and power, and investigate the loading effect.

### Day 02 — Series and Parallel Resistor Networks

**Concepts:**
- Series and Parallel Resistance
- Equivalent Resistance
- Current Division
- Voltage Distribution
- Power Dissipation
- Network Analysis

**Simulation:** `.op`

**Engineering Objective:** Analyse combined resistor networks and verify equivalent resistance, branch currents, voltage distribution, and power dissipation.

### Day 03 — RC Charging and Discharging Circuit

**Concepts:**
- Capacitor Behaviour
- Time Constant
- Charging and Discharging
- Initial and Final Conditions
- Transient Response

**Simulation:** `.tran`

**Engineering Objective:** Investigate capacitor charging and discharging behaviour and verify the theoretical RC time constant against simulation results.

### Day 04 — RL Transient Response Circuit

**Concepts:**
- Inductor Behaviour
- Magnetic Energy Storage
- Inductor Current
- RL Time Constant
- Switching Transients

**Simulation:** `.tran`

**Engineering Objective:** Analyse inductor current and voltage during switching and investigate transient response and stored magnetic energy.

### Day 05 — RLC Resonance Circuit

**Concepts:**
- Series and Parallel RLC Networks
- Resonant Frequency
- Damping
- Quality Factor
- Bandwidth
- Frequency Response

**Simulation:** `.ac` and `.tran`

**Engineering Objective:** Study resonance, frequency response, damping characteristics, and the effect of component values on circuit behaviour.

### Day 06 — Diode Characteristics and Half-Wave Rectifier

**Concepts:**
- PN Junction Diode
- Forward and Reverse Bias
- Diode Forward Voltage
- Reverse Behaviour
- Half-Wave Rectification

**Simulation:** `.dc` and `.tran`

**Engineering Objective:** Investigate diode characteristics and simulate AC-to-pulsating-DC conversion using a half-wave rectifier.

### Day 07 — Full-Wave Bridge Rectifier with Capacitor Filter

**Concepts:**
- Bridge Rectification
- Diode Conduction
- Capacitor Filtering
- Ripple Voltage
- Ripple Frequency
- Rectifier Losses

**Simulation:** `.tran`

**Engineering Objective:** Design a full-wave bridge rectifier and investigate how a capacitor filter reduces output voltage ripple.

---

## Level 02 — Intermediate Electronics

**Days 08–15 | Semiconductor Devices, Analog Circuits and Signal Conditioning**

Develop practical knowledge of semiconductor-based circuits, amplifiers, operational amplifiers, filters, and regulated power supplies.

### Day 08 — Zener Diode Voltage Regulator

**Concepts:**
- Zener Breakdown
- Voltage Regulation
- Series Resistance
- Line Regulation
- Load Regulation
- Current Limiting

**Simulation:** `.op`, `.dc` and `.tran`

**Engineering Objective:** Design a Zener-based voltage regulator and evaluate output stability under different input voltages and load conditions.

### Day 09 — BJT Common-Emitter Amplifier

**Concepts:**
- BJT Operating Regions
- Transistor Biasing
- Q-Point
- Voltage Gain
- Signal Amplification
- Clipping and Distortion

**Simulation:** `.op`, `.tran` and `.ac`

**Engineering Objective:** Design and analyse a common-emitter amplifier, establish its operating point, and evaluate gain and signal distortion.

### Day 10 — MOSFET Common-Source Amplifier

**Concepts:**
- MOSFET Operating Regions
- Gate Biasing
- Drain Current
- Common-Source Configuration
- Voltage Gain
- Frequency Response

**Simulation:** `.op`, `.tran` and `.ac`

**Engineering Objective:** Design a MOSFET amplifier and investigate biasing, voltage gain, operating regions, and frequency response.

### Day 11 — Operational Amplifier Inverting and Non-Inverting Amplifier

**Concepts:**
- Ideal and Practical Op-Amp Behaviour
- Negative Feedback
- Inverting Amplifier
- Non-Inverting Amplifier
- Closed-Loop Gain
- Saturation and Bandwidth

**Simulation:** `.op`, `.tran` and `.ac`

**Engineering Objective:** Design and compare inverting and non-inverting amplifier configurations and verify their theoretical and simulated gains.

### Day 12 — Active Low-Pass, High-Pass and Band-Pass Filters

**Concepts:**
- Frequency Response
- Cutoff Frequency
- Passband and Stopband
- Filter Gain
- Bandwidth
- Bode Plot Analysis

**Simulation:** `.ac`

**Engineering Objective:** Design and analyse active filter configurations and investigate how component values affect cutoff frequency and frequency response.

### Day 13 — Comparator with Schmitt Trigger

**Concepts:**
- Comparator Operation
- Reference Voltage
- Positive Feedback
- Hysteresis
- Upper and Lower Thresholds
- Noise Immunity

**Simulation:** `.op` and `.tran`

**Engineering Objective:** Design a Schmitt trigger circuit and verify switching thresholds and noise-resistant behaviour.

### Day 14 — Precision Rectifier and Peak Detector

**Concepts:**
- Precision Rectification
- Op-Amp Applications
- Peak Detection
- Diode Compensation
- Signal Conditioning
- Capacitor Discharge

**Simulation:** `.tran`

**Engineering Objective:** Design precision rectifier and peak detector circuits and investigate their response to low-amplitude input signals.

### Day 15 — Complete Regulated DC Power Supply

**Concepts:**
- AC Rectification
- Capacitor Filtering
- Voltage Regulation
- Ripple Analysis
- Load Regulation
- Power Dissipation

**Simulation:** `.tran` and `.op`

**Engineering Objective:** Integrate rectification, filtering, and voltage regulation into a complete DC supply and evaluate its output under different operating conditions.

---

## Level 03 — Advanced Electronics and Power Conversion

**Days 16–23 | Switching Electronics, Power Converters, Motor Drivers and Feedback Systems**

Develop practical understanding of switching behaviour, power conversion, MOSFET gate driving, motor control, and feedback regulation.

### Day 16 — MOSFET Switching and Gate-Drive Circuit

**Concepts:**
- MOSFET Switching
- Gate Threshold Voltage
- Gate Charge
- Gate Resistance
- Rise and Fall Time
- Switching Losses

**Simulation:** `.tran`

**Engineering Objective:** Investigate MOSFET switching behaviour and evaluate gate-drive requirements, switching transitions, and power losses.

### Day 17 — PWM Generator and Controlled Resistive Load

**Concepts:**
- Pulse Width Modulation
- Duty Cycle
- Switching Frequency
- Average Output Voltage
- Switching Behaviour
- Load Response

**Simulation:** `.tran`

**Engineering Objective:** Develop a PWM-based switching circuit and evaluate the effect of duty cycle and switching frequency on load behaviour.

### Day 18 — DC-DC Buck Converter

**Concepts:**
- Step-Down Conversion
- Inductor Energy Storage
- MOSFET Switching
- Output Ripple
- Continuous Conduction Mode
- Discontinuous Conduction Mode

**Simulation:** `.tran`

**Engineering Objective:** Design and analyse a buck converter and investigate output voltage, inductor current, ripple, and operating modes.

### Day 19 — DC-DC Boost Converter

**Concepts:**
- Step-Up Conversion
- Inductor Charging and Discharging
- Switching Operation
- Output Voltage
- Current Ripple
- Conversion Efficiency

**Simulation:** `.tran`

**Engineering Objective:** Design a boost converter and investigate voltage conversion, inductor current, switching behaviour, and efficiency.

### Day 20 — Non-Isolated Buck-Boost Converter

**Concepts:**
- Step-Up and Step-Down Conversion
- Switching Energy Transfer
- Inductor Current
- Output Polarity
- Duty Cycle
- Component Stress

**Simulation:** `.tran`

**Engineering Objective:** Analyse a non-isolated buck-boost converter and investigate output regulation and component operating conditions.

### Day 21 — MOSFET H-Bridge DC Motor Driver

**Concepts:**
- H-Bridge Configuration
- Motor Direction Control
- MOSFET Switching
- Inductive Load Behaviour
- Dead Time
- Shoot-Through Prevention

**Simulation:** `.tran`

**Engineering Objective:** Simulate an H-bridge motor driver and investigate switching combinations, direction control, and protection against shoot-through.

### Day 22 — Closed-Loop Voltage Regulator

**Concepts:**
- Feedback Control
- Reference Voltage
- Error Amplifier
- Closed-Loop Regulation
- Compensation
- Stability and Transient Response

**Simulation:** `.tran`, `.ac` and `.op`

**Engineering Objective:** Develop a feedback-based voltage regulator and investigate output regulation, load response, and loop stability.

### Day 23 — Isolated Flyback Converter

**Concepts:**
- Isolated Power Conversion
- Transformer Modelling
- Primary and Secondary Switching
- Energy Transfer
- Output Regulation
- Snubber Design

**Simulation:** `.tran`

**Engineering Objective:** Develop a simplified flyback converter model and analyse switching operation, energy transfer, voltage stress, and snubber behaviour.

---

## Level 04 — Industry-Oriented Electronics Applications

**Days 24–30 | Power Management, Protection, Sensing, Automotive Electronics and Design Verification**

Apply the previously developed circuit design and simulation skills to more complete engineering applications.

### Day 24 — Synchronous Buck Converter

**Concepts:**
- High-Side and Low-Side MOSFETs
- Synchronous Rectification
- Gate Driving
- Dead-Time Control
- Conduction Losses
- Switching Efficiency

**Simulation:** `.tran`

**Engineering Objective:** Design and evaluate a synchronous buck converter and compare its behaviour with a conventional buck converter.

### Day 25 — CC-CV Battery Charging Controller

**Concepts:**
- Constant Current Charging
- Constant Voltage Charging
- Current Regulation
- Voltage Regulation
- Charging Profile
- Protection Thresholds

**Simulation:** `.op` and `.tran`

**Engineering Objective:** Develop a simplified CC-CV charging controller model and investigate the transition between constant-current and constant-voltage operation.

### Day 26 — Overvoltage, Overcurrent and Reverse-Polarity Protection

**Concepts:**
- Overvoltage Protection
- Overcurrent Protection
- Reverse-Polarity Protection
- TVS Diodes
- Current Limiting
- Fault Response

**Simulation:** `.op`, `.dc` and `.tran`

**Engineering Objective:** Develop a protection circuit and evaluate its behaviour under normal operating conditions and simulated electrical fault conditions.

### Day 27 — Precision Voltage and Current Sensing

**Concepts:**
- Current Shunt Resistor
- Differential Amplifier
- Voltage Measurement
- Current Measurement
- Signal Conditioning
- Measurement Accuracy

**Simulation:** `.op`, `.dc` and `.ac`

**Engineering Objective:** Design voltage and current sensing circuits and investigate measurement range, sensitivity, signal conditioning, and accuracy.

### Day 28 — Automotive-Style 12 V Load Protection and Driver

**Concepts:**
- Automotive-Style 12 V Supply
- Load Switching
- Inductive Load Protection
- Reverse-Battery Protection
- Transient Suppression
- MOSFET Load Driver

**Simulation:** `.op` and `.tran`

**Engineering Objective:** Develop a simplified automotive-style load driver and evaluate its response to switching, reverse-polarity, and transient test conditions.

### Day 29 — Component Tolerance and Reliability Verification

**Concepts:**
- Component Tolerances
- Parameter Sweeps
- Monte Carlo Analysis
- Worst-Case Analysis
- Sensitivity Analysis
- Fault Testing

**Simulation:** Parameter Sweeps and Monte Carlo Analysis

**Engineering Objective:** Investigate how component variations and operating conditions affect circuit performance and identify potential design weaknesses.

### Day 30 — Complete Industrial DC-DC Power Management System

**Concepts:**
- Integrated Power Conversion
- Feedback Regulation
- Voltage Sensing
- Current Sensing
- Circuit Protection
- Efficiency Evaluation
- Design Verification

**Simulation:** `.op`, `.tran`, `.ac` and parameter-based verification where applicable.

**Engineering Objective:** Develop an integrated DC-DC power management system combining conversion, feedback, sensing, and protection. Evaluate its performance across multiple operating conditions.

---

# Engineering Workflow

Each circuit is approached using a systematic engineering design and verification process.

### 1. Requirement Analysis
- Understand the purpose of the circuit.
- Identify input and output requirements.
- Define expected operating conditions.

### 2. Theoretical Design
- Apply relevant electrical and electronic principles.
- Derive important equations.
- Calculate expected voltage, current, power, gain, frequency, and other relevant parameters.

### 3. Component Selection
- Select suitable electronic components.
- Determine component values.
- Consider voltage, current, power, and operating limits.

### 4. Circuit Development
- Create the circuit schematic in LTspice.
- Configure component values.
- Connect and label circuit nodes.
- Use appropriate component models.

### 5. Simulation
- Select the appropriate simulation method.
- Configure simulation parameters.
- Execute the simulation.
- Observe circuit behaviour.

### 6. Waveform and Measurement Analysis
- Analyse voltage and current waveforms.
- Evaluate power dissipation.
- Measure relevant operating parameters.
- Identify unexpected circuit behaviour.

### 7. Engineering Verification
- Compare theoretical and simulated results.
- Test multiple input and load conditions.
- Perform relevant component-value variations.
- Investigate fault and protection behaviour where applicable.

### 8. Technical Documentation
- Record circuit specifications.
- Include theoretical calculations.
- Save schematic and simulation results.
- Explain engineering observations.
- Document limitations and possible improvements.

---

# Simulation Techniques

The following LTspice simulation techniques are used throughout the portfolio:

| Simulation | Application |
|---|---|
| `.op` | DC operating point analysis |
| `.tran` | Time-dependent transient analysis |
| `.ac` | AC frequency response analysis |
| `.dc` | DC source or parameter sweep |
| Parameter Sweep | Performance under different component values |
| Monte Carlo | Statistical component tolerance analysis |
| `.meas` | Automated measurement of simulation parameters |

Not every circuit requires every analysis method. The simulation method is selected according to the circuit's engineering requirements.

---

# Circuit Verification Standards

Each circuit should be evaluated against relevant engineering requirements.

- Theoretical calculations must be completed before simulation.
- Simulated results must be compared with expected values.
- Voltage and current measurements must be verified.
- Power dissipation must be evaluated where relevant.
- Multiple operating conditions must be tested.
- Component variations should be investigated where applicable.
- Fault conditions should be simulated for protection circuits.
- Waveforms and important measurements must be documented.
- Any assumptions and simulation limitations must be clearly identified.

---

# Technical Documentation Standards

Each completed circuit should include relevant project documentation:

| Deliverable | Description |
|---|---|
| LTspice Schematic | Original circuit design (`.asc`) |
| Calculations | Theoretical equations and calculations |
| Project README | Circuit description and engineering explanation |
| Simulation Results | Relevant waveform and operating-point screenshots |
| Verification | Theoretical versus simulated comparison |
| Engineering Conclusion | Observations, limitations, and findings |

The documentation should be clear, technically accurate, reproducible, and professionally presented.

---

# Engineering Tools

| Tool / Technology | Purpose |
|---|---|
| LTspice | Circuit design and SPICE simulation |
| SPICE Models | Semiconductor and component modelling |
| Git | Version control |
| GitHub | Project hosting and technical documentation |

---

# Learning Outcomes

After completing the 30 circuit exercises, the intended learning outcomes are:

1. Understand and apply fundamental electrical circuit laws.
2. Design and analyse passive electronic networks.
3. Understand semiconductor device behaviour.
4. Develop and evaluate analog amplifier circuits.
5. Design and analyse active and passive filters.
6. Understand transient and frequency-domain circuit behaviour.
7. Develop switching and MOSFET-based circuits.
8. Understand fundamental DC-DC power conversion.
9. Analyse feedback-based regulation systems.
10. Develop simplified electronic protection circuits.
11. Perform component tolerance and parameter analysis.
12. Document engineering designs and simulation results professionally.

---

# Engineering Applications

The knowledge and techniques explored in this portfolio are relevant to:

- Electronics Hardware Engineering
- Analog Circuit Design
- Power Electronics Engineering
- Embedded Hardware Development
- Automotive Electronics
- Electronic Circuit Simulation
- Power Management Systems
- Hardware Testing and Verification
- Electronics Research and Development

---

# Important Engineering Limitations

LTspice simulations are based on the selected mathematical models and component parameters.

Simulation results do not automatically establish real-world performance or product qualification.

In particular:

- Semiconductor models may differ from actual component behaviour.
- PCB parasitics and layout effects may not be fully represented.
- Thermal performance requires appropriate thermal modelling.
- Automotive protection simulations do not establish compliance with automotive qualification standards.
- Battery charging simulations are simplified engineering models and must not be treated as validation of a real battery charger.
- Practical hardware testing and datasheet verification remain necessary for real product development.

---

# Final Objective

The objective of this portfolio is to develop a strong foundation in electronic circuit design, simulation, analysis, and engineering verification through 30 progressively challenging circuit exercises.

The portfolio is intended to demonstrate practical learning, technical problem-solving, simulation proficiency, and the ability to document electronic circuit designs systematically.

**30 Circuits. 30 Engineering Exercises. One Practical Electronics Portfolio.**

---

**Primary Software:** LTspice  
**Engineering Domain:** Electronics Engineering  
**Portfolio Duration:** 30 Days  
**Total Circuit Exercises:** 30  
**Focus:** Circuit Design | SPICE Simulation | Electrical Analysis | Power Electronics | Engineering Verification
