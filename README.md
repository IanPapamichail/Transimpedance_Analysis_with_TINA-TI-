# Transimpedance Analysis with TINA-TI

![Project](https://img.shields.io/badge/Project-Optoelectronics-blue)
![Tool](https://img.shields.io/badge/Tool-TINA--TI-red)
![Platform](https://img.shields.io/badge/Platform-Texas%20Instruments-darkred)
![Focus](https://img.shields.io/badge/Focus-Transimpedance%20Amplifiers-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

Simulation and analysis of photodiode and transimpedance amplifier circuits using **TINA-TI** and **Texas Instruments reference designs**.

# Transimpedance Analysis with TINA-TI

Simulation and analysis of photodiode and transimpedance amplifier circuits using **TINA-TI** and **Texas Instruments reference designs**.

---

## Overview

This repository contains the simulation, analysis, and documentation of multiple **photodiode amplifier** and **transimpedance amplifier (TIA)** circuits using **TINA-TI**, a circuit simulation tool provided by Texas Instruments.

The project focuses on how different amplifier configurations convert very small photodiode currents into measurable output voltages. Each circuit is evaluated through simulation results, graphical analysis, and comparison with the expected behavior described in Texas Instruments reference material and datasheets.

This work was developed as part of the final project for the **Optoelectronics** course.

---

## Author

**Papamichail Nickolas Adrianos**  
Student ID: **2806**  
Course: **Optoelectronics**  
Year: **2026**

---

## Project Goal

The goal of this project is to study the behavior of different photodiode amplifier and transimpedance amplifier circuits under various simulation conditions.

The main objectives are:

- To understand how photodiode current is converted into output voltage.
- To analyze the frequency response of each circuit.
- To evaluate gain, bandwidth, phase response, and stability.
- To observe time-domain behavior through transient analysis.
- To study output noise and signal distortion.
- To compare the simulated behavior with Texas Instruments reference designs.
- To evaluate the suitability of each circuit for optical sensing applications.

---

## Theory Background

Photodiodes generate very small currents when exposed to light. These currents are usually too small to be measured directly, so they must be converted into voltage.

The most common circuit used for this purpose is the **transimpedance amplifier**.

The basic relationship is:

Vout = -IPD × Rf

Where:

* Vout is the output voltage
* IPD is the photodiode current
* Rf is the feedback resistor

* A larger feedback resistor increases sensitivity, while a smaller feedback resistor can improve bandwidth. Therefore, each circuit design represents a different trade-off between speed, gain, noise, and stability.

Tools Used

* TINA-TI
* Texas Instruments simulation models
* Texas Instruments reference circuits
* Photodiode amplifier schematics
* Transimpedance amplifier simulation examples
* Datasheet-based evaluation
* Simulation plots and waveform analysis

* Analyses Performed

AC Gain Analysis

AC gain analysis was used to study the frequency response of each circuit.

This analysis shows how the gain changes as frequency increases. It helps identify the useful bandwidth of the amplifier and shows where the gain begins to decrease due to frequency limitations.

A stable gain response in the useful frequency range indicates correct amplifier behavior.

⸻

AC Phase Analysis

AC phase analysis was used to evaluate the phase behavior and stability of each circuit.

A smooth phase response indicates that the circuit remains stable and does not show strong oscillatory behavior. Phase shift at higher frequencies is expected because of amplifier poles, feedback components, and parasitic capacitances.

⸻

Transient Analysis

Transient analysis was used to observe how the circuit responds to changes in the input signal over time.

This analysis is important because optical signals can change quickly. The transient response shows:

* Rise time
* Settling time
* Overshoot
* Output stability
* Response to fast light variations

A good transient response means that the circuit can follow changes in light intensity reliably.

⸻

Noise Analysis

Noise analysis was used to evaluate the output noise of each circuit.

This is especially important in photodiode applications because the input signal is often very small. A low-noise response improves the ability of the circuit to detect weak optical signals.

Noise behavior depends on the amplifier, feedback resistor, bandwidth, parasitic capacitances, and circuit configuration.

⸻

Fourier Analysis

Fourier analysis was used to study the harmonic content of the output signal.

A strong fundamental component with limited harmonics indicates low distortion and good signal quality. This is important in applications where accurate optical signal measurement is required.

⸻

DC Analysis

DC analysis was used to examine the static behavior of the circuit.

It shows how the output voltage changes when the input photocurrent is varied slowly or remains constant. A linear DC response confirms that the circuit correctly converts photodiode current into voltage.

In the OPT101-based circuit, the DC response shows that the output voltage increases almost linearly as the input photocurrent increases.

⸻

Steady-State Analysis

Steady-state analysis was used to observe the final stable output after transient effects have settled.

This confirms whether the circuit reaches a stable operating condition after input changes. A stable steady-state response means that the output does not continue oscillating and remains reliable under fixed optical input conditions.

For the OPT101 circuit, the analog output stabilizes at a fixed value and the TTL output remains clearly at logic low or logic high depending on the threshold.


Key Findings

The simulation results show that the analyzed circuits operate correctly as photodiode amplifier and transimpedance amplifier systems.

Main findings:

* The circuits convert photodiode current into output voltage successfully.
* High-speed circuits such as the OPA657 and THS4304 provide wide bandwidth.
* High-sensitivity circuits such as the OPA627 are suitable for detecting very small currents.
* OPA380-based circuits provide stable high-gain photodiode amplification.
* The OPA350 AC-coupled circuit helps reduce unwanted DC background light.
* The OPT101 circuit provides both analog output and TTL threshold-based output.
* Noise performance remains acceptable for optical sensing applications.
* Fourier analysis shows limited distortion in most cases.
* The simulation results are consistent with Texas Instruments reference behavior.

* Repository Structure
* Transimpedance_Analysis_with_TINA-TI/
│
├── README.md
├── LICENSE
│
├── report/
│   └── Transimpedance_Amplifier_Analysis_Report.pdf
│
├── presentation/
│   └── Final_Presentation.pdf
│
├── circuits/
│   ├── opa657_100mhz_photodiode_amplifier/
│   ├── opa350_ac_coupled_photodiode_amplifier/
│   ├── ths4304_high_speed_tia/
│   ├── opa380_negative_supply_tia/
│   ├── opa627_high_sensitivity_tia/
│   └── opt101_analog_ttl_detector/
│
├── simulations/
│   ├── ac_analysis/
│   ├── transient_analysis/
│   ├── noise_analysis/
│   ├── fourier_analysis/
│ 
│
└── images/
    ├── schematics/
    ├── plots/
    └── presentation_figures/

  Applications

The analyzed circuits are useful for:

* Optical sensing systems
* Photodiode signal conditioning
* Light detection circuits
* Fiber optic receiver circuits
* Industrial optical sensors
* Scientific measurement systems
* Low-noise photodiode applications
* High-speed optical detection
* Threshold-based light detection
* Educational circuit simulation projects

* Conclusion

This project demonstrates the simulation and analysis of multiple Texas Instruments photodiode amplifier and transimpedance amplifier circuits using TINA-TI.

Through AC, transient, noise, Fourier, DC, and steady-state analyses, the circuits were evaluated in terms of gain, bandwidth, stability, time response, noise performance, distortion, and optical detection capability.

The results show that each circuit is suitable for different optical sensing scenarios depending on the required sensitivity, speed, bandwidth, and output type.

⸻

License

This project is licensed under the MIT License.

⸻

Acknowledgements

* Texas Instruments for TINA-TI, simulation models, reference circuits, and datasheets.
* University Optoelectronics course for the academic framework of this project.
