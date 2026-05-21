# DC Motor Control: Linear Time-Invariant (LTI) vs. Nonlinear Parameter-Varying (LPV)

This repository contains a comparative Simulink simulation framework that demonstrates the difference between a standard textbook **Linear Time-Invariant (LTI)** DC motor model and an advanced, industry-grade **Linear Parameter-Varying (LPV)** motor model featuring nonlinear friction and external disturbance loading. 

The system utilizes an **Extended State-Space Controller Design with Integral Action** to achieve precise position tracking.

---

## 📊 Simulation Results

When subjected to a $12\text{V}$ sinusoidal input wave across a $2\pi$ second period ($1$ cycle), the two plants display completely distinct behavioral profiles:

![LTI vs LPV Sine Wave Response](images/Result.PNG)

### Key Physical Observations:
1. **The Stiction Deadzone:** At approximately $3\text{s}$ (where input voltage crosses zero), the advanced LPV model (blue line) stalls completely horizontal. This accurately simulates real-world **Coulomb static friction** where the motor shaft stays stuck until the voltage builds enough torque to break free. The basic LTI model (yellow line) unrealistically sweeps smoothly through zero.
2. **Asymmetric Disturbance Handling:** The LPV model handles a physical external load disturbance ($M_{load}$). It tracks smoothly in the positive direction but struggles to descend deeply into the negative direction because it is actively fighting the physical burden of the load torque on the shaft.

---

## 🛠️ Simulink Architecture

The simulation is built entirely using matrix-based state-space representations rather than classical transfer functions, allowing for simultaneous tracking of position, speed, and armature current.

![Simulink Model Architecture](images/Simulink.PNG)

### Model Highlights:
* **`B_plant` (Multi-Input Matrix):** Configured as a $3 \times 2$ matrix to ingest both electrical effort (Voltage, $U_a$) and mechanical load ($M_{load}$) concurrently.
* **LPV Function Block (`lpv_A_matrix`):** Replaces the static $A$ matrix with a dynamic MATLAB Function block. It utilizes a smoothed sigmoid approximation ($2 / (1 + \exp(-1000 \cdot \omega_m)) - 1$) to calculate the instantaneous sign of velocity, handling the math safely near zero speed without crashing the numerical solver.
* **Actuator Saturation:** Includes a hardware physical limit block caging the controller's voltage command to a strict $\pm 12\text{V}$ ceiling, inducing real-world integrator windup dynamics.

---

## ⚙️ Simulation Solver Settings

To handle the highly dynamic snappings of nonlinear Coulomb friction seamlessly, the model configuration is locked to a robust fixed-step integration profile:

* **Solver Type:** Fixed-step
* **Solver Algorithm:** `ode4 (Runge-Kutta)`
* **Fundamental Step Size:** `0.0001` seconds ($100\mu\text{s}$)

---

## 💻 How to Run the Model

1. Clone or download this repository to your local machine.
2. Open MATLAB and navigate to the project directory.
3. Run the MATLAB parameter script (`motor_parameters.m`) to load the electrical variables, plant matrices, and calculate the optimal pole-placement controller gains (`k_c` and `k_i`) into your workspace.
4. Open the Simulink file (`basicLTIVsAdvancedLPV.slx`) and press **Run**.

---
