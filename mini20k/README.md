# MiSTle Mini20k

This is a minimal yet complete and fully integrated MiSTle board based on the
[Gowin GW2AR-LV18QN88C8/I7](https://www.gowinsemi.com/en/product/detail/38/) FPGA
(the same one as on the Tang Nano 20k) and the
[RP2350](https://en.wikipedia.org/wiki/RP2350) Microcontroller
(the same one as on the Raspberry Pi Pico2). It runs all the Cores developed for the
by the MiSTle project for the Tang Nano 20k including the NanoMig Amiga AGA core and
the MiSTeryNano Atari STE core.

![Board Photo](mini20k_stand.jpg)

The board features:

- [Gowin GW2AR-LV18QN88C8/I7](https://www.gowinsemi.com/en/product/detail/38/) FPGA
  - 8MB SDRAM inside the FPGA
  - 8MB external SPI flash
- [RP2350](https://en.wikipedia.org/wiki/RP2350) Microcontroller
  - 8MB external SPI flash
- HDMI connector
- 4 port USB hub providing four USB-A peripheral connectors
- Micro SD card slot
- 3 way rocker switch for menu control
- LEDs
  - white rp2350 controlled status led
  - green core controlled LED (e.g. Amiga power led)
  - yellow core controlled LED (e.g. Amiga floppy led)
  - red core controlled LED (e.g. Amiga HDD led)
- Core controlled button (e.g. Amiga Reset)
- Optional
  - 4 pin grove connector for e.g. [MIDI](https://docs.m5stack.com/en/unit/Unit_MIDI)
  - Buzzer/drive sound connector
  - RP2350 SDW/UART debug connector

## Hardware

The full schematics are available in KiCAD format and as [PDF](mini20k_sch.pdf)
as well as the board design files [PDF](mini20k_pcb.pdf).

![PCB Photo](mini20k_pcb.jpg)

## Cases

The Mini20k comes with a very basic [case designed in FreeCAD](mini20k_case.FCStd).
This can be used directly or as a basis for custom cases. This case requires four M2.5*8
sheet metal screws and four short pieces of 2mm plastic light guides for the LEDs.

![Case Photo](mini20k_cased.jpg)

Alternally a [stand design](mini20k_stand.FCStd) is available that protects the
open PCB when doing development work providing full access to the board and all
its connectors.

![Stand Photo](mini20k_stand.jpg)


## Flashing

The board runs a custom version of the [rp2040 variant](https://github.com/MiSTle-Dev/FPGA-Companion/tree/main/src/rp2040) of the [MiSTle FPGA Companion](https://github.com/MiSTle-Dev/FPGA-Companion).

The FPGA Companion needs to be built with

   ```cmake -DBOARD=MINI20K ..```
   
The Companion will then act as the regular support device during
runtime but will also provide USB/JTAG functionality for setup and
flashing from a PC.

The 3 way rocker switch acts as the Pico boot button during power-up and
keeping it pressed during that will bring the RP2350 into flash mode.

