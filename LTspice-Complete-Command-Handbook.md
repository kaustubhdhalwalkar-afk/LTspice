# LTspice Complete Command & Syntax Handbook

**Reference:** LTspice 26
**Purpose:** Comprehensive reference for simulation directives, SPICE netlist statements, source definitions, expressions, functions, parameters and simulator settings.

---

## 1. Understanding LTspice Commands

LTspice uses several different types of instructions. They must not be confused.

| Type                 | What it does                     | Example             |
| -------------------- | -------------------------------- | ------------------- |
| Simulation directive | Selects the analysis to perform  | `.tran`, `.ac`      |
| Control directive    | Controls simulation settings     | `.options`, `.temp` |
| Parameter directive  | Defines reusable values          | `.param`, `.step`   |
| Model directive      | Defines component behaviour      | `.model`            |
| Circuit statement    | Defines an electrical component  | `R1`, `C1`, `M1`    |
| Source definition    | Defines an input signal          | `PULSE()`, `SINE()` |
| Expression           | Performs mathematical operations | `V(out)*I(R1)`      |
| Comment              | Documents the circuit            | `* comment`         |

A command beginning with a dot is generally a SPICE directive. Component statements and source definitions do not necessarily begin with a dot.

**Important:** Not every directive can be used as an active analysis simultaneously. A normal simulation uses one main analysis directive at a time.

---

# PART A — SIMULATION DIRECTIVES

## 2. Transient Analysis — `.tran`

**Purpose:** Simulates voltage and current changes over time.

**Where used:**

- RC charging and discharging
- Switching circuits
- PWM circuits
- Motor drivers
- Power converters
- Startup and transient response

**Syntax:**

```spice
.tran Tstop
.tran Tstep Tstop
.tran Tstep Tstop Tstart Tmax
.tran Tstep Tstop Tstart Tmax modifiers
```

**Examples:**

```spice
.tran 5m
.tran 10u 5m
.tran 1u 10m 0 1u
.tran 0 5m startup
.tran 0 10m uic
.tran 0 10m steady
```

| Parameter    | Meaning                               |
| ------------ | ------------------------------------- |
| Tstep        | Suggested plotting or output interval |
| Tstop        | Simulation ending time                |
| Tstart       | Time from which data is saved         |
| Tmax / dTmax | Maximum internal timestep             |

**Important modifiers:**

| Modifier        | Meaning                                                                       |
| --------------- | ----------------------------------------------------------------------------- |
| `uic`           | Skip initial DC operating-point solution                                      |
| `startup`       | Start with sources initially off and ramp them on                             |
| `steady`        | Continue until steady-state conditions are reached                            |
| `nodiscard`     | Preserve data that would otherwise be discarded during steady-state operation |
| `step`          | Compute a step response                                                       |
| `convreport`    | Add convergence information to the log                                        |
| `loadstate`     | Load a saved circuit state                                                    |
| `savestate`     | Save a circuit state                                                          |
| `savestatetime` | Select the time at which the state is saved                                   |

**Example:**

```spice
.tran 0 10m startup
```

## 3. AC Analysis — `.ac`

**Purpose:** Studies circuit response over a range of frequencies.

**Where used:**

- Filters
- Amplifiers
- Frequency response
- Bandwidth
- Resonance
- Gain and phase analysis

**Syntax:**

```spice
.ac dec N Fstart Fstop
.ac oct N Fstart Fstop
.ac lin N Fstart Fstop
.ac list F1 F2 F3
.ac file=filename
```

| Mode   | Meaning                              |
| ------ | ------------------------------------ |
| `dec`  | Logarithmic sweep, points per decade |
| `oct`  | Logarithmic sweep, points per octave |
| `lin`  | Linear frequency sweep               |
| `list` | Simulate specified frequencies       |
| `file` | Read frequencies from a file         |

**Examples:**

```spice
.ac dec 100 10 1Meg
.ac oct 10 100 100k
.ac lin 1000 1k 10k
.ac list 50 100 500 1k 10k
.ac file=freq_list.txt
```

For AC analysis, the input source must have an AC magnitude configured.

## 4. DC Sweep — `.dc`

**Purpose:** Changes a DC input source across a specified range and calculates the circuit response.

**Where used:**

- Diode characteristics
- BJT characteristics
- MOSFET characteristics
- Voltage regulator testing
- Load-line analysis
- Transfer characteristics

**Syntax:**

```spice
.dc Source Start Stop Increment
.dc Source list Value1 Value2 Value3
.dc Source file=filename
.dc dec Source Start Stop Points
.dc oct Source Start Stop Points
.dc lin Source Start Stop Points
```

**Examples:**

```spice
.dc V1 0 12 0.1
.dc V1 0 5 0.01
.dc V1 list 1 2 3 5 12
.dc I1 0 10m 0.1m
```

**Nested sweep:**

```spice
.dc VDS 0 5 0.1 VGS 0 5 1
```

LTspice supports up to three nested source sweeps.

## 5. Operating Point — `.op`

**Purpose:** Finds the DC operating condition of a circuit.

**Where used:**

- Voltage and current verification
- Bias-point calculation
- Transistor operating-point analysis
- Power consumption
- Circuit debugging

**Syntax:**

```spice
.op
```

It reports the DC operating-point values. Capacitors behave as open circuits and inductors as short circuits in the ideal DC steady-state equivalent.

## 6. Noise Analysis — `.noise`

**Purpose:** Calculates circuit noise.

**Where used:**

- Low-noise amplifiers
- Sensor circuits
- Precision electronics
- Audio amplifiers
- Analog front ends

**Syntax:**

```spice
.noise V(output) InputSource dec N Fstart Fstop
.noise V(output) InputSource oct N Fstart Fstop
.noise V(output) InputSource lin N Fstart Fstop
.noise V(output) InputSource list F1 F2
.noise V(output) InputSource file=filename
```

**Example:**

```spice
.noise V(out) V1 dec 100 10 1Meg
```

Useful noise traces include:

- `V(onoise)` — output-referred noise density.
- `V(inoise)` — input-referred noise density.

## 7. Transfer Function — `.tf`

**Purpose:** Calculates DC small-signal gain, input resistance and output resistance.

**Where used:**

- Amplifier analysis
- Analog circuit design
- Small-signal circuit verification

**Syntax:**

```spice
.tf V(output) InputSource
.tf I(VoltageSource) InputSource
```

**Examples:**

```spice
.tf V(out) V1
.tf I(Vload) V1
```

## 8. Frequency Response Analysis — `.fra`

**Purpose:** Performs time-domain frequency-response analysis of feedback loops.

**Where used:**

- Switching power supplies
- Buck and boost converters
- Feedback control systems
- Loop stability analysis
- Bode plots of power converters

**Syntax:**

```spice
.fra [Tstart=value] [dTmax=value] [Tstep=value] [Tstop=value]
+ [uic] [startup]
+ [loadstate="filename"]
+ [savestate="filename"]
+ [savestatetime=time]
```

**Example:**

```spice
.fra Tstop=5m startup
```

An FRA device must be configured in the circuit. The `.fra` directive alone does not create the required frequency-response stimulus.

## 9. Fourier Analysis — `.four`

**Purpose:** Calculates harmonic components of a periodic waveform.

**Where used:**

- Inverter output analysis
- PWM signals
- Rectifiers
- Oscillators
- Harmonic distortion studies

**Syntax:**

```spice
.four Frequency V(node)
.four Frequency NumberOfHarmonics NumberOfPeriods V(node)
```

**Examples:**

```spice
.four 1k V(out)
.four 50 10 5 V(out)
```

Use transient analysis with a suitable steady-state waveform before interpreting Fourier results.

---

# PART B — MEASUREMENT AND OUTPUT DIRECTIVES

## 10. Measurement — `.meas` / `.measure`

**Purpose:** Automatically extracts numerical results from simulation data.

**Where used:**

- Peak voltage
- Minimum voltage
- Average voltage
- RMS voltage
- Ripple
- Rise time
- Fall time
- Delay
- Efficiency
- Switching measurements

**General syntax:**

```spice
.meas Analysis Name Operation Expression
```

Both `.meas` and `.measure` are measurement directive spellings.

### Common measurement operations

| Operation | Meaning                              |
| --------- | ------------------------------------ |
| `AVG`     | Average                              |
| `MAX`     | Maximum                              |
| `MIN`     | Minimum                              |
| `PP`      | Peak-to-peak                         |
| `RMS`     | Root mean square                     |
| `INTEG`   | Integral                             |
| `FIND`    | Find a value at a specified point    |
| `WHEN`    | Find a value when a condition occurs |
| `TRIG`    | Define trigger condition             |
| `TARG`    | Define target condition              |
| `DERIV`   | Derivative                           |
| `PARAM`   | Evaluate an expression               |

**Examples:**

```spice
.meas TRAN VMAX MAX V(out)
.meas TRAN VMIN MIN V(out)
.meas TRAN VAVG AVG V(out)
.meas TRAN VRMS RMS V(out)
.meas TRAN VRIPPLE PP V(out)
.meas TRAN VFINAL FIND V(out) AT=5m
.meas TRAN ENERGY INTEG V(out)*I(Rload)
.meas TRAN RISE_TIME TRIG V(out) VAL=1 RISE=1 TARG V(out) VAL=9 RISE=1
```

**Important:** Measurement expressions, trigger thresholds and time windows must match your actual circuit. A measurement can fail if its trigger never occurs.

### Time-window examples

```spice
.meas TRAN VAVG AVG V(out) FROM=5m TO=10m
.meas TRAN VPP PP V(out) FROM=5m TO=10m
```

## 11. Save Selected Data — `.save`

**Purpose:** Controls which circuit quantities are stored in simulation output.

**Where used:**

- Large circuits
- Long simulations
- Reducing waveform file size
- Selecting important node voltages and currents

**Syntax:**

```spice
.save V(node)
.save I(component)
.save V(node1) V(node2)
```

**Examples:**

```spice
.save V(out)
.save V(in) V(out)
.save V(out) I(L1) I(V1)
```

## 12. WAV Output — `.wave`

**Purpose:** Exports selected simulation signals to a WAV audio file.

**Where used:**

- Audio signal simulation
- Amplifier output inspection
- Sound waveform experiments

**Syntax:**

```spice
.wave filename.wav Nbits SampleRate V(node)
```

**Example:**

```spice
.wave output.wav 16 44100 V(out)
```

Additional voltage nodes and current sources can be selected according to the directive syntax.

## 13. Fourier Output

Use `.four` to obtain harmonic analysis from transient waveforms.

```spice
.four 1k V(out)
```

This is a numerical analysis directive, not a general audio-file export command.

---

# PART C — PARAMETERS AND AUTOMATION

## 14. Parameter Definition — `.param`

**Purpose:** Creates reusable variables.

**Where used:**

- Component value control
- Circuit calculations
- Design optimization
- Parameter sweeps
- Reusable circuit templates

**Syntax:**

```spice
.param NAME=VALUE
```

**Examples:**

```spice
.param VIN=12
.param R1=10k
.param C1=100u
.param FREQ=50k
.param DUTY=0.5
```

Use braces to refer to parameters in component values:

```spice
{R1}
{C1}
{VIN}
```

**Complete example:**

```spice
.param VIN=12
.param RLOAD=100
```

Set the source value to `{VIN}` and load resistance to `{RLOAD}`.

## 15. Parameter Sweep — `.step`

**Purpose:** Repeats simulation for multiple values of a parameter or component.

**Where used:**

- Resistor selection
- Capacitor selection
- Load variation
- Component tolerance
- Design comparison

**Syntax:**

```spice
.step param NAME Start Stop Increment
.step param NAME list Value1 Value2 Value3
.step temp Value1 Value2 Value3
.step COMPONENT list Value1 Value2
```

**Examples:**

```spice
.step param RLOAD 10 100 10
.step param RLOAD list 10 20 50 100
.step param C1 list 10u 47u 100u 220u
.step temp list -40 25 85 125
```

## 16. Temperature Sweep — `.temp`

**Purpose:** Runs a simulation at specified temperatures.

**Where used:**

- Automotive electronics
- Industrial electronics
- Semiconductor testing
- Thermal sensitivity studies

**Syntax:**

```spice
.temp Temperature1 Temperature2 Temperature3
```

**Example:**

```spice
.temp -40 25 85 125
```

## 17. User-Defined Function — `.func`

**Purpose:** Defines reusable mathematical expressions.

**Syntax:**

```spice
.func FunctionName(arguments) {expression}
```

**Examples:**

```spice
.func square(x) {x*x}
.func gain(x,y) {x/y}
.func clamp(x,lo,hi) {min(max(x,lo),hi)}
```

Use a defined function in a component expression or behavioural source:

```spice
B1 out 0 V={square(V(in))}
```

---

# PART D — CIRCUIT STRUCTURE AND MODEL DIRECTIVES

## 18. Model Definition — `.model`

**Purpose:** Defines the electrical characteristics of a device model.

**Where used:**

- Diodes
- BJTs
- MOSFETs
- JFETs
- Switches
- Other supported model-based devices

**General syntax:**

```spice
.model ModelName DeviceType(Parameter1=Value1 Parameter2=Value2)
```

**Examples:**

```spice
.model DFAST D(Is=1n Rs=0.1 N=1.2)
.model QNPN NPN(Bf=100 Vaf=100)
.model SW1 SW(Ron=0.01 Roff=1Meg Vt=2 Vh=0.1)
```

Model parameters depend on the device type. A diode model parameter cannot automatically be used in a MOSFET model.

## 19. Include External File — `.include`

**Purpose:** Loads another text file containing circuit statements, models or subcircuits.

**Syntax:**

```spice
.include filename
```

**Examples:**

```spice
.include diode_model.lib
.include amplifier.sub
.include parameters.inc
```

Use a correct file path and ensure the file is available to LTspice.

## 20. Library — `.lib`

**Purpose:** Loads model libraries, optionally selecting a named library section.

**Syntax:**

```spice
.lib filename
.lib filename SectionName
```

**Examples:**

```spice
.lib transistor.lib
.lib amplifier.lib TYPICAL
```

## 21. Subcircuit Definition — `.subckt`

**Purpose:** Creates a reusable circuit block.

**Syntax:**

```spice
.subckt NAME pin1 pin2 pin3
* Circuit statements
.ends NAME
```

**Example:**

```spice
.subckt DIVIDER IN OUT GND
R1 IN OUT 10k
R2 OUT GND 2k
.ends DIVIDER
```

## 22. Subcircuit Invocation — `X`

**Purpose:** Connects a previously defined subcircuit to the main circuit.

**Syntax:**

```spice
XNAME node1 node2 node3 SubcircuitName
```

**Example:**

```spice
X1 input output 0 DIVIDER
```

## 23. Global Nodes — `.global`

**Purpose:** Declares node names that are shared globally across subcircuits.

**Syntax:**

```spice
.global NodeName
.global Node1 Node2 Node3
```

**Example:**

```spice
.global VCC GND
```

Use global nodes carefully because they connect circuits across subcircuit boundaries.

## 24. Initial Conditions — `.ic`

**Purpose:** Sets initial voltages and currents for transient simulation.

**Syntax:**

```spice
.ic V(node)=value
.ic V(node1)=value V(node2)=value
.ic I(inductor)=value
```

**Example:**

```spice
.ic V(out)=12
```

With `uic`, LTspice skips the normal initial DC operating-point solution and uses specified initial conditions.

## 25. Initial Solver Hint — `.nodeset`

**Purpose:** Gives the operating-point solver an initial voltage guess.

**Syntax:**

```spice
.nodeset V(node)=value
```

**Example:**

```spice
.nodeset V(out)=5
```

**Difference:**

- `.ic` specifies initial conditions.
- `.nodeset` provides a solver hint.

They are not interchangeable.

## 26. Save Operating-Point Bias — `.savebias`

**Purpose:** Saves operating-point information for later use.

**Syntax:**

```spice
.savebias filename
.savebias filename internal
.savebias filename temp=value
.savebias filename time=value
.savebias filename step=value
```

The complete supported syntax includes optional temperature, time, repeat, step and DC sweep selectors.

## 27. Load Bias — `.loadbias`

**Purpose:** Loads a previously saved bias or nodeset file.

**Syntax:**

```spice
.loadbias filename
```

This is different from loading a complete saved simulation state.

## 28. Save Simulation State — `.savestate`

**Purpose:** Saves a solved circuit state for reuse.

**Syntax:**

```spice
.savestate filename
.savestate filename time=value
```

## 29. Load Simulation State — `.loadstate`

**Purpose:** Loads a previously saved circuit state.

**Syntax:**

```spice
.loadstate filename
.loadstate filename reset
```

The saved state must be compatible with the circuit and simulation setup.

## 30. End Subcircuit — `.ends`

**Purpose:** Marks the end of a subcircuit definition.

**Syntax:**

```spice
.ends
.ends SubcircuitName
```

## 31. End Netlist — `.end`

**Purpose:** Marks the end of a SPICE netlist.

**Syntax:**

```spice
.end
```

## 32. Back Annotation — `.backanno`

**Purpose:** Supports subcircuit pin-current annotation and related netlister metadata.

**Syntax:**

```spice
.backanno
```

This directive is normally generated automatically by the LTspice netlister.

## 33. Network Parameters — `.net`

**Purpose:** Computes network parameters during AC analysis.

**Syntax:**

```spice
.net V(out) Vin
```

Additional input/output resistance settings can be supplied using the supported `Rin=` and `Rout=` parameters.

---

# PART E — ADVANCED STATE-MACHINE DIRECTIVE

## 34. State Machine — `.machine`

**Purpose:** Defines a state machine for supported LTspice simulations.

**Where used:**

- State-based control
- Switching logic
- Control-system experiments

**Structure:**

```spice
.machine
.state StateName StateValue
.rule OldState NewState Condition
.output(node) Expression
.endmachine
```

The machine directive also supports its documented optional timestep argument.

**Important:** `.machine` is an advanced feature. Learn the exact state and rule semantics from the LTspice help for your installed version before using it in a design.

---

# PART F — COMPONENT NETLIST STATEMENTS

These are circuit-element statements, not simulation directives. The first letter identifies the device family.

| Prefix | Component                         | Typical purpose                      |
| ------ | --------------------------------- | ------------------------------------ |
| `A`    | Special function device           | Special-purpose simulation devices   |
| `B`    | Behavioural source                | Mathematical voltage/current sources |
| `C`    | Capacitor                         | Energy storage                       |
| `D`    | Diode                             | Rectification and switching          |
| `E`    | Voltage-controlled voltage source | Voltage gain/control                 |
| `F`    | Current-controlled current source | Current control                      |
| `G`    | Voltage-controlled current source | Transconductance                     |
| `H`    | Current-controlled voltage source | Transresistance                      |
| `I`    | Independent current source        | Current input                        |
| `J`    | JFET                              | Field-effect transistor              |
| `K`    | Mutual inductance                 | Coupled inductors                    |
| `L`    | Inductor                          | Magnetic energy storage              |
| `M`    | MOSFET                            | Power and signal switching           |
| `O`    | Lossy transmission line           | Transmission-line modelling          |
| `Q`    | BJT                               | Bipolar transistor                   |
| `R`    | Resistor                          | Resistance                           |
| `S`    | Voltage-controlled switch         | Controlled switching                 |
| `T`    | Lossless transmission line        | Transmission-line modelling          |
| `U`    | Uniform RC line                   | Distributed RC modelling             |
| `V`    | Independent voltage source        | Voltage input                        |
| `W`    | Current-controlled switch         | Controlled switching                 |
| `X`    | Subcircuit instance               | Reusable circuit block               |
| `Z`    | MESFET / IGBT device family       | Supported transistor models          |
| `@`    | FRA device                        | Frequency response analysis          |
| `&`    | FRA probe                         | Differential FRA measurement         |

### 35. Resistor — `R`

```spice
R1 node1 node2 10k
```

### 36. Capacitor — `C`

```spice
C1 node1 node2 100u
```

### 37. Inductor — `L`

```spice
L1 node1 node2 10m
```

### 38. Independent Voltage Source — `V`

```spice
V1 node1 0 DC 12
```

### 39. Independent Current Source — `I`

```spice
I1 node1 0 DC 1m
```

### 40. Diode — `D`

```spice
D1 anode cathode DMODEL
```

### 41. BJT — `Q`

```spice
Q1 collector base emitter QMODEL
```

### 42. MOSFET — `M`

```spice
M1 drain gate source bulk MOSMODEL
```

### 43. JFET — `J`

```spice
J1 drain gate source JMODEL
```

### 44. Mutual Inductance — `K`

```spice
K1 L1 L2 0.99
```

### 45. Voltage-Controlled Switch — `S`

```spice
S1 node1 node2 control_positive control_negative SWMODEL
```

### 46. Current-Controlled Switch — `W`

```spice
W1 node1 node2 VCONTROL SWMODEL
```

### 47. Voltage-Controlled Voltage Source — `E`

```spice
E1 out 0 in 0 10
```

### 48. Voltage-Controlled Current Source — `G`

```spice
G1 out 0 in 0 0.01
```

### 49. Current-Controlled Current Source — `F`

```spice
F1 out 0 VSENSE 2
```

### 50. Current-Controlled Voltage Source — `H`

```spice
H1 out 0 VSENSE 100
```

### 51. Behavioural Source — `B`

```spice
B1 out 0 V=V(in)*2
B2 out 0 I=V(in)/1000
```

### 52. Transmission-Line and Distributed Elements

The following element families are also part of LTspice's netlist syntax:

- `O` — lossy transmission line
- `T` — lossless transmission line
- `U` — uniform RC line

Their required node order and model parameters depend on the element type. Use the corresponding element reference when writing these statements manually.

### 53. Special Function Device — `A`

`A` is a special-function device prefix. The required syntax depends on the particular supported device or model. It is not one universal component statement.

### 54. MESFET / IGBT Device Family — `Z`

`Z` identifies the supported MESFET/IGBT device family in LTspice netlist syntax. The exact model and pin syntax depend on the selected device.

---

# PART G — VOLTAGE AND CURRENT SOURCE WAVEFORMS

These waveform definitions are entered in the voltage or current source's value field.

## 55. DC Source

```spice
DC 12
```

A constant DC value.

## 56. SINE Source — `SINE()`

**Purpose:** Creates a sinusoidal waveform.

**Syntax:**

```spice
SINE(VOFF VAMP FREQ TD THETA PHASE)
```

**Example:**

```spice
SINE(0 10 50)
```

Common parameters:

| Parameter | Meaning        |
| --------- | -------------- |
| VOFF      | DC offset      |
| VAMP      | Amplitude      |
| FREQ      | Frequency      |
| TD        | Delay          |
| THETA     | Damping factor |
| PHASE     | Phase angle    |

## 57. Pulse Source — `PULSE()`

**Purpose:** Creates a pulse or square-wave signal.

**Syntax:**

```spice
PULSE(V1 V2 TD TR TF PW PER)
```

**Example:**

```spice
PULSE(0 12 0 1u 1u 5u 10u)
```

| Parameter | Meaning       |
| --------- | ------------- |
| V1        | Initial value |
| V2        | Pulse value   |
| TD        | Delay         |
| TR        | Rise time     |
| TF        | Fall time     |
| PW        | Pulse width   |
| PER       | Period        |

## 58. Piecewise Linear Source — `PWL()`

**Purpose:** Creates a signal from specified time-value points.

**Syntax:**

```spice
PWL(T1 V1 T2 V2 T3 V3 ...)
```

**Example:**

```spice
PWL(0 0 1m 5 2m 10 3m 0)
```

## 59. Exponential Source — `EXP()`

**Purpose:** Creates an exponential waveform.

**Syntax:**

```spice
EXP(V1 V2 TD1 TAU1 TD2 TAU2)
```

**Example:**

```spice
EXP(0 10 1m 2m 5m 3m)
```

## 60. Behavioural Voltage and Current Expressions

```spice
V=expression
I=expression
```

**Examples:**

```spice
V=5
V=V(in)*2
V=sin(2*pi*1000*time)
I=V(in)/100
I=if(V(in)>5,0.01,0)
```

Behavioural sources are useful for modelling control laws, sensors, nonlinear relationships and custom signal generators.

---

# PART H — MATHEMATICAL OPERATORS AND EXPRESSIONS

## 61. Arithmetic Operators

| Operator | Meaning        | Example      |
| -------- | -------------- | ------------ |
| `+`      | Addition       | `V(a)+V(b)`  |
| `-`      | Subtraction    | `V(a)-V(b)`  |
| `*`      | Multiplication | `V(a)*I(R1)` |
| `/`      | Division       | `V(a)/R1`    |
| `^`      | Power          | `V(a)^2`     |
| `%`      | Remainder      | `x%2`        |

## 62. Comparison Operators

| Operator | Meaning               |
| -------- | --------------------- |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |
| `==`     | Equal                 |
| `!=`     | Not equal             |

Example:

```spice
if(V(in)>5,12,0)
```

## 63. Logical Operators

Common logical operators include:

- `&&` — logical AND
- `||` — logical OR
- `!` — logical NOT

Example:

```spice
if((V(in)>5)&&(V(enable)>2),12,0)
```

Check the expression parser rules for complex nested expressions.

## 64. Common Mathematical Functions

| Function            | Purpose                        |
| ------------------- | ------------------------------ |
| `abs(x)`            | Absolute value                 |
| `sqrt(x)`           | Square root                    |
| `exp(x)`            | Exponential                    |
| `ln(x)`             | Natural logarithm              |
| `log(x)`            | Logarithm                      |
| `log10(x)`          | Base-10 logarithm              |
| `sin(x)`            | Sine                           |
| `cos(x)`            | Cosine                         |
| `tan(x)`            | Tangent                        |
| `asin(x)`           | Inverse sine                   |
| `acos(x)`           | Inverse cosine                 |
| `atan(x)`           | Inverse tangent                |
| `atan2(y,x)`        | Two-argument inverse tangent   |
| `sinh(x)`           | Hyperbolic sine                |
| `cosh(x)`           | Hyperbolic cosine              |
| `tanh(x)`           | Hyperbolic tangent             |
| `floor(x)`          | Round down                     |
| `ceil(x)`           | Round up                       |
| `round(x)`          | Round to nearest integer       |
| `int(x)`            | Integer conversion             |
| `min(x,y)`          | Smaller value                  |
| `max(x,y)`          | Larger value                   |
| `limit(x,lo,hi)`    | Limit a value to a range       |
| `if(condition,a,b)` | Conditional expression         |
| `sgn(x)`            | Sign of a value                |
| `pow(x,y)`          | Power function where supported |
| `hypot(x,y)`        | Hypotenuse where supported     |

Use functions in supported expression contexts, including behavioural sources and parameter expressions.

## 65. Electrical Quantities

| Expression       | Meaning                                |
| ---------------- | -------------------------------------- |
| `V(out)`         | Voltage at node out relative to ground |
| `V(a,b)`         | Voltage from node a to node b          |
| `I(R1)`          | Current through resistor R1            |
| `I(L1)`          | Current through inductor L1            |
| `I(V1)`          | Current through voltage source V1      |
| `P=V(out)*I(R1)` | Example power expression               |

**Important:** Current reference direction follows the component's defined pin orientation. A negative current does not automatically mean the circuit is wrong.

---

# PART I — ENGINEERING MULTIPLIERS

## 66. Number Suffixes

| Suffix |  Multiplier | Example |
| ------ | ----------: | ------- |
| `T`    |        10¹² | `1T`    |
| `G`    |         10⁹ | `1G`    |
| `Meg`  |         10⁶ | `1Meg`  |
| `K`    |         10³ | `10K`   |
| `m`    |        10⁻³ | `10m`   |
| `u`    |        10⁻⁶ | `10u`   |
| `n`    |        10⁻⁹ | `100n`  |
| `p`    |       10⁻¹² | `10p`   |
| `f`    |       10⁻¹⁵ | `1f`    |
| `mil`  | 25.4 × 10⁻⁶ | `1mil`  |

**Critical warning:**

```text
1M   = 1 milliohm / 10^-3 multiplier
1Meg = 1 mega / 10^6 multiplier
```

Use `1Meg` for one megaohm.

LTspice generally ignores unrecognized trailing unit letters. Therefore, use clean values such as `10k`, `100u`, and `1Meg`, not text such as `10kOhm`.

---

# PART J — SIMULATOR OPTIONS

## 67. Simulator Configuration — `.options`

**Purpose:** Changes the numerical behaviour and configuration of the simulator.

**Syntax:**

```spice
.options option_name=value
```

Multiple options can be supplied in one directive or in multiple directives.

### Important option groups

| Option         | General purpose                                   |
| -------------- | ------------------------------------------------- |
| `reltol`       | Relative error tolerance                          |
| `abstol`       | Absolute current error tolerance                  |
| `vntol`        | Absolute voltage error tolerance                  |
| `chgtol`       | Charge tolerance                                  |
| `trtol`        | Transient error control                           |
| `gmin`         | Minimum conductance used in numerical methods     |
| `gminsteps`    | Gmin stepping configuration                       |
| `srcsteps`     | Source stepping configuration                     |
| `method`       | Integration method                                |
| `maxstep`      | Maximum transient timestep option where supported |
| `plotwinsize`  | Waveform data compression setting                 |
| `numdgt`       | Numerical output precision                        |
| `cshunt`       | Adds shunt capacitance to nodes                   |
| `rshunt`       | Adds shunt resistance to nodes                    |
| `temp`         | Simulation temperature setting                    |
| `tnom`         | Nominal model temperature                         |
| `itl1`         | DC operating-point iteration limit                |
| `itl4`         | Transient iteration limit                         |
| `list`         | Displays available option information             |
| `logopinfo`    | Logs operating-point information                  |
| `savecurrents` | Controls current saving behaviour                 |
| `savepowers`   | Controls power-saving behaviour where supported   |

**Examples:**

```spice
.options reltol=0.001
.options abstol=1n
.options vntol=1u
.options method=gear
.options plotwinsize=0
.options numdgt=7
.options logopinfo
```

Do not change simulator tolerances just to make a circuit converge. First inspect the circuit topology, device models, initial conditions and timestep.

**Version note:** Simulator options vary by LTspice release. Confirm the exact accepted spelling and range in Help for your installed version.

---

# PART K — COMMENTS AND NETLIST FORMATTING

## 68. Full-Line Comment — `*`

```spice
* This is a comment
```

## 69. Inline Comment — `;`

```spice
R1 in out 10k ; Input resistor
```

## 70. Line Continuation — `+`

```spice
.model DFAST D(Is=1n
+ Rs=0.1
+ N=1.2)
```

The `+` at the start of a line continues the preceding statement.

## 71. Ground Node — `0`

Node `0` is the global circuit reference.

```spice
V1 in 0 DC 12
```

`GND` is also a special synonym for node `0`.

---

# PART L — COMPLETE PRACTICAL EXAMPLES

## 72. DC Operating Point Example

```spice
* DC Divider
V1 in 0 DC 12
R1 in out 10k
R2 out 0 2k
.op
.end
```

## 73. Transient RC Charging Example

```spice
* RC Charging
V1 in 0 DC 12
R1 in out 10k
C1 out 0 100u
.tran 0 5
.end
```

## 74. AC Filter Example

```spice
* RC Low Pass Filter
V1 in 0 AC 1
R1 in out 1k
C1 out 0 100n
.ac dec 100 10 1Meg
.end
```

## 75. Parameter Sweep Example

```spice
* Load Variation
.param RLOAD=100
V1 in 0 DC 12
R1 in out 1k
R2 out 0 {RLOAD}
.step param RLOAD list 100 220 470 1k
.op
.end
```

## 76. MOSFET DC Sweep Example

```spice
* MOSFET DC Sweep
VDS drain 0 0
VGS gate 0 0
M1 drain gate 0 0 NMOS1
.model NMOS1 NMOS(VTO=2 KP=1)
.dc VDS 0 10 0.1 VGS 0 5 1
.end
```

This is an illustrative model, not a substitute for a manufacturer's validated MOSFET model.

## 77. Measurement Example

```spice
* Transient Measurement
V1 in 0 PULSE(0 12 0 1u 1u 5m 10m)
R1 in out 1k
C1 out 0 100u
.tran 0 50m
.meas TRAN VMAX MAX V(out)
.meas TRAN VMIN MIN V(out)
.meas TRAN VAVG AVG V(out) FROM=20m TO=50m
.end
```

---

# PART M — COMPLETE DIRECTIVE INVENTORY

The following is the consolidated directive inventory from the LTspice 26 command reference.

| Directive            | Purpose                          |
| -------------------- | -------------------------------- |
| `.ac`                | AC analysis                      |
| `.backanno`          | Pin-current annotation support   |
| `.dc`                | DC source sweep                  |
| `.end`               | End netlist                      |
| `.ends`              | End subcircuit                   |
| `.four`              | Fourier analysis                 |
| `.func`              | User-defined function            |
| `.fra`               | Feedback-loop frequency response |
| `.global`            | Global nodes                     |
| `.ic`                | Initial conditions               |
| `.include`           | Include external file            |
| `.lib`               | Load model library               |
| `.loadbias`          | Load bias/nodeset file           |
| `.loadstate`         | Load saved circuit state         |
| `.machine`           | State machine                    |
| `.meas` / `.measure` | Numerical measurements           |
| `.model`             | Device model                     |
| `.net`               | Network parameters               |
| `.nodeset`           | Operating-point solver hint      |
| `.noise`             | Noise analysis                   |
| `.op`                | DC operating point               |
| `.options`           | Simulator settings               |
| `.param`             | Parameter definition             |
| `.save`              | Select saved quantities          |
| `.savebias`          | Save bias information            |
| `.savestate`         | Save circuit state               |
| `.step`              | Parameter sweep                  |
| `.subckt`            | Define subcircuit                |
| `.temp`              | Temperature sweep                |
| `.tf`                | Transfer function                |
| `.tran`              | Transient analysis               |
| `.wave`              | WAV output                       |

This inventory covers the documented directive families in the cited LTspice 26 reference. Some commands are generated automatically by the netlister, and some are version-specific or intended for advanced use.

---

# PART N — IMPORTANT DIFFERENCES

| Do not confuse               | Actual difference                                       |
| ---------------------------- | ------------------------------------------------------- |
| `.tran` and `.ac`            | Time-domain analysis vs frequency-domain analysis       |
| `.op` and `.ic`              | DC operating point vs initial conditions                |
| `.ic` and `.nodeset`         | Initial condition vs solver hint                        |
| `.param` and `.step`         | Define a variable vs repeat simulations                 |
| `.model` and `.subckt`       | Device model vs reusable circuit                        |
| `.include` and `.lib`        | Include a file vs select a library section              |
| `.save` and `.savestate`     | Save selected waveform quantities vs save circuit state |
| `.savebias` and `.savestate` | Save bias information vs save a fuller circuit state    |
| `.meas` and `.four`          | Numerical measurements vs harmonic analysis             |
| `PULSE()` and `.tran`        | Define an input waveform vs run transient analysis      |
| `B` and `.func`              | Behavioural source vs reusable mathematical function    |

---

# PART O — COMMAND LEARNING PRIORITY

| Level             | Learn these first                                                               |
| ----------------- | ------------------------------------------------------------------------------- |
| Beginner          | `.op`, `.tran`, `.param`, `.ic`, `.nodeset`                                     |
| Intermediate      | `.ac`, `.dc`, `.step`, `.meas`, `.model`                                        |
| Advanced          | `.noise`, `.tf`, `.four`, `.options`, `.temp`                                   |
| Industry-oriented | `.fra`, `.subckt`, `.include`, `.lib`, `.save`                                  |
| Specialist        | `.machine`, `.net`, `.wave`, `.savebias`, `.savestate`, `.loadstate`, `.global` |

---


---

## Final Technical Note

This handbook is designed as a broad working reference for LTspice 26. It covers the documented directive inventory, major netlist element families, source waveform forms, common mathematical expressions and simulator options.

It is not a claim that every semiconductor model parameter, every special-device pin definition, every GUI shortcut, every internal parser feature or every future-version extension is reproduced here. Those are much larger reference areas and must be checked against the exact device and LTspice release being used.

`LTspice`

**Recommended filename:** `-Complete-Command-Handbook.md`
