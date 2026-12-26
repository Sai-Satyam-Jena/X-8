# X8 — CUSTOM 8-BIT HOME COMPUTER

## System Architecture, Hardware Specification and Engineering Documentation

**Project:** X8
**Document:** System Architecture and Technical Specification
**Version:** 1.0
**Status:** Living Technical Document
**Architecture Direction:** Custom 8-bit Von Neumann Computer
**Development Platform:** Logisim Evolution 5.1.0
**Repository:** X-8

---

# DOCUMENT CONTROL

| Field                     | Description                                            |
| ------------------------- | ------------------------------------------------------ |
| Project name              | X8                                                     |
| Project type              | Custom 8-bit home computer                             |
| Architecture              | Von Neumann (planned system architecture)              |
| Data width                | 8 bits                                                 |
| Address width             | 8 bits in the current RAM design                       |
| Development environment   | Logisim Evolution                                      |
| Primary language          | Digital logic design                                   |
| Hardware implementation   | Digital simulation                                     |
| Repository                | X-8                                                    |
| Documentation status      | Continuously maintained                                |
| Current development stage | Individual CPU building blocks and early control logic |

## Document Purpose

This document describes the architecture, design principles, hardware components, interfaces, operational behaviour, development status, and long-term direction of the X8 computer.

It serves as the main technical reference for the project.

It will be updated whenever a component is designed, tested, integrated, modified, or replaced.

The document distinguishes between:

- Implemented and tested components.
- Components created but not yet implemented.
- Components currently under development.
- Planned architectural features.
- Future upgrades.

---

# PART I — PROJECT OVERVIEW

## 1. Introduction

X8 is a custom-designed 8-bit home computer being developed entirely in Logisim Evolution.

The objective is to build a complete computer from individual digital logic circuits, gradually combining them into a functioning processor and computer system.

The project begins with fundamental logic gates and progresses toward a complete computer capable of executing programs.

The long-term vision includes graphics, sound, keyboard input, storage, programming tools, an operating environment, applications, and games.

## 2. Project Vision

X8 aims to become a fully functional custom 8-bit home computer with its own hardware architecture and software ecosystem.

The project will develop as one continuous computer system, with capabilities added and improved over time.

The intended system will eventually include:

- A custom 8-bit CPU.
- An arithmetic and logic unit.
- General-purpose registers.
- Program control and instruction decoding.
- RAM and ROM.
- A shared system bus.
- Input and output controllers.
- Graphics and display hardware.
- Sound generation hardware.
- Keyboard input.
- Storage facilities.
- Firmware and system software.
- An assembler and programming tools.
- An operating environment.
- Games and applications.

These are long-term objectives, not claims about currently completed hardware.

## 3. Core Design Principles

X8 will follow these engineering principles:

1. Build individual components before integrating them.
2. Test every important circuit independently.
3. Use clear signal names and consistent bus widths.
4. Keep circuits modular and reusable.
5. Document design decisions and limitations.
6. Avoid changing working circuits without a reason.
7. Use version control for development milestones.
8. Expand the architecture without unnecessarily replacing existing working components.
9. Design software and hardware to work together.
10. Verify the complete system through repeatable tests.

## 4. Development Philosophy

The development process follows:

**Design → Build → Test → Commit → Document → Integrate**

Every component should have a clear purpose, defined inputs and outputs, and a testing procedure.

A circuit should not be marked complete merely because it has been created. It must also pass its intended tests.

## 5. Project Goals

### Primary goals

- Build a working custom 8-bit processor.
- Develop a usable instruction set.
- Implement memory and control logic.
- Execute programs through the processor.
- Integrate the CPU with the computer's memory and peripherals.
- Create a complete digital computer in Logisim Evolution.

### Extended goals

- Develop a graphics system.
- Develop a sound system.
- Add keyboard and controller input.
- Implement storage and program loading.
- Create firmware and programming tools.
- Develop an operating environment.
- Build applications and games.

---

# PART II — SYSTEM ARCHITECTURE

## 6. Overall Computer Architecture

The planned X8 system will contain several interconnected subsystems.

| Subsystem            | Main responsibility                        |
| -------------------- | ------------------------------------------ |
| CPU                  | Executes instructions                      |
| ALU                  | Performs arithmetic and logical operations |
| Register system      | Stores temporary data                      |
| Control Unit         | Coordinates processor operations           |
| Instruction Decoder  | Interprets instructions                    |
| Program Counter      | Tracks instruction addresses               |
| Instruction Register | Holds the current instruction              |
| RAM                  | Stores working data and programs           |
| ROM                  | Stores firmware and startup code           |
| System Bus           | Transfers data between components          |
| Input/Output         | Connects external devices                  |
| Graphics             | Produces visual output                     |
| Sound                | Generates audio                            |
| Storage              | Stores programs and data                   |

## 7. High-Level Architecture Diagram

```text
                 X8 COMPUTER SYSTEM
                         |
          +--------------+--------------+
          |                             |
       PROCESSOR                     MEMORY
          |                             |
   +------+-------+                +----+----+
   |              |                |         |
  ALU         CONTROL UNIT         RAM       ROM
   |              |
   |        +-----+------+
   |        |            |
Registers  Decoder    Program
   |        |          Counter
   +--------+------------+
              |
         SYSTEM BUS
              |
      +-------+--------+
      |       |        |
    INPUT   GRAPHICS  SOUND
      |       |        |
   Keyboard Display   Audio
              |
          STORAGE
```

This is a conceptual architecture. The final wiring, bus structure, memory map, and control signals will be defined during integration.

## 8. Architecture Type

The planned computer architecture is Von Neumann.

This means program instructions and data will share a common memory address space.

The processor will fetch instructions from memory, decode them, execute the required operation, and continue to the next instruction.

The final memory organisation and address allocation remain subject to implementation and testing.

## 9. Data Width

The primary processor data width is 8 bits.

An 8-bit data path can represent:

- Unsigned values from 0 to 255.
- Two's-complement signed values from -128 to 127.
- Eight individual binary flags or bits.

## 10. Address Width

The current RAM circuit uses an 8-bit address input.

This provides:

[
2^8 = 256
]

addressable locations.

The current RAM therefore has a capacity of 256 bytes.

The final system may use additional memory banks or an expanded addressing design if required.

## 11. System Components and Interfaces

Every component must have documented:

- Component name.
- Purpose.
- Input signals.
- Output signals.
- Signal widths.
- Clock requirements.
- Reset behaviour.
- Enable conditions.
- Test cases.
- Integration dependencies.

---

# PART III — PROCESSOR ARCHITECTURE

## 12. CPU Overview

The CPU is the central processing unit of X8.

Its responsibility will be to execute machine instructions and coordinate data movement between registers, memory, the ALU, and peripherals.

The CPU will be assembled from separately designed and tested circuits.

## 13. CPU Datapath

The planned datapath will contain:

- General-purpose registers.
- Arithmetic and Logic Unit.
- Program Counter.
- Instruction Register.
- Data paths.
- Internal register selection.
- Memory interfaces.
- Result-routing logic.

The datapath will provide the connections required to move and process data.

## 14. Arithmetic and Logic Unit

The ALU performs arithmetic and logical operations.

Current ALU inputs:

| Signal |  Width | Description         |
| ------ | -----: | ------------------- |
| A      | 8 bits | First operand       |
| B      | 8 bits | Second operand      |
| OP     | 3 bits | Operation selection |

Current ALU outputs:

| Signal |  Width | Description           |
| ------ | -----: | --------------------- |
| RESULT | 8 bits | Operation result      |
| CARRY  |  1 bit | Addition carry output |

### Current operation table

| OP  | Operation | Status                 |
| --- | --------- | ---------------------- |
| 000 | Addition  | Implemented and tested |
| 001 | AND       | Implemented and tested |
| 010 | OR        | Implemented and tested |
| 011 | XOR       | Implemented and tested |
| 100 | NOT       | Implemented and tested |
| 101 | Reserved  | Future                 |
| 110 | Reserved  | Future                 |
| 111 | Reserved  | Future                 |

Subtraction and shift operations are reserved for future upgrades.

The current working ALU must remain unchanged unless a planned upgrade specifically requires modification.

## 15. Register Architecture

Registers provide fast temporary storage inside the processor.

The current register circuits support storing and selecting 8-bit values.

The planned CPU will require registers for:

- General-purpose data.
- Temporary calculations.
- Memory addressing.
- Instruction handling.
- Processor state.
- Program execution.

The final register names, number, and roles will be determined during CPU integration.

## 16. Register8

Register8 stores one 8-bit value.

| Signal | Direction | Width |
| ------ | --------- | ----: |
| D      | Input     |     8 |
| WE     | Input     |     1 |
| CLK    | Input     |     1 |
| Q      | Output    |     8 |

The register stores input data when enabled at the configured clock edge.

When write enable is inactive, it retains its previous value.

**Status:** Implemented and tested.

## 17. RegisterBank

RegisterBank contains four 8-bit registers.

| Register | Description              |
| -------- | ------------------------ |
| R0       | General-purpose register |
| R1       | General-purpose register |
| R2       | General-purpose register |
| R3       | General-purpose register |

Current interface:

- DATA_IN
- REG_SEL
- WE
- CLK
- R0_OUT
- R1_OUT
- R2_OUT
- R3_OUT

A 2-to-4 decoder selects which register receives a write-enable signal.

**Status:** Implemented and tested.

## 18. Program Counter

The Program Counter tracks the address of the instruction being executed.

Current interface:

| Signal | Direction | Width |
| ------ | --------- | ----: |
| CLK    | Input     |     1 |
| RESET  | Input     |     1 |
| ENABLE | Input     |     1 |
| PC_OUT | Output    |     8 |

The current circuit increments the program counter by one when enabled and clocked.

Reset returns the counter to zero.

The final CPU may add branch and jump loading functionality.

**Status:** Implemented and tested for increment, hold, and reset.

## 19. Instruction Register

The Instruction Register holds the instruction currently being processed.

Current interface:

| Signal  | Direction | Width |
| ------- | --------- | ----: |
| DATA_IN | Input     |     8 |
| LOAD    | Input     |     1 |
| CLK     | Input     |     1 |
| IR_OUT  | Output    |     8 |

It stores an instruction when LOAD is active at the configured clock edge.

**Status:** Implemented and tested.

## 20. Instruction Decoder

The Instruction Decoder interprets the instruction stored in the Instruction Register.

It will identify the instruction operation and generate information needed by the Control Unit.

Planned responsibilities:

- Identify the opcode.
- Identify instruction categories.
- Extract register-selection fields.
- Identify immediate-value formats.
- Produce decoded control information.

The final instruction format and decoder outputs are not yet finalized.

**Status:** Circuit created; implementation pending.

## 21. Control Unit

The Control Unit will coordinate the processor.

It will generate control signals for:

- Register writes.
- ALU operation selection.
- Memory reads.
- Memory writes.
- Instruction loading.
- Program Counter updates.
- Data routing.
- Processor halt.
- Branch and jump operations.

The Control Unit may use a finite-state machine or another suitable control architecture.

Its implementation will be designed after the instruction format and datapath interfaces are defined.

**Status:** Planned.

## 22. Processor Flags

The processor will eventually need status flags for conditional operations.

Potential flags include:

| Flag | Meaning         |
| ---- | --------------- |
| C    | Carry           |
| Z    | Zero            |
| N    | Negative        |
| V    | Signed overflow |

The final flag definitions, update conditions, and storage mechanism remain to be designed.

## 23. CPU Clock

The clock controls the timing of sequential processor operations.

The final processor will need a consistent clocking strategy for:

- Register updates.
- Program Counter updates.
- Instruction loading.
- Memory operations.
- Control sequencing.

Clock frequency and timing constraints will be determined after the complete CPU is integrated.

## 24. CPU Reset

The reset mechanism will initialise the processor into a known state.

It should define the initial behaviour of:

- Program Counter.
- Processor registers where required.
- Control Unit.
- Instruction execution state.

The reset behaviour of individual circuits will be documented separately.

---

# PART IV — INSTRUCTION SET AND EXECUTION

## 25. Instruction Set Architecture

The Instruction Set Architecture (ISA) defines the machine instructions available to software.

The X8 instruction set will determine how programs communicate with the CPU.

It must define:

- Instruction names.
- Opcode values.
- Instruction lengths.
- Operand formats.
- Register fields.
- Addressing modes.
- Flag behaviour.
- Execution behaviour.
- Clock or cycle requirements.

The final ISA has not yet been implemented or frozen.

## 26. Proposed Instruction Categories

Potential instruction categories include:

| Category          | Purpose                                |
| ----------------- | -------------------------------------- |
| Data transfer     | Move data between registers and memory |
| Arithmetic        | Perform mathematical operations        |
| Logical           | Perform bitwise operations             |
| Memory access     | Load and store values                  |
| Branching         | Change program execution flow          |
| Comparison        | Compare values                         |
| Input             | Read peripheral data                   |
| Output            | Send data to peripherals               |
| Processor control | Halt or control execution              |

## 27. Proposed Instructions

Possible instruction names include:

| Instruction | Intended purpose                |
| ----------- | ------------------------------- |
| LOAD        | Load a value                    |
| STORE       | Store a value                   |
| MOV         | Move data                       |
| ADD         | Addition                        |
| SUB         | Subtraction, future ALU upgrade |
| AND         | Bitwise AND                     |
| OR          | Bitwise OR                      |
| XOR         | Bitwise XOR                     |
| NOT         | Bitwise NOT                     |
| JMP         | Unconditional jump              |
| JZ          | Jump if zero                    |
| JC          | Jump if carry                   |
| IN          | Read input                      |
| OUT         | Write output                    |
| HALT        | Stop execution                  |

These are proposed names, not finalized opcode assignments.

## 28. Instruction Formats

The instruction format defines how the processor interprets instruction bytes.

Potential formats include:

- Opcode only.
- Opcode with register field.
- Opcode with immediate value.
- Opcode with memory address.
- Opcode with multiple register fields.

The exact format will be designed around the available instruction width and addressing requirements.

## 29. Addressing Modes

Potential addressing modes:

1. Immediate addressing.
2. Register addressing.
3. Direct memory addressing.
4. Indirect addressing.
5. Relative addressing.

Only modes supported by the final ISA will be documented as implemented.

## 30. Instruction Execution Cycle

The planned instruction lifecycle consists of:

1. Fetch instruction address.
2. Read instruction from memory.
3. Load instruction into the Instruction Register.
4. Decode the instruction.
5. Generate control signals.
6. Fetch required operands.
7. Execute the operation.
8. Store the result.
9. Update flags where required.
10. Update the Program Counter.
11. Begin the next instruction.

The exact number of clock cycles will depend on the final implementation.

## 31. Branching and Jumping

Branching changes the normal sequential flow of execution.

The processor will eventually support:

- Unconditional jumps.
- Conditional jumps.
- Branches based on status flags.
- Subroutine support if included in the ISA.

## 32. Halt and Processor State

The processor should support a defined halted state.

The HALT instruction will stop normal instruction execution until the specified restart or reset condition occurs.

The exact behaviour remains to be implemented.

---

# PART V — MEMORY ARCHITECTURE

## 33. Memory Overview

Memory stores program instructions and data.

The X8 memory architecture will include working memory and non-volatile program storage.

## 34. RAM

RAM provides temporary read/write storage.

Current RAM configuration:

| Property          | Value       |
| ----------------- | ----------- |
| Circuit name      | RAM8        |
| Address width     | 8 bits      |
| Data width        | 8 bits      |
| Locations         | 256         |
| Total capacity    | 256 bytes   |
| Trigger           | Rising edge |
| Asynchronous read | Disabled    |

Current interface:

- ADDRESS
- DATA_IN
- DATA_OUT
- WRITE_EN
- READ_EN
- CLK

**Status:** Implemented and tested.

## 35. ROM

ROM is planned to store firmware and startup instructions.

Possible uses include:

- Boot code.
- System routines.
- Hardware initialisation.
- Basic system services.

ROM configuration, capacity, and memory interface are pending design.

## 36. Memory Addressing

The current RAM supports 256 address locations.

The final memory system must define how addresses are assigned to:

- Program storage.
- Working data.
- Stack space.
- Peripheral registers.
- Reserved system areas.

## 37. Proposed Memory Map

The following is a preliminary planning example, not an implemented memory map.

| Address range | Proposed use                      |
| ------------- | --------------------------------- |
| 0x00–0x7F     | Program and general memory        |
| 0x80–0xBF     | Working data                      |
| 0xC0–0xDF     | Reserved for future system use    |
| 0xE0–0xFF     | Potential I/O or system registers |

These ranges must be reviewed against the final RAM, ROM, and peripheral architecture before implementation.

## 38. Memory Controller

The planned Memory Controller will coordinate access to RAM and ROM.

Responsibilities may include:

- Address selection.
- Read control.
- Write control.
- Memory device selection.
- Peripheral address decoding.
- Access timing.

**Status:** Planned.

## 39. Stack Architecture

A stack may be required for:

- Temporary data.
- Return addresses.
- Subroutine calls.
- Interrupt handling.

The stack pointer, stack direction, and reserved memory region remain to be designed.

---

# PART VI — BUS ARCHITECTURE

## 40. Bus Overview

Buses provide communication paths between computer components.

The final system will need defined rules for transferring data, addresses, and control information.

## 41. Data Bus

The data bus will carry 8-bit values between the processor, memory, and peripherals.

Current DataBus circuit:

- Four 8-bit data inputs.
- One 2-bit selection input.
- One 8-bit output.
- A 4-to-1 multiplexer.

**Status:** Implemented and tested as a 4-to-1 data selector.

It is not yet the complete integrated system data bus.

## 42. Address Bus

The address bus will carry memory or peripheral addresses.

The current RAM interface uses an 8-bit address input.

The final address-bus design will depend on the memory map and any future expansion.

## 43. Control Bus

The control bus will carry signals such as:

- Clock.
- Reset.
- Read enable.
- Write enable.
- Register enable.
- Memory selection.
- Peripheral selection.
- Interrupt requests.

The complete control-bus structure remains planned.

## 44. Bus Arbitration

If multiple components can request access to a shared bus, the architecture must define which component controls it.

Possible future requirements include:

- CPU memory access.
- Graphics memory access.
- Peripheral access.
- Storage transfers.

A bus arbitration mechanism will be considered if the final design requires multiple bus masters.

---

# PART VII — INPUT AND OUTPUT

## 45. I/O Architecture

The I/O subsystem will allow the computer to communicate with external devices.

It will eventually connect the processor to keyboard, display, sound, and storage hardware.

## 46. Keyboard Input

The planned keyboard subsystem should support:

- Key detection.
- Key identification.
- Input buffering.
- CPU-readable input data.
- Key press and release handling.

The keyboard interface and encoding method remain to be designed.

## 47. Display Output

The display subsystem will provide visual output.

Potential features include:

- Text output.
- Character display.
- Pixel-based graphics.
- Colour support.
- Screen memory.
- Display timing.

The first implementation will be selected according to the capabilities and complexity of the overall computer.

## 48. Graphics Architecture

The future graphics subsystem may include:

- Display memory.
- Pixel generation.
- Character rendering.
- Colour control.
- Video timing.
- Graphics registers.
- CPU-to-graphics communication.

Advanced graphics features will be added incrementally after the core computer works.

## 49. Sound Architecture

The future sound subsystem may include:

- Tone generation.
- Multiple audio channels.
- Frequency control.
- Volume control.
- Sound registers.
- Audio output.

More advanced sound features may be added in later upgrades.

## 50. Storage Architecture

Storage will eventually allow programs and data to be retained and loaded.

Potential storage features include:

- Program files.
- Data files.
- Loading and saving.
- Storage management.
- Program transfer.

The final storage method will be chosen during peripheral development.

## 51. Peripheral Expansion

The architecture should allow additional peripherals without requiring a complete redesign of the CPU.

Potential future peripherals include:

- Game controllers.
- Timers.
- Serial communication.
- Additional input devices.
- Additional display devices.

---

# PART VIII — SYSTEM SOFTWARE

## 52. Firmware

Firmware will provide the lowest-level software required to initialise and operate the computer.

Potential responsibilities:

- Initial hardware setup.
- Startup routines.
- Basic device initialisation.
- Program loading.
- Basic system services.

## 53. Boot Process

The planned startup process is:

1. Reset the computer.
2. Initialise the processor.
3. Begin execution at the defined startup address.
4. Execute firmware.
5. Initialise required peripherals.
6. Load or select a program.
7. Transfer control to the program.

The exact boot sequence will be documented after ROM and Control Unit implementation.

## 54. Machine Code

Machine code is the binary instruction representation executed by the CPU.

The final ISA will define the exact binary encoding of each instruction.

## 55. Assembler

An assembler is planned to convert human-readable assembly instructions into X8 machine code.

Potential features:

- Mnemonic recognition.
- Opcode encoding.
- Label support.
- Address calculation.
- Error reporting.
- Binary output.

## 56. Programming Tools

The long-term software environment may include:

- Assembly editor.
- Assembler.
- Program loader.
- Debugging tools.
- Memory inspection.
- Register inspection.
- Program execution controls.

## 57. Operating Environment

An operating environment is a future goal.

It may provide:

- Program launching.
- Basic command interface.
- File management.
- Device access.
- System utilities.
- Application support.

Its complexity will depend on the final hardware capabilities.

## 58. Applications and Games

The long-term goal is to run programs created for X8.

Potential software includes:

- Text utilities.
- Simple editors.
- Mathematical programs.
- Demonstration programs.
- Graphics applications.
- Sound applications.
- Games.

---

# PART IX — TIMING AND SYSTEM OPERATION

## 59. Clocking Strategy

The final system must define how the CPU, RAM, and peripherals interact with the clock.

Documentation should include:

- Clock source.
- Clock edge.
- Component timing.
- Enable conditions.
- Reset timing.
- Read/write timing.

## 60. Timing Diagrams

Timing diagrams will be added as the design becomes sufficiently developed.

They should describe:

- Instruction fetch.
- Register writes.
- Memory reads.
- Memory writes.
- ALU operations.
- Bus transfers.
- Peripheral communication.

## 61. Control Signal Reference

A signal reference will be maintained for all important control signals.

| Signal    | Intended purpose             | Status                     |
| --------- | ---------------------------- | -------------------------- |
| CLK       | Sequential timing            | Used in completed circuits |
| RESET     | Initialise a circuit         | Used in ProgramCounter     |
| WE        | Register write enable        | Implemented                |
| LOAD      | Instruction register loading | Implemented                |
| READ_EN   | RAM read control             | Implemented                |
| WRITE_EN  | RAM write control            | Implemented                |
| ALU_OP    | Select ALU operation         | Current ALU uses OP        |
| PC_ENABLE | Enable Program Counter       | Implemented                |

Additional signals will be documented when designed.

---

# PART X — INTERRUPTS AND SYSTEM CONTROL

## 62. Interrupt Architecture

Interrupts may allow peripherals to request CPU attention.

Potential interrupt sources include:

- Keyboard input.
- Timers.
- Display events.
- External devices.

The interrupt mechanism, priority system, and interrupt service routines are future design topics.

## 63. Timer Architecture

A timer may be added for:

- Delays.
- Time measurement.
- Program scheduling.
- Periodic interrupts.
- Game timing.

Its register interface and clock source remain to be designed.

## 64. Error and Fault Handling

The final computer should define behaviour for invalid or unsupported operations.

Potential conditions include:

- Unknown opcode.
- Invalid memory access.
- Unsupported instruction.
- Invalid peripheral selection.
- Unexpected processor state.

The response to each condition will be defined during CPU and system integration.

---

# PART XI — DEVELOPMENT ENVIRONMENT

## 65. Logisim Evolution

Logisim Evolution is the primary environment for developing and testing X8.

All hardware is currently being designed as digital circuits.

The project does not require physical breadboards or electronic hardware for its current development approach.

## 66. Circuit Organisation

The project will use reusable subcircuits.

Examples include:

- Gate circuits.
- Adders.
- ALU.
- Registers.
- Memory.
- Processor control circuits.
- Peripheral circuits.

The main X8 circuit will eventually integrate these components.

## 67. GitHub Repository Structure

The existing X-8 repository will be maintained as the single project repository.

Planned organisation:

```text
X-8/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── specifications.md
│   ├── roadmap.md
│   ├── development-log.md
│   ├── testing.md
│   ├── glossary.md
│   │
│   ├── cpu/
│   ├── memory/
│   ├── buses/
│   ├── peripherals/
│   └── software/
│
├── logisim/
│   └── X8.circ
│
├── microcode/
│
├── emulator/
│
└── software/
```

Folders will be populated when the corresponding development work begins.

## 68. Version Control

GitHub will be used to preserve the development history.

Important rules:

- Commit working milestones.
- Use meaningful commit messages.
- Keep tested circuits in the repository.
- Avoid committing broken or unverified changes as completed features.
- Update documentation after tested milestones.

## 69. Documentation Organisation

The architecture document provides the overall technical reference.

Additional documents will be developed when needed:

| Document                 | Purpose                                |
| ------------------------ | -------------------------------------- |
| specifications.md        | System requirements and specifications |
| roadmap.md               | Planned development stages             |
| development-log.md       | Daily development history              |
| testing.md               | Test cases and results                 |
| glossary.md              | Technical terminology                  |
| CPU documentation        | Processor design details               |
| Memory documentation     | Memory and addressing details          |
| Peripheral documentation | Device interfaces                      |
| Software documentation   | ISA, assembler, and software           |

---

# PART XII — TESTING AND VERIFICATION

## 70. Testing Principles

Every circuit should be tested independently before integration.

Testing should verify:

- Correct input behaviour.
- Correct output behaviour.
- Expected clock behaviour.
- Enable and disable behaviour.
- Reset behaviour.
- Data retention.
- Boundary conditions.
- Interaction with other components.

## 71. Logic Testing

Individual logic gates must be checked against their truth tables.

## 72. Arithmetic Testing

Arithmetic circuits should be tested with:

- Zero values.
- Maximum values.
- Carry generation.
- Overflow cases.
- Different operand combinations.

## 73. Register Testing

Registers should be tested for:

- Data loading.
- Data retention.
- Write-enable behaviour.
- Clock-edge behaviour.
- Reset behaviour where supported.

## 74. Memory Testing

Memory tests should include:

- Writing values.
- Reading values.
- Different addresses.
- Independent storage locations.
- Data retention.
- Read/write enable behaviour.

## 75. Integration Testing

After individual components work, they must be tested together.

Integration tests will eventually cover:

- CPU-to-memory communication.
- Instruction fetch.
- Instruction decoding.
- ALU execution.
- Register updates.
- Branch operations.
- Program execution.
- Peripheral communication.

## 76. Verification Records

Each completed circuit should have a recorded result.

| Field           | Description             |
| --------------- | ----------------------- |
| Circuit         | Component being tested  |
| Test ID         | Unique test identifier  |
| Inputs          | Applied values          |
| Expected output | Correct result          |
| Actual output   | Observed result         |
| Result          | Pass or fail            |
| Notes           | Additional observations |

---

# PART XIII — CURRENT IMPLEMENTATION STATUS

## 77. Completed and Tested Components

The following circuits have been built and tested.

| No. | Circuit             | Description                           | Status   |
| --: | ------------------- | ------------------------------------- | -------- |
|   1 | AND                 | Logical AND gate                      | Complete |
|   2 | OR                  | Logical OR gate                       | Complete |
|   3 | NOT                 | Logical NOT gate                      | Complete |
|   4 | XOR                 | Logical XOR gate                      | Complete |
|   5 | HalfAdder           | One-bit half adder                    | Complete |
|   6 | FullAdder           | One-bit full adder                    | Complete |
|   7 | Adder8              | Eight-bit ripple-carry adder          | Complete |
|   8 | ALU                 | Five working operations               | Complete |
|   9 | Register8           | Eight-bit register                    | Complete |
|  10 | RegisterBank        | Four 8-bit registers                  | Complete |
|  11 | RAM8                | 256 × 8-bit RAM                       | Complete |
|  12 | ProgramCounter      | Eight-bit incrementing counter        | Complete |
|  13 | InstructionRegister | Eight-bit instruction register        | Complete |
|  14 | DataBus             | Four-input 8-bit multiplexer selector | Complete |

## 78. Circuits Created but Not Yet Implemented

| Circuit            | Current status  | Next work                     |
| ------------------ | --------------- | ----------------------------- |
| InstructionDecoder | Circuit created | Design and test decoder logic |

## 79. Planned Hardware Components

| Component             | Purpose                        | Status  |
| --------------------- | ------------------------------ | ------- |
| Control Unit          | Processor control              | Planned |
| ROM                   | Firmware storage               | Planned |
| Memory Controller     | Memory access coordination     | Planned |
| Integrated System Bus | System communication           | Planned |
| Stack Pointer         | Stack management               | Planned |
| Flags Register        | Processor status               | Planned |
| CPU                   | Complete processor integration | Planned |
| Main Computer         | Full system integration        | Planned |
| Graphics Controller   | Display output                 | Planned |
| Sound Controller      | Audio output                   | Planned |
| Keyboard Controller   | Keyboard input                 | Planned |
| Storage Controller    | Program and data storage       | Planned |

## 80. Current Integration Status

Individual hardware components have been tested independently.

The complete CPU has not yet been integrated.

The complete computer has not yet been integrated.

The current DataBus is a multiplexer-based selector, not yet a complete shared system bus.

The InstructionDecoder circuit exists, but its logic remains to be implemented.

These distinctions will be maintained in future updates.

---

# PART XIV — ROADMAP AND FUTURE DEVELOPMENT

## 81. Development Stages

The project will progress through the following broad stages.

| Stage    | Objective                                          |
| -------- | -------------------------------------------------- |
| Stage 1  | Logic gates and arithmetic circuits                |
| Stage 2  | ALU development                                    |
| Stage 3  | Register and memory circuits                       |
| Stage 4  | Processor control and instruction decoding         |
| Stage 5  | CPU datapath and integration                       |
| Stage 6  | Instruction execution and program testing          |
| Stage 7  | ROM, boot, and memory organisation                 |
| Stage 8  | Complete computer integration                      |
| Stage 9  | Input/output and display                           |
| Stage 10 | Programming tools and system software              |
| Stage 11 | Graphics, sound, storage, and expanded peripherals |
| Stage 12 | Operating environment, applications, and games     |
| Stage 13 | Further architectural upgrades                     |

These stages are a broad roadmap, not fixed deadlines.

## 82. Future CPU Upgrades

Possible upgrades include:

- Additional ALU operations.
- Improved register architecture.
- Expanded instruction set.
- More addressing modes.
- Interrupt support.
- Improved execution control.

## 83. Future Memory Upgrades

Possible upgrades include:

- Increased RAM capacity.
- Expanded address space.
- ROM support.
- Memory banking.
- Improved memory controller.
- Dedicated stack organisation.

## 84. Future Graphics Upgrades

Possible upgrades include:

- Text modes.
- Colour graphics.
- Higher resolutions.
- Sprite support.
- Dedicated graphics registers.
- Improved display memory organisation.

## 85. Future Sound Upgrades

Possible upgrades include:

- Multiple sound channels.
- Programmable tones.
- Volume control.
- Sound effects.
- Music playback.

## 86. Future Software Upgrades

Possible upgrades include:

- Improved assembler.
- Program editor.
- Debugger.
- Program loader.
- System utilities.
- Operating environment.
- Game and application library.

## 87. Future Expansion to 16 Bits

After X8 reaches its intended development milestones, the experience and architecture lessons may be used to develop a related 16-bit computer.

This will be a future project direction, not part of the current 8-bit hardware implementation.

---

# PART XV — ENGINEERING STANDARDS

## 88. Circuit Naming

Circuit names should be clear and descriptive.

Examples:

- ALU
- Register8
- RegisterBank
- RAM8
- ProgramCounter
- InstructionRegister
- InstructionDecoder
- ControlUnit

## 89. Signal Naming

Signals should use consistent names.

Examples:

- DATA_IN
- DATA_OUT
- ADDRESS
- CLK
- RESET
- ENABLE
- WRITE_EN
- READ_EN
- RESULT
- CARRY

## 90. Bus Width Standards

The default data width is 8 bits.

Signal widths must be explicitly documented.

Any exception must be intentional and explained.

## 91. Circuit Modularity

Each circuit should have a clearly defined responsibility.

Reusable circuits should be designed as independent subcircuits wherever practical.

## 92. Change Management

Changes to working circuits should be tested before being accepted.

When a circuit is modified:

1. Record the reason for the change.
2. Preserve the previous working version through Git.
3. Make the modification.
4. Run the relevant tests.
5. Update the documentation.
6. Commit the verified change.

## 93. Known Limitations

The current project is still under development.

Important limitations include:

- The CPU is not yet fully integrated.
- The instruction set is not finalized.
- The Control Unit is not implemented.
- ROM is not implemented.
- The complete system bus is not implemented.
- The memory map is provisional.
- Peripherals are not implemented.
- No complete program execution environment exists yet.

These limitations will be revised as the project progresses.

## 94. Completion Criteria

X8 will be considered a functioning computer when it can:

- Start from a defined reset state.
- Fetch instructions from memory.
- Decode instructions.
- Execute supported operations.
- Read and write memory.
- Control program flow.
- Run a test program correctly.
- Communicate with implemented peripherals.

Additional goals will define the expanded home-computer capabilities.

## 95. Long-Term Project Objective

The ultimate objective is to create a complete custom 8-bit home computer with its own processor architecture, memory system, peripherals, programming tools, system software, and applications.

X8 will be developed incrementally, with each feature designed, tested, documented, and integrated into the same continuing project.

---

# DOCUMENT MAINTENANCE

This document is a living technical reference.

It must be updated whenever a meaningful architectural decision or verified implementation milestone is reached.

### Update procedure

1. Build the component.
2. Test its behaviour.
3. Commit the working circuit to GitHub.
4. Update the relevant section of this document.
5. Update the implementation status.
6. Record important design decisions and limitations.
7. Continue to the next development task.

**Documentation rule:** Never mark a planned or partially implemented feature as complete until it has been built and tested.

---

**End of X8 System Architecture and Technical Specification**

---

**Document:** X8 System Architecture and Technical Specification  
**Version:** 1.0  
**Project:** X8 — Custom 8-Bit Home Computer  
**Document Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

**© X8 Project — Technical Documentation**
