<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

> **Status:** early placeholder. The architecture and pinout below are provisional and will change as the RTL is written.

## How it works

The General-Purpose Protocol Emulator is a small, reprogrammable micro-sequencer built for the Jane Street Protocol
Emulator challenge. Instead of hardcoding UART, SPI or I2C peripherals in silicon, the chip runs firmware that a
host loads at runtime. The firmware drives and samples the I/O pins cycle by cycle, so the same hardware can speak
many different serial protocols.

Planned blocks:

- **Program memory** loaded over a simple serial interface from the host (e.g. the demo board's RP2350).
- **Sequencer core** with a small instruction set tuned for bit-level I/O: set/clear/toggle pins, wait for edges,
  shift data in and out, count loops and delay for precise numbers of clock cycles.
- **Pin interface** with firmware-controlled direction on the bidirectional pins, so open-drain protocols like I2C work.
- **Toolchain:** a Python assembler/disassembler plus protocol firmware for UART, SPI (modes 0-3) and I2C
  (100/400 kHz), with stretch goals such as JTAG, SWD, CAN, PS/2 and low-speed USB.

## How to test

1. Hold `rst_n` low, then release it.
2. Assemble a firmware image with the project assembler and stream it into program memory over the `LOAD_*` pins.
3. Raise `RUN` to start the firmware, then talk to the emulated protocol on the `OUT*`, `IN*` and `GPIO*` pins.

Detailed loader timing and example firmware will be added once the RTL is finalized.

## External hardware

None required beyond the Tiny Tapeout demo board. Protocol testing can use a logic analyzer or any
UART/SPI/I2C device connected to the PMOD headers.
