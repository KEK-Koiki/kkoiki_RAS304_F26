# Hardware V2.0

Rev D proved that the PIC could track both motor encoders and detect changes in direction. A second revision would focus on signal integrity, predictable power-up, and faster troubleshooting. The [Rev D schematic](../04-Schematic/schematic.md) shows the starting circuit.

## Encoder wiring and input conditioning

The J2 and J3 inputs use pull-ups, RC filters, MCP6004 buffers, and SN74HC14 Schmitt inverters. Keep the four conditioned test points and add clearly labeled probe pads ahead of the filters. That gives a technician a way to distinguish a harness fault from a conditioning fault before testing firmware. Add keyed encoder connectors with strain relief and mark every pin by function. The off-board motor winding pair should remain physically separate from the sensor supply and signal conductors. Validate both phases on a scope at the highest intended shaft speed before changing RC values and check that the A/B phase order consistently reverses with motion.

## Power and interface

The fuse and LM7805 supply the Nano and both sensors from the barrel input. Measure rail current and regulator temperature with both encoders connected, then use the measured load to choose regulator margin. At a 9 V input the linear regulator dissipates about 0.4 W for every 100 mA of load. If measured temperature makes that design unsuitable, evaluate a regulated buck stage and measure its ripple at the encoder inputs before committing to it.

J6 provides team UART and common ground. Document the logic levels at both boards and test the link with motors switching under load. Add an accessible TX test pad near the connector and select a level translator if the receiver is incompatible with the 5 V logic swing. Keeping JP1 as an isolation point would make it possible to debug the encoder board with the team link disconnected.

## Bring-up and acceptance tests

Mark the supply and ground test points with their expected readings. Check the 5 V rail at the Nano and both encoder headers, scope all four conditioned signals, and verify direction and counts per full output-shaft revolution for each motor. Then repeat with both motors running and compare the PIC counts to an independent edge capture. Record the highest verified counting rate and confirm the teammate receives UART packets at the expected cadence. These measurements would establish the limits of the revised board and make future builds repeatable.
