# X8 — DEVELOPMENT ROADMAP

## Project Milestones, Development Phases and Future Expansion

**Document Version:** 0.1 
**Project:** X8 — Custom 8-Bit Home Computer  
**Document Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

---

# PART I — PROJECT DIRECTION

## 1. Vision

X8 is a custom 8-bit home computer being developed digitally using Logisim Evolution.

The goal is to create a working computer capable of executing programs, interacting with peripherals, and eventually supporting graphics, sound, storage, programming tools, applications, and games.

X8 will be developed as one continuous project, with progressively more advanced capabilities.

## 2. Development Principles

- Build small components before integrating large systems.
- Test each component independently.
- Preserve working circuits.
- Use GitHub for version control.
- Maintain technical documentation.
- Develop the processor before building advanced peripherals.
- Add features incrementally.
- Keep future expansion in mind.

## 3. Milestone Status

| Status | Meaning |
|---|---|
| Complete | Finished and tested |
| In Progress | Currently being developed |
| Pending | Created but not completed |
| Planned | Future development |
| Future Upgrade | Enhancement after initial implementation |

---

# PART II — CURRENT DEVELOPMENT

## 4. Completed Hardware Foundations

The following components have been built and tested:

| Component | Status |
|---|---|
| AND Gate | Complete |
| OR Gate | Complete |
| NOT Gate | Complete |
| XOR Gate | Complete |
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

## 5. Current Development Stage

The project has completed its initial logic, arithmetic, register, memory, and basic processor-support circuits.

The InstructionDecoder circuit has been created but its implementation is still pending.

The CPU has not yet been fully integrated.

---

# PART III — PROCESSOR DEVELOPMENT

## 6. Phase 1: InstructionDecoder

**Status:** Pending implementation

Objectives:

- Define the instruction format.
- Identify opcode fields.
- Build instruction decoding logic.
- Generate operation selection signals.
- Test supported instruction patterns.
- Document the decoder interface.

Completion criteria:

- Correct decoding of defined instruction fields.
- Successful verification of all implemented cases.
- Stable outputs for valid instruction inputs.

## 7. Phase 2: Control Unit

**Status:** Planned

Objectives:

- Design the control architecture.
- Generate register control signals.
- Control ALU operations.
- Coordinate memory reads and writes.
- Manage instruction execution.
- Implement the fetch and execution sequence.

Completion criteria:

- Correct control signal generation.
- Successful coordination of processor components.
- Verified instruction sequencing.

## 8. Phase 3: CPU Integration

**Status:** Planned

Objectives:

- Integrate the ALU.
- Integrate register storage.
- Connect the Program Counter.
- Connect the Instruction Register.
- Integrate the InstructionDecoder.
- Integrate the Control Unit.
- Develop CPU data pathways.

Completion criteria:

- All major CPU components communicate correctly.
- Instructions can be fetched and executed.
- Arithmetic and logical results are correct.

## 9. Phase 4: Basic Instruction Execution

**Status:** Planned

Objectives:

- Implement instruction fetching.
- Implement instruction decoding.
- Implement operand selection.
- Implement arithmetic operations.
- Implement data movement.
- Implement program control.
- Test short programs.

Completion criteria:

- Execute a sequence of instructions.
- Produce expected results.
- Correctly update processor state.

---

# PART IV — MEMORY AND SYSTEM INTEGRATION

## 10. Phase 5: Memory Integration

**Status:** Planned

Objectives:

- Connect RAM to the processor.
- Design memory access control.
- Develop program storage.
- Design the memory organization.
- Implement memory read and write instructions.

Future considerations:

- Program ROM.
- Memory mapping.
- Expanded RAM.
- Peripheral address mapping.

Completion criteria:

- CPU can read and write memory.
- Program instructions can be stored and retrieved.
- Memory operations pass verification.

## 11. Phase 6: Complete System Bus

**Status:** Planned

Objectives:

- Develop the shared data bus.
- Define address pathways.
- Define control pathways.
- Connect CPU and memory.
- Support future peripheral communication.

Completion criteria:

- Correct data transfer between subsystems.
- No unintended bus conflicts.
- Reliable control of data selection.

## 12. Phase 7: Complete Basic Computer

**Status:** Planned

Objectives:

- Integrate CPU and memory.
- Establish system clock and reset.
- Connect the system bus.
- Implement basic program execution.
- Verify the complete system.

Completion criteria:

- X8 can fetch instructions from memory.
- X8 can execute a program.
- X8 can store and manipulate data.
- X8 operates reliably in Logisim Evolution.

---

# PART V — BASIC HOME COMPUTER DEVELOPMENT

## 13. Phase 8: Input and Output

**Status:** Planned

Objectives:

- Design input interfaces.
- Design output interfaces.
- Connect peripherals to the system.
- Implement CPU input/output instructions.
- Test peripheral communication.

Potential devices:

- Keyboard.
- Display.
- User input controls.
- Joystick or game controller.

## 14. Phase 9: Display System

**Status:** Planned

Objectives:

- Design a basic display interface.
- Generate display signals.
- Develop text output.
- Connect display memory.
- Allow programs to produce visible output.

Future expansion:

- Pixel graphics.
- Colour.
- Sprites.
- More advanced display modes.

## 15. Phase 10: Program Storage and Loading

**Status:** Planned

Objectives:

- Develop a method of storing programs.
- Load programs into memory.
- Start program execution.
- Verify program loading and data integrity.

---

# PART VI — SOFTWARE DEVELOPMENT

## 16. Phase 11: Instruction Set Finalization

**Status:** Planned

Objectives:

- Finalize opcode assignments.
- Define instruction formats.
- Define addressing modes.
- Document instruction behaviour.
- Create an instruction reference.

Proposed instruction categories:

- Data transfer.
- Arithmetic.
- Logic.
- Branching.
- Input/output.
- Processor control.

## 17. Phase 12: Assembler

**Status:** Planned

Objectives:

- Define assembly syntax.
- Convert assembly instructions into machine code.
- Support labels.
- Support basic program organization.
- Generate programs suitable for X8.

## 18. Phase 13: Development Tools

**Status:** Planned

Potential tools:

- Program loader.
- Machine-code editor.
- Debugging utilities.
- Register inspection.
- Memory inspection.
- Execution control.

## 19. Phase 14: System Software

**Status:** Planned

Long-term objectives:

- System monitor.
- Basic operating environment.
- Program management.
- Utility programs.
- Applications.
- Games.

---

# PART VII — ADVANCED COMPUTER EXPANSION

## 20. Phase 15: Advanced Graphics

**Status:** Future upgrade

Potential capabilities:

- Pixel-based graphics.
- Colour modes.
- Sprite engine.
- Screen memory.
- Improved rendering.
- Game-oriented graphics.

## 21. Phase 16: Sound System

**Status:** Future upgrade

Potential capabilities:

- Programmable sound generation.
- Multiple channels.
- Sound effects.
- Music playback.
- Software-controlled audio.

## 22. Phase 17: Keyboard and Advanced Input

**Status:** Future upgrade

Potential capabilities:

- Full keyboard input.
- Input buffering.
- Key-state handling.
- Game controller support.
- Improved interaction.

## 23. Phase 18: Storage Expansion

**Status:** Future upgrade

Potential capabilities:

- Persistent storage.
- Program libraries.
- File management.
- Data storage.
- Program loading and saving.

## 24. Phase 19: Advanced Software Environment

**Status:** Future upgrade

Potential capabilities:

- Improved operating environment.
- Programming utilities.
- Development applications.
- Graphics tools.
- Sound tools.
- Games and applications.

---

# PART VIII — LONG-TERM PROJECT GOALS

## 25. Ultimate X8 Vision

The long-term objective is to evolve X8 into a complete and expandable 8-bit home computer.

The intended platform will combine:

- Custom CPU.
- Memory system.
- Advanced graphics.
- Sound hardware.
- Keyboard and input.
- Storage.
- Programming tools.
- Operating environment.
- Applications.
- Games.

These capabilities will be introduced progressively.

## 26. Future Processor Research

After X8 has matured, the project may expand into a related 16-bit computer.

This will be treated as a future engineering milestone, not part of the current 8-bit implementation.

---

# PART IX — DEVELOPMENT MANAGEMENT

## 27. Development Workflow

Every hardware milestone follows this workflow:

1. Create the circuit.
2. Connect the components.
3. Test the circuit.
4. Verify expected behaviour.
5. Commit the working circuit.
6. Update technical documentation.
7. Commit documentation changes.
8. Continue to the next milestone.

## 28. GitHub Management

GitHub is the official version-control and project-history platform for X8.

Each completed milestone should have a meaningful commit message.

The repository remains the central home of the project.

## 29. Documentation Maintenance

The roadmap must be updated whenever:

- A phase is completed.
- A major component is added.
- An architectural decision changes.
- A milestone is delayed or redesigned.
- A new capability is introduced.

All statuses must reflect actual development progress.

## 30. Progress Tracking

The project will track:

- Completed circuits.
- Pending circuits.
- CPU integration.
- Memory integration.
- Software development.
- Peripheral development.
- Testing results.
- Future upgrades.

---

# DOCUMENT MAINTENANCE

This roadmap is a living development plan for X8.

It will be updated as the project progresses. Planned milestones may be adjusted when engineering requirements become clearer.

**Document:** X8 Development Roadmap  
**Version:** 0.1  
**Project:** X8 — Custom 8-Bit Home Computer  
**Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

**© X8 Project — Technical Documentation**