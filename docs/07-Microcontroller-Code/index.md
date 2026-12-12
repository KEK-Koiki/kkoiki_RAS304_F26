# Microcontroller Code

The Rev D encoder board measures how far two motor shafts turn and in which direction. J2 connects encoder 1 and J3 connects encoder 2. The board supplies 5 V to the sensors. A separate motor driver powers the windings and turns the motors during testing.

[Download the latest MPLAB X project and production HEX (ZIP)](Team103_Encoder_RevD_MPLABX_Angle_UART.zip){.download}

[Download the original bench verification project (ZIP)](Encoder-Verification-Source.zip)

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

## Bench results from the original verification build

Both counts were observed in MPLAB X Watches through the Nano’s USB debugger. For each encoder, the PIC ran while the motor driver turned the shaft. After the motor stopped, the debugger was paused to read the count. The test was then repeated in the opposite direction.

| Encoder | Starting count | After first run | After reverse run | Change during reverse run |
| --- | ---: | ---: | ---: | ---: |
| 1 (J2) | 0 | 31,383 | −42,715 | −74,098 |
| 2 (J3) | 0 | 46,089 | 10,164 | −35,925 |

Both counters increased on the first run and decreased on reversal. Encoder 2 finished above zero because the reverse run subtracted fewer counts than the first run added. Counts per revolution and maximum reliable shaft speed remain unmeasured.

## Latest firmware update

The current project adds shaft angle readouts to MPLAB X and lights yellow D2 when either encoder registers motion. D2 stays lit for about 150 ms after the last valid step. Holding SW1 still lights it for the button check.

The angle watches display tenths of a degree relative to the startup position. They show −1 until the measured counts per output-shaft revolution are entered for each encoder.

The PIC transmits both positions every 10 ms at 115200 baud, 8N1, through RC6 and the JP1 shunt to J6 pin 1. The six-byte frame is `AA pos1_low pos1_high pos2_low pos2_high 55`. Each transmitted position is clamped to 0–4095. The signed counts remain available in MPLAB X. Reception on the teammate's board has yet to be verified.

The extracted project was rebuilt with MPLAB X v6.35 and XC8 v3.10. Its production HEX matched the copy in the ZIP byte for byte.

## Original button and programming checks

The green D1 indicates power on the 5 V rail. Pressing SW1 pulls RA4 low. The PIC drives RA3 high to light yellow D2 while the button is held and continues sampling both encoders. The checkoff firmware leaves the team UART on J6 idle.

The production image was built with MPLAB X v6.35, XC8 v3.10 and PIC18F-Q_DFP v1.30.487. All 382 addressed bytes matched the PIC readback.

[Rev D schematic (PDF)](../04-Schematic/Team103_Encoder_RevD_Schematic.pdf) · [Rev D PCB front and back (PDF)](../06-PCB-Design/Team103_Encoder_RevD_PCB_Front_Back.pdf)
