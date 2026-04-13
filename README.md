# Quadrature Down-Converter

![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)
![Environment](https://img.shields.io/badge/Environment-LTspice-blue)
![Topic](https://img.shields.io/badge/Topic-Analog_Electronic_Circuits-orange)

## 📌 Overview

This project details the design and simulation of a **100 kHz Quadrature Down-Converter (QDC)**. High-frequency Radio Frequency (RF) signals are difficult for standard circuit components to process directly. This system cleanly converts high-frequency RF signals into lower Intermediate Frequency (IF) signals without losing any information content, making signal filtration, amplification, and processing much more viable.

This architecture is highly applicable in modern wireless receivers such as Bluetooth, Wi-Fi, and WLAN systems. It aids in interference mitigation, reducing the impact of high-frequency noise and improving overall signal quality.

## 🏗️ System Architecture

The QDC circuitry is fundamentally composed of three main blocks:

1. **Oscillator (Wien Bridge)**
   Designed to generate a precise **100 kHz local oscillator frequency**. It utilizes a Wien Bridge Oscillator configuration aiming for a 0° phase shift across the closed loop and unity gain. A **Limiter** circuit is integrated to accurately restrict and maintain the output's peak-to-peak amplitude at 1V (compensating for a natural 1.8V output).
   
2. **Phase Shifter**
   Generates the required quadrature ($90^\circ$ phase-shifted) component essential for complex signal processing and down-conversion.
   
3. **Mixer (Multiplier / Switch)**
   Serves as the multiplication/switching stage to mix the incoming RF input with the local oscillator frequencies (In-phase and Quadrature signals).
   
4. **Low-Pass Filter (LPF)**
   An RC-based filter engineered with a -3dB cut-off frequency of **2 kHz** to filter out the high-frequency components post-mixing and isolate the desired low-frequency IF signal.

## 📁 Repository Structure

```text
├── LTspice Simulation/
│   ├── Complete Oscillator.asc          # Integrated oscillator circuit
│   ├── Mixer.asc                        # Mixer component simulation
│   ├── RC Phase Shifter.asc             # Phase shifter sub-circuit
│   ├── Wien Bridge with limiter.asc     # Source oscillator with amplitude limiting
│   ├── Wien Bridge.asc                  # Basic Wien Bridge implementation
│   └── ... (Iterative drafts & tests)
├── Submission & Results/                # Final outputs, waveforms, and documentation
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- [LTspice](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html) (by Analog Devices) installed on your machine.

### Running Simulations
1. Clone the repository.
2. Open LTspice.
3. Navigate to the `LTspice Simulation/` directory.
4. Open the individual `.asc` files (e.g., `Complete Oscillator.asc` or `Wien Bridge with limiter.asc`) to view the schematics.
5. Click **Run** in LTspice to simulate the circuits and view the resulting voltage/current waveforms.

## 💡 Key Learnings & Outcomes
* Designed, simulated, and validated a complete analog frequency down-conversion chain from scratch.
* Mastered oscillator stability criteria (Barkhausen criterion) and implemented practical amplitude stabilization techniques using non-linear components (diode limiters).
* Analyzed phase-shift networks and their impact on signal integrity in quadrature modulation.

## 📝 License
This project was developed as part of the Analog Electronic Circuits (AEC) coursework. Feel free to explore and use the schematics for educational purposes.
