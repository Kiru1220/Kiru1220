# Usha Kiran H N | VLSI & Digital Design

## About Me

I'm an Electronics & Communication Engineering graduate (2025) with specialized VLSI training from IIIT Bangalore. I work on RTL design, functional verification, and low-power digital circuit techniques, with hands-on project experience spanning processor microarchitecture and RF signal processing front-ends. I'm looking for an entry-level RTL/Digital Design or Verification Engineer role.

---

## Featured Projects

### 1. RISC-V Microarchitecture for Low-Power Applications
*Final Year B.E. Project*

A 32-bit RV32I RISC-V core implemented in Verilog, built around a 5-stage in-order pipeline (IF → ID → EX → MEM → WB) with forwarding and hazard detection to keep the pipeline moving without unnecessary stalls.

**Key contributions:**
- Designed and verified modular RTL blocks — ALU, Register File, Control Unit, and Memory Interface — each validated independently before integration
- Added forwarding logic (EX→EX, MEM→EX) and a hazard detection unit to resolve data hazards, with stalls inserted only where forwarding can't cover the dependency (e.g., load-use hazards)
- Applied strategic clock gating across pipeline stages to cut dynamic power consumption by **35%**
- Wrote a verification plan using SystemVerilog assertions, reaching **95%+ functional coverage**
- Synthesized in Xilinx Vivado; timing analysis confirmed the **50 MHz** target frequency with an optimized area footprint

📎 [View repository](https://github.com/Kiru1220/RISC-V_Microarchitecture_Low_Power)

---

### 2. Wideband Spectrum Sensor for Cognitive Radio Networks
*PG Diploma Project*

Parameterized SystemVerilog RTL modules for real-time wideband spectrum sensing, built around multicoset (sub-Nyquist) sampling paired with the MUSIC algorithm for spectral peak detection.

**Key contributions:**
- Applied multicoset sampling to detect signals across a **2 GHz** band without sampling at the full Nyquist rate
- Designed RTL for compressive sampling, FFT-based spectral analysis, eigen decomposition, and peak identification
- Cut hardware resource usage by **40%** compared to Nyquist-rate sampling, while maintaining detection accuracy above **90%**
- Tuned the design for **200 MSPS** throughput and validated area-power-performance tradeoffs through simulation and synthesis reports

📎 [View repository](https://github.com/Kiru1220/Wideband_Spectrum_Sensor)

---

## Technical Skills

**HDLs:** Verilog, SystemVerilog, VHDL
**Digital Design & RTL:** Digital logic design, RTL coding, ASIC/FPGA design flow, synthesis, STA, timing closure, CDC, DFT, CMOS logic design, clock gating, power gating, multi-VT
**Verification:** Functional verification, SystemVerilog assertions, testbench development, UVM basics, code/functional coverage, simulation, debugging, lint checking
**Programming:** Python, C/C++
**EDA Tools:** Xilinx Vivado, ModelSim, QuestaSim, EDA Playground, Synopsys Design Compiler (basic), Cadence tools (exposure)
**Analog / Semiconductor:** CMOS analog circuit design coursework, semiconductor device physics, semiconductor device modelling & simulation

---

## Education

- PG Diploma in Advanced VLSI Design — IIIT Bangalore & FutureWiz Academy, Noida (2025)
- B.E. in Electronics & Communication Engineering — SJB Institute of Technology, Bangalore (2025, CGPA 8.67, Honours)
- Diploma in Electronics & Communication Engineering — BES Institute of Technology (2022, 87%)

---

## Contact

- **Email:** ushakiru20@gmail.com
- **LinkedIn:** [linkedin.com/in/usha-kiran-h-n](https://linkedin.com/in/usha-kiran-h-n)
