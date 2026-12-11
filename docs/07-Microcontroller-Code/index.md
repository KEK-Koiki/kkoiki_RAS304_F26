# Microcontroller Code

The Rev D encoder board measures how far two motor shafts turn and in which direction. J2 connects encoder 1 and J3 connects encoder 2. The board supplies 5 V to the sensors. A separate motor driver powers the windings and turns the motors during testing.

[Download the verification firmware source (ZIP)](Encoder-Verification-Source.zip){.download}

![Assembled encoder board with the Curiosity Nano, barrel supply and encoder harness connected](assembled-encoder-board.webp)

*Rev D carrier on the bench with the encoder harness connected and the green power LED lit.*

![Underside of the Rev D carrier showing capacitors C8, C9 and C10](encoder-board-underside.webp)

*C8, C9 and C10 are mounted on the back of the board to decouple the logic and Nano supply connections.*

## How the PIC reads each encoder

Each encoder sends two signals, A and B. RC filters reduce noise, the MCP6004 buffers the signals, and the SN74HC14 produces clean digital edges for the PIC18F57Q43.

| Encoder | Channel A | Channel B |
| --- | --- | --- |
| 1 (J2) | J2 pin 3 → TP4 → RB0 | J2 pin 4 → TP5 → RB1 |
| 2 (J3) | J3 pin 3 → TP6 → RB2 | J3 pin 4 → TP7 → RB3 |

The firmware reads all four pins together and keeps a separate signed 32-bit count for each shaft. It compares each A/B pair with its previous state. With the bits written in B:A order, the sequence `00 → 01 → 11 → 10 → 00` adds four counts. Reversing that sequence subtracts four. A repeated state or a simultaneous change on both bits adds zero.

## Bench results

Both counts were observed in MPLAB X Watches through the Nano’s USB debugger. For each encoder, the PIC ran while the motor driver turned the shaft. After the motor stopped, the debugger was paused to read the count. The test was then repeated in the opposite direction.

| Encoder | Starting count | After first run | After reverse run | Change during reverse run |
| --- | ---: | ---: | ---: | ---: |
| 1 (J2) | 0 | 31,383 | −42,715 | −74,098 |
| 2 (J3) | 0 | 46,089 | 10,164 | −35,925 |

Both counters increased on the first run and decreased on reversal. Encoder 2 finished above zero because the reverse run subtracted fewer counts than the first run added. Counts per revolution and maximum reliable shaft speed remain unmeasured.

## Button, LEDs and programming

The green D1 indicates power on the 5 V rail. Pressing SW1 pulls RA4 low. The PIC drives RA3 high to light yellow D2 while the button is held and continues sampling both encoders. The checkoff firmware leaves the team UART on J6 idle.

The production image was built with MPLAB X v6.35, XC8 v3.10 and PIC18F-Q_DFP v1.30.487. All 382 addressed bytes matched the PIC readback.

[Rev D schematic (PDF)](../04-Schematic/Team103_Encoder_RevD_Schematic.pdf) · [Rev D PCB front and back (PDF)](../06-PCB-Design/Team103_Encoder_RevD_PCB_Front_Back.pdf)
