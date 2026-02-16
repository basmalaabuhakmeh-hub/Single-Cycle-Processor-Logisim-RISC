# Single-Cycle-Processor-Logisim-RISC

**ENCS2380 Computer Organization and Microprocessor**  
Design and simulation of a **32-bit single-cycle RISC processor** with **16-bit instructions** in **Logisim**. Implements a custom ISA with R-type, I-type, S-type, and J-type instructions (ALU, branches, jumps, load/store), 20-bit PC, separate instruction and data memories, register file (R0–R7, R0 hardwired to zero), and a control unit. The report and `control.txt` document control signals and ALU op encoding.


## Overview

- **ISA:** 16-bit instructions; 5-bit opcode; R-type (x, y, z, f), I-type (x, y, Imm5), S-type (Imm3, y, z, Imm2), J-type (Imm11). Registers R1–R7 (32-bit); R0 always zero.
- **Instructions:** AND, CAND, OR, XOR, ADD, NADD, SEQ, SLT; ANDI–ROR (immediate/shift); BEQ, BNE, BLT, BGE; LW, SW; J, JAL. PC-relative branches/jumps; displacement addressing for LW/SW.
- **Datapath:** Register file (BusX write, BusY/BusZ read), ALU, instruction memory, data memory (4-byte word), PC (20-bit). Control signals: RegDst, RegWrite, ExtOp, BSel, MemWrite, MemRead, Wdata; ALU op derived from opcode and f field.
- **control.txt:** Defines control signal encodings (binary and hex) per instruction and ALU operation codes (opcode + f → ALUOp hex), used as reference for the Logisim control unit.

---

## Project structure

```
.
├── README.md
├── project_document.pdf     # Project spec: ISA, encoding, PC, memories, register file
├── report.pdf               # Report: register file, ALU, datapath, control, testing
├── control.txt              # Control signals and ALU op encoding per instruction
└── 1220724_1221124_1220184.circ   # Logisim circuit (single-cycle processor)
```

---

## Requirements

- **Logisim** (or **Logisim Evolution**) — Open the `.circ` file to view and simulate the processor. Download from the course site or [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) if allowed.
- No other tools required; `control.txt` is for reference when building or verifying the control unit.

---

## Usage

1. Install **Logisim** (or Logisim Evolution).
2. Open **1220724_1221124_1220184.circ** in Logisim.
3. Load instruction and data memory as specified in the project document; run the clock to single-step or simulate execution.
4. Use **control.txt** to check control signal and ALU op values for each instruction when debugging or extending the design.
5. Refer to **project_document.pdf** for the full ISA and **report.pdf** for design details, schematics, and test results.

---

## Report and specification

- **project_document.pdf** — Instruction set, encoding, PC and memories, register file, addressing modes.
- **report.pdf** — Register file and ALU design, datapath, control unit, testing and verification (including branches and jumps).

---

## Control reference

**control.txt** lists, for each instruction:

- **Main control:** RegDst, RegWrite, ExtOp, BSel, MemWrite, MemRead, Wdata (binary and hex).
- **ALU op:** Mapping from 5-bit opcode and 2-bit f to ALUOp (hex) for ALU operations (XOR, AND, OR, CAND, ADD, NADD, SEQ, SLT, SLL, SRL, SRA, ROR, etc.).

Use it when implementing or checking the control unit in Logisim.
