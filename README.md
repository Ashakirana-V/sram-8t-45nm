# 8T SRAM Cell Design and Analysis in 45nm GPDK CMOS Technology

> Transistor-level design and simulation of a low-power 8-Transistor (8T) Static RAM cell with a decoupled read port, implemented in **Cadence Virtuoso** using **GPDK 45nm CMOS** technology. This work investigates how architectural enhancement (rather than complex assist circuitry) can eliminate read disturb and improve the Static Noise Margin in scaled CMOS memory design.

## Table of Contents
- [Motivation](#motivation)
- [Project Overview](#project-overview)
- [Technical Specifications](#technical-specifications)
- [Architecture](#architecture)
- [Methodology](#methodology)
- [Simulation Results](#simulation-results)
- [Key Findings](#key-findings)
- [Tools and Environment](#tools-and-environment)
- [Repository Structure](#repository-structure)
- [Authorship and Contributions](#authorship-and-contributions)
- [Future Work](#future-work)
- [References](#references)

---

## Motivation

As CMOS technology scales into deep-submicron nodes (45 nm and below), conventional 6-Transistor (6T) SRAM cells suffer from serious **read-disturb** problems. Because the same access transistors are used for both read and write operations, voltage division at the internal storage nodes during a read can flip the stored data — especially at reduced supply voltages.

This project addresses that challenge by implementing an **8T SRAM cell with a decoupled read port**, in which read and write paths are electrically isolated. The goal was to demonstrate — through transistor-level simulation in industry-standard EDA tools — that architectural modification can eliminate read disturb and significantly improve the read Static Noise Margin (SNM) without relying on expensive assist circuitry.

---

## Project Overview

This was a final-year B.E. (Electronics and Communication Engineering) project carried out at **CMR Institute of Technology, Bengaluru**, under the guidance of **Dr. M. Venkatesh, Associate Professor, Dept. of ECE**. The work forms part of the VTU academic curriculum for the academic year 2025–26.

**Project objectives:**
1. Design an 8T SRAM cell in 45 nm GPDK CMOS technology that addresses read-stability limitations of the conventional 6T design.
2. Eliminate read disturb by using a decoupled read port, thereby improving read SNM.
3. Functionally verify write, hold, and read operations through transient analysis.
4. Evaluate SNM using the butterfly-curve method and confirm improved read stability.
5. Study how technology scaling to 45 nm and FinFET-aware design methodology impacts SRAM performance parameters.

---

## Technical Specifications

| Parameter | Value |
|---|---|
| **Technology node** | 45 nm GPDK CMOS (Cadence Generic PDK) |
| **Supply voltage (VDD)** | 1.2 V |
| **SRAM cell type** | 8-Transistor, decoupled read port |
| **Storage core** | Cross-coupled CMOS inverters (6T core) |
| **Write port** | 2 NMOS access transistors controlled by WWL |
| **Read port** | 2 NMOS transistors controlled by RWL, sensed via RBL |
| **Simulation tool** | Cadence Spectre |
| **Operating temperature** | 27 °C |
| **Analysis performed** | DC sweep, Transient, SNM butterfly curve |

---

## Architecture

The 8T SRAM cell retains the 6T cross-coupled inverter pair as its storage core, with two key architectural additions:

- **2 NMOS write access transistors** (M1, M2) controlled by the Write Word Line (WWL) and connected to complementary Write Bit Lines (WBL, WBLB)
- **2 NMOS read access transistors** (M7, M8) controlled by the Read Word Line (RWL) and sensed via a separate Read Bit Line (RBL)

The decoupling of the read path from the internal storage nodes Q and QB is the central design idea — during a read, the RBL discharge path does not interact with the storage nodes, eliminating read disturb.

### Cadence Virtuoso schematic

![8T SRAM Schematic in Cadence Virtuoso](8T_SRAM_schematic_cadence.jpeg)

*Transistor-level schematic of the 8T SRAM cell implemented in Cadence Virtuoso using GPDK 45 nm technology. Storage nodes Q and QB are isolated from the read path (right side) through two additional NMOS transistors.*

### Operating modes

| Mode | WWL | RWL | Behavior |
|---|---|---|---|
| **Write** | 1 | 0 | WBL / WBLB drive complementary data into Q / QB through M1, M2 |
| **Hold** | 0 | 0 | Cross-coupled inverters retain data via regenerative feedback |
| **Read** | 0 | 1 | RBL discharge or hold based on Q value, sensed through M7, M8 |

The strict non-overlap between WWL and RWL timing guarantees disturbance-free reads.

---

## Methodology

### 1. Tool and technology setup
- Cadence Virtuoso IC design environment
- GPDK 45 nm CMOS PDK for transistor models
- Cadence Spectre for accurate nanoscale-device simulation
- Cadence ViVA for waveform inspection and SNM extraction

### 2. Design flow
1. Created the two cross-coupled CMOS inverters as the 6T storage core
2. Added differential write-access transistors controlled by WWL
3. Added the decoupled read port (M7, M8) controlled by RWL, sensing via RBL
4. Sized transistors for read stability (pull-down stronger than access) and write-ability
5. Configured VPULSE stimuli for WBL, WBLB, WWL, RWL on a 40 ns period

### 3. Stimulus timing (key detail)
- **WWL is asserted 5–15 ns** (10 ns pulse width) — only during the write window
- **RWL is asserted 20–30 ns** (10 ns pulse width) — strictly after the write completes
- **No temporal overlap** between WWL and RWL — ensures read operation cannot corrupt writes or vice versa

### 4. Analyses performed
- **DC sweep** of the cross-coupled inverter pair to confirm bistable operation
- **Transient analysis** to validate write → hold → read sequence
- **SNM butterfly-curve extraction** via DC sweep with noise voltage injection at Q

### 5. FinFET design methodology discussion
While the simulation was carried out in planar **GPDK 45 nm CMOS**, the project also covers FinFET device physics and discusses how the decoupled-read-port architecture scales naturally to FinFET-based SRAM at 45 nm and below. The architectural principle is technology-agnostic.

---

## Simulation Results

### Write operation
- WWL asserted; WBL / WBLB apply complementary data
- Storage nodes Q and QB transition cleanly to the new logic state
- Result: Strong write-ability with clean node transitions at 1.2 V VDD

### Hold operation
- WWL = RWL = 0
- Q and QB remain stable — no leakage-induced drift observed during the idle window

### Read operation
- **Read '1':** RBL stays near VDD; Q and QB show **zero disturbance**, confirming effectiveness of the decoupled read path
- **Read '0':** RBL discharges only during RWL activation; storage nodes remain rock-stable
- **Read disturb:** Completely eliminated, which is the architectural goal of this design

### Static Noise Margin (SNM)
- Wide, symmetric butterfly curve
- SNM significantly improved compared to a conventional 6T design in the same technology
- Demonstrates high noise tolerance — the cell can retain data under reasonable noise, process variations, and supply-voltage fluctuations

**For full waveforms and numerical analysis, see the [full project report](8T_SRAM_Project_Report.pdf).**

---

## Key Findings

1. **Architectural isolation beats transistor tricks.** The decoupled read port eliminates read disturb completely — without needing wordline boosting, assist circuits, or complex supply-voltage tricks.
2. **SNM improvement is measurable.** The butterfly curve shows a markedly wider opening compared to 6T SRAM at the same technology node, confirming improved read stability.
3. **Low-voltage operation becomes viable.** With read-disturb eliminated, the 8T cell can operate reliably at reduced supply voltages — promising for low-power and near-threshold computing applications.
4. **Architectural cost is real but acceptable.** The 8T design adds 2 transistors (~33% area overhead vs. 6T). For applications where data integrity matters more than density (e.g., cache memories in high-reliability SoCs), this trade-off is well justified.
5. **The principle scales.** The decoupled-read-port concept is technology-agnostic and applies equally to FinFET-based SRAM designs at sub-45 nm nodes.

---

## Tools and Environment

| Category | Tool / Version |
|---|---|
| IC design environment | Cadence Virtuoso |
| Circuit simulator | Cadence Spectre |
| Waveform analysis | Cadence ViVA |
| Process design kit | GPDK 45 nm CMOS |
| Operating system (for tools) | Linux (CentOS / Ubuntu) |
| Documentation | Microsoft Word, LaTeX |

---

## Repository Structure

```
sram-8t-45nm/
├── README.md                           ← You are here
├── 8T_SRAM_schematic_cadence.jpeg      ← Cadence Virtuoso schematic capture
└── 8T_SRAM_Project_Report.pdf          ← Full 48-page project report
```

**Note:** Cadence Virtuoso design files (`.oa`, `.cdl`, library files) are not included in this repository. These files are tied to a specific Cadence installation and GPDK license, and cannot be shared publicly. All design details, transistor sizing, stimulus configuration, and simulation parameters are documented in the project report.

---

## Authorship and Contributions

This was a 4-member academic team project submitted to **Visvesvaraya Technological University (VTU), Belagavi** as the final-year project (Project Phase 2), 2025–26.

**Team members (USN):**
- Deeksha KN (1CR22EC058)
- Bhumika S (1CR22EC037)
- Bhoomika G (1CR22EC035)
- **Ashakirana V (1CR22EC023)** — this repository owner

**Project guide:** Dr. M. Venkatesh, Associate Professor, Dept. of ECE, CMRIT, Bengaluru

**My specific contributions (Ashakirana V):**

- **Schematic Design in Cadence Virtuoso:** Implemented the full transistor-level schematic of the 8T SRAM cell in Cadence Virtuoso using the GPDK 45 nm CMOS library. This included instantiating the cross-coupled inverter storage core, the differential write-access transistors (M1, M2) driven by WWL, and the decoupled read-port transistors (M7, M8) driven by RWL; wiring the complementary bitlines (WBL / WBLB), read bitline (RBL), power (VDD) and ground (GND) rails; assigning pin labels and net names; and verifying connectivity before hand-off to simulation. The schematic shown in this repository (see `images/`) is from this design work.

- **Project Documentation and Report:** Authored and consolidated substantial portions of the 48-page final-year project report submitted to VTU. This included structuring the architecture and methodology chapters, writing the results and discussion sections, organizing simulation figures and parameter tables into a coherent narrative, compiling the literature review, and handling final formatting / referencing to meet academic submission standards.

---

## Future Work

- Extend the design to **sub-45 nm FinFET technology** using BSIM-CMG models
- Carry out **physical layout** in Virtuoso Layout-XL, followed by DRC / LVS verification and post-layout simulation
- Scale the cell to a **full SRAM array** with peripheral circuits (row/column decoders, sense amplifiers, precharge circuitry)
- Perform **process-corner and Monte Carlo variability analysis** to study design robustness
- Integrate the cell into a **low-power SoC memory block** and evaluate real-world access latency and power

---

## References

Key references used in this project (full list available in the [project report](8T_SRAM_Project_Report.pdf)):

1. S. Nalam and B. H. Calhoun, *"An 8T SRAM Cell for Ultralow-Voltage Operation,"* IEEE TVLSI, vol. 18, no. 2, pp. 313–321, Feb. 2010.
2. K. Ishibashi and K. Osada, *Low Power and Reliable SRAM Memory Cell and Array Design,* Springer, 2011.
3. S. Mukhopadhyay and K. Roy, *"Accurate Estimation of SRAM Read Stability and Write-Ability in Scaled CMOS,"* IEEE TCAD, vol. 32, no. 6, 2013.
4. Y. Taur and T. H. Ning, *Fundamentals of Modern VLSI Devices,* Cambridge University Press, 2013.
5. A. J. Bhavnagarwala et al., *"Impact of Process Variations on SRAM Cell Stability in Nanometer CMOS Technologies,"* IEEE JSSC, vol. 49, no. 1, pp. 165–176, 2014.
6. Cadence Design Systems, *Cadence Virtuoso Spectre Circuit Simulator User Guide,* 2023.

---

## About the Author

**Ashakirana V** — Graduate in Electronics and Communication Engineering student at CMR Institute of Technology, Bengaluru (CGPA 8.91). Incoming MSc Microelectronics Systems Design student at the University of Southampton, UK (September 2026) — Excellence Scholarship recipient.

- 🌐 LinkedIn: [linkedin.com/in/ashakiranavenkataswamy](https://linkedin.com/in/ashakiranavenkataswamy)
- 📧 Email: asv22ece@cmrit.ac.in
- 🏫 Institution: [CMR Institute of Technology, Bengaluru (VTU)](https://www.cmrit.ac.in/)

---

*This repository is maintained for academic and portfolio purposes. Industry collaborators and VLSI recruiters: please feel free to open an issue or reach out via LinkedIn for discussion.*
