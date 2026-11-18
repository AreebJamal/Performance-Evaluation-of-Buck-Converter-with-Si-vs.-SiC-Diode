
# Performance Evaluation of Buck Converter with Si vs. SiC Diode

This project is a reproduction of the research paper *"Performance Evaluation of Buck Converter with SiC Diode"* using eSim (KiCad + Ngspice).
The main objective was to study how the choice of freewheeling diode affects the performance of an open-loop buck converter. For this, I simulated the same converter using two different diode models: a Silicon (Si) fast-recovery diode (MUR860) and a Silicon Carbide (SiC) Schottky diode (CSD04060).
The simulations were performed under identical operating conditions to compare their reverse recovery behaviour, MOSFET turn-on current, and overall switching characteristics.

## Project Objectives

- Reproduce the simulation study presented in the reference research paper using eSim.
- Design and simulate an open-loop buck converter.
- Integrate Si and SiC diode SPICE models into the simulation.
- Compare reverse recovery current during diode turn-off.
- Analyse the effect of diode reverse recovery on MOSFET turn-on current.
- Compare current overshoot and settling time for both diode types.

## Circuit Specifications

| Parameter | Value |
|---|---|
| Input Voltage (Vin) | 40 V |
| Switching Frequency | 10 kHz |
| Duty Cycle | 75% |
| MOSFET | IRF510 (N-Channel) |
| Inductor (L) | 500 µH |
| Capacitor (C) | 690 µF |
| Load Resistance (R) | 5 Ω |
| Si Diode | MUR860 |
| SiC Diode | CSD04060 |

## Simulation Environment

**Software & Tools:**
- **eSim:** Circuit design and simulation environment.
- **KiCad:** Schematic design and editing.
- **Ngspice:** Circuit simulation and transient analysis.

**Device Models:**
- IRF510 – N-channel power MOSFET.
- MUR860 – Silicon fast-recovery diode.
- CSD04060 – Silicon Carbide Schottky diode.

Custom SPICE models were used for the device comparison, including a CSD04060 model with negligible reverse recovery time (TT = 0).

## Project Files

| File | Description |
|---|---|
| [SiC_BuckConverter.pdf](SiC_BuckConverter.pdf) | Project report containing the circuit schematic, simulation waveforms, diode comparison, and results. |
| [SiC_BuckConverter.zip](SiC_BuckConverter.zip) | Complete eSim project archive, including the KiCad schematic, SPICE netlist, device libraries, and simulation files. |

### Contents of the eSim Project

The ZIP archive includes:

- `SiC_BuckConverter.kicad_sch` – Circuit schematic.
- `SiC_BuckConverter.cir` – Generated SPICE netlist.
- `irf510.lib` – IRF510 MOSFET model.
- `mur860.lib` – MUR860 Silicon diode model.
- `csd04060.lib` – CSD04060 SiC diode model.
- Corresponding XML files and simulation output files.

## Simulation Results

The output voltage and inductor current were analysed over a transient simulation of 0–50 ms to observe startup behaviour and steady-state settling.

The output voltage settled around **29–30 V**, which is close to the ideal buck converter output:

Vout = Vin × D = 40 × 0.75 = 30 V

The main comparison focused on the switching behaviour of the two diode models.

### 1. Diode Reverse Recovery

The MUR860 Silicon diode shows a noticeable reverse recovery current spike during turn-off due to stored minority-carrier charge.

In comparison, the CSD04060 SiC Schottky diode exhibits negligible reverse recovery current, resulting in a much cleaner switching transition.

### 2. MOSFET Turn-On Current

The reverse recovery current of the Silicon diode produces an additional current spike through the MOSFET during turn-on.

With the SiC diode, this transient current is significantly reduced, indicating lower switching stress on the MOSFET.

### 3. Quantitative Comparison

The following values were obtained from the zoomed simulation waveforms:

| Parameter | Si Diode (MUR860) | SiC Diode (CSD04060) |
|---|---:|---:|
| Turn-on Settling Time | 50 µs | < 1 µs |
| Peak Current Overshoot | 42 A | 2.0 A |
| Reverse Recovery | Noticeable | Negligible |

**Key Observation:** The SiC diode demonstrated a much smaller current overshoot and faster settling behaviour compared to the Silicon diode under the simulated conditions.

*Note: These values are based on the specific simplified SPICE models used in the simulation. They illustrate relative switching behaviour and should not be interpreted as exact hardware measurements or manufacturer datasheet values.*

## Reference Research Paper

**Title:** Performance Evaluation of Buck Converter with SiC Diode

**Authors:** Naman Dwivedi, Akash Verma, Dipta Ghosh, Rajendra Pratap and Vineeta Agarwal.

**Conference:** 2011 International Conference on Recent Advancements in Electrical, Electronics and Control Engineering.

[View Original Research Paper – IEEE Xplore](https://ieeexplore.ieee.org/document/6129732)

## About

This project was carried out as part of the FOSSEE Research Migration Project. It gave me an opportunity to reproduce an existing research study in eSim and understand how semiconductor device selection influences power converter performance.

Through this work, I gained practical experience in circuit migration, SPICE model integration, KiCad schematic design, Ngspice simulation, transient analysis, and the comparison of Silicon and Wide-Bandgap semiconductor devices.

---

**Author:** Areeb Jamal

**GitHub:** [@AreebJamal](https://github.com/AreebJamal)
