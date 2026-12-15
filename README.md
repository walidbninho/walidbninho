<div align="center">

# Hi, I'm Walid

**Aeronautical Engineering · Prognostics & Health Management (PHM) · Model-Based Design (MBD) · Embedded Robotics**

[![Portfolio](https://img.shields.io/badge/Portfolio-walid--aero.tech-0B3D91?style=for-the-badge&logo=vercel&logoColor=white)](https://walid-aero.tech)
[![GitHub](https://img.shields.io/badge/GitHub-walidbninho-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/walidbninho)
[![Location](https://img.shields.io/badge/Location-Morocco-006233?style=for-the-badge)](#)

</div>

---

### About Me

Aerospace engineering student & builder focused on turning physical systems modeling, reliability engineering, and explainable machine learning into reproducible, well-tested engineering software.

- **Predictive Maintenance & Reliability (PHM):** Remaining Useful Life (RUL) estimation, Weibull survival analysis, and leakage-free time-series pipelines in Python (`NumPy`, `Pandas`, `Scikit-Learn`, `SciPy`).
- **Flight Control & Model-Based Design (MBD):** 6-DOF drone autopilot architecture, control law tuning, and Stateflow mission logic in `MATLAB / Simulink`.
- **Embedded Robotics:** Quadruped locomotion, inverse kinematics, and real-time telemetry on `ESP32` / `C++`.

---

### Featured Engineering Projects

#### 1. [Turbofan Predictive Maintenance & Reliability Engineering (NASA C-MAPSS)](https://github.com/walidbninho/turbofan-predictive-maintenance)

End-to-end aerospace PHM pipeline built on pure scientific Python (zero deep learning) with strict `GroupKFold(unit_id)` anti-leakage validation, 2-parameter Weibull reliability (complete & right-censored), quantile prediction intervals, FD001–FD004 multi-regime benchmarking, and maintenance cost optimization.

<div align="center">
  <a href="https://github.com/walidbninho/turbofan-predictive-maintenance">
    <img src="https://raw.githubusercontent.com/walidbninho/turbofan-predictive-maintenance/main/assets/animations/03_engine_rul_tracking.gif" alt="Live Engine RUL Tracking Dashboard" width="760" />
  </a>
</div>

| Metric (NASA C-MAPSS FD001) | Result |
| :--- | :--- |
| **Best Model (`Ridge`, `alpha=0.863`, 159 causal features)** | Test RMSE **15.19** cycles (**13.93** capped) · $R^2 = 0.866$ · NASA PHM08 Score **323.7** |
| **95% Quantile Prediction Intervals** | **91.0%** empirical coverage (capped) · mean width `57.6` cycles |
| **Weibull Reliability (2-param MLE, `floc=0`)** | $\beta = 4.41$ (wear-out regime) · $B_{10} = 135.1$ · $\text{MTTF} = 205.1$ cycles |
| **Maintenance Cost Optimization (5x AOG ratio)** | Optimal alert $T^* = 34$ cycles · **-73.4%** fleet cost vs. reactive maintenance |
| **Engineering Quality** | 69 automated tests (`pytest`) · 11 publication plots · 4 animated GIFs · executed walkthrough notebook · Streamlit cockpit |

#### 2. [Autonomous Quadrotor Autopilot — Model-Based Design (F450, MATLAB / Simulink)](https://github.com/walidbninho/drone-autopilot-mbd)

End-to-end 6-DOF quadrotor GNC autopilot built in `MATLAB / Simulink R2022b` following aerospace V-Cycle Model-Based Design: formal Simulink Project (`DroneAutopilot_MBD.prj`), unified Data Dictionary (`DroneParams.sldd`), 5 modular Model References, 7-state Stateflow mission supervisor, 3D outer-loop guidance (Waypoints, Line-of-Sight Corridor, Dynamic Figure-8) under MIL-F-8785C Dryden Wind Turbulence (`5 m/s`), and one-command headless V&V (`run_all.m`).

<div align="center">
  <a href="https://github.com/walidbninho/drone-autopilot-mbd">
    <img src="https://raw.githubusercontent.com/walidbninho/drone-autopilot-mbd/main/assets/animations/01_3d_line_tracking_mission.gif" alt="3D Line Tracking Mission Simulation Under Dryden Wind" width="760" />
  </a>
</div>

| Metric (MIL-F-8785C Dryden `5 m/s`) | Result |
| :--- | :--- |
| **Mode 1 — 3D Waypoints (`[0,0,5] -> [0,12,6]`)** | Final 3D error **0.016 m** (`< 0.25 m`) · Peak tilt `26.4°` |
| **Mode 2 — 3D LOS Corridor (Carrot-Chasing)** | Cross-Track RMSE **0.288 m** (`< 0.35 m`) · Final error **0.031 m** |
| **Mode 3 — Dynamic 3D Figure-8 (5–9 m Alt)** | 3D Tracking RMSE **0.301 m** (`< 0.50 m`) · Peak tilt `26.6°` |
| **Flight Envelope & MBD Integrity** | `|Roll, Pitch| < 35°` across all modes · `Dirty = 0` (native `logsout`) |
| **Engineering Quality** | **10 / 10 PASS** automated V&V (`run_all.m`) · 6 Simulink schematics · 4 plots · 2 looping 3D GIFs · `uavScenario` F450 scene |

#### 3. Sesame Quadruped Robot (ESP32 / C++ / CAD) *(Publishing Soon)*
- 12-DOF quadruped robot powered by `ESP32` + `PCA9685`, inverse kinematics gait engine, OLED telemetry, and mechanical CAD/BOM documentation.

---

### Engineering Stack

<div align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/MATLAB%20%2F%20Simulink-0076A8?style=flat-square" alt="MATLAB / Simulink" />
  <img src="https://img.shields.io/badge/C%20%2F%20C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C/C++" />
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/React%20%2F%20Next.js-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React / Next.js" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</div>
