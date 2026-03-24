# ⚡ FPGA-Based Real-Time Power Quality Anomaly Detection using Edge AI

---

## 📌 Project Overview
This project implements a real-time power quality anomaly detection system using an FPGA-based Edge AI approach. The system detects disturbances such as voltage sag, swell, and harmonic distortion using a neural network deployed directly in hardware.

The design is implemented on a Xilinx Artix-7 FPGA using hand-coded Verilog RTL, enabling low-latency and energy-efficient inference suitable for smart energy systems.

---

## 🎯 Objectives
- Detect power quality disturbances in real time  
- Implement neural network on FPGA without HLS  
- Achieve low latency and low power consumption  
- Demonstrate Edge AI for smart grid applications  

---

## 🧠 System Architecture
- **Model:** Multilayer Perceptron (MLP)  
- **Architecture:** 4 → 8 → 4  
- **Activation Function:** ReLU  
- **Output:** Argmax classification (2-bit output)  

### 📥 Input Features
- RMS Voltage  
- RMS Current  
- Total Harmonic Distortion (THD)  
- Frequency Deviation  

### 📤 Output Classes
| Binary | Condition |
|--------|----------|
| 00 | Normal |
| 01 | Voltage Sag |
| 10 | Voltage Swell |
| 11 | Harmonic Distortion |

---

## ⚙️ Hardware Implementation
- **FPGA:** Xilinx Artix-7 (xc7a35tftg256-1)  
- **Tool:** Vivado 2025.2  
- **Design:** Hand-coded Verilog RTL  
- **Pipeline Depth:** 3 stages  
- **Data Format:** Q1.7 Fixed-Point  

---

## 📊 Performance
- **Clock Frequency:** 50 MHz  
- **Latency:** 3 clock cycles (~60 ns)  
- **Power Consumption:** ~0.08 W  

### Resource Utilization
- LUT: ~450 (2.1%)  
- FF: ~320 (0.7%)  
- DSP: 8  

---

## 🧪 Verification
- Functional simulation performed using Vivado  
- Testbench verifies correct classification  
- Output displayed using **on-board LEDs**  

---

## 🔌 Hardware Setup
- Artix-7 FPGA board  
- On-board LEDs used for output display  
*(No external LEDs required)*  

---

## 📁 Project Structure

```text
.
├── Docs/
│   └── technical_report.pdf
│
├── Rtl/
│   ├── constrs/
│   │   ├── constraints.xdc
│   │   └── top_module.xdc
│   │
│   ├── sim/
│   │   └── testbench.v
│   │
│   ├── src/
│   │   ├── hidden_layer.v
│   │   ├── relu.v
│   │   ├── output_layer.v
│   │   ├── argmax_classifier.v
│   │   └── top_module.v
│   │
│   └── fpga_power_integrity_ai.xpr
│
├── Software/
│   └── fpga_mlp.ipynb
│
└── README.md
```

> 💡 Open the `.xpr` file directly in Vivado to run synthesis, implementation, and bitstream generation.

---

## 🚀 How to Run

### 🔹 Hardware (FPGA)
1. Open `fpga_power_integrity_ai.xpr` in Vivado 2025.2  
2. Run synthesis  
3. Run implementation  
4. Generate bitstream  
5. Program FPGA  
6. Observe output on on-board LEDs  

---

### 🔹 Software (Model Training)
1. Open `fpga_mlp.ipynb`  
2. Run all cells  
3. Extract weights and biases  
4. Use them in RTL design  

---

## 🔮 Future Scope
- Integration with real-time sensors and ADC  
- Dynamic input using switches or ROM  
- Implementation of advanced AI models  
- IoT-based monitoring system  

---

## 👨‍💻 Participants
- Sai Rahul Bhat Gaadhi Raju  
- Anurag Dash  

---

## 📌 Conclusion
This project demonstrates the feasibility of implementing AI models directly on FPGA hardware for real-time smart energy monitoring, achieving low latency and efficient resource utilization.

---
