# X8 — HARDWARE AND SYSTEM SPECIFICATIONS

## Technical Reference Document

**Document Version:** 0.1 
**Project:** X8 — Custom 8-Bit Home Computer  
**Document Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

---

# PART I — GENERAL SYSTEM SPECIFICATIONS

## 1. System Overview

X8 is a custom 8-bit digital computer being developed using Logisim Evolution.

This document defines the technical specifications of its hardware components, interfaces, signals, data widths and planned subsystems.

Specifications are classified as:

- **Implemented:** Built and tested in Logisim Evolution.
- **Pending:** Circuit created, but implementation or testing is incomplete.
- **Planned:** Intended for future development.
- **Proposed:** A possible design that requires confirmation.

## 2. General Specifications

| Parameter | Specification | Status |
|---|---|---|
| Project name | X8 | Defined |
| Computer type | Custom digital computer | Defined |
| Processor data width | 8 bits | Defined |
| Design environment | Logisim Evolution | Active |
| Architecture | Von Neumann | Planned |
| Main data size | 1 byte | Defined |
| Current RAM address width | 8 bits | Implemented |
| Current RAM capacity | 256 bytes | Tested |
| CPU integration | Not yet complete | Pending |

## 3. Data Representation

| Unit | Size |
|---|---:|
| Bit | 1 binary digit |
| Nibble | 4 bits |
| Byte | 8 bits |
| Word | 8 bits in the current processor design |

The final instruction and memory formats will be documented when the ISA and CPU architecture are finalized.

---

# PART II — LOGIC AND ARITHMETIC SPECIFICATIONS

## 4. Logic Gates

The following logic circuits have been implemented and tested.

| Circuit | Inputs | Output | Status |
|---|---|---|---|
| AND | A, B | A AND B | Tested |
| OR | A, B | A OR B | Tested |
| NOT | A | NOT A | Tested |
| XOR | A, B | A XOR B | Tested |

## 5. Half Adder

| Property | Specification |
|---|---|
| Circuit | HalfAdder |
| Inputs | A, B |
| Outputs | SUM, CARRY |
| Function | Adds two single-bit values |
| Status | Complete and tested |

## 6. Full Adder

| Property | Specification |
|---|---|
| Circuit | FullAdder |
| Inputs | A, B, Cin |
| Outputs | SUM, Cout |
| Function | Adds two bits and an incoming carry |
| Status | Complete and tested |

## 7. Eight-Bit Adder

| Property | Specification |
|---|---|
| Circuit | Adder8 |
| Operand A | 8 bits |
| Operand B | 8 bits |
| Initial carry | 0 |
| Result | 8 bits |
| Final carry | 1 bit |
| Design | Ripple-carry adder |
| Status | Complete and tested |

The circuit uses eight FullAdder instances connected in sequence.

The carry output of each stage feeds the carry input of the next stage.

---

# PART III — ALU SPECIFICATIONS

## 8. Arithmetic Logic Unit

| Property | Specification |
|---|---|
| Circuit | ALU |
| Input A | 8 bits |
| Input B | 8 bits |
| Operation selector | 3 bits |
| Result | 8 bits |
| Carry output | 1 bit |
| Internal arithmetic circuit | Adder8 |
| Selection circuit | 8-to-1 multiplexer |
| Status | Complete and tested |

## 9. ALU Operation Table

| OP | Operation | Description |
|---|---|---|
| 000 | ADD | A + B |
| 001 | AND | Bitwise AND |
| 010 | OR | Bitwise OR |
| 011 | XOR | Bitwise XOR |
| 100 | NOT | NOT operation |
| 101 | Reserved | Future expansion |
| 110 | Reserved | Future expansion |
| 111 | Reserved | Future expansion |

The five implemented operations have passed functional tests.

Subtraction and shift operations are reserved for future upgrades.

## 10. ALU Output

| Signal | Width | Description |
|---|---:|---|
| RESULT | 8 bits | Operation result |
| CARRY | 1 bit | Carry output from the arithmetic circuit |

The carry output's final behaviour for each operation will be specified during CPU integration.

---

# PART IV — REGISTER SPECIFICATIONS

## 11. Register8

| Property | Specification |
|---|---|
| Circuit | Register8 |
| Data width | 8 bits |
| Input | D |
| Write enable | WE |
| Clock | CLK |
| Output | Q |
| Trigger | Rising edge |
| Status | Complete and tested |

The register stores an 8-bit value when enabled and holds its previous value when write enable is disabled.

## 12. RegisterBank

| Property | Specification |
|---|---|
| Circuit | RegisterBank |
| Register count | 4 |
| Width per register | 8 bits |
| Total storage | 32 bits |
| Shared input | DATA_IN |
| Write control | WE |
| Register selection | REG_SEL |
| Clock | CLK |
| Selection circuit | 2-to-4 decoder |
| Status | Complete and tested |

## 13. RegisterBank Interface

| Signal | Direction | Width |
|---|---|---:|
| DATA_IN | Input | 8 bits |
| WE | Input | 1 bit |
| CLK | Input | 1 bit |
| REG_SEL | Input | 2 bits |
| R0_OUT | Output | 8 bits |
| R1_OUT | Output | 8 bits |
| R2_OUT | Output | 8 bits |
| R3_OUT | Output | 8 bits |

## 14. Register Selection

| REG_SEL | Selected register |
|---|---|
| 00 | R0 |
| 01 | R1 |
| 10 | R2 |
| 11 | R3 |

Only the selected register is enabled for writing.

---

# PART V — MEMORY SPECIFICATIONS

## 15. RAM8

| Property | Specification |
|---|---|
| Circuit | RAM8 |
| Address width | 8 bits |
| Data width | 8 bits |
| Number of addresses | 256 |
| Total capacity | 256 bytes |
| Trigger | Rising edge |
| Asynchronous read | Disabled |
| Status | Complete and tested |

## 16. RAM8 Interface

| Signal | Direction | Width |
|---|---|---:|
| ADDRESS | Input | 8 bits |
| DATA_IN | Input | 8 bits |
| DATA_OUT | Output | 8 bits |
| WRITE_EN | Input | 1 bit |
| READ_EN | Input | 1 bit |
| CLK | Input | 1 bit |

## 17. RAM Address Range

| Address | Description |
|---|---|
| 0 | First memory location |
| 1 | Second memory location |
| ... | ... |
| 255 | Last memory location |

The current RAM provides 256 independently addressable byte locations.

## 18. Future Memory Components

| Component | Status |
|---|---|
| Program ROM | Planned |
| Additional RAM | Planned |
| Memory map | Pending design |
| Peripheral mapping | Planned |
| Storage interface | Planned |

---

# PART VI — PROGRAM CONTROL SPECIFICATIONS

## 19. ProgramCounter

| Property | Specification |
|---|---|
| Circuit | ProgramCounter |
| Output width | 8 bits |
| Register type | Memory → Register |
| Clock | Rising edge |
| Enable | ENABLE |
| Reset | RESET |
| Increment circuit | Adder8 |
| Increment value | 1 |
| Status | Complete and tested |

## 20. ProgramCounter Interface

| Signal | Direction | Width |
|---|---|---:|
| CLK | Input | 1 bit |
| RESET | Input | 1 bit |
| ENABLE | Input | 1 bit |
| PC_OUT | Output | 8 bits |

The current ProgramCounter increments by one when enabled and holds its value when disabled.

The 8-bit output wraps around after the maximum representable value.

## 21. InstructionRegister

| Property | Specification |
|---|---|
| Circuit | InstructionRegister |
| Data width | 8 bits |
| Input | DATA_IN |
| Load control | LOAD |
| Clock | CLK |
| Output | IR_OUT |
| Trigger | Rising edge |
| Status | Complete and tested |

## 22. InstructionRegister Interface

| Signal | Direction | Width |
|---|---|---:|
| DATA_IN | Input | 8 bits |
| LOAD | Input | 1 bit |
| CLK | Input | 1 bit |
| IR_OUT | Output | 8 bits |

---

# PART VII — BUS SPECIFICATIONS

## 23. DataBus

| Property | Specification |
|---|---|
| Circuit | DataBus |
| Multiplexer | 4-to-1 |
| Data width | 8 bits |
| Input channels | 4 |
| Selection width | 2 bits |
| Output width | 8 bits |
| Status | Complete and tested |

## 24. DataBus Interface

| Signal | Direction | Width |
|---|---|---:|
| DATA0 | Input | 8 bits |
| DATA1 | Input | 8 bits |
| DATA2 | Input | 8 bits |
| DATA3 | Input | 8 bits |
| SEL | Input | 2 bits |
| BUS_OUT | Output | 8 bits |

## 25. DataBus Selection Table

| SEL | Output source |
|---|---|
| 00 | DATA0 |
| 01 | DATA1 |
| 10 | DATA2 |
| 11 | DATA3 |

This circuit currently performs input selection. It is not yet the complete shared system bus.

---

# PART VIII — INSTRUCTION AND CONTROL SPECIFICATIONS

## 26. InstructionDecoder

| Property | Specification |
|---|---|
| Circuit | InstructionDecoder |
| Intended input | Instruction data |
| Intended function | Decode instruction fields |
| Outputs | To be defined |
| Implementation | Pending |
| Status | Circuit created |

The instruction format and output signals will be finalized during implementation.

## 27. Control Unit

| Property | Specification |
|---|---|
| Circuit | Control Unit |
| Main function | Coordinate CPU operations |
| Instruction sequencing | Planned |
| Register control | Planned |
| ALU control | Planned |
| Memory control | Planned |
| Status | Not implemented |

## 28. Proposed Control Signals

The following signals are candidates for the final control architecture.

| Signal | Intended purpose |
|---|---|
| PC_ENABLE | Enable Program Counter |
| PC_LOAD | Load a new Program Counter value |
| IR_LOAD | Load Instruction Register |
| REG_WRITE | Enable register writing |
| ALU_OP | Select ALU operation |
| MEM_READ | Enable memory reading |
| MEM_WRITE | Enable memory writing |
| HALT | Stop instruction execution |

These are proposed signal names and functions, not yet implemented CPU connections.

---

# PART IX — CLOCK AND RESET SPECIFICATIONS

## 29. Clock

The clock coordinates sequential circuit operation.

Current sequential components use rising-edge triggering where configured.

## 30. Reset

Reset establishes a known initial state for supported components.

The final system-wide reset behaviour remains to be designed.

## 31. Timing

The following timing specifications remain to be established:

- CPU clock frequency.
- Instruction execution cycles.
- Memory access timing.
- Control signal duration.
- Peripheral timing.
- Reset sequencing.

---

# PART X — FUTURE PERIPHERAL SPECIFICATIONS

## 32. Keyboard

**Status:** Planned.

Potential features:

- Key detection.
- Input buffering.
- Key-state reporting.
- CPU-readable input data.

## 33. Display and Graphics

**Status:** Planned.

Potential features:

- Text display.
- Pixel graphics.
- Screen memory.
- Colour output.
- Sprite support.

## 34. Sound

**Status:** Planned.

Potential features:

- Tone generation.
- Multiple channels.
- Sound effects.
- Programmable sound control.

## 35. Storage

**Status:** Planned.

Potential features:

- Program storage.
- Data storage.
- Program loading.
- Persistent file access.

---

# PART XI — SOFTWARE SPECIFICATIONS

## 36. Instruction Set

The final instruction set is pending development of the InstructionDecoder and Control Unit.

Proposed instruction categories include:

- Data transfer.
- Arithmetic.
- Logical operations.
- Program control.
- Input/output.
- Processor control.

## 37. Programming Tools

Planned tools include:

- Assembler.
- Machine-code representation.
- Program loader.
- Debugger.
- Development utilities.

## 38. System Software

The long-term software environment may include:

- System monitor.
- Operating environment.
- Applications.
- Games.
- Programming utilities.

---

# PART XII — VERIFICATION AND CHANGE CONTROL

## 39. Hardware Verification

A component may be marked complete only after its intended behaviour has been tested.

Verification records should include:

- Test inputs.
- Expected outputs.
- Actual outputs.
- Pass or fail result.
- Relevant design notes.

## 40. Specification Changes

Specifications must be updated whenever a verified component changes.

Planned features must remain clearly distinguished from implemented features.

Changes should be committed to GitHub with descriptive commit messages.

## 41. Current Specification Status

| Subsystem | Current status |
|---|---|
| Logic gates | Implemented and tested |
| Adders | Implemented and tested |
| ALU | Implemented and tested |
| Registers | Implemented and tested |
| RAM | Implemented and tested |
| Program Counter | Implemented and tested |
| Instruction Register | Implemented and tested |
| DataBus selector | Implemented and tested |
| Instruction Decoder | Created; implementation pending |
| Control Unit | Planned |
| CPU integration | Planned |
| Graphics | Planned |
| Sound | Planned |
| Keyboard | Planned |
| Software environment | Planned |

---

# DOCUMENT MAINTENANCE

This document is the technical specification reference for X8.

It will be updated as hardware components are designed, implemented, tested, and integrated.

**Document:** X8 Hardware and System Specifications  
**Version:** 0.1
**Project:** X8 — Custom 8-Bit Home Computer  
**Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

**© X8 Project — Technical Documentation**