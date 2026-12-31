# From Gates to Gateway with RISC-V

**RISC-V processors in Chisel and MicroPython on the iCESugar-Pro: a laboratory book**

This book follows one processor from its description to its use. You describe RISC-V processors in
**Chisel**, verify them instruction by instruction against a reference model, synthesize them for a
**Lattice ECP5** FPGA with open tools, and then turn the best of them into a **stand-alone computer**
with an HDMI screen, a USB keyboard, an SD card and **MicroPython**. Finally you connect that computer
to the Internet, to sensors and to a LoRa radio.

Every layer is open: the instruction set, the hardware description, the simulators, the FPGA flow from
Yosys and nextpnr to the bitstream, and the software. **No step is a black box.**

```
  Applications   shell, editor, menu · sockets, HTTP, MQTT · LoRa stations · sensors     Part C
  Language       MicroPython 1.25 with @micropython.asm_rv32 · C drivers                C1, C2
  System         boot ROM · caches · SDRAM · HDMI text layer · USB host · SD · UART/SPI/I2C
  Processor      RV32I / RV32IM / RV32IMF · 1, 2 or 5 stages · one Chisel generator     Part A
  Tools          sbt + Chisel · chiseltest · GTKWave · Yosys · nextpnr-ecp5 · ecppack
  FPGA           Lattice ECP5 LFE5U-25F on the iCESugar-Pro · 32 MB SDRAM · PMOD headers
```
<p align="center">
  <img src="images/Computer.all.png" width="600" alt="The 1-, 2- and 5-stage datapaths">
  <br><em>Figure 1 : The Computer from SmartComputerLab </em>
</p>
<p align="center">
  <img src="images/From.Gates.to.Processors.and.Computer.png" width="600" alt="The 1-, 2- and 5-stage datapaths">
  <br><em>Figure 2. The Book on Amazon.com</em>
</p>
---

## Contents of the book

| Chapter | Pages | What it covers |
|---|---|---|
| About the Book | 2 | aims, the two parts, what makes the book different, who it is for |
| Introduction | 10 | RISC-V and its ecosystem; the open hardware tools; the plan of the labs; outcomes and equipment |
| **Part A · The Processor labs** | 1 | overview of the four labs and their key numbers |
| Lab A1 · RV32I, one stage | 9 | encoding, datapath, critical path, traps, Chisel generators, a first test |
| Lab A2 · RV32IM, two stages | 7 | pipeline register, branch penalty, DSP multiplier, 34-cycle divider, stalls |
| Lab A3 · RV32IMF, five stages | 7 | forwarding, load-use stall, IEEE 754, sequential FPU, scheduling code |
| Lab A4 · Synthesis and comparison | 8 | ECP5 resources, Yosys and nextpnr, critical paths, seeds, CPI × clock |
| **Part C · The Computer labs** | 1 | the computer, where the modules plug in, the thread of the four labs |
| About the Computer | 1 | the computer at a glance |
| Lab C1 · The Computer and Python | 12 | text-mode HDMI, terminal, USB keyboard, files; shell, editor, menu |
| Lab C2 · MicroPython and assembly | 10 | RV32 functions inside Python, calling convention, cycle counts |
| Lab C3 · Sockets | 22 | TCP and UDP over WiFi (ESP32-C3) and Ethernet (W5500) with the same code |
| Lab C4 · LoRa and I2C sensors | 13 | sensors read by their registers, chirps and spreading factor, AES, a gateway |

Every lab has the same structure: **aims, equipment, background, the design or the project, how it
was verified, preparation, lab work in parts, report questions, reference tables**. The Computer labs
add worked examples, exercises and a section for when something does not work.

---

## Part A · The Processor labs

One parametrized Chisel source generates **nine RISC-V processors**: three instruction sets times three
pipeline depths, chosen by one line.

```scala
val core = RvCore(CoreConfig(isa = "IM", stages = 2))   // RV32IM, IF | EX
```

|          | RV32I      | RV32IM     | RV32IMF               |
|----------|------------|------------|-----------------------|
| 1 stage  | **Lab A1** |            |                       |
| 2 stages |            | **Lab A2** |                       |
| 5 stages |            |            | **Lab A3** (Part C)   |

The decoder, ALU, register files, multiplier, divider and FPU are shared; only the pipeline shell
changes. All nine cores have the same ports, run the same programs, and pass the same tests **in
lockstep** with an instruction-set reference model: after every instruction both must agree on the PC,
the register written and its value. Lab A4 synthesizes them for the LFE5U-25F and compares them.

| Processor              | LUT4   | Fmax     | sort CPI | MIPS |
|------------------------|--------|----------|----------|------|
| RV32I, 1 stage (A1)    | 7,754  | 21.4 MHz | 1.00     | 21.4 |
| RV32IM, 2 stages (A2)  | 7,987  | 21.0 MHz | 1.20     | 17.5 |
| RV32IMF, 5 stages (A3) | 12,727 | 27.8 MHz | 1.52     | 18.3 |

*LUT4 of the core alone; Fmax of the core with 1 KiB memories (Yosys + nextpnr-ecp5, seed 1);
MIPS = Fmax / CPI. All nine configurations are in Lab A4.*

The best CPI does not make the fastest processor, an extra stage does not always raise the clock, and
the FPU roughly doubles the core. Without F, the 5-stage cores reach about 39 MHz and are the fastest
of all nine. The 5-stage RV32IMF is kept for the computer: it computes floats in hardware and still
meets the 25 MHz of the system.

---

## Part C · The Computer labs

Plug an HDMI monitor, a USB keyboard and a microSD card into the iCESugar-Pro, power it, and a
MicroPython prompt appears on the screen. You write programs in the built-in editor, save them on the
card and start them from a shell or a menu. The PC is needed only to build and flash.

| Part        | How it is built |
|-------------|-----------------|
| Processor   | the RV32IMF 5-stage pipeline of Lab A3, with its FPU, at 25 MHz |
| Memory      | 32 MB SDRAM behind 8 KiB instruction and data caches; boot ROM; 4 MiB Python heap |
| Screen      | HDMI 640 × 480 or 1280 × 720: 80 × 30 text layer (8 × 16 font, 16 colours, hardware cursor and scrolling) over 320 × 180 graphics |
| Keyboard    | low-speed USB keyboard through a USB host written in Chisel; QWERTY and AZERTY |
| Disk        | microSD, FAT32 or exFAT, mounted at `/sd` |
| Software    | MicroPython 1.25 with the inline RV32 assembler; shell, editor, menu, demos |
| Network     | WiFi through an ESP32-C3 on a UART, or Ethernet through a W5500 on SPI; `socket` API |
| Radio       | SX1276/78 LoRa modem with AES-128; I2C bus for SHT40, SGP30, MAX44009, BH1750, BMP280 |
| In the FPGA | about 18,400 LUTs (75 % of the LFE5U-25F), 35 of 56 block RAMs |

### Where things plug in

| PMOD | Module |
|------|--------|
| P5   | USB host module (left spot): the keyboard |
| P2   | ESP32-C3 on UART1 (WiFi, Lab C3) |
| P3   | SPI port: W5500 (Ethernet, C3) **or** SX1276/78 (LoRa, C4) |
| P6   | SD card module (left spot, turned round); I2C bus (right spot, row A): CardKB and sensors |

---

## Projects

| Archive | Part | Contents |
|---|---|---|
| `rv32_param_core.zip` | A | the Chisel generator of the nine cores, the reference model, the lockstep tests, example programs, synthesis scripts and reference logs |
| `icesugar_pro_computer.zip` | C | the computer for a 640 × 480 monitor: Chisel hardware, boot ROM, MicroPython port and modules, simulations and checks, **ready-made flash file** |
| `icesugar_pro_computer_720p.zip` | C | the same computer for a 1280 × 720 monitor |

Work in a copy and keep the reference: when something stops working, it tells you whether the fault is
in your change.

---

## Quick start

### Part A: simulate and synthesize the processors

Requirements: a JDK (11 or later) and sbt; sbt downloads Chisel.

```bash
cd rv32_param_core
```

```bash
sbt "runMain rv32i.Emit all"
```

```bash
sbt test
```

```bash
sbt "testOnly *rv32im_2stage"
```

The first command writes the Verilog of the nine cores to `generated/`; the second runs every test on
every configuration; the third runs one configuration. For Lab A4, install Yosys and nextpnr-ecp5
(OSS CAD Suite, or the YoWASP Python packages) and run the script in `synth/` for one configuration.

### Part C: run the computer

1. Wire the modules as in the table above (USB keyboard and SD card at least).
2. Plug the iCESugar-Pro into a PC: a drive called **iCELink** appears.
3. Copy `fpga/icesugar_pro_computer.bin` (bitstream and MicroPython in one file) onto it.
4. Connect the HDMI monitor and press a key: the prompt appears.

```python
>>> ls()
>>> edit('hello.py')
>>> run('hello.py')
>>> menu()
```

To rebuild from source, see section 8 of the project `README.md`: the boot ROM, MicroPython (RISC-V
GCC and the MicroPython 1.25 sources) and the bitstream (sbt, Yosys, nextpnr-ecp5, ecppack).

---

## Equipment

| Labs     | You need |
|----------|----------|
| A1 to A3 | a PC only: the processors are simulated |
| A4       | a PC; the iCESugar-Pro for the optional part on the board |
| C1, C2   | iCESugar-Pro (LFE5U-25F) and USB-C cable; HDMI monitor; PMOD-USBHOST with a low-speed USB keyboard; PMOD-SDCARD with a microSD card |
| C3       | also an ESP32-C3 board and a 2.4 GHz WiFi network; a W5500 module and an Ethernet cable |
| C4       | also I2C sensor modules and two SX1276 (868 MHz) or SX1278 (433 MHz) LoRa modules with antennas |

## Software

| Step | Open-source tool |
|---|---|
| Hardware description | Chisel (Scala), generating Verilog |
| Simulation | chiseltest; CXXRTL / Verilator; GTKWave |
| Synthesis | Yosys (`synth_ecp5`) |
| Place and route | nextpnr-ecp5 |
| Bitstream | ecppack (Project Trellis) |
| Software | RISC-V GCC, MicroPython 1.25 |

Every tool runs on Linux, macOS and Windows.

---

## What was verified

- **Part A:** all nine configurations pass the lockstep test suite against the reference model. The
  cycle counts in Labs A1 to A3, and the predictions of their exercises, were measured on the
  simulated cores. The synthesis of the three lab processors was repeated with current Yosys and
  nextpnr and reproduced the reference results exactly.
- **Part C:** both computers meet timing (25 MHz system clock). The text layer, the USB host, the SD
  port and the ESP32-C3 UART have RTL tests; the whole system boots MicroPython in simulation, and
  system checks with models of the external modules (SD card, ESP32-C3 bridge, W5500, SX127x, I2C
  sensors) exercise the shell, the file system, the assembler, the sockets, LoRa and the sensors.
- **On the board:** earlier versions of the computer were run on the iCESugar-Pro. The current wiring
  (SD card and I2C bus on P6) has been built and checked in simulation but not yet tested on the board.

---

## Who it is for

A one-semester laboratory course in computer architecture or digital design, at bachelor or master
level, and readers who learn on their own. You should know the basics of digital design, a little
Scala and enough Python to read a short program. RISC-V, Chisel, the FPGA tools and MicroPython are
introduced as they are needed.

## Further reading

- *The RISC-V Instruction Set Manual*, Volumes I and II, RISC-V International.
- K. Asanović, D. Patterson, *Instruction Sets Should Be Free: The Case for RISC-V*, UC Berkeley, 2014.
- D. Patterson, A. Waterman, *The RISC-V Reader: An Open Architecture Atlas*, 2017.
- D. Patterson, J. Hennessy, *Computer Organization and Design, RISC-V Edition*.
- M. Schoeberl, *Digital Design with Chisel* (free online).

> By the end you will have designed a processor, compared it with its alternatives on a real FPGA,
> used it as a computer, written its machine code, and connected it to the Internet and to a radio:
> from the gates to the gateway.
