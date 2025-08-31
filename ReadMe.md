# BNN Hardware Accelerator for MNIST Image Classification

This project implements a **Binary Neural Network (BNN)** in **Verilog** for classifying MNIST digits on 8×8 binary images. Designed for FPGA deployment, the architecture is fully synthesized and tested using Vivado. 

---

## Project Overview

- **Objective**: Classify handwritten digits using a binarized neural network implemented in hardware.
- **Input**: 8×8 binary images (padded from 7×7 MNIST digits).
- **Output**: Predicted digit label (0–9).
- **Platform**: Verilog HDL, Xilinx Vivado.

---

## Architecture

The BNN uses a simplified CNN-style architecture:

1. **Binary Convolution Layer 1**
2. **Max Pooling Layer 1**
3. **Binary Convolution Layer 2**
4. **Max Pooling Layer 2**
5. **Fully Connected Layer 1**
6. **Fully Connected Layer 2 (Output)**

All weights and activations are binarized to `+1/-1`, represented as `1/0` in logic.

---

## 📁 Folder Structure

```
BNN_MNIST_Classifier_V2/
├── srcs/                               # Verilog source files
├── synthesis_report.txt                # Post-synthesis timing/resource report
├── utilization_synthesis_report.txt    # Area utilization report
├── create_project.tcl                  # Tcl script to recreate Vivado project (optional)
└── README.md                           # This file
```

> ⚠️ Auto-generated folders like `.runs/`, `.cache/`, `.sim/`, `.ip_user_files/`, etc. are excluded using `.gitignore`.

---

## ⚙️ Usage Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/BNN_MNIST_Classifier_V2.git
cd BNN_MNIST_Classifier_V2
```

### 2. Open in Vivado

- **Option A**: Use Vivado GUI and open the `.xpr` file *(less portable)*.
- **Option B**: Use the Tcl script (recommended):

```tcl
# In Vivado Tcl Console
source create_project.tcl
```

### 3. Run Synthesis & Implementation

Use Vivado's GUI or batch mode to run synthesis and generate reports.

---

## 🧪 Testbench and Simulation

- Input images are hardcoded binary arrays (8×8 pixels).
- Simulation is done using Verilog testbenches to validate the pipeline stages.
- RTL and waveform analysis confirm layer-wise functionality.

---

## 📊 Synthesis Summary

| Metric                  | Value (Example) |
|-------------------------|-----------------|
| Target FPGA             | xc7a35tcpg236-1 |
| LUT Utilization         | 63061             |
| Flip-Flop Utilization   | 54458         |


---

## Future Improvements

- Integrate UART or VGA for external I/O.
- Support dynamic weight loading via BRAM or memory.
- Scale to grayscale inputs using binarized approximations.
- Add support for more complex datasets.

---

*Built with ❤️ for hardware acceleration and digital design for VLSI Design Course.*
