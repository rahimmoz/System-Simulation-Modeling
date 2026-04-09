# Control System Simulation & Modeling

A comprehensive control systems engineering project demonstrating the modeling, simulation, and closed-loop control of a **[Insert System Name, e.g., Non-Linear Inverted Pendulum / DC Motor]** using MATLAB and Simulink. 

This repository contains the mathematical plant model, the control logic, and the parameter initialization scripts necessary to run the simulation and analyze the system's stability and dynamic response.

## 🛠️ Tech Stack & Tools
* **MATLAB**: Used for parameter initialization, matrix calculations, and state-space evaluation.
* **Simulink**: Used for block-diagram modeling of the physical plant and the closed-loop control architecture.
* **Control Systems Theory**: PID tuning, state-space representation, and transient response analysis.

## 📂 Project Structure

* `setup_parameters.m` — The initialization script. This defines all physical constants, mathematical parameters, and initial conditions required before running the Simulink models.
* `simmodel.slx` — The primary Simulink model representing the physical plant/system dynamics.
* `control.slx` — The Simulink model containing the implemented control architecture (e.g., PID controller / State-Feedback controller) to achieve the desired system response.
* `Report of my solution.pdf` — A detailed academic report breaking down the theoretical mathematics, transfer functions, block diagram reduction, and final performance analysis of the system.

## 📸 System Architecture
*(Note: Recruiters reviewing this repository may not have MATLAB installed. Below is a snapshot of the Simulink block diagram and the system's step response.)*

<img width="940" height="674" alt="image" src="https://github.com/user-attachments/assets/aef49e81-333a-43f9-a254-c3c010327f92" />
**[Simulink Model](model.png)**

<img width="940" height="305" alt="image" src="https://github.com/user-attachments/assets/377b82c1-ba51-470e-b4ce-78ca3625cd6c" />
**[stepresponse Model](stepresponse.png)**

## 🚀 How to Run the Simulation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/rahimmoz/](https://github.com/rahimmoz/)[System-Simulation-Modeling].git

1. **Open MATLAB** and navigate to the cloned directory.
2. **Initialize the parameters:**
   Run the setup script in the MATLAB command window to load all variables into the workspace:
   ```matlab
   run('setup_parameters.m')
Launch Simulink:
Open control.slx or simmodel.slx directly from the MATLAB workspace.

Run the Simulation:
Click the Run button in the Simulink toolbar. Open the Scope block to view the system's real-time response, overshoot, and settling time.

For a full mathematical breakdown and theoretical justification, please refer to the attached Report of my solution.pdf.
