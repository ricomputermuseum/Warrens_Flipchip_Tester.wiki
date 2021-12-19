# Welcome to Warren's Flipchip Tester wiki!

## The original parallel port version

Warren Stearn's original wire-wrap prototype FlipChip tester was interfaced to a PC parallel port. The C code that Warren wrote used porttalk to get to the parallel port and bit-bashed 5x SPI buses running at 140 kHz connected to the SPI GPIO chips on the tester. This worked fine as long as you like to work with a CLI, had a real parallel port on your PC, and were not running an OS newer than Windows 7.

![Warren's_FlipChip_Tester_Top](https://so-much-stuff.com/pdp8/repair/fc-tester/Warren's_FlipChip_Tester_Top.jpg)
![Warren's_FlipChip_Tester_Bottom](https://so-much-stuff.com/pdp8/repair/fc-tester/Warren's_FlipChip_Tester_Bottom.jpg)

Warren passed away in 2017 and in 2018 his FlipChip tester software and design were put in the public domain. [Vince Slyngstad made an Eagle PCB design of the original FlipChip tester](http://svn.so-much-stuff.com/svn/trunk/Eagle/projects/Stearns%20Tester/) that still uses the PC parallel port interface and Warren's original software.

## Hardware Modifications to the original design to support a USB interface

Since PCs with parallel ports are scarce we modified Vince's PCB by cutting and jumpering traces to bus all of the SPI GPIO chips together, and to configure each SPI GPIO chip with a unique hardware address.

### These modifications set the SPI Hardware Addresses of each IC to match the IC number.

	Add 10k pullup from IC1-15 to Vdd.
	Add Ground to IC1-16, 17.
	Add 10k pullup from IC2-16 to Vdd.
	Add Ground to IC2-15, 17.
	Add 10k pullup from IC3-15, 16 to Vdd.
	Add Ground to IC3-17.
	Add 10k pullup from IC4-17 to Vdd.
	Add Ground to IC4-15, 16.
	Add 10k pullup from IC5-15, 17 to Vdd.
	Add Ground to IC5-16.

The USB/SPI cable to interface the PC to the FlipChip tester is an FTDI C232HM-DDHSL-0. Digi-Key, Farnell, and Mouser usually have lots of them in stock for about $40. You can find technical details on the USB/SPI cable here: http://www.ftdichip.com/Products/Cables/USBMPSSE.htm

### Implementing the FlipChip tester code with Visual Studio

You must replace the standard Windows driver for the USB/SPI cable with the FTDI D2XX driver. You can download the Windows D2XX driver and installation guide here: http://www.ftdichip.com/Drivers/D2XX.htm

The FTDI LibMPSSE-SPI library provides the SPI protocol for this application. A wrapper library, FTD2XX_NET.dll, provides an interface between this managed code application and the unmanaged code LibMPSSE-SPI library. Both the libMPSSE.dll and libMPSSEWrapper.dll files need to be in the same directory as the Warrens_Flipchip_Tester.exe file.

The FlipChip Tester needs to be supplied with +5V to power the FlipChip and the SPI GPIO chips.

The toggle switch needs to be set towards the right to enable +5V power to the FlipChip. The amber LED will illuminate when the +5V power to the FlipChip is on. You should turn off the +5V when installing or removing a FlipChip.

The Green LED will turn on at the beginning of a test, and will stay on as long as no faults are found. The Yellow LED will illuminate when a test is running. The Red LED will illuminate if a fault is found during a test.

## FTDI SPI Performance Issue

We noticed that the performance of the SPI bus was significantly less than expected. We wrote a C# application SpitestGui to talk to a MCP23S17 SPI GPIO parts using a C232HM-DDHSL-0 cable so we could measure the SPI performance.

During a SPI register write the SPI CS goes active (low),
The SPI bus is idle for 243 us,
The SPI SK, SO, and DI signals are active for 16 us,
The SPI bus is idle for 243 us,
The SPI SK, SO, and DI signals are active for 16 us,
The SPI bus is idle for 1300 us,
The SPI CS goes inactive (high). 

With this timing we can only get one SPI transaction every 2.0 ms. During the 2 ms transaction the SPI bus is idle for more than 1300 us. Using this time we can only utilize 1.6% of the SPI bus bandwidth.

Rewriting the FTDi SPI library to delete the delays would dramatically improve the SPI performance and the performance of the FlipChip tester.

## Windows C# FlipChip Tester Software

Copyright (C) 2018-2021, The Rhode Island Computer Museum

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program.  If not, see <https://www.gnu.org/licenses/>.

Author(s):
    Michael Thompson <mike@ricomputermuseum.org>