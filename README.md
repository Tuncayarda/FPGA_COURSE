# FPGA_COURSE

Small gate-level Verilog designs (a 4-bit comparator, a 4-bit array multiplier and a 4-bit Wallace tree multiplier) built as Vivado projects for the Basys 3 board's Artix-7 FPGA (`xc7a35tcpg236-1`).

![Wallace tree multiplier block diagram](wallace_tree_multiplier_4bit/docs/block_diagram.png)

## Overview

Each folder is one Vivado 2025.2 project. The designs are purely combinational and are written structurally, one half adder or full adder instance at a time, so the Verilog follows the block diagrams line by line.

The two multipliers solve the same problem, `Z = A * B` for 4-bit unsigned inputs, with different adder layouts. Both were placed and routed on the same device, and the timing, utilization and power reports are committed in each project's `docs/` folder. That makes a direct comparison possible (see [Array vs. Wallace tree](#array-vs-wallace-tree)).

## Designs

| Project | Top module | Inputs / outputs | Testbench |
|---|---|---|---|
| [`comparator_4bit`](comparator_4bit) | `comparator_4bit_behavioral` (synthesis top); also contains structural `comparator_4bit` | `a[3:0]`, `b[3:0]` -> `equal`, `less`, `greater` | `tb_comparator_4bit_behavioral` (sim top), `tb_comparator_4bit` |
| [`array_multiplier_4bit`](array_multiplier_4bit) | `array_multiplier_4bit` | `A[3:0]`, `B[3:0]` -> `Z[7:0]` | `tb_array_multiplier_4bit` |
| [`wallace_tree_multiplier_4bit`](wallace_tree_multiplier_4bit) | `wallace_tree_multiplier_4bit` | `A[3:0]`, `B[3:0]` -> `Z[7:0]` | none |

### 4-bit comparator

Two versions with the same ports:

- **Structural** (`comparator_4bit.v`): four `comparator_1bit` cells produce per-bit `E`, `L`, `G` signals. The outputs are combined from the most significant bit down, for example `less = L3 | (E3 & L2) | (E3 & E2 & L1) | (E3 & E2 & E1 & L0)`.
- **Behavioral** (`comparator_4bit_behavioral.v`): an `always` block with `if (a > b) ... else if (a < b) ... else ...`.

### 4-bit array multiplier

![Array multiplier block diagram](array_multiplier_4bit/docs/block_diagram.webp)

The 16 partial products are formed with AND gates (`P0 = A & {4{B[0]}}` and so on). They are then summed in a regular grid of 4 half adders and 8 full adders, where carries ripple diagonally and along the bottom row. `Z[0]` is the partial product `a0·b0` directly.

### 4-bit Wallace tree multiplier

The block diagram at the top of this page shows this design. Partial products are generated the same way. They are reduced in two stages of half and full adders (HA1 to HA3, FA4 to FA6), and the last two rows go into a ripple-carry adder (HA7, FA8 to FA12) that produces `Z[1]` to `Z[7]`. The instance names in the Verilog match the diagram. The sum and carry wires are zero-indexed in the code, so diagram signal `S7` is `S[6]` in the code and `C12` is `C[11]`.

A Vivado schematic of the implemented netlist (IBUF, LUT and OBUF cells) is in [`schematic.pdf`](wallace_tree_multiplier_4bit/docs/schematic.pdf).

## Array vs. Wallace tree

All numbers are copied from the post-route Vivado reports in each project's `docs/` folder (Vivado v2025.2, `xc7a35tcpg236-1`, design state "Routed").

| Metric | Array | Wallace tree | Source report |
|---|---|---|---|
| Worst input-to-output delay (max, slow corner) | 9.366 ns (`B[0]` -> `Z[4]`) | 9.884 ns (`B[1]` -> `Z[7]`) | `timing_max_io_impl.rpt` |
| Logic levels on that path | 5 | 6 | `timing_max_io_impl.rpt` |
| Shortest input-to-output delay (min, fast corner) | 2.125 ns (`B[0]` -> `Z[1]`) | 2.171 ns (`B[1]` -> `Z[2]`) | `timing_min_io_impl.rpt` |
| Slice LUTs | 15 | 17 | `utilization_impl.rpt` |
| Slices | 4 | 5 | `utilization_impl.rpt` |
| Bonded IOB | 16 | 16 | `utilization_impl.rpt` |
| Total on-chip power | 4.018 W | 4.083 W | `power_impl.rpt` |
| Dynamic power | 3.935 W | 3.999 W | `power_impl.rpt` |
| of which I/O | 3.714 W | 3.762 W | `power_impl.rpt` |
| of which LUT logic | 0.080 W | 0.095 W | `power_impl.rpt` |
| Device static power | 0.083 W | 0.083 W | `power_impl.rpt` |

Report files:

- Array: [`timing_max_io_impl.rpt`](array_multiplier_4bit/docs/timing_max_io_impl.rpt), [`timing_min_io_impl.rpt`](array_multiplier_4bit/docs/timing_min_io_impl.rpt), [`utilization_impl.rpt`](array_multiplier_4bit/docs/utilization_impl.rpt), [`power_impl.rpt`](array_multiplier_4bit/docs/power_impl.rpt)
- Wallace tree: [`timing_max_io_impl.rpt`](wallace_tree_multiplier_4bit/docs/timing_max_io_impl.rpt), [`timing_min_io_impl.rpt`](wallace_tree_multiplier_4bit/docs/timing_min_io_impl.rpt), [`utilization_impl.rpt`](wallace_tree_multiplier_4bit/docs/utilization_impl.rpt), [`power_impl.rpt`](wallace_tree_multiplier_4bit/docs/power_impl.rpt)

Notes on reading the table:

- At 4 bits on this FPGA, the Wallace tree came out slightly slower and larger than the array multiplier. Vivado maps both adder networks into LUTs, so the gate-level structure does not carry over one to one.
- The timing reports were generated with `report_timing -from [all_inputs] -to [all_outputs]`. There is no clock, so slack is reported as `inf`. Most of each delay is in the I/O buffers and routing. On the array multiplier's worst path, for example, the three LUTs add only 0.402 ns of the 9.366 ns.
- Power is dominated by I/O. The power reports rate their confidence as "Low" because no switching activity was given for the inputs (no simulation activity file was used).

## Opening the projects

Requirements: AMD Vivado. The projects were saved with Vivado 2025.2 and target the Basys 3 board part (`digilentinc.com:basys3:part0:1.2`).

```
git clone https://github.com/Tuncayarda/FPGA_COURSE.git
```

Then in Vivado:

1. **File > Project > Open** and choose one of the `.xpr` files, for example `array_multiplier_4bit/array_multiplier_4bit.xpr`.
2. **Run Simulation > Run Behavioral Simulation** runs the project's simulation top. The testbenches apply 20 random input pairs, 10 ns apart, and stop at 200 ns. Check the results in the waveform window. The testbenches do not check results themselves.
3. **Run Synthesis** and **Run Implementation** give the utilization, timing and power reports.

In `comparator_4bit`, the simulation top is `tb_comparator_4bit_behavioral`. To simulate the structural version, set `tb_comparator_4bit` as the simulation top.

## Project structure

```
FPGA_COURSE/
├── comparator_4bit/
│   ├── comparator_4bit.xpr
│   └── comparator_4bit.srcs/
│       ├── sources_1/new/   comparator_1bit.v, comparator_4bit.v, comparator_4bit_behavioral.v
│       └── sim_1/new/       tb_comparator_4bit.v, tb_comparator_4bit_behavioral.v
├── array_multiplier_4bit/
│   ├── array_multiplier_4bit.xpr
│   ├── array_multiplier_4bit.srcs/
│   │   ├── sources_1/new/   half_adder.v, full_adder.v, array_multiplier_4bit.v
│   │   └── sim_1/new/       tb_array_multiplier_4bit.v
│   └── docs/                block diagram + implementation reports
└── wallace_tree_multiplier_4bit/
    ├── wallace_tree_multiplier_4bit.xpr
    ├── wallace_tree_multiplier_4bit.srcs/
    │   └── sources_1/new/   half_adder.v, full_adder.v, wallace_tree_multiplier_4bit.v
    └── docs/                block diagram, schematic + implementation reports
```

## Known limitations

- There are no `.xdc` constraint files. Inputs and outputs are not mapped to Basys 3 switches or LEDs (Vivado picked the pins during placement), so the designs cannot be tried on the board as they are.
- The Wallace tree project has no testbench.
- The testbenches only drive random inputs. They do not compare outputs against expected values.
- There are no reports for the comparator.
