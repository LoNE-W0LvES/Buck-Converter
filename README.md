# Buck Converter & Linear Power Supply Modules

High-efficiency DC-DC step-down switching buck converter and low-dropout (LDO) linear power supply hardware designs developed in **EasyEDA**. This repository contains schematics, component selection, and compact PCB layouts for multiple power regulation stages.

---

## ⚡ Overview & Specifications

This project provides three distinct voltage regulation designs suitable for embedded systems, microcontrollers (ESP32, STM32, Arduino), IoT sensors, and general power distribution:

| Module | Topology | IC | Input Voltage (`V_IN`) | Output Voltage (`V_OUT`) | Max Current (`I_OUT`) | Features |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **High-Current Buck** | Synchronous Step-Down | **TI LMR14050SDDAR** | 4V – 40V | 3.3V | 5A | Wide input range, adjustable switching frequency, high efficiency |
| **5V Step-Down Buck** | Synchronous Step-Down | **TI TPS563201DDCR** | 12V | 5V | Up to 3A | Compact SOT-23-6, low ripple, ceramic capacitor optimized |
| **3.3V Linear LDO** | Low-Dropout Linear | **AMS1117-3.3** | 5V | 3.3V | 1A | Ultra-low noise, LC filter stage, thermal tab copper plane |

---

## 🛠️ Circuit Details

### 1. 4V–40V to 3.3V 5A Buck Converter (`LMR14050SDDAR`)
- **Controller:** Texas Instruments LMR14050 (SO-PowerPAD-8).
- **Inductor (`LL1`):** 8.2 µH high-saturation power inductor.
- **Catch Diode (`DD`):** SS34 Schottky Barrier Rectifier (40V, 3A SMD).
- **Frequency Setting (`RC`):** 84.5 kΩ connected from RT/SYNC to GND.
- **Feedback Network:** R_A = 100 kΩ, R_B = 29.4 kΩ, C_E = 470 pF.
- **Input Filtering:** 220 µF bulk electrolytic (`CH`) + 10 µF ceramic (`CG`).
- **Output Filtering:** Quad ceramic capacitor array (4 × 47 µF: `CA`, `CB`, `CC`, `CD`) for low-ripple output.

### 2. 12V to 5V Synchronous Buck Converter (`TPS563201DDCR`)
- **Controller:** Texas Instruments TPS563201 synchronous step-down converter with integrated FETs (SOT-23-6).
- **Inductor (`L1`):** 4.7 µH power inductor.
- **Bootstrap Capacitor (`C39`):** 100 nF between VBST and SW.
- **Feedback Network:** R20 = 56 kΩ, R18 = 10 kΩ, with C38 = 22 pF feedforward compensation.
- **Capacitance:** 100 µF + 10 µF + 100 nF at input and output for noise suppression.

### 3. 5V to 3.3V LDO Regulator (`AMS1117-3.3`)
- **Linear Regulator:** AMS1117-3.3 fixed 3.3V output in SOT-223 package.
- **Filtering:** High-capacitance electrolytic + ceramic filter stages with ferrite/inductor (`L5` = 1000Ω @ high freq) for clean analog/digital supplies.

---

## 📐 PCB Layout Highlights

- **Thermal Dissipation:** Large ground plane copper pours and multiple thermal vias under IC exposed pads (`EP` / thermal tabs) to minimize junction temperature under continuous 5A loads.
- **EMI Reduction:** Minimized high-frequency di/dt switching loop areas between input capacitors, switching FETs, and catch diode.
- **Kelvin Sensing:** Feedback voltage sensing traces routed away from noisy inductor switching nodes.

---

## 📂 Repository Contents

- `easyeda_NmlPWO677m.png`: Schematic diagram of the 4V–40V to 3.3V 5A LMR14050 buck converter.
- `easyeda_FnsHw0FRKI.png`: 2-layer PCB layout of the 3.3V 5A buck converter board.
- `easyeda_KnJL6jnMHm.png`: Schematic diagram of the 12V to 5V TPS563201 buck converter.
- `easyeda_N1AbiRCLp2.png`: Schematic diagram of the 5V to 3.3V AMS1117 LDO circuit.
- `easyeda_rX699A3p42.png`: 2-layer PCB layout of the AMS1117 3.3V regulator board.

---

## 💻 Design Tools

- Designed and routed in **EasyEDA**.