ALU Design and Verification

Overview

This project implements a 4-bit Arithmetic Logic Unit (ALU) using Verilog HDL and verifies its functionality through simulation. The ALU performs arithmetic and logical operations based on a 3-bit select signal.

Features

- Addition
- Subtraction
- Bitwise AND
- Bitwise OR
- Bitwise XOR
- Default case handling

Design Details

The ALU accepts two 4-bit inputs (A and B) and a 3-bit select signal (SEL). Based on the selected operation, the output Y produces the corresponding result.

Verification

A Verilog testbench was developed to verify all ALU operations. Multiple test cases were executed to validate correct functionality, including arithmetic operations, logical operations, default case behavior, and maximum-value addition. Waveforms were generated using VCD files for simulation analysis.

Tools Used

- Verilog HDL
- EDA Playground
- Waveform Viewer (EPWave)

Learning Outcomes

- RTL Design using Verilog
- Testbench Development
- Functional Verification
- Simulation and Debugging
- Waveform Analysis
