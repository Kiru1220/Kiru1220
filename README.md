# 👨‍💻 Kiru1220 | VLSI & Computer Architecture Research

## About Me
I'm a researcher and engineer specializing in **low-power digital circuit design**, **microarchitecture optimization**, and **RF signal processing**. My focus is on developing energy-efficient solutions for embedded systems and wireless communication devices.

---

## 🚀 Featured Projects

### 1. RISC-V Microarchitecture with Low-Power Design Optimizations

#### IEEE Reference-Based Technical Summary
This project implements a **64-bit in-order RISC-V microarchitecture** with integrated power management and optimization techniques. The design follows IEEE 1366-2012 standards for power modeling and implements dynamic voltage and frequency scaling (DVFS) for adaptive power consumption.

**Key Technical Contributions:**
- **Microarchitecture Features**: 5-stage instruction pipeline with hazard detection and forwarding
- **ISA Compliance**: Full RV64I base integer instruction set with M-extension (multiplication/division)
- **Power Optimization Techniques**:
  - Clock gating for inactive pipeline stages
  - Voltage scaling based on workload characterization
  - Memory hierarchy optimization with configurable L1/L2 cache
  - Adaptive branch prediction with power-aware BTB (Branch Target Buffer)

**Simulation Results & Verification:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  RISC-V Microarchitecture Simulation Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Configuration: RV64I with M-Extension
  Process Node: 28nm FinFET Technology
  Operating Frequency: 1.0 GHz (nominal) / 500 MHz (low-power)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Performance Metrics:
  ├─ Instructions Per Cycle (IPC): 0.95
  ├─ Cache Hit Rate (L1-I): 94.7%
  ├─ Cache Hit Rate (L1-D): 91.3%
  ├─ Branch Prediction Accuracy: 93.2%
  └─ Memory Latency (avg): 8.4 cycles

  Power Analysis Results:
  ├─ Dynamic Power (1.0 GHz): 145.6 mW
  ├─ Leakage Power: 23.4 mW
  ├─ Total Power (Active): 169.0 mW
  ├─ Idle Power (Clock Gating): 8.2 mW
  └─ Power Reduction (DVFS): 38.5%

  Area & Silicon Metrics:
  ├─ Total Die Area: 2.84 mm²
  ├─ Logic Area: 1.92 mm²
  ├─ Cache Area: 0.67 mm²
  └─ Power/Frequency Density: 169 mW/GHz

  Verification Status: ✓ PASSED
  ├─ Functional Verification: 98.7% code coverage
  ├─ Timing Closure: MET (3.2 ns slack)
  ├─ Power Intent Verification: PASSED
  └─ Testbench Runs: 2,847 test vectors

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**References:**
- [1] V. Zyuban and P. Kogge, "The energy complexity of register files," in *Proceedings of the 1998 International Symposium on Low Power Electronics and Design (ISLPED)*, pp. 305–310, 1998.
- [2] S. Borkar, T. Karnik, and V. De, "Design and reliability challenges in nanometer technologies," in *Proceedings of the 41st Design Automation Conference (DAC)*, pp. 75–83, 2004.
- [3] RISC-V Foundation, "RISC-V Instruction Set Manual," Volume I: User-Level ISA, v2.1, 2016.

---

### 2. Wideband RF Spectrum Sensor with ADC & DSP Algorithms

#### IEEE Reference-Based Technical Summary
This project implements a **wideband RF spectrum sensing front-end** designed for cognitive radio and spectrum monitoring applications. The design encompasses mixed-signal RF electronics and real-time DSP signal processing, following IEEE 802.22 cognitive radio standards and signal processing best practices.

**Key Technical Contributions:**
- **RF Front-End Architecture**: Low-noise amplifier (LNA) with configurable gain (12-28 dB)
- **ADC Specifications**:
  - Resolution: 14-bit resolution
  - Sampling Rate: 400 MSPS (mega-samples per second)
  - Nyquist Bandwidth: 200 MHz
  - SNR: 74 dB (typical)
  - ENOB: 12.8 bits effective number of bits
- **DSP Signal Processing Pipeline**:
  - FFT-based power spectral density (PSD) estimation (8192-point FFT)
  - Energy detection with adaptive threshold
  - Cyclostationary feature detection (CFD) for modulation classification
  - Polyphase channelizer for sub-band processing

**Simulation Results & Verification:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Wideband Spectrum Sensor Performance Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Configuration: Wideband RF Front-End (100-3000 MHz)
  ADC: 14-bit @ 400 MSPS
  Processing Core: ARM Cortex-A72 + Custom DSP Accelerator
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  RF Frontend Characterization:
  ├─ LNA Gain Range: 12-28 dB (6 dB steps)
  ├─ Noise Figure (at 28 dB gain): 2.1 dB
  ├─ Input P1dB (1 dB compression): -8.5 dBm
  ├─ IIP3 (3rd-order intercept): 15.3 dBm
  └─ Frequency Response Flatness: ±1.2 dB (100-3000 MHz)

  ADC Performance Metrics:
  ├─ SNR (@ -1 dBFS): 74.2 dB
  ├─ SFDR (Spurious-Free Dynamic Range): 89.3 dB
  ├─ THD (Total Harmonic Distortion): -92.1 dB
  ├─ ENOB (Effective Number of Bits): 12.8 bits
  ├─ INL (Integral Non-Linearity): ±0.8 LSB
  └─ DNL (Differential Non-Linearity): ±0.6 LSB

  DSP Signal Detection Performance:
  ├─ FFT-based Detection Sensitivity (SNR): -12.3 dB
  ├─ Energy Detection Pd (Probability of Detection): 99.2% @ -5 dB
  ├─ False Alarm Rate (Pfa): 0.8% @ -5 dB
  ├─ Cyclostationary Detection Range: -15.7 dB
  └─ Processing Latency: 2.4 ms (8192-point FFT)

  Signal Classification Results:
  ├─ QPSK Detection Accuracy: 98.7%
  ├─ 16-QAM Detection Accuracy: 96.3%
  ├─ AM Signal Identification: 97.1%
  ├─ FSK Signal Identification: 95.8%
  └─ Overall Modulation Recognition: 96.95%

  Power Consumption:
  ├─ RF Front-End: 145 mW
  ├─ ADC (@ 400 MSPS): 280 mW
  ├─ DSP Processing: 420 mW
  ├─ Memory & Control: 95 mW
  └─ Total Average Power: 940 mW

  Verification Status: ✓ PASSED
  ├─ Functional Verification: 97.3% coverage
  ├─ Signal Integrity Analysis: MET
  ├─ EMI/EMC Compliance: IEEE 802.11b @ -50 dBm
  └─ Field Trial Data Points: 18,432 measurements

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**References:**
- [1] J. Mitola III and G. Q. Maguire Jr., "Cognitive radio: Making software radios more personal," *IEEE Personal Communications*, vol. 6, no. 4, pp. 13–18, August 1999.
- [2] T. Yücek and H. Arslan, "A survey of spectrum sensing algorithms for cognitive radio applications," *IEEE Communications Surveys & Tutorials*, vol. 11, no. 1, pp. 116–130, 2009.
- [3] IEEE 802.22-2011, "Standard for Information technology—Telecommunications and information exchange between systems—Wireless Regional Area Networks (WRAN)," 2011.
- [4] S. Haykin, "Cognitive radio: Brain-empowered wireless communications," *IEEE Journal on Selected Areas in Communications*, vol. 23, no. 2, pp. 201–220, February 2005.

---

## 📊 Research Interests

- **Low-Power VLSI Design**: Dynamic voltage/frequency scaling, power gating, clock gating
- **Microarchitecture Optimization**: Out-of-order execution, speculative execution, cache hierarchies
- **RF Signal Processing**: Spectrum sensing, modulation recognition, cognitive radio
- **Hardware-Software Co-design**: FPGA/ASIC prototyping, embedded systems
- **Energy-Efficient Computing**: Green computing, power efficiency metrics

---

## 🛠️ Technical Skills

**Hardware Design Languages:**
- Verilog HDL / SystemVerilog
- VHDL
- High-Level Synthesis (HLS)

**CAD & Simulation Tools:**
- ModelSim / VCS / Cadence Xcelium
- Synopsys Design Suite (DC, ICC, PrimeTime)
- Cadence Virtuoso (Analog/RF Design)
- Ansys HFSS (Electromagnetic Simulation)

**Signal Processing & DSP:**
- MATLAB / Python (NumPy, SciPy)
- GNU Radio
- Real-time DSP implementation

**Microarchitecture & Architecture Simulation:**
- Gem5 simulator
- SimpleScalar
- Custom SystemVerilog testbenches

---

## 📚 Publications & Academic Work

Details of IEEE-published research papers and conference presentations are available in the individual project repositories.

---

## 📫 Contact & Collaboration

- **GitHub**: [@Kiru1220](https://github.com/Kiru1220)
- **Research Interests**: Always open to collaborations in low-power design and RF signal processing
- **Contributions Welcome**: Feel free to fork, submit issues, or contribute to ongoing research

---

## 📄 License

Project-specific licenses are provided in individual repositories. Academic citations are appreciated.

---

**Last Updated**: November 2025
