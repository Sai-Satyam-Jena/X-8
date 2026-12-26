# X8 — DEVELOPMENT LOG

**Project:** X8 — Custom 8-Bit Home Computer  
**Document:** Development History and Engineering Progress  
**Version:** 1.0  
**Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

---

## 1. Purpose

This document records the complete development history of X8.

It tracks hardware construction, circuit testing, architectural decisions, software development, documentation updates, Git commits, problems and solutions.

Every significant development milestone should be recorded here.

## 2. Development Principles

X8 follows these principles:

- Build circuits in small, understandable stages.
- Test every component before integrating it.
- Preserve working circuits.
- Commit tested hardware milestones to GitHub.
- Update technical documentation after important changes.
- Keep implemented features separate from planned features.
- Develop X8 as one continuously evolving computer project.

## 3. Development Timeline

### Day 1 — Basic Logic Gates

**Completed components:**
- AND gate.

**Testing:**
- Verified the AND gate truth table.
- Confirmed correct output behaviour.

**Status:** Completed and tested.

### Day 2 — Additional Gates and Adder Foundations

**Completed components:**
- OR gate.
- NOT gate.
- XOR gate.
- HalfAdder.
- FullAdder.

**Testing:**
- Verified gate operations.
- Tested half-adder sum and carry.
- Tested full-adder inputs, sum and carry-out.

**Status:** Completed and tested.

### Day 3 — 8-Bit Adder

**Completed component:**
- Adder8.

**Implementation:**
- Eight FullAdder circuits connected in a ripple-carry arrangement.
- Eight-bit A and B inputs.
- Initial carry-in set to zero.
- Eight-bit SUM output.
- Final carry output.

**Testing:**
- Tested addition.
- Verified carry propagation and overflow.

**Status:** Completed and tested.

### Day 4 — Arithmetic Logic Unit

**Completed component:**
- ALU.

**Supported operations:**

| OP | Operation |
|---|---|
| 000 | ADD |
| 001 | AND |
| 010 | OR |
| 011 | XOR |
| 100 | NOT |

**Implementation:**
- Integrated Adder8.
- Added an 8-bit result multiplexer.
- Added a three-bit operation selector.
- Added carry output.

**Testing:**
- All five operations tested successfully.

**Deferred upgrades:**
- Subtraction.
- Left shift.
- Right shift.

These operations are reserved for future development.

**Status:** Completed and tested.

### Day 5 — Registers

**Completed components:**
- Register8.
- RegisterBank.

**Register8:**
- Eight-bit data storage.
- Write enable.
- Clock input.
- Eight-bit output.

**RegisterBank:**
- Four eight-bit registers.
- Shared data input and clock.
- Register selection using a decoder.
- Individual register outputs.

**Testing:**
- Tested data storage.
- Tested register selection.
- Verified that registers retain their values when write enable is disabled.

**Status:** Completed and tested.

### Day 6 — RAM

**Completed component:**
- RAM8.

**Configuration:**
- Address width: 8 bits.
- Data width: 8 bits.
- Capacity: 256 locations.
- Total capacity: 256 bytes.
- Rising-edge write trigger.
- Synchronous read configuration.

**Testing:**
- Tested writing and reading data.
- Verified independent memory locations.
- Confirmed stored values remain available.

**Status:** Completed and tested.

### Day 7 — Program Counter

**Completed component:**
- ProgramCounter.

**Features:**
- Eight-bit program counter.
- Increment operation.
- Clock input.
- Reset input.
- Enable input.

**Implementation:**
- Register-based counter.
- Adder8 used to increment the current address by one.

**Testing:**
- Tested increment.
- Tested hold behaviour.
- Tested reset.

**Status:** Completed and tested.

### Day 8 — Instruction Register

**Completed component:**
- InstructionRegister.

**Features:**
- Eight-bit instruction storage.
- Data input.
- Load control.
- Clock input.
- Instruction output.

**Testing:**
- Tested loading instructions.
- Tested holding the previous instruction when load is disabled.
- Verified replacement of stored instructions.

**Status:** Completed and tested.

### Day 9 — Data Bus

**Completed component:**
- DataBus.

**Implementation:**
- Four-to-one multiplexer.
- Eight-bit data inputs.
- Two-bit selection input.
- Eight-bit bus output.

**Testing:**
- Tested all four input selections.
- Verified correct output for every selection.

**Important note:**
This is an initial data-selection circuit. It is not yet the complete shared system bus.

**Status:** Completed and tested.

### Day 10 — Instruction Decoder

**Initial work:**
- Created the InstructionDecoder circuit in Logisim Evolution.
- Committed the initial circuit.

**Pending work:**
- Define the instruction format.
- Identify opcode fields.
- Design decoding logic.
- Generate control signals.
- Test instruction decoding.

**Status:** Circuit created; implementation pending.

## 4. Current Hardware Inventory

| Component | Development status |
|---|---|
| AND, OR, NOT, XOR | Complete and tested |
| HalfAdder | Complete and tested |
| FullAdder | Complete and tested |
| Adder8 | Complete and tested |
| ALU | Complete and tested |
| Register8 | Complete and tested |
| RegisterBank | Complete and tested |
| RAM8 | Complete and tested |
| ProgramCounter | Complete and tested |
| InstructionRegister | Complete and tested |
| DataBus | Complete and tested |
| InstructionDecoder | Created; implementation pending |
| Control Unit | Planned |
| ROM | Planned |
| Complete system bus | Planned |
| Integrated CPU | Planned |
| Complete computer | Planned |

## 5. GitHub Development History

X8 uses GitHub to preserve development progress.

Development workflow:

1. Build a circuit.
2. Test its functionality.
3. Save the Logisim project.
4. Commit the completed hardware milestone.
5. Update relevant documentation.
6. Commit documentation changes.

Each commit should have a clear summary and description.

## 6. Future Development Entries

The following milestones will be recorded when work begins:

- InstructionDecoder implementation.
- Control Unit development.
- Instruction execution and control signals.
- ROM development.
- CPU integration.
- Complete memory subsystem.
- System bus integration.
- CPU testing.
- Complete computer integration.
- Input and output peripherals.
- Display and graphics.
- Sound system.
- Storage.
- System software and programming tools.
- Games and applications.

These are future development items, not completed features.

## 7. Engineering Decisions and Changes

Important architectural decisions and changes must be recorded here with their dates and reasons.

The current ALU will retain its five working operations until the planned future upgrade stage.

The current DataBus remains a four-input selector until full system-bus integration is designed.

The CPU and computer must not be described as complete until their integration and testing are finished.

## 8. Development Log Maintenance

This document is a living development record.

Update it after:
- Completing a new circuit.
- Passing a significant test.
- Integrating components.
- Changing an architectural decision.
- Completing a major project milestone.
- Adding a new subsystem.

Maintain accurate dates, commit references and implementation statuses.

---

**Document:** X8 Development Log  
**Version:** 1.0  
**Project:** X8 — Custom 8-Bit Home Computer  
**Document Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

© X8 Project — Technical Documentation