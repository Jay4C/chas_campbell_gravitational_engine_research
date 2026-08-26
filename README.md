# Chas Campbell Gravitational Engine — Fundamental Research

Fundamental theoretical research project investigating the physical, mathematical, and dynamical principles associated with the Chas Campbell Gravitational Engine.

**Author:** Jason Aloyau  
**Project status:** Fundamental theoretical research  
**Initial project version:** v0.1  
**Current documented version:** v0.3  
**Date:** August 2026

---

## 1. Project Overview

This repository contains a structured research program dedicated to the theoretical investigation of the Chas Campbell Gravitational Engine.

The objective is to establish a rigorous mathematical and physical framework capable of describing the proposed machine, its mechanical components, gravitational interactions, rotational dynamics, energy transfers, and electromechanical conversion processes.

The project is organized as a research document supported by Python-based computational tools for future numerical modelling, simulation, and validation.

The research does **not** assume that the proposed machine produces net energy from gravity alone. Instead, the purpose is to formulate the mechanism mathematically and determine, through explicit analysis and simulation, what physical behaviour follows from the stated assumptions.

---

## 2. Research Objectives

The principal objectives are:

1. Define the physical configuration of the proposed machine.
2. Establish the relevant assumptions and boundary conditions.
3. Develop a mathematical model of the mechanical system.
4. Analyse gravitational forces and torques.
5. Analyse rotational dynamics.
6. Model the flywheel and associated inertial effects.
7. Model the motor-generator system.
8. Develop an integrated machine model.
9. Perform numerical simulations.
10. Analyse the resulting energy and power balances.
11. Compare theoretical predictions with conservation laws and established mechanics.
12. Identify experimentally testable predictions and possible limitations of the model.

---

## 3. Repository Structure

```text
chas_campbell_gravitational_engine_research/
│
├── paper/
│   ├── main.tex
│   ├── preamble.tex
│   │
│   ├── chapters/
│   │   ├── 01_introduction.tex
│   │   ├── 02_theoretical_foundations.tex
│   │   ├── 03_assumptions.tex
│   │   ├── 04_mathematical_model.tex
│   │   ├── 05_gravitational_dynamics.tex
│   │   ├── 06_rotational_dynamics.tex
│   │   ├── 07_flywheel_model.tex
│   │   ├── 08_motor_generator.tex
│   │   ├── 09_machine_model.tex
│   │   ├── 10_simulations.tex
│   │   ├── 11_results.tex
│   │   ├── 12_discussion.tex
│   │   └── 13_conclusion.tex
│   │
│   ├── figures/
│   ├── bibliography/
│   └── appendices/
│
├── src/
│   └── python/
│       ├── constants.py
│       ├── equations.py
│       ├── model.py
│       ├── simulation.py
│       ├── validation.py
│       └── plots.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── results/
│   ├── figures/
│   └── simulations/
│
├── research-notes/
│   └── journal/
│       └── README.md
│
├── LICENSE
├── CHANGELOG.md
└── README.md
````

---

## 4. Research Document

The principal theoretical document is located in:

```text
paper/main.tex
```

The document is divided into the following sections:

### 1. Introduction

Defines the purpose, scope, and methodology of the research.

### 2. Theoretical Foundations

Establishes the physical and mathematical foundations required for the analysis.

### 3. Assumptions

Defines the assumptions, idealizations, constraints, reference frames, and modelling hypotheses used throughout the research.

### 4. Mathematical Model

Develops the mathematical representation of the proposed mechanical system.

### 5. Gravitational Dynamics

Analyses gravitational forces, potential energy, torques, and their evolution throughout the machine's motion.

### 6. Rotational Dynamics

Develops the rotational equations governing angular position, angular velocity, angular acceleration, torque, and angular momentum.

### 7. Flywheel Model

Models the flywheel as an inertial energy-storage component and examines its contribution to the system dynamics.

### 8. Motor and Generator Model

Develops the electromechanical model of the motor-generator subsystem, including mechanical and electrical power flows.

### 9. Machine Model

Combines the individual physical subsystems into an integrated mathematical model.

### 10. Simulations

Defines the numerical simulation methodology and computational experiments.

### 11. Results

Presents the results obtained from analytical calculations and numerical simulations.

### 12. Discussion

Interprets the results, examines their physical meaning, identifies limitations, and compares the model with established physical principles.

### 13. Conclusion

Summarizes the theoretical findings and identifies directions for further research.

---

## 5. Computational Research

The `src/python/` directory contains the computational framework intended to support the theoretical work.

### `constants.py`

Contains physical constants and model parameters.

### `equations.py`

Contains mathematical relationships and equations used by the computational model.

### `model.py`

Defines the mathematical representation of the machine and its subsystems.

### `simulation.py`

Provides numerical simulation functionality.

### `validation.py`

Provides tools for checking numerical results against analytical relationships, conservation laws, and limiting cases.

### `plots.py`

Provides visualization tools for simulation results.

The computational framework is intended to remain separate from the LaTeX research document so that theoretical derivations and numerical implementation can be independently reviewed.

---

## 6. Physical Framework

The research is based primarily on classical mechanics and electromechanical modelling.

Relevant concepts include:

* Newtonian mechanics
* gravitational potential energy
* force and torque
* work and power
* conservation of energy
* conservation of angular momentum
* rotational inertia
* rigid-body dynamics
* flywheel dynamics
* motor dynamics
* generator dynamics
* electromagnetic energy conversion
* numerical integration
* system-level energy balance

The fundamental energy balance is treated as a central validation criterion.

For an isolated conservative mechanical system, the total mechanical energy must remain consistent with the governing physical laws. Any claim of sustained net power production therefore requires identification and quantification of the corresponding energy source.

---

## 7. Methodology

The research follows a staged methodology:

```text
Physical configuration
        │
        ▼
Assumptions
        │
        ▼
Mathematical formulation
        │
        ▼
Force and torque analysis
        │
        ▼
Rotational dynamics
        │
        ▼
Subsystem models
        │
        ▼
Integrated machine model
        │
        ▼
Numerical simulation
        │
        ▼
Energy and power balance
        │
        ▼
Validation
        │
        ▼
Results and conclusions
```

Each stage is intended to provide inputs to the following stage while preserving traceability between physical assumptions, equations, numerical implementation, and conclusions.

---

## 8. Validation Principles

The model will be evaluated using several independent criteria.

### Energy balance

Input, stored, transferred, dissipated, and output energies must be explicitly accounted for.

### Power balance

Mechanical and electrical power flows must be quantified rather than inferred from rotational behaviour alone.

### Limiting cases

The model should reproduce known physical behaviour when particular parameters approach limiting values.

### Numerical consistency

Numerical simulations should remain consistent with the governing differential equations and conservation relationships.

### Dimensional consistency

All mathematical expressions must be dimensionally consistent.

### Parameter sensitivity

The effect of important physical parameters should be investigated systematically.

---

## 9. Scientific Position

The project is exploratory theoretical research.

The repository does not treat the proposed gravitational engine as experimentally proven, nor does it assume that an apparent mechanical imbalance necessarily implies net energy production.

A central objective is to distinguish between:

* force imbalance,
* torque imbalance,
* angular acceleration,
* transient energy release,
* stored mechanical energy,
* continuous power production,
* external energy input,
* and net energy generation.

Any positive result must therefore survive an explicit accounting of all relevant energy flows.

---

## 10. Reproducibility

The project is structured to make the research progressively reproducible.

The intended workflow is:

```text
Source equations
      ↓
Parameter definitions
      ↓
Python implementation
      ↓
Numerical simulation
      ↓
Generated data
      ↓
Plots and analysis
      ↓
LaTeX research document
```

Generated LaTeX auxiliary files and local development files are excluded from version control through `.gitignore`.

---

## 11. LaTeX Compilation

The research paper can be compiled using MiKTeX and `pdflatex`.

From the `paper` directory:

```powershell
pdflatex main.tex
```

For documents requiring multiple compilation passes, run:

```powershell
pdflatex main.tex
pdflatex main.tex
```

The resulting document is:

```text
paper/main.pdf
```

---

## 12. Version History

The repository is versioned using Git tags.

Current milestones include:

* `v0.1` — Initial research project architecture
* `v0.2` — Initial compilable LaTeX research document
* `v0.3` — Expanded theoretical research document

Future versions should correspond to meaningful research milestones rather than arbitrary file changes.

---

## 13. Research Status

Current status:

**Theoretical framework under development.**

The document structure and initial theoretical chapters are established. The next stages concern progressively more rigorous mathematical modelling, quantitative simulation, validation, and analysis.

No conclusion concerning the feasibility or net energy performance of the proposed machine should be drawn until the complete mechanical and energy balance has been established.

---

## 14. Author

**Jason Aloyau**

Chas Campbell Gravitational Engine — Fundamental Theoretical Research

August 2026