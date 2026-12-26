# X8 — LOGISIM EVOLUTION DEVELOPMENT GUIDE

**Project:** X8 — Custom 8-Bit Home Computer  
**Document:** Logisim Evolution User and Development Manual  
**Version:** 1.0  
**Software:** Logisim Evolution 5.1.0  
**Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

---

# PART I — INTRODUCTION

## 1. Purpose

This manual explains how Logisim Evolution is used to design, simulate, test and maintain the X8 computer.

It serves as a practical reference for building digital circuits, creating reusable components, connecting subsystems and developing the complete eight-bit computer.

The guide will evolve alongside the X8 project.

## 2. What Is Logisim Evolution?

Logisim Evolution is a digital logic design and simulation application.

It allows users to:
- Design digital circuits.
- Connect logic gates.
- Build arithmetic circuits.
- Create registers and memory.
- Simulate clock signals.
- Test digital components.
- Organize circuits into reusable subcircuits.
- Develop complete digital computer architectures.

X8 is being developed entirely as a digital simulation project in Logisim Evolution.

No physical breadboard or hardware is required.

## 3. X8 Development Environment

| Item | Configuration |
|---|---|
| Project | X8 |
| Software | Logisim Evolution |
| Software version | 5.1.0 |
| Main circuit file | `logisim/X8.circ` |
| Operating environment | Windows |
| Repository | X-8 |
| Version control | Git and GitHub |

---

# PART II — INSTALLATION AND SETUP

## 4. Installing Logisim Evolution

The X8 development environment uses Logisim Evolution 5.1.0.

General installation procedure:

1. Visit the official Logisim Evolution GitHub releases page.
2. Select the appropriate Windows installer.
3. Download the installer.
4. Run the installer.
5. Follow the installation instructions.
6. Launch Logisim Evolution.
7. Verify that the application opens successfully.

Official project:

https://github.com/logisim-evolution/logisim-evolution

## 5. Creating the X8 Project

The X8 project is maintained in the existing GitHub repository named `X-8`.

The primary Logisim project file is:

`logisim/X8.circ`

Recommended project organization:

```text
X-8/
├── README.md
├── docs/
├── logisim/
│   └── X8.circ
├── microcode/
├── emulator/
└── software/
```

The Logisim circuit file contains the hardware design.

The documentation directory contains explanations, specifications, testing records and development manuals.

---

# PART III — UNDERSTANDING THE INTERFACE

## 6. Main Interface Areas

The Logisim Evolution interface contains several important areas.

| Area | Purpose |
|---|---|
| Menu Bar | Access application commands and settings. |
| Toolbar | Provides commonly used tools. |
| Project Explorer | Displays circuits and project organization. |
| Component Library | Contains gates, wires, memory and other components. |
| Circuit Canvas | Main workspace for designing circuits. |
| Attributes Panel | Displays settings for selected components. |
| Simulation Controls | Controls simulation and clock operation. |

## 7. Project Explorer

The Project Explorer displays the circuits contained in the project.

Each circuit can be opened independently.

Examples from X8:

- ALU
- Adder8
- Register8
- RegisterBank
- RAM8
- ProgramCounter
- InstructionRegister
- DataBus
- InstructionDecoder

## 8. Circuit Canvas

The circuit canvas is the workspace where components are placed and connected.

Common operations include:

- Selecting components.
- Moving components.
- Connecting wires.
- Adding inputs and outputs.
- Editing component properties.
- Testing circuit behaviour.

## 9. Component Library

The component library contains the building blocks used in digital circuit design.

Important categories include:

| Category | Examples |
|---|---|
| Wiring | Pin, Tunnel, Splitter, Constant |
| Gates | AND, OR, NOT, XOR |
| Plexers | Multiplexer, Demultiplexer, Decoder |
| Arithmetic | Adder, Subtractor, Comparator |
| Memory | Register, RAM, ROM |
| Input/Output | Button, LED, Seven-Segment Display |
| Base | Clock and other basic components |

Component names and available settings may vary slightly between versions.

---

# PART IV — DIGITAL CIRCUIT FUNDAMENTALS

## 10. Binary Signals

Digital circuits use binary values:

- 0 represents a low logic level.
- 1 represents a high logic level.

An individual binary value is called a bit.

Eight bits form one byte.

X8 is an eight-bit computer, so its principal data paths are designed around eight-bit values.

## 11. Logic Gates

Logic gates are the fundamental building blocks of digital circuits.

X8 includes the following basic gates:

### AND

The output becomes 1 only when all inputs are 1.

### OR

The output becomes 1 when at least one input is 1.

### NOT

The output is the inverse of the input.

### XOR

The output becomes 1 when the two inputs are different.

## 12. Truth Tables

Truth tables describe the output of a logic circuit for every possible input combination.

They are useful for:
- Designing circuits.
- Checking logical behaviour.
- Finding incorrect connections.
- Verifying components.

Every X8 logic gate should be tested against its expected truth table.

---

# PART V — BUILDING CIRCUITS

## 13. Creating a New Circuit

General procedure:

1. Open the X8 Logisim project.
2. Create a new circuit using the Project menu.
3. Give the circuit a meaningful name.
4. Select the required components.
5. Place the components on the canvas.
6. Add input and output pins.
7. Connect the circuit.
8. Test its behaviour.
9. Save the project.

## 14. Input and Output Pins

Pins provide the external interface of a circuit.

An input pin supplies a value to the circuit.

An output pin exposes the result produced by the circuit.

Important attributes include:
- Pin name.
- Input or output direction.
- Data bit width.
- Other pin-specific properties.

X8 uses descriptive names such as:

- A
- B
- CLK
- RESET
- ENABLE
- DATA_IN
- DATA_OUT
- RESULT

## 15. Wiring

Wires connect component inputs and outputs.

Important wiring practices:

- Connect signals to the correct component pins.
- Avoid accidental disconnections.
- Check wire junctions.
- Verify bit widths.
- Use clear layouts.
- Keep circuits readable.

## 16. Multi-Bit Connections

A multi-bit signal carries multiple binary values together.

For example:

- 1-bit signal: one binary value.
- 8-bit signal: eight binary values.
- 16-bit signal: sixteen binary values.

X8 primarily uses eight-bit data signals.

## 17. Splitters

Splitters separate a multi-bit signal into smaller signals or combine smaller signals into a larger signal.

They are useful for:

- Separating eight-bit data into individual bits.
- Connecting individual adder stages.
- Combining result bits.
- Connecting data buses.

Important attributes include:
- Bit width.
- Fan-out.
- Bit mapping.
- Facing direction.

Always verify bit ordering when configuring a splitter.

---

# PART VI — IMPORTANT DIGITAL COMPONENTS

## 18. Multiplexers

A multiplexer selects one input from several available inputs.

The selected input is determined by the selection signal.

X8 uses multiplexers in:
- ALU result selection.
- DataBus selection.
- Future processor data routing.

## 19. Decoders

A decoder converts encoded input values into individual output signals.

For example, a two-bit selection input can identify one of four outputs.

X8 uses a decoder in the RegisterBank to select which register receives a write enable signal.

## 20. Adders

Adders perform binary addition.

X8 contains:
- HalfAdder.
- FullAdder.
- Adder8.

The Adder8 uses eight FullAdder circuits connected in a ripple-carry configuration.

## 21. Registers

Registers store binary information.

X8 contains:
- Register8.
- RegisterBank.
- ProgramCounter.
- InstructionRegister.

Sequential circuits such as registers depend on clock signals and control inputs.

## 22. Memory

Memory stores data and instructions.

X8 currently includes RAM8.

Its configuration is:

| Property | Value |
|---|---|
| Address width | 8 bits |
| Data width | 8 bits |
| Number of locations | 256 |
| Total capacity | 256 bytes |

ROM and further memory subsystems are planned.

---

# PART VII — CLOCK AND SEQUENTIAL CIRCUITS

## 23. Clock Signals

A clock provides timing for sequential digital circuits.

X8 uses clock-controlled components such as registers and RAM.

Important concepts:
- Rising edge.
- Falling edge.
- Clock frequency.
- Clock cycle.
- Synchronization.

## 24. Rising-Edge Operation

A rising edge occurs when a clock changes from 0 to 1.

X8 register and memory configurations use rising-edge triggering where specified.

## 25. Testing Sequential Circuits

When testing a sequential circuit:

1. Set the required data input.
2. Set the control signals.
3. Apply the required clock transition.
4. Observe the output.
5. Change inputs without enabling storage.
6. Verify that stored data remains unchanged.

Always check both loading and holding behaviour.

---

# PART VIII — SIMULATION AND TESTING

## 26. Simulation

Simulation allows a circuit to be tested without physical hardware.

The user can change input values and observe outputs.

This makes it possible to verify X8 components before integration.

## 27. Manual Testing

Manual testing involves changing inputs and checking the resulting outputs.

For example, an AND gate can be tested using all four combinations of its two inputs.

## 28. Sequential Testing

Sequential testing verifies behaviour over multiple clock transitions.

Examples include:
- Register loading.
- Register holding.
- Program counter increment.
- RAM writing and reading.
- Instruction register updates.

## 29. Testing Standards

Every X8 circuit should be tested before being marked complete.

Testing records are maintained in:

`docs/testing.md`

Possible statuses:

| Status | Meaning |
|---|---|
| PASS | Test succeeded. |
| FAIL | Test failed. |
| PENDING | Test has not been performed. |
| BLOCKED | A dependency prevents testing. |

---

# PART IX — SUBCIRCUITS AND INTEGRATION

## 30. Subcircuits

A subcircuit is a reusable circuit inside a larger Logisim project.

X8 uses subcircuits to organize its architecture.

For example:

- FullAdder is reused in Adder8.
- Adder8 is used by the ALU.
- Register8 is used in RegisterBank.
- Smaller components will eventually be integrated into the CPU.

## 31. Circuit Integration

Integration means connecting independently tested components into larger systems.

The X8 development sequence includes:

1. Logic gates.
2. Arithmetic circuits.
3. ALU.
4. Registers.
5. Memory.
6. Processor control.
7. CPU integration.
8. Complete computer integration.

Every integration stage requires additional testing.

## 32. Circuit Naming

Use clear and consistent circuit names.

Examples:

- AND
- OR
- NOT
- XOR
- HalfAdder
- FullAdder
- Adder8
- ALU
- Register8
- RegisterBank
- RAM8
- ProgramCounter
- InstructionRegister
- DataBus
- InstructionDecoder

Avoid unnecessary duplicate circuits.

---

# PART X — DEBUGGING AND TROUBLESHOOTING

## 33. Common Problems

| Problem | Possible cause |
|---|---|
| Output is incorrect | Incorrect logic or wiring. |
| Red or error-coloured wire | Bit-width mismatch or incompatible connections. |
| Register does not update | Clock or write-enable problem. |
| RAM does not store data | Incorrect address, write enable or clock connection. |
| Multiplexer selects the wrong input | Incorrect selection-bit configuration. |
| Splitter output is incorrect | Incorrect bit mapping. |
| Circuit cannot be found | Incorrect project organization or circuit name. |
| Component behaves unexpectedly | Incorrect component attributes. |

## 34. Debugging Procedure

When a circuit does not work:

1. Stop and inspect the circuit.
2. Check all input pins.
3. Check component attributes.
4. Inspect every important wire.
5. Verify bit widths.
6. Test smaller sections independently.
7. Correct the identified problem.
8. Repeat the original tests.
9. Record the result.

Do not replace a working circuit without understanding the problem.

---

# PART XI — GITHUB AND VERSION CONTROL

## 35. Why GitHub Is Used

GitHub maintains the development history of X8.

It provides:
- Version history.
- Backup of project files.
- Documentation storage.
- Development milestone tracking.
- A place to publish the finished project.

## 36. Development Commit Workflow

X8 follows this workflow:

1. Build the circuit.
2. Test the circuit.
3. Save the Logisim project.
4. Commit the completed circuit.
5. Update relevant documentation.
6. Commit the documentation.

## 37. Commit Messages

Use descriptive commit summaries.

Examples:

`Day 7: Complete and test ProgramCounter`

`Day 8: Build and test InstructionRegister`

`Docs: Update X8 architecture documentation`

A commit description should explain what changed and why.

---

# PART XII — X8 DEVELOPMENT STATUS

## 38. Completed and Tested Components

| Component | Status |
|---|---|
| AND | Complete |
| OR | Complete |
| NOT | Complete |
| XOR | Complete |
| HalfAdder | Complete |
| FullAdder | Complete |
| Adder8 | Complete |
| ALU | Complete |
| Register8 | Complete |
| RegisterBank | Complete |
| RAM8 | Complete |
| ProgramCounter | Complete |
| InstructionRegister | Complete |
| DataBus | Complete |

## 39. Development in Progress

| Component | Status |
|---|---|
| InstructionDecoder | Circuit created; implementation pending |
| Control Unit | Planned |
| ROM | Planned |
| System Bus | Planned |
| CPU Integration | Planned |
| Complete Computer | Planned |

These statuses must be updated as actual development progresses.

---

# PART XIII — FUTURE EXPANSION

## 40. Future Development Areas

The Logisim development guide will eventually expand to cover:

- CPU integration.
- Instruction execution.
- ROM and memory systems.
- Shared system bus.
- Keyboard input.
- Display controllers.
- Graphics hardware.
- Sound generation.
- Storage controllers.
- Computer boot process.
- Software development.
- Operating environment.
- Games and applications.

These are planned development areas, not currently implemented capabilities.

## 41. Document Maintenance

This guide is a living technical manual.

It should be updated when:

- Logisim workflows change.
- New components are introduced.
- New design techniques are used.
- New simulation or testing procedures are adopted.
- X8 architecture changes.
- New subsystems are integrated.

All instructions must reflect actual X8 development practices.

---

**Document:** X8 Logisim Evolution Development Guide  
**Version:** 1.0  
**Project:** X8 — Custom 8-Bit Home Computer  
**Document Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

© X8 Project — Technical Documentation