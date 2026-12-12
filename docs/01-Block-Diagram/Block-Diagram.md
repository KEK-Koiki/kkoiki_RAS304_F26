---
title: Block Diagram
---

# Block Diagram

Revision D monitors the two teacher-supplied motors through their integrated Hall encoders. Each motor contributes A/B quadrature signals.

![Revision D signal and power paths](encoder-revd.svg)

1. The motor driver powers the winding pair separately, keeping motor current off the sensor carrier. On the tested harness, red and white spun the motor.
2. This board supplies +5 V and common ground to both encoder sensors through J2/J3, so both sensors use the same regulated reference.
3. Four A/B signals pass through pull-ups, 1 kΩ / 1 nF RC filters, MCP6004 buffers and HC14 Schmitt inverters to reject noise and give the PIC clean digital edges.
4. RB0–RB3 receive the conditioned signals. Firmware counts transitions and determines direction so the controller can track joint motion.
5. RC6 sends both counts to the team controller through JP1 and J6 pin 1. J6 pin 8 supplies the common reference. RC7 is wired to J6 pin 2 for RX.

A 9 V barrel input, fuse and HTC LM7805 produce the local 5 V rail. The Nano uses VTG with VOFF grounded for external-powered USB operation. See the [schematic](../04-Schematic/schematic.md) for pin-level details and [PCB Design](../06-PCB-Design/PCB-Design.md) for fabrication files.

[Editable block diagram source (ZIP)](RevD-Block-Diagram-Source.zip)
