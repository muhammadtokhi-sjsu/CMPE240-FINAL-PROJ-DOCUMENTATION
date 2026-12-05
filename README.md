# 8x8 Systolic-Array TPU on Zynq-7000

A small matrix-multiply accelerator: an 8x8 **weight-stationary systolic
array** written in Verilog, packaged as an AXI4-Lite IP in the programmable
logic (PL) of a Zynq-7000 (Zybo Z7-10), and driven by a bare-metal C program on
the ARM Cortex-A9 processing system (PS).

CMPE 240 final project.

```
C = X . W        X, W : 8x8 int8      C : 8x8 int32
C[m][n] = sum_{k=0..7} X[m][k] * W[k][n]
```

One matmul (512 MACs) takes **31 clock cycles** in the core - 620 ns at
50 MHz.

---

## Contents

- [Repository layout](#repository-layout)
- [How it works](#how-it-works)
- [Register map](#register-map)
- [Simulation](#simulation)
- [Running on the board](#running-on-the-board)
- [Results](#results)
- [Limitations and future work](#limitations-and-future-work)
- [Documentation index](#documentation-index)

---

## Repository layout

```
.
+- README.md               this file
+- ARCHITECTURE.md         full system design, rationale, performance analysis
+- EXECUTION_TIMELINE.md   one matmul traced through PS, AXI and the core
+- main.c                  bare-metal PS driver (Vitis application)
+- main.md                 driver walkthrough
+- rtl/                    synthesizable Verilog
|  +- pe.v                 one multiply-accumulate cell
|  +- pe_array.v           8x8 grid of PEs
|  +- delay_line.v         parameterized shift-register delay
|  +- skew.v               bank of delay lines (diagonal skew / de-skew)
|  +- tpu_core.v           skew -> pe_array -> skew, plus FSM controller
|  +- tpu.v                AXI4-Lite slave wrapper (the packaged IP)
+- sim/                    self-checking testbenches
|  +- pe_tb.v
|  +- pe_array_tb.v
|  +- skew_tb.v
|  +- tpu_core_tb.v
|  +- tpu_tb.v             full IP driven over AXI4-Lite
+- <module>.md             one design note per RTL module
+- <module>_tb.md          one note per testbench
```

---

## How it works

### System

```
 PS (ARM Cortex-A9)                    PL (FPGA fabric, 50 MHz)
 +----------------------+   AXI4-Lite  +-------------- tpu ---------------+
 | main.c               | <==========> | register file  W | X | C | CTRL  |
 |  write W, X          |              |        |                        |
 |  write CTRL = 1      |              |   tpu_core (IDLE/RUN/DONE FSM)  |
 |  poll STATUS         |              |   skew -> pe_array -> skew      |
 |  read C              |              +---------------------------------+
 +----------------------+
```

The PS and PL share one AXI4-Lite link and nothing else. The IP is a single
clock domain (`s_axi_aclk` = FCLK_CLK0 = 50 MHz).

### Module hierarchy

```
tpu                 AXI4-Lite slave + W/X/C register storage
+- tpu_core         datapath + 3-state FSM and cycle counter
   +- skew (DIR=0)  input skew: lane i delayed i cycles
   |  +- delay_line
   +- pe_array      N x N grid, no logic of its own
   |  +- pe         psum_out = psum_in + weight * act_in
   +- skew (DIR=1)  output de-skew: lane i delayed N-1-i cycles
      +- delay_line
```

All modules are parameterized on `IN_W` (8), `ACC_W` (32) and `N` (8).

### Dataflow

- **Weight-stationary.** `W[k][n]` is shifted down into PE `(k, n)` over 8
  cycles (bottom row first) and stays there for the whole run.
- **Activations flow right**, one PE per cycle; **partial sums flow down**,
  one PE per cycle. A partial sum leaving the bottom of column `n` has
  accumulated `C[m][n]`.
- **Input skew.** Column `k` of `X` must reach array row `k` one cycle later
  than column `k-1`. The input `skew` buffer does this staggering in
  hardware, so the PS sends plain row-major matrices.
- **Output de-skew.** Results leave the array staggered by column; the output
  `skew` buffer realigns them so a full result row is captured in one cycle.
- Each `pe` carries `(* use_dsp = "yes" *)`, so each MAC maps to one DSP48E1
  (64 of the XC7Z010's 80).

### Schedule (one `start` pulse)

| `cnt` | Phase | Action |
|-------|-------|--------|
| 0-7 | LOAD | shift weight rows into the array (`wrow = 7 - cnt`) |
| 8-15 | STREAM | feed rows of `X` into the input skew |
| 16-22 | DRAIN | data propagates through array and output skew |
| 23-30 | CAPTURE | latch result rows into `c_mat` |
| -> | DONE | `busy` drops, `done` rises |

`done` stays high until the next `start`.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full explanation and design
rationale.

---

## Register map

Offsets are from the base address assigned in the Vivado block design
(`XPS_FPGA_AXI_S0_BASEADDR` in the driver). All registers are 32-bit.

| Offset | Name | Access | Description |
|--------|------|--------|-------------|
| `0x000` | `CTRL` | W | write `1` to bit 0 to start a matmul (one-cycle pulse) |
| `0x004` | `STATUS` | R | bit 0 = `done`, bit 1 = `busy` |
| `0x040`-`0x07C` | `W[0..15]` | R/W | weights, 4 x int8 per word |
| `0x080`-`0x0BC` | `X[0..15]` | R/W | activations, 4 x int8 per word |
| `0x100`-`0x1FC` | `C[0..63]` | R | results, 1 x int32 per word |

- Matrices are row-major. In `W`/`X`, element `4k` sits in the low byte of
  word `k`.
- `W`/`X` writes honor `WSTRB`. `W`/`X` can also be read back (the RTL decodes
  them on reads), though the driver never does.
- `BRESP`/`RRESP` are always `OKAY`; unmapped reads return `0`.

### Driver sequence

1. Write 16 `W` words and 16 `X` words.
2. Write `1` to `CTRL`.
3. Poll `STATUS` until `busy` (bit 1) is set, **then** until `done` (bit 0) is
   set. `done` is left over from the previous run until `start` clears it, so
   polling `done` alone can return early.
4. Read 64 `C` words.

### Smaller matrices

Zero-pad: put an `M x K` and `K x N` operand in the top-left of `X` and `W`,
write zeros everywhere else, and read the top-left `M x N` of `C`. The padding
must be written each run. It takes exactly as long as a full 8x8.

---

## Simulation

Every testbench is self-checking and ends by printing `ALL TESTS PASSED` or
`TESTS FAILED ...`.

| Testbench | Top module | Checks |
|-----------|-----------|--------|
| `sim/pe_tb.v` | `pe_tb` | weight load, MAC, activation forwarding, reset |
| `sim/skew_tb.v` | `skew_tb` | per-lane delay for `DIR=0` and `DIR=1` |
| `sim/pe_array_tb.v` | `pe_array_tb` | full 8x8 matmul with hand-skewed inputs |
| `sim/tpu_core_tb.v` | `tpu_core_tb` | two back-to-back matmuls through the core |
| `sim/tpu_tb.v` | `tpu_tb` | two matmuls through the IP over AXI4-Lite |

### Icarus Verilog

> These commands have not been run against this repository yet. They follow
> the standard Icarus flow; adjust if your setup differs.

```sh
# one testbench (pass every RTL file; -s selects the top)
iverilog -g2005 -s tpu_tb -o tpu_tb.vvp rtl/*.v sim/tpu_tb.v
vvp tpu_tb.vvp

# all testbenches
for tb in pe_tb skew_tb pe_array_tb tpu_core_tb tpu_tb; do
  iverilog -g2005 -s $tb -o $tb.vvp rtl/*.v sim/$tb.v && vvp $tb.vvp | tail -1
done
```

### Vivado

Add `rtl/*.v` as design sources and `sim/*.v` as simulation sources, set the
testbench you want as the simulation top, and run Behavioral Simulation.

---

## Running on the board

**Hardware:** Digilent Zybo Z7-10 (XC7Z010). **Tools:** Vivado + Vitis.

1. **Package the IP.** In Vivado, package `rtl/` with `tpu` as the top module.
   Its AXI4-Lite slave port is `s_axi_*`.
2. **Block design.** Add the Zynq7 Processing System (run block automation),
   add the `tpu` IP, and run connection automation so it attaches to
   `M_AXI_GP0` through an AXI interconnect / SmartConnect. Clock the PL from
   FCLK_CLK0 at **50 MHz**.
3. **Build.** Generate the HDL wrapper, then synthesize, implement and generate
   the bitstream. Export the hardware (`.xsa`) including the bitstream.
4. **Software.** In Vitis, create a platform from the `.xsa` and a bare-metal
   application from the Hello World template, then replace its source with
   [`main.c`](main.c). The platform supplies `XPS_FPGA_AXI_S0_BASEADDR` and the
   BSP headers.
5. **Run.** Program the FPGA, launch the application, and open a serial
   terminal at **115200 baud**.

Expected output: matrices A, B and `C = A x B`, a `result OK - matches the CPU`
line, and three timing lines. The driver computes the same matmul on the CPU and
compares all 64 elements.

---

## Results

Measured with the Cortex-A9 global timer; all printing happens after the timed
regions.

| Measurement | Time |
|-------------|------|
| Core latency (design) | 31 cycles = 620 ns @ 50 MHz |
| PS software matmul | 6148 ns |
| PL compute (`CTRL` write to `done`) | 263 ns |
| PL full run (write W/X + compute + read C) | 9743 ns |

**The array is not the bottleneck; the bus is.** A full run moves 384 bytes as
96 single-word AXI4-Lite transactions (32 writes, 64 reads). Each one is a full
PS-to-PL round trip, and each read stalls the CPU until data returns. That
transfer cost (~9.5 us) is far larger than the compute, so the end-to-end TPU
path ends up slower than doing the 8x8 matmul in software on the ARM core. See
[ARCHITECTURE.md, section 8](ARCHITECTURE.md#8-performance).

---

## Limitations and future work

- Fixed 8x8 x 8x8 shape. Larger problems need software tiling with `int32`
  accumulation across `K` tiles.
- Inputs limited to signed 8-bit (-128..127).
- Per-word AXI4-Lite transfer dominates run time. An AXI4 master + DMA or
  AXI-Stream path would move operands in bursts.
- Weights are reloaded every run (8 cycles), even when unchanged.
- The CPU spins on `STATUS`. A `done` interrupt would free it.
- `N` is a parameter, so a larger array is possible up to the DSP budget.

---

## Documentation index

| Document | Covers |
|----------|--------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | system design, dataflow, design decisions, performance |
| [EXECUTION_TIMELINE.md](EXECUTION_TIMELINE.md) | AXI handshakes and the run, stage by stage |
| [main.md](main.md) | PS driver: packing, timing method, output |
| [pe.md](pe.md) | processing element |
| [pe_array.md](pe_array.md) | systolic grid |
| [delay_line.md](delay_line.md) | shift-register delay |
| [skew.md](skew.md) | skew / de-skew buffers |
| [tpu_core.md](tpu_core.md) | datapath and FSM |
| [tpu.md](tpu.md) | AXI4-Lite wrapper |
| [pe_tb.md](pe_tb.md), [pe_array_tb.md](pe_array_tb.md), [skew_tb.md](skew_tb.md), [tpu_core_tb.md](tpu_core_tb.md), [tpu_tb.md](tpu_tb.md) | testbenches |
