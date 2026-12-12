---
title: Component Selection
---

# Component Selection

The teacher-approved motor change removes four TCST2103 optical interrupters and their emitter resistors. The website's visual theme is retained; the current circuit is **Revision D**.

<div class="component-cards" markdown>
<div class="component-card" markdown><div class="number">OFF-BOARD · 2 MOTORS</div>
### E-S Motor 25SG-370CA-78-EN
12 V gear motor, 108 rpm, integrated two-channel magnetic encoder. The encoder receives 5 V from this board. On the tested harness, the red and white winding leads go to the motor driver. Verify wiring by function before connecting a replacement.

[Teacher's exact motor listing](https://www.robotshop.com/products/e-s-motor-25dx54l-12v-gear-motor-with-magnetic-encoder-108-rpm) · [Encoder wiring document](https://cdn.robotshop.com/rbm/a00a7635-653b-4220-aac9-b0c23c5c5e2c/7/7ef8b36b-a206-40b0-a32b-885875d30965/ba82ad34_25SG-370CA-encoder.pdf)
</div>
<div class="component-card" markdown><img src="../../static/parts/nano.jpg" alt="Curiosity Nano reference photo" width="160"><div class="number">A1 · 1 MODULE</div>
### PIC18F57Q43 Curiosity Nano
Existing DM164150 module; two 1×28 sockets, 2.54 mm pitch, 15.24 mm row spacing. External regulated 5 V enters VTG; VOFF is grounded.
</div>
<div class="component-card" markdown><img src="../../static/parts/mcp6004.jpg" alt="MCP6004 reference photo" width="160"><div class="number">U2 · DIP-14</div>
### MCP6004-I/P
Four rail-to-rail unity buffers preserve the encoder logic swing after the RC filters. All four amplifiers are used.

[Manufacturer datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf)
</div>
<div class="component-card" markdown><img src="../../static/parts/hc14.jpg" alt="HC14 reference photo" width="160"><div class="number">U3 · DIP-14</div>
### SN74HC14N
Four Schmitt inverter channels, with two unused inputs pulled low individually through 10 kΩ. Both phases are inverted.

[TI datasheet](https://www.ti.com/lit/ds/symlink/sn74hc14.pdf)
</div>
</div>

## Power and connectors

U1 is the class **HTC LM7805**, marking 317, selected as TO-220 with 1 IN / 2 GND / 3 OUT. J1 selects the PJ-102AH center-positive 2.1 mm barrel-jack footprint; verify the actual adapter and class part. F1 selects 5×20 mm cartridge clips and a provisional 500 mA fast fuse, subject to measured current and kit compatibility. J2/J3 are four-way 5.08 mm screw terminals, and J6 is a keyed 2×4 2.54 mm IDC header. Do not substitute parts by appearance without checking pin assignments and dimensions.

## PIC signal plan

| Function | PIC pins | Requirement |
| --- | --- | --- |
| Motor 1 A/B | RB0 / RB1 | Digital encoder inputs |
| Motor 2 A/B | RB2 / RB3 | Digital encoder inputs |
| UART TX / RX | RC6 / RC7 | PPS and 5 V receiver compatibility |
| Debug LED / button | RA3 / RA4 | RA3 active-high output and RA4 active-low input |
| Auxiliary header | RA0 / RA1 | Available for debug |

The firmware counts both encoders. Counts-per-revolution calibration remains pending. The supplier attachment and listing give conflicting pulse counts. See the [schematic](../04-Schematic/schematic.md), [PCB page](../06-PCB-Design/PCB-Design.md) and [current BOM](../03-BOM/BOM.md).

## Final major components

| Component | Role and selection rationale |
| --- | --- |
| Two 25SG-370CA-78-EN gearmotors | Integrated quadrature encoders provide direction and relative motion with fewer mechanical parts than external interrupters. |
| PIC18F57Q43 Curiosity Nano | Reads both A/B pairs, provides USB debugging and sends position counts to the team controller. |
| MCP6004-I/P | Four unity-gain buffers isolate the RC filters from the following logic stage. |
| SN74HC14N | Schmitt thresholds turn slow or noisy transitions into clean logic edges for the PIC. |
| HTC LM7805 | Provides a regulated local 5 V rail for the Nano and both encoder sensors. |

## Final PIC configuration

The delivered MPLAB X project configures the PIC registers directly in main.c. The project contains no MCC-generated configuration. The oscillator is HFINTOSC at 64 MHz, the watchdog is off, and low-voltage programming is enabled. RB0–RB3 are digital inputs, sampled together for quadrature decoding. RA3 drives D2 and RA4 reads SW1. UART1 TX is assigned to RC6 using PPS at 115200 baud, 8N1. Timer0 uses Fosc/4, a 1:128 prescaler, and a 1:5 postscaler with TMR0H = 249 for a nominal 10 ms service interval. The latest source and project settings are in [Microcontroller Code](../07-Microcontroller-Code/index.md).