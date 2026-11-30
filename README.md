# Single-Cycle RISC-V Core

A 32-bit single-cycle processor written in Verilog to explore how a RISC-V instruction moves from fetch to register write-back. The design has separate instruction and data memories, a 32-register file, an ALU, and a two-stage instruction decoder.

This is an educational implementation of a subset of RV32I. The program counter currently advances by four bytes per instruction; branches and jumps do not redirect it.

## How the datapath works

[`Single_Cycle_Top.v`](./Single_Cycle_Top.v) connects the datapath. It has two inputs: `clk` and an active-low reset, `rst`. The easiest way to follow the design is to trace a load:

1. The program counter selects a 32-bit instruction from instruction memory.
2. The decoder identifies the load. The register file supplies the base address, and `Sign_Extend` produces the signed offset.
3. The ALU adds the base and offset. Data memory returns the word at the resulting address.
4. The write-back multiplexer selects the memory value. On the rising clock edge, the register file writes it to `rd` and the PC advances to `PC + 4`.

A store uses the same address calculation but writes `rs2` to memory. A register-to-register ALU instruction bypasses data memory and writes the ALU result directly to `rd`.

## Instruction coverage

| Instruction or group | Current RTL behavior |
|---|---|
| `and`, `or`, `sub` | Register-to-register ALU paths are connected. |
| `add` | Intended, but currently decodes as subtraction because the top-level `funct7` connection uses the opcode bits. |
| `slt` | Uses the sign of `rs1 - rs2`; signed-overflow cases can produce an incorrect comparison. |
| `lw`, `sw` | Word load/store paths are connected. Data memory currently uses the ALU address directly as a word-array index. Byte and halfword accesses are not implemented. |
| Branches and jumps | The decoder produces a branch signal, but the PC input is wired to `PC + 4`. Jumps are not implemented. |

## Run the simulation

You need **Icarus Verilog** (`iverilog` and `vvp`). **GTKWave** is optional for viewing the waveform.

```sh
git clone https://github.com/Mukulsinghmirzapur/Single-Cycle-RISC_V-core.git
cd Single-Cycle-RISC_V-core
```

Create `memfile.hex` in the repository root with the following contents. The `@` line explicitly places the first instruction at memory index zero.

```text
@00000000
0062e233
00432c23
01832383
```

The example uses the initial values already in `Register_File.v`: `x5 = 5` and `x6 = 4`.

| PC | Instruction | Expected effect |
|---|---|---|
| `0x00` | `or x4, x5, x6` | `x4` becomes `5` (`5 \| 4`). |
| `0x04` | `sw x4, 24(x6)` | Stores `5` at effective address `28`. |
| `0x08` | `lw x7, 24(x6)` | Reads the stored value back into `x7`. |

Compile and run from the repository root so `$readmemh` can find the program:

```sh
iverilog -g2012 -Wall -s Single_Cycle_Top_Tb -o simv Single_Cycle_Top.v Single_Cycle_Top_Tb.v
vvp simv
gtkwave "Single Cycle.vcd"
```

The top-level source includes its dependencies, so only the top-level file and testbench are passed to `iverilog`.

**What to look for:** Inside the `Single_Cycle_Top` testbench instance, trace `PC_Top`, `RD_Instr`, `ALUResult`, `MemWrite`, `ReadData`, and `Result`. At PC `0x04`, `MemWrite` should be high and `ALUResult` should be `28`. At PC `0x08`, `ReadData` and `Result` should both be `5`. The testbench writes a waveform and stops after a fixed time; it does not print a pass/fail result. Instruction values beyond the three-word program are uninitialized.

## Source map

| Files | Purpose |
|---|---|
| `Single_Cycle_Top.v`, `Single_Cycle_Top_Tb.v` | Processor wiring and simulation testbench |
| `PC.v`, `PC_Adder.v`, `Instruction_Memory.v` | Program counter, sequential next address, and instruction fetch |
| `Control_Unit_Top.v`, `Main_Decoder.v`, `ALU_Decoder.v` | Decode opcode and function fields into control signals |
| `Register_File.v`, `Sign_Extend.v`, `ALU.v`, `Mux.v` | Register operands, immediate generation, execution, and datapath selection |
| `Data_Memory.v` | Data storage for loads and stores |
