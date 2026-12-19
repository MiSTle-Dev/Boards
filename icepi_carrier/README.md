# MiSTle Icepi Carrier

This is a carrier/base board for the [Icepi-Zero](https://github.com/cheyao/icepi-zero).
It adds the FPGA Companion with its USB ports and two classic Dsub9 joystick ports.

The IcePi mounts face down onto the carrier which will then provide the IcePi with an
[RP2350 as FPGA Companion](https://github.com/MiSTle-Dev/FPGA-Companion), two DB9
joystick/mouse ports and a few LEDs.

![With icepi](icepi_carrier.jpg)

> [!WARNING]
> The IcePi Zero needs to be mounted face down. Otherwise the IcePi and/or the carrier
> board may be damaged!

This carrier board is supported by the [Lattice/IcePi port of NanoMig](https://github.com/MiSTle-Dev/NanoMig/tree/main/src/lattice/icepi-zero). 

> [!IMPORTANT]
> The 3.3V voltage regulation of the IcePi is being used for the carrier as well. This means
> that the RP2350 on the carrier will not work without the IcePi installed.

The RP2350 on the IcePi Carrier runs the [PICO2 variant of the FPGA Companion firmware](https://github.com/MiSTle-Dev/FPGA-Companion/tree/main/src/rp2040) which is configured like so:

```
$ cd FPGA-Companion/src/rp2040
$ mkdir build
$ cd build
$ cmake -DBOARD=PICO2 ..
...
$ make
```

The resulting ```fpga_companion.uf2``` can be copied via USB to the Carrier.

![Without icepi](icepi_carrier_empty.jpg)

See the [schematics](icepi_carrier_sch.pdf) and the [board layout](icepi_carrier_pcb.pdf).

![Without icepi](icepi_carrier_pcb.jpg)

## Using the carrier as JTAG programmer

The FPGA Companion running on the Carrier is also being used with
boards that unlike the Iecpi don't come with a seperate JTAG
programming interface. In these cases the RP2350 running the Companion
firmware also acts as a JTAG interface to the PC. The Carrier board
has the necessary JTAG signals routed to four test pads on the PCBs
bottoms side and so has the Icepi itself. It's thus possible to solder
wires from the Carrier to the Icepi creating the necessary JTAG
connection between both. Four wires are needed for ```TCK```,
```TMS```, ```TDI``` and ```TDO```. In the example below these are
blue for ```TCK```, orange for ```TMS```, yellow for ```TDI``` and
green for ```TDO```.

![JTAG on Carrier](jtag_carrier.jpg)
![JTAG on Icepi](jtag_icepi.jpg)

The Carrier then needs to run a Companion variant that has support for
JTAG enabled. E.g. the MSP2_20K variant provides this, so you need to
flash the Companion variant ``M̀SP2_20K``` board to your Carrier.  All
the remaining functionality will stay intact. You can get a version
like that e.g. [here](https://github.com/MiSTle-Dev/FPGA-Companion/releases/download/v1.4.33/fpga_companion_MSP2_20K.uf2).

You can then use openFPGAloader with the IcePi connected to the PC
(only) through the Carriers USB. Note, that you _must not_ specify the
pins as you would do when using the IcePi's own USB interface:

```
$ openFPGALoader --detect
No cable or board specified: using direct ft2232 interface
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
index 0:
        idcode 0x41112043
        manufacturer lattice
        family ECP5
        model  LFE5U-45
        irlength 8
```

Flashing also works:

```
$ openFPGALoader -f NanoMig_ICEPI_XL.bit 
write to flash
No cable or board specified: using direct ft2232 interface
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Open file DONE
Parse file b3bdffff
DONE
Enable configuration: DONE
SRAM erase: DONE
JEDEC ID: 0xef4018
Detected: Winbond W25Q128 256 sectors size: 128Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 0007a000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
Refresh: DONE
```

As a bonus, flashing and SRAM loading is significantly faster with the Carrier.

## Production

![Render with icepi](icepi_carrier_render.jpg)

![Render without icepi](icepi_carrier_empty_render.jpg)

This board can be manfactured through [JLCPCBs assembly service](http://jlcpcb.com) using the [production data](production). The production data does not include the pin header/socket required to mount the IcePi as this needs to match what's mounted on the IcePi itself.

## History

  - V1.0: Initial version
  - V1.0a: Replaced ws2812b with slightly bigger one with better availability at JLC

