# Welcome to Modelling Modern Digital Cameras 👋

Welcome to the central hub for mathematical frameworks and software simulation logic in modern digital photography. 

The goal of this project is to deconstruct how camera firmware works behind the scenes and redefine how modern digital camera functionalities are modeled mathematically.

---

## 📊 Core Research Papers

### 🟢 Part 1: Output-Driven Lightness (Standard JPEGs)
*   **[[Demystifying the APEX System: The Transition from Exposure Value to Modern Light Value]]**
    *   **Scope:** This framework models the automated in-camera metering software logic aimed at a predictable mid-gray output. It proves why digital algorithms actually compute a Light Value Difference ($\Delta LV$) rather than traditional Exposure Values.
    *   **Status:** Open-Source (MIT License)

### 🔴 Part 2: Input-Driven Sensor Optimization (Linear RAW & ETTR)
*   **[[A Utopia for RAW Shooters: An Extension from Light Meters to Linear RAW Meters (ETTR)]]**
    *   **Scope:** This advanced framework shifts the focus to linear sensor saturation limits ($Y_{\text{sat}}$) to maximize dynamic range without highlight clipping. Features independent white-balance analysis and a mathematically decoupled operational UI.
    *   **Status:** Proprietary / Commercial Exploitation Strictly Prohibited

---

## 💻 Interactive Simulations
Both frameworks feature dedicated, real-time Python simulations with interactive control sliders. You can launch them directly inside your browser via Google Colab through the links provided within each specific article.

Light-Meter Simulation: 👉 **[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/photominion777/exposure-value-to-light-value/blob/main/light-meter/Light_Meter_Simulation.ipynb)**

RAW-Meter Simulation: 👉 **[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/photominion777/exposure-value-to-light-value/blob/main/raw-meter/RAW_Meter_Simulation.ipynb)**