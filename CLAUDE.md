# Jane Street Protocol Emulator ASIC Competition (Tiny Tapeout IHP CMOS5L)

## Competition Target & Hard Constraints
- **Deadline:** January 18, 2027 (11:59 PM AoE) for March 2027 Tiny Tapeout shuttle.
- **Process & Template:** IHP 130nm CMOS5L via Tiny Tapeout Verilog template (`main` branch, GitHub Actions RTL-to-GDS + precheck).
- **Area Budget:** `8x4` tiles (32 tiles ≈ 1.0 mm², ~1K logic cells/tile ≈ ~32K cells nominal; leave routing & clock-tree headroom).
- **Memory:** IHP SRAM macros are allowed (and encouraged over flip-flops for program/data memory) provided they pass Tiny Tapeout precheck (`ExtendPowerStripes` for power, LVS, IR-drop, KLayout DRC).
- **Pins:** 24 digital pins (`ui_in[7:0]`, `uo_out[7:0]`, `uio_in[7:0]`, `uio_out[7:0]`, `uio_oe[7:0]`) plus `clk`, `rst_n`, `ena`. 1.2V core, 3.3V digital I/O on demo board. No analog pads.
- **Clock & Timing:** Demo board RP2350 drives a clean 60 MHz clock (~10 ns pad+mux round trip, ~66 MHz max output toggle). Target a clock frequency that closes STA cleanly after place-and-route.
- **Reset & Loading:** ASIC flip-flops do NOT initialize to 0, and deselected designs are powered down. Every state register must reset cleanly via `rst_n`, and firmware must be loadable from a host (e.g., demo board RP2350).
- **Goal:** A genuinely reprogrammable protocol emulator (NOT hardcoded UART/SPI/I2C peripherals). Must include an assembler/toolchain + protocol firmware. Start with UART, SPI (modes 0-3), I2C (100/400 kHz); stretch toward JTAG/SWD/CAN/PS2/low-speed USB/10BASE-T.

## Team & Explanation Style
- **Team:** Arush (lead/environment host), Raghav, Himanshi, Piyush, Atharva, Tanush (2nd-year EE students at IIT Delhi).
- **Background:** Comfortable with Digital Electronics (gates, MUXes, flip-flops, shift registers, counters, FSMs), Signals & Systems, and Python. No formal VLSI/Verilog course yet; skip semiconductor device physics and explain RTL/timing concepts in Digital Electronics terms.
- **Updates:** We coordinate in Microsoft Teams. When asked for a team update, output concise markdown bullets ready to copy-paste into Teams.

## Toolchain & Verification Loop (GitHub Codespaces Ubuntu)
- **Installed tools:** `iverilog`, `verilator`, `yosys`, `cocotb`, `z3-solver`, `python3`, `make`.
- **Synthesizability rule:** Write clean, synthesizable Verilog (`src/`). Avoid unintended latches, initial blocks for ASIC state, or unsynthesizable delays.
- **Test every change:** After editing RTL, run `cocotb` tests in `test/` AND run a quick `yosys` synthesis check (`yosys -p "read_verilog src/*.v; synth -top <top>; stat"`) to catch synthesis warnings and track cell count early.
- **Waveforms:** Generate `.vcd` or `.fst` dumps in tests so we can inspect signals in the Vaporview VS Code extension.
- **AI Transparency Log:** Jane Street explicitly permits AI tools and asks how they were used in the write-up. Keep `docs/ai_usage_log.md` updated at major milestones.
