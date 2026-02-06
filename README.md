
# 🧪 Silvaco Codes — Analog Modelling Lab

This directory contains **Silvaco TCAD simulation codes** used for device-level modelling and semiconductor analysis as part of the **Analog Modelling Lab**.

The simulations are written using **Silvaco ATLAS / DeckBuild syntax** and are intended for studying physical behaviour of semiconductor devices through numerical modelling.

---

## 🎯 Objectives

* Model semiconductor devices using TCAD
* Study electrical characteristics from physics-based simulations
* Analyze process & device parameters
* Understand scaling effects and non-idealities
* Bridge device physics with circuit design

---

## 📦 Contents

This folder includes Silvaco simulation decks for devices such as:

### 🔹 MOSFET Simulations

* NMOS structure definition
* PMOS structure definition
* Id–Vg characteristics
* Id–Vd output curves
* Threshold voltage extraction

### 🔹 Diode Simulations

* PN junction modelling
* Forward & reverse bias analysis
* Breakdown behaviour

### 🔹 BJT Simulations *(if included / expandable)*

* NPN structure modelling
* Ic–Vce characteristics
* Gain (β) extraction

---

## 📊 Typical Analyses Performed

Silvaco decks in this folder may perform:

* **Id–Vg sweeps** → Transfer characteristics
* **Id–Vd sweeps** → Output characteristics
* **Threshold extraction**
* **Subthreshold slope analysis**
* **Doping profile visualization**
* **Electric field distribution**

---

Plots may include:

* Drain current vs gate voltage
* Drain current vs drain voltage
* Energy band diagrams
* Electric field contours
* Doping concentration maps

---

## ⚠️ Notes

* Results depend on selected physical models.
* Mesh density affects accuracy & runtime.
* Convergence issues may occur for complex decks.
* Requires licensed Silvaco installation.

---

