## How it works

SoCratics is a programmable protocol emulator: a small instruction-set
processor whose instruction set is built around pin reads, pin writes, and
cycle-exact waits. The protocol is not fixed in silicon; it lives in a program
loaded into on-chip program memory. The core fetches one instruction per cycle,
executes pin operations on the eight bidirectional pins, and uses a hardware
cycle counter to generate the exact delays required by UART, SPI, and I2C
bit-banging.

Because the protocol is firmware, the same die can be reprogrammed after
fabrication to speak a different protocol or to fix a timing bug. The design
targets UART, SPI, and I2C first; low-speed USB and 10 Mbit Ethernet are
stretch goals.

## How to test

1. Reset the design with `rst_n` low, then release it.
2. Load a protocol program through the programming interface described in the
   repository README.
3. Select the protocol on `ui[2:0]` and assert `ui[3]` (START) to begin
   emulation. Assert `ui[4]` (STOP) to halt.
4. Connect a USB-UART adapter, an SPI peripheral, or an I2C sensor to `uio[7:0]`
   and observe the generated waveforms with a logic analyzer.
5. For a quick smoke test, load the UART loopback example: bytes written to
   `uio[0]` (TX) are echoed back on `uio[1]` (RX) at the configured baud rate.

## External hardware

- USB-UART adapter (FT232RL or CP2102) for UART tests
- 8-channel logic analyzer for SPI and I2C verification
- 4.7 kOhm I2C pull-up resistors when testing I2C
