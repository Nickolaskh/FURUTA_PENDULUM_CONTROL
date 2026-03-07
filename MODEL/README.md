# Furuta Pendulum Modeling

## Overview
This repository contains a complete modeling workflow for the **Furuta Pendulum**, from detailed handwritten derivations to MATLAB implementation of system matrices for simulation. It also includes the Quaser RIP manual with all physical parameters and technical details.

The workflow bridges manual derivations, LaTeX documentation, and numerical simulations, ensuring full traceability from theory to practical implementation.

## Repository Contents

- **Handwritten Derivations**: `furuta_model_detailed.pdf`  
  Step-by-step derivations of the Furuta pendulum dynamics, including diagrams, torque calculations, and all intermediate steps.

- **LaTeX Model**: `furuta_model.tex` & `furuta_model.pdf`  
  A clean, typeset version of the derivation for review or presentation. Focused on general modeling without specific numeric parameters.

- **MATLAB Implementation**: `StateSpaceRIP.m`  
  Includes all numerical parameters and computes the system matrices (A, B, C, D) for simulation. Ready for control design and state-space analysis.

- **Quaser RIP Manual**: `QuaserRIP_Manual.pdf`  
  Provides detailed specifications, parameters, and technical information for the Quaser rotary inverted pendulum used in simulations.

## Modeling Workflow

1. **Manual Modeling**
   - Derived equations of motion using Lagrangian mechanics.
   - Calculated kinetic and potential energy, torques, and other key terms.
   - Documented all steps and diagrams by hand (`furuta_model_detailed.pdf`).

2. **LaTeX Documentation**
   - Transcribed handwritten derivations into LaTeX (`furuta_model.tex`).
   - Produced a clean PDF (`furuta_model.pdf`) summarizing the modeling process without numeric values.

3. **Numerical Implementation in MATLAB**
   - Defined all physical parameters (masses, lengths, inertia, gravity, etc.).
   - Computed system matrices (A, B, C, D) for state-space simulation (`StateSpaceRIP.m`).
   - Enables simulation, controller design, and parameter testing.

4. **Reference Manual**
   - The Quaser RIP manual provides exact hardware parameters and details to ensure accurate simulation and reproducibility.

## Usage Instructions

1. Review the handwritten notes (`furuta_model_detailed.pdf`) for detailed derivations.
2. Use the LaTeX PDF (`furuta_model.pdf`) for a concise theoretical overview.
3. Run `StateSpaceRIP.m` to compute the state-space matrices for simulations.
4. Refer to the Quaser RIP manual (`QuaserRIP_Manual.pdf`) for hardware parameters and specifications.

## Notes

- This workflow provides full traceability from theory to simulation.
- Handwritten notes contain detailed derivation steps and assumptions.
- MATLAB implementation is modular; parameters can be modified for different pendulum configurations or experiments.