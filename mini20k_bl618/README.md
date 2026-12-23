# MiSTle Mini20k - BL618

This is a minimal yet complete and fully integrated MiSTle board based on the
[Gowin GW2AR-LV18QN88C8/I7](https://www.gowinsemi.com/en/product/detail/38/) FPGA
(the same one as on the Tang Nano 20k) and the
[BL618](https://en.bouffalolab.com/) Microcontroller
(same as on the Tang boards but more GPIO). It runs all the Cores developed for the
by the MiSTle project for the Tang Nano 20k including the NanoMig Amiga AGA core and
the MiSTeryNano Atari STE core.

![Board Photo](mini20k_bl618.png)

The board features:

- [Gowin GW2AR-LV18QN88C8/I7](https://www.gowinsemi.com/en/product/detail/38/) FPGA
  - 8MB SDRAM inside the FPGA
  - 8MB external SPI flash
- [Bouffalolab BL618](https://aithinker-static.oss-cn-shenzhen.aliyuncs.com/docs/Public%20Document%20Center/WiFi/ai_m61/ChipManual/bl616_bl618_ds_en_2.5_open_.pdf) Microcontroller
  - [Ai-M61-32SU](https://aithinker-static.oss-cn-shenzhen.aliyuncs.com/docs/Public%20Document%20Center/WiFi/ai_m61/Specification/Ai-M61-32SU_V1.1.0%20Specification-20231117.pdf) module (BLOFN8IR4OD)  
  <img src="Libraries/top.jpg" alt="mod_top" width="20%">
  <img src="Libraries/bottom.jpg" alt="mod_bot" width="20%">
  <img src="Libraries/antenna.avif" alt="IPEX Gen 1 antenna" width="10%">
  - 532 KByte SRAM and 4MB PSRAM
  - 8MB external SPI flash
  - WIFI 6 / BT, requires external IPEX gen 1 patch antenna
- BL618 USB 2.0 HS multiplexed in between USB-C connector for programming and USB-Hub
- HDMI connector
- 4 port USB hub providing four USB-A peripheral connectors
- Micro SD card slot
- 3 way rocker switch for menu control
- LEDs
  - white MPU controlled status led
  - green core controlled LED (e.g. Amiga power led)
  - yellow core controlled LED (e.g. Amiga floppy led)
  - red core controlled LED (e.g. Amiga HDD led)
- Core controlled button (e.g. Amiga Reset)
- Optional
  - 4 pin grove connector for e.g. [MIDI](https://docs.m5stack.com/en/unit/Unit_MIDI)
  - Buzzer/drive sound connector
  - MPU UART debug connector (openOCD JTAG prepared)

## Hardware

The full schematics are available in KiCAD format and as [PDF](mini20k_bl618.pdf)
as well as the board design files [PDF](mini20k_bl618-F_Cu.pdf).

The project library tables use KiCad 10's standard symbol libraries and the
custom libraries in `Libraries/`. The `KICAD10_SYMBOL_DIR` path must point to
the installed KiCad symbol libraries.

![PCB Photo](mini20k_bl618.png)

## Cases

The Mini20k comes with a very basic [case designed in FreeCAD](mini20k_case.FCStd).
This can be used directly or as a basis for custom cases. This case requires four M2.5*8
sheet metal screws and four short pieces of 2mm plastic light guides for the LEDs.

![Case Photo](mini20k_cased.jpg)

Alternally a [stand design](mini20k_stand.FCStd) is available that protects the
open PCB when doing development work providing full access to the board and all
its connectors.

![Stand Photo](mini20k_bl618.png)


## Flashing

The board runs a custom version of the [bl616 variant](https://github.com/MiSTle-Dev/FPGA-Companion/tree/main/src/bl616) of the [MiSTle FPGA Companion](https://github.com/MiSTle-Dev/FPGA-Companion).

The FPGA Companion needs to be built with

   ```cmake -DBOARD=MINI20KBL618 ..```
   
The Companion will then act as the regular support device during
runtime but will also provide USB/JTAG functionality for setup and
flashing from a PC.

The 3 way rocker switch acts as the Pico boot button during power-up and
keeping it pressed during that will bring the RP2350 into flash mode.

