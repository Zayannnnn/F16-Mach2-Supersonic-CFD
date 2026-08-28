<div align="center">

# ✈️ F-16 SUPersonic CFD
### **Mach 2 External Aerodynamics • ANSYS Fluent**

<p>
  <img src="https://img.shields.io/badge/CFD-ANSYS%20Fluent-00D4FF?style=for-the-badge&logo=ansys" alt="CFD">
  <img src="https://img.shields.io/badge/Flow-Supersonic%20Mach%202-7C3AED?style=for-the-badge" alt="Mach 2">
  <img src="https://img.shields.io/badge/Turbulence-SST%20k--%CF%89-FF4D6D?style=for-the-badge" alt="SST k-omega">
  <img src="https://img.shields.io/badge/Status-Completed-00C853?style=for-the-badge" alt="Completed">
</p>

**A high-speed computational fluid dynamics study of an F-16 geometry at Mach 2, developed in ANSYS Fluent.**

</div>

---

## ⚡ Project Overview

This project investigates **supersonic external flow around an F-16 aircraft geometry** using computational fluid dynamics.

The simulation was configured as a compressible, density-based CFD case and solved in **ANSYS Fluent** with a focus on capturing high-speed aerodynamic flow features such as pressure variations, shocks, and viscous effects around the aircraft.

> **Simulation condition:** approximately **Mach 2**  
> **Freestream velocity:** **680.6 m/s**  
> **Freestream temperature:** **300 K**

---

## 🛰️ Simulation Configuration

| Parameter | Configuration |
|---|---|
| **Solver** | Density-Based |
| **Flow Regime** | Supersonic |
| **Mach Number** | ~2.0 |
| **Velocity** | 680.6 m/s |
| **Temperature** | 300 K |
| **Working Fluid** | Air |
| **Turbulence Model** | SST k-ω |
| **Flux Scheme** | Roe-FDS |
| **Flow Discretization** | Second Order Upwind |
| **Gradient** | Least Squares Cell Based |
| **Wall Condition** | Stationary / No-Slip |
| **Initialization** | Hybrid |
| **Aircraft Geometry** | F-16 |
| **CAD Format** | STEP |

---

## 🧠 Why Mach 2?

At approximately Mach 2, the flow is strongly compressible and shock waves become an important part of the aerodynamic solution.

The simulation therefore requires a formulation capable of handling **high-speed compressible flow**, rather than treating the air as an incompressible fluid.

Key phenomena of interest include:

- 💥 Shock-wave formation
- 🌪️ Expansion and compression regions
- 📈 Pressure distribution
- 🧱 Boundary-layer effects
- 🔥 Compressibility effects
- ✈️ Supersonic flow around the aircraft

---

## 🧩 CFD Workflow

```text
F-16 CAD Geometry
       │
       ▼
   Computational
      Domain
       │
       ▼
      Mesh
       │
       ▼
Material Definition
   └── Air
       │
       ▼
Density-Based Solver
       │
       ├── SST k-ω
       ├── Roe-FDS
       └── Second-Order Upwind
       │
       ▼
Boundary Conditions
       │
       ├── Supersonic Inlet
       ├── Pressure Outlet
       └── No-Slip Walls
       │
       ▼
Hybrid Initialization
       │
       ▼
   Iterative Solution
       │
       ▼
   CFD Post-Processing
```

---

# 🖥️ Simulation Screenshots

The following images document the major stages of the Fluent setup and simulation.

## 01 — Solver / Physics Setup

<img src="Screenshot%202026-08-28%20225824.png" alt="F-16 CFD Solver Setup" width="900">

---

## 02 — CFD Model Configuration

<img src="Screenshot%202026-08-28%20225845.png" alt="F-16 CFD Model Configuration" width="900">

---

## 03 — Boundary Conditions

<img src="Screenshot%202026-08-28%20225916.png" alt="F-16 CFD Boundary Conditions" width="900">

---

## 04 — Supersonic Inlet / Mach 2 Setup

<img src="Screenshot%202026-08-28%20230603.png" alt="F-16 Mach 2 Inlet Setup" width="900">

---

## 05 — Fluent Solution / Calculation

<img src="Screenshot%202026-08-28%20231109.png" alt="F-16 Fluent Solution" width="900">

---

# 📊 Fluent Report

A detailed Fluent report is included with the project:

### [`Report.htm`](Report.htm)

The report contains the exported CFD information generated during the simulation.

> **Tip:** Keep `Report.htm` in the root directory of the GitHub repository so the link above remains valid.

---

# 📐 CAD Geometry

The original F-16 geometry is provided in STEP format:

### [`f16.STEP`](f16.STEP)

The STEP file can be imported into compatible CAD/CAE software for geometry inspection or further preprocessing.

---

# 🔬 Technical Notes

### Solver

A **density-based formulation** was selected because the case operates in the supersonic regime, where compressibility and shock-related effects are significant.

### Turbulence

The **SST k-ω** model was used to represent turbulent viscous effects and provide improved near-wall treatment compared with simpler turbulence formulations.

### Numerical Flux

**Roe-FDS** was selected as the flux formulation for the high-speed compressible flow solution.

### Spatial Discretization

The solution uses:

- Least Squares Cell Based gradients
- Second Order Upwind flow discretization
- Second Order Upwind turbulent kinetic energy
- Second Order Upwind specific dissipation rate

---

# 📁 Repository Structure

```text
F16-Supersonic-CFD/
│
├── 📄 README.md
├── 📊 Report.htm
├── ✈️ f16.STEP
│
├── 🖼️ Screenshot 2026-08-28 225824.png
├── 🖼️ Screenshot 2026-08-28 225845.png
├── 🖼️ Screenshot 2026-08-28 225916.png
├── 🖼️ Screenshot 2026-08-28 230603.png
└── 🖼️ Screenshot 2026-08-28 231109.png
```

---

# 🎯 Project Objectives

- Model high-speed flow around an F-16 geometry.
- Set up a compressible supersonic CFD simulation.
- Understand the effect of shock waves on aerodynamic flow.
- Apply an appropriate turbulence model for viscous effects.
- Practice professional ANSYS Fluent workflow.
- Document the complete CFD setup for reproducibility.

---

# 🚀 Future Improvements

Possible extensions of this study include:

- [ ] Mesh-independence study
- [ ] Multiple Mach-number cases
- [ ] Angle-of-attack sweep
- [ ] Pressure coefficient (**Cp**) distribution
- [ ] Lift and drag coefficient comparison
- [ ] Shock-location analysis
- [ ] Surface pressure visualization
- [ ] Mach-number contour comparison
- [ ] Validation against published aerodynamic data

---

## ⚠️ Disclaimer

This is an **educational CFD study**. The geometry, boundary conditions, mesh quality, numerical settings, and computational assumptions should be validated before using the results for engineering design decisions.

---

<div align="center">

### ✈️ F-16 • MACH 2 • CFD

**Designed • Simulated • Documented**

</div>
