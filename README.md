# RV32I Five-Stage Pipelined Processor

A Verilog implementation of a 32-bit RISC-V processor organized as a five-stage pipeline. The design includes data forwarding, load-use hazard handling, and conditional branch control.

## Pipeline

| Stage | Main modules | Responsibility |
|---|---|---|
| Instruction Fetch (IF) | `Fetch_Cycle.v`, `PC.v`, `Instruction_Memory.v` | Fetch instructions and update the program counter |
| Instruction Decode (ID) | `Decode_Cyle.v`, `Control_Unit_Top.v`, `Register_File.v`, `Sign_Extend.v` | Decode instructions, read registers, and generate control/immediate values |
| Execute (EX) | `Execute_Cycle.v`, `ALU.v`, `ALU_Decoder.v` | Perform ALU operations, calculate branch targets, and evaluate branch conditions |
| Memory (MEM) | `Memory_Cycle.v`, `Data_Memory.v` | Perform data-memory reads and writes |
| Write Back (WB) | `Writeback_Cycle.v` | Select and write the result to the register file |

`Pipeline_Top.v` connects the stages and the hazard/forwarding unit.

## Pipeline control

- Forwarding selects results from the memory and write-back stages for dependent instructions.
- A load-use dependency stalls fetch and decode and flushes the instruction entering execute.
- Branch control flushes the fetched wrong-path instruction when a branch is taken.
- Branch comparisons cover `beq`, `bne`, `blt`, `bge`, `bltu`, and `bgeu`.
- Register `x0` reads as zero and is excluded from forwarding and load-use matches.

This is an RV32I-oriented implementation, not a claim that every RV32I instruction or corner case has been verified.

## Simulation

The supplied `src/pipeline_tb.v` is a waveform-oriented testbench. It applies reset, runs the processor, and writes `dump.vcd`; it does not contain self-checking assertions or a 50-test regression suite.

With Icarus Verilog installed, compile and run from the repository root:

```bash
iverilog -g2012 -I src -s tb -o pipeline_sim.vvp src/Pipeline_Top.v src/pipeline_tb.v
vvp pipeline_sim.vvp
```

The instruction memory initializes unused entries to `nop` and loads `memfile.hex` from the repository root or `src/memfile.hex`.

## Project scope

This checkout contains the five-stage pipeline RTL and its waveform testbench. It does not contain instruction/data cache RTL or Yosys/OpenROAD synthesis reports, so cache, 50-self-checking-test, and area/timing claims do not describe this checkout.
