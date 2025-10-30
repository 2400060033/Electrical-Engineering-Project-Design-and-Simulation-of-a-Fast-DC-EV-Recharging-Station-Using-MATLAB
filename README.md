<!-- PROJECT BANNER -->
<p align="center">
  <img src="https://user-images.githubusercontent.com/your-banner-image.png" alt="Fast DC EV Recharging Station Banner" width="80%">
</p>

<h1 align="center">🚗⚡ Design and Simulation of a Fast DC EV Recharging Station Using MATLAB 🛠️🔋</h1>

<p align="center">
  <strong>Electrical Engineering Project – Fast, Smart, and Sustainable Charging Solution</strong>
</p>

<p align="center">
  <a href="https://www.mathworks.com/products/matlab.html"><img src="https://img.shields.io/badge/MATLAB-Simulink-blue.svg?logo=mathworks" alt="MATLAB Badge"></a>
  <a href="https://github.com/<your-username>/Electrical-Engineering-Project-Design-and-Simulation-of-a-Fast-DC-EV-Recharging-Station-Using-MATLAB/stargazers"><img src="https://img.shields.io/github/stars/<your-username>/Electrical-Engineering-Project-Design-and-Simulation-of-a-Fast-DC-EV-Recharging-Station-Using-MATLAB?color=yellow&style=flat-square" alt="GitHub Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License Badge"></a>
  <a href="https://github.com/topics/electric-vehicles"><img src="https://img.shields.io/badge/Topic-Electric%20Vehicles-orange.svg" alt="EV Badge"></a>
</p>

---

## 📝 Overview
This project presents the **Design and Simulation of a Fast DC Electric Vehicle (EV) Recharging Station** using **MATLAB/Simulink**.  
The system supports **Grid-to-Vehicle (G2V)** and **Vehicle-to-Grid (V2G)** operation with **Constant Current (CC)** and **Constant Voltage (CV)** control.  
It ensures optimal **charging performance**, **power quality**, and **energy efficiency** for modern EV infrastructure.

---

## 📂 Repository Information

| Item | Description |
|------|--------------|
| **Repository Name** | Electrical-Engineering-Project-Design-and-Simulation-of-a-Fast-DC-EV-Recharging-Station-Using-MATLAB |
| **Focus** | Design, control, and simulation of a bidirectional fast DC charging station using MATLAB/Simulink |
| **Keywords** | Control, Design, Electric Vehicles, Electrical Engineering, MATLAB, Simulink, Power Electronics, Renewable Energy, Simulation |

---

## ⚙️ System Architecture

### 🔌 Main Components
1. **AC Grid Interface** – Supplies the input power.
2. **AC/DC Converter** – Converts AC grid voltage to regulated DC.
3. **DC Link & Filter** – Smoothens and stabilizes DC voltage.
4. **DC/DC Converter (Buck/Boost)** – Manages charging voltage and current for EV batteries.
5. **Control Unit** – Implements CC and CV charging algorithms.
6. **Battery Model (EV)** – Represents the load with SOC-based dynamics.

### ⚡ Control Modes
- **Constant Current (CC)** → Rapid charging in initial phase.  
- **Constant Voltage (CV)** → Safe final charging stage to prevent overcharging.  
- **Vehicle-to-Grid (V2G)** → Bidirectional energy flow for grid support.

---

## 🧠 Methodology

1. Model each subsystem using standard electrical engineering equations.  
2. Implement feedback control loops using PI controllers in Simulink.  
3. Design the DC/DC converter for desired voltage/current profiles.  
4. Simulate under different load and grid conditions.  
5. Evaluate power quality metrics (THD, voltage stability, etc.).

---

## 📊 Simulation Results and Analysis

- **Charging Characteristics:** Smooth transition between CC and CV phases.  
- **Power Quality:** Maintained within IEEE-519 standards.  
- **V2G Operation:** Demonstrated reverse power flow efficiency.  
- **Validation:** Stable control, high efficiency, minimal ripples.  

📈 *Simulation plots and data are available in the results folder.*

---

## 🧩 How to Run the Simulation

### ✅ Requirements
- MATLAB **R2023a** or later  
- Simulink  
- Simscape Electrical Toolbox  

### ▶️ Steps
1. **Clone** or **download** the repository.  
2. Open MATLAB and navigate to the project directory.  
3. Launch the Simulink model:  
   ```matlab
   open('Fast_DC_EV_Recharging_Station.slx')

## ▶️ Run the Simulation

Follow the steps below to simulate the **Fast DC EV Recharging Station** in MATLAB/Simulink.

### 🧠 Steps

```matlab
% Step 1: Navigate to the project folder
cd('path_to_your_project_directory')

% Step 2: Open the main Simulink model
open('Fast_DC_EV_Recharging_Station.slx')

% Step 3: Run the simulation
sim('Fast_DC_EV_Recharging_Station')

% Step 4: View the output scopes for voltage, current, and THD
% (These scopes are available in the Simulink model dashboard)
% Example: Change battery capacity
Battery.Capacity = 75;   % in kWh

% Example: Modify converter output voltage
Converter.Vout = 400;    % in Volts

---

```markdown
## 🔗 Download and Resources

📥 **Download Complete Project Files**

Click the link below to access the full MATLAB/Simulink project, documentation, and simulation results:

```text
https://github.com/<your-username>/Electrical-Engineering-Project-Design-and-Simulation-of-a-Fast-DC-EV-Recharging-Station-Using-MATLAB

---

### ✅ How to Use It:
1. Copy the entire code blocks above into your `README.md` where you want to include them.  
2. Replace:
   - `path_to_your_project_directory` → with your MATLAB project path.  
   - `<your-username>` → with your GitHub username.  
   - Update the `.slx` filename if your Simulink model has a slightly different name.  
3. Preview your README on GitHub to ensure formatting and links look perfect.

---
