# Clock-Gated 32-Bit RISC-V Pipelined Processor Using Verilog HDL

## Project Overview
This project explores a 32-bit RISC-V pipelined processor using Verilog HDL with a five-stage pipeline architecture. It also includes an experimental clock-gating extension to study dynamic power reduction.

## Pipeline Architecture
1. Instruction Fetch (IF)
2. Instruction Decode (ID)
3. Execute (EX)
4. Memory Access (MEM)
5. Write Back (WB)

## Key Modules
- ALU
- Register File
- Control Unit
- Instruction Memory
- Data Memory
- Forwarding Unit
- Hazard Detection Unit
- Immediate Generator

## Project Structure
- BASE – Normal processor design
- EXTENSION – Clock-gated processor design
- DOC – Project documentation and reports

## Tools and Technologies
- Verilog HDL
- Xilinx Vivado
- RTL Simulation
- Logic Synthesis

## Learning Outcomes
- RISC-V processor architecture
- Five-stage pipelining
- Data hazards and forwarding
- Hazard detection
- Clock-gating concepts
- Simulation and synthesis fundamentals

## Project Status
Academic team project. The clock-gating implementation and reported power results require further verification. No FPGA hardware implementation is claimed in this repository.
