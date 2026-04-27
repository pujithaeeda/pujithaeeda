# Verilog Foundation — RTL Design Portfolio

> **Pujitha Eeda** | 3rd-year B.Tech EEE, VR Siddhartha Engineering College  
> A structured collection of Verilog HDL designs covering combinational logic, sequential circuits, FSMs, memory, and communication protocols — built as a hands-on foundation in digital design.

---

## Repository Structure

```
verilog-foundation/
│
├── 01_basics/              ← Logic gates, half adder, full adder
├── 02_combinational/       ← ALU, MUX, Decoder, Encoder, Ripple Carry Adder
├── 03_sequential/          ← Flip-flops, Counters, Shift Registers
├── 04_fsm/                 ← Traffic Light Controller, Sequence Detector
├── 05_memory/              ← SRAM, ROM
└── 06_advanced/            ← UART Transmitter, PWM Generator
```

Each folder contains:
- `design.v` — synthesisable RTL design
- `design_tb.v` — self-checking testbench with pass/fail output

---

## Projects at a Glance

| # | Module | Category | Key Concepts |
|---|--------|----------|--------------|
| 1 | Basic Logic Gates | Basics | AND, OR, NOT, NAND, NOR, XOR, XNOR |
| 2 | Half Adder | Basics | Combinational, XOR, AND |
| 3 | Full Adder | Basics | Combinational, carry propagation |
| 4 | 4-bit Ripple Carry Adder | Combinational | Structural instantiation, carry chain |
| 5 | 4-bit ALU | Combinational | 8 operations, zero/carry flags |
| 6 | 2:1 and 4:1 MUX | Combinational | always block, case statement |
| 7 | 3:8 Decoder + 8:3 Encoder | Combinational | casex, priority logic |
| 8 | D / JK / T Flip-Flops | Sequential | Synchronous reset, clock edge |
| 9 | Mod-10 + Up/Down Counter | Sequential | Terminal count, load, enable |
| 10 | SISO/SIPO/PISO/PIPO Shift Registers | Sequential | Serial data, shift operations |
| 11 | Traffic Light FSM | FSM | Moore machine, timer-based states |
| 12 | Sequence Detector (1011) | FSM | Mealy machine, overlapping detection |
| 13 | SRAM 16×8 | Memory | Write enable, output enable, high-Z |
| 14 | ROM 8×8 | Memory | Lookup table, combinational read |
| 15 | UART Transmitter | Advanced | 8N1 protocol, baud rate, state machine |
| 16 | PWM Generator | Advanced | Duty cycle, counter comparison |

---


## Skills Demonstrated

- RTL coding in Verilog HDL (behavioral and structural)
- Synchronous design with clock and reset
- Testbench writing with self-checking `$display` output
- FSM design (Moore and Mealy)
- Protocol-level design (UART)
- Memory modelling (SRAM, ROM)
- Waveform analysis using VCD output

---

## Tools Used
- Verilog HDL (IEEE 1364-2001)
- EDA Playground / Icarus Verilog
- GTKWave (waveform viewer)

---

*This repository is actively maintained and expanded as part of my VLSI and digital design coursework.*
