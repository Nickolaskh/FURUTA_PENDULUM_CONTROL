# Furuta Pendulum Modeling and Control

This project focuses on modeling, simulating, and controlling a **Furuta Pendulum** using Lagrangian mechanics, followed by linearization and control design. The project also includes practical implementation of PID control on the hardware based on the QUBE Servo Quaser platform.

## Project Overview

1. **Modeling**
   - The Furuta Pendulum system was modeled using **Lagrangian mechanics**.
   - Equations of motion were derived by hand and documented in a LaTeX file.
   - The model accounts for all relevant physical parameters, including pendulum length, mass, and motor properties.

2. **Linearization**
   - The nonlinear model was linearized around the **upright equilibrium point**.
   - Linearized state-space representation was used for control design.

3. **Simulation**
   - Simulations were performed in **MATLAB/Simulink**.
   - Two control strategies were tested:
     - **PID Control**
     - **LQR (Linear Quadratic Regulator) Control**
   - Simulations include both setpoint tracking and stabilization of the pendulum.

4. **Control Implementation**
   - PID control was implemented on the hardware (QUBE Servo Quaser) during lab sessions.
   - LQR control was **simulated only**, not implemented on hardware.
   - MATLAB scripts were used to tune PID gains and calculate optimal LQR gains based on linearized model.

## Files in Repository

| File | Description |
|------|-------------|
| `Furuta_Pendulum_Model.tex` | LaTeX file with derived equations of motion |
| `Simulink/` | Simulink models for nonlinear and linearized system simulations |
| `MATLAB/` | MATLAB scripts for PID tuning, LQR design, and simulation plots |
| `README.md` | Project documentation |

## Tools and Platforms

- **MATLAB & Simulink** – System simulation and control design  
- **QUBE Servo Quaser** – Hardware platform for PID control experiments  
- **LaTeX** – Documentation of equations and derivations  

## Usage

1. Open MATLAB and navigate to the repository.
2. Run the simulation scripts in `MATLAB/` folder to simulate PID or LQR control.
3. Open the Simulink models to visualize system dynamics.
4. If using the QUBE hardware, upload the PID control script to the servo for real-time experiments.

## References

- QUBE Servo Quaser Documentation and Lab Manual  
- Lagrangian Mechanics textbooks for pendulum modeling  
- MATLAB & Simulink control tutorials  

## Notes

- LQR was only simulated; PID was tested on the actual hardware.
- All parameter substitutions (mass, length, inertia, etc.) were made based on the QUBE Servo Quaser system.

