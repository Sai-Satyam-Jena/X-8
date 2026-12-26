# X8 — TECHNICAL GLOSSARY

**Project:** X8 — Custom 8-Bit Home Computer  
**Document:** Computer Architecture and Engineering Glossary  
**Version:** 1.0  
**Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

---

## 1. Purpose

This glossary explains the technical terms, concepts, components and engineering terminology used throughout the X8 project.

It is designed to serve as a reference for understanding computer architecture, digital logic, processor design, memory systems, hardware integration and software development.

Definitions will be expanded as X8 develops.

## 2. Basic Digital Electronics

| Term | Definition |
|---|---|
| Digital Logic | A system that processes information using binary values. |
| Binary | A number system using only 0 and 1. |
| Bit | The smallest unit of digital information. |
| Byte | A group of eight bits. |
| Logic Gate | An electronic or digital circuit that performs a logical operation. |
| AND Gate | Produces 1 only when all inputs are 1. |
| OR Gate | Produces 1 when at least one input is 1. |
| NOT Gate | Reverses a binary input. |
| XOR Gate | Produces 1 when its two inputs are different. |
| Truth Table | A table showing the output for every possible input combination. |
| Logic Level | A binary signal represented by 0 or 1. |
| Input | A signal supplied to a circuit. |
| Output | A signal produced by a circuit. |
| Constant | A fixed binary value supplied to a circuit. |
| Wire | A connection that transfers signals between components. |
| Splitter | A component used to separate or combine groups of bits. |

## 3. Arithmetic Circuits

| Term | Definition |
|---|---|
| HalfAdder | A circuit that adds two single-bit values and produces SUM and CARRY. |
| FullAdder | A circuit that adds two bits and a carry input. |
| SUM | The result bit produced by an addition operation. |
| Carry | A bit passed to the next higher position during binary addition. |
| Carry-In (Cin) | The carry received from the previous addition stage. |
| Carry-Out (Cout) | The carry produced by an addition stage. |
| Adder | A digital circuit that performs binary addition. |
| Ripple-Carry Adder | An adder where carry propagates from one stage to the next. |
| Overflow | A condition where a calculation produces a result outside the available number of bits. |
| Arithmetic Operation | A mathematical operation such as addition or subtraction. |

## 4. Processor Architecture

| Term | Definition |
|---|---|
| CPU | Central Processing Unit; executes program instructions. |
| ALU | Arithmetic Logic Unit; performs arithmetic and logical operations. |
| Control Unit | Coordinates processor operations using control signals. |
| Register | Small, fast storage located within a processor. |
| RegisterBank | A collection of registers accessible through selection logic. |
| Program Counter (PC) | Holds the address of the next instruction to be fetched. |
| Instruction Register (IR) | Stores the instruction currently being processed. |
| Instruction Decoder | Interprets instruction bits and identifies the required operation. |
| Clock | A timing signal used to coordinate sequential circuits. |
| Clock Cycle | One complete cycle of a clock signal. |
| Rising Edge | The transition of a clock signal from 0 to 1. |
| Falling Edge | The transition of a clock signal from 1 to 0. |
| Reset | A control signal that returns a circuit to a defined initial state. |
| Enable | A control signal that allows a circuit to perform an operation. |
| Write Enable (WE) | A signal that permits data to be stored in a register or memory. |
| Control Signal | A signal that determines how a circuit operates. |
| Data Path | The collection of circuits through which data moves and is processed. |
| Microarchitecture | The internal organization and implementation of a processor. |

## 5. Memory

| Term | Definition |
|---|---|
| Memory | Hardware used to store instructions and data. |
| RAM | Random Access Memory; allows data to be read and written. |
| ROM | Read-Only Memory; stores information intended to be read rather than normally modified during operation. |
| Address | A value identifying a particular memory location. |
| Address Bus | A group of signals carrying memory addresses. |
| Data Bus | A group of signals carrying data. |
| Memory Location | An individual storage position within memory. |
| Memory Capacity | The total amount of information memory can store. |
| Read Operation | Retrieving stored information from memory. |
| Write Operation | Storing information into memory. |
| Synchronous Read | A memory read operation coordinated with a clock. |
| Asynchronous Read | A memory read operation that does not require a clock edge. |
| RAM8 | The X8 project's eight-bit-wide RAM circuit. |
| Memory Map | A description of how address ranges are assigned to memory and devices. |
| ROM Image | A prepared collection of data loaded into ROM. |

## 6. Buses and Data Transfer

| Term | Definition |
|---|---|
| Bus | A group of signal lines used to transfer information. |
| DataBus | The X8 circuit that currently selects one of four eight-bit inputs. |
| System Bus | The shared communication pathways connecting processor, memory and peripherals. |
| Multiplexer (MUX) | A circuit that selects one input from multiple inputs. |
| Demultiplexer (DEMUX) | A circuit that routes one input to a selected output. |
| Decoder | A circuit that converts encoded input bits into individual output signals. |
| Bus Width | The number of bits carried by a bus. |
| Data Transfer | Moving information from one component to another. |
| Bus Selection | Choosing which data source is connected to a destination. |
| Contention | A conflict caused when multiple sources attempt to drive the same shared signal lines. |

## 7. Instructions and Programming

| Term | Definition |
|---|---|
| Instruction | A command that tells the processor to perform an operation. |
| Instruction Set | The collection of instructions supported by a processor. |
| ISA | Instruction Set Architecture; defines the instructions and programmer-visible behaviour of a processor. |
| Opcode | The part of an instruction that identifies the operation. |
| Operand | A value or reference used by an instruction. |
| Instruction Format | The arrangement of fields within an instruction. |
| Instruction Fetch | Retrieving an instruction from memory. |
| Instruction Decode | Determining what an instruction means. |
| Instruction Execute | Performing the operation specified by an instruction. |
| Machine Code | Instructions represented in a binary or encoded form understood by a processor. |
| Assembly Language | A human-readable representation of machine instructions. |
| Assembler | Software that converts assembly language into machine code. |
| Compiler | Software that translates a programming language into another form of code. |
| Program | A sequence of instructions that performs a task. |
| Branch | An instruction that changes the normal instruction sequence. |
| Jump | An instruction that transfers execution to another address. |
| HALT | An instruction that stops normal processor execution. |

## 8. Computer Architecture

| Term | Definition |
|---|---|
| Computer Architecture | The overall design and organization of a computer system. |
| Von Neumann Architecture | A computer architecture in which instructions and data share memory. |
| Harvard Architecture | An architecture that uses separate instruction and data memories. |
| 8-Bit Computer | A computer whose principal processor data width is eight bits. |
| 16-Bit Computer | A computer whose principal processor data width is sixteen bits. |
| CPU Integration | Connecting processor components so they operate together. |
| System Integration | Connecting the processor, memory and peripherals into a complete computer. |
| Boot Process | The sequence used to start a computer and initialize its software. |
| Interrupt | A signal or event that requests processor attention. |
| Peripheral | A device or subsystem that provides input, output or additional functionality. |
| I/O | Input/Output; communication between a computer and external devices. |

## 9. Graphics and Display

| Term | Definition |
|---|---|
| Display | A device or subsystem that presents visual information. |
| Resolution | The number of horizontal and vertical pixels in an image. |
| Pixel | The smallest addressable element of a digital image. |
| Frame Buffer | Memory containing the image data used to produce a display. |
| Graphics Controller | Hardware responsible for managing graphics output. |
| Sprite | A movable graphical object used in games and graphical applications. |
| Color Depth | The number of bits used to represent a pixel's color. |
| Video Memory | Memory used to store display-related information. |
| Refresh Rate | The number of times a display updates its image per second. |

## 10. Sound and Audio

| Term | Definition |
|---|---|
| Audio | Digitally or electronically represented sound. |
| Sound Generator | A circuit or subsystem that produces sound signals. |
| Frequency | The number of signal cycles per second, measured in hertz. |
| Waveform | The shape of a repeating or changing signal. |
| Square Wave | A waveform that alternates between two levels. |
| Audio Channel | An independent sound signal path. |
| Sound Controller | Hardware responsible for controlling audio generation. |
| Sample Rate | The number of audio samples produced or processed per second. |

## 11. Input, Output and Storage

| Term | Definition |
|---|---|
| Keyboard | An input device used to enter characters and commands. |
| Input Device | Hardware that supplies information to a computer. |
| Output Device | Hardware that presents information produced by a computer. |
| Storage | Hardware or media used to retain data. |
| Persistent Storage | Storage that retains information when power is removed. |
| File System | A method of organizing and accessing stored files. |
| Controller | Hardware that manages communication with a device or subsystem. |
| Device Register | A register used to control or exchange information with a peripheral. |

## 12. Software and Development

| Term | Definition |
|---|---|
| Operating System | Software that manages computer resources and provides services to programs. |
| Kernel | The central part of an operating system. |
| Monitor Program | A small program that provides basic system control and interaction. |
| Emulator | Software that imitates the behaviour of another computer system. |
| Simulator | Software used to model and test a system. |
| Debugging | Finding and correcting errors in hardware or software. |
| Firmware | Software closely associated with hardware operation. |
| Development Environment | The tools used to create, test and maintain a project. |
| Logisim Evolution | The digital logic design and simulation software used to build X8. |
| Git | A version control system used to track changes. |
| GitHub | A platform used to host and manage project repositories. |
| Commit | A recorded change in a Git repository. |
| Markdown | A lightweight formatting language used for project documentation. |

## 13. Testing and Verification

| Term | Definition |
|---|---|
| Test Case | A defined test with inputs and expected results. |
| Expected Result | The output a circuit should produce. |
| Actual Result | The output observed during testing. |
| PASS | The observed result matches the expected result. |
| FAIL | The observed result does not match the expected result. |
| PENDING | A test that has not yet been performed. |
| BLOCKED | A test that cannot proceed because a dependency is incomplete. |
| Verification | Checking whether a component meets its specified requirements. |
| Validation | Checking whether a system fulfils its intended purpose. |
| Regression Testing | Repeating tests after changes to ensure existing functionality still works. |
| Integration Testing | Testing multiple connected components together. |
| Unit Testing | Testing an individual component independently. |

## 14. X8-Specific Terminology

| Term | Definition |
|---|---|
| X8 | The name of this custom eight-bit home computer project. |
| Adder8 | The X8 eight-bit ripple-carry adder. |
| ALU | The X8 arithmetic and logic processing circuit. |
| Register8 | The X8 eight-bit storage register. |
| RegisterBank | The X8 collection of four eight-bit registers. |
| RAM8 | The X8 memory circuit with 256 eight-bit locations. |
| ProgramCounter | The X8 eight-bit instruction address counter. |
| InstructionRegister | The X8 circuit that stores the current instruction. |
| DataBus | The X8 four-input, eight-bit data selector. |
| InstructionDecoder | The X8 circuit being developed to interpret instruction opcodes. |

## 15. Glossary Maintenance

This document is a living technical reference.

New terms will be added whenever X8 introduces new hardware, architecture, software or engineering concepts.

Definitions may be expanded or corrected as the design becomes more detailed.

All terminology should remain consistent across the X8 architecture, specifications, roadmap, development log and testing documentation.

---

**Document:** X8 Technical Glossary  
**Version:** 1.0  
**Project:** X8 — Custom 8-Bit Home Computer  
**Document Status:** Active — Under Continuous Development  
**Last Updated:** 26 December 2026

© X8 Project — Technical Documentation