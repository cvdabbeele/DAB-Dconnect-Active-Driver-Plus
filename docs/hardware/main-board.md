# DAB Active Driver Plus M/M 1.5 — main board, devices and connectors

**Date:** 2026-12-18
**Contributed by:** Chris (@cvdabbeele)
**Device:** DAB Active Driver Plus M/M 1.5 Dual, Cod. 60170686, Hw 06/3, **Sw 2.13**, built 2019
**Scope:** photographs and identification of the control electronics. No firmware was read
out. The drive was opened, photographed and closed again. It still works.

> **Safety.** The logic section is probably not isolated from the mains. The ground of
> J3, J6 and J12 can be at mains potential. Use an isolated probe, a USB isolator, or a
> laptop on its battery. Never connect an earthed instrument. Switch the drive off and
> wait some minutes before you touch the board, because the DC-bus capacitors stay
> charged.

## 1. Why this document

The repository maps the CAN protocol from the outside. This document adds the view from
the inside: which device speaks CAN, which device runs the motor, how the two are
separated, and where you can probe.

## 2. Figure 1 — control section

![Control section of the main board](../../media/hardware/board_control_section.jpg)

The photograph is turned so that the silkscreen reads normally. The power section is on
the left. The low-voltage control section is on the right.

## 3. Figure 2 — the board in place

![Main board with the external connectors](../../media/hardware/board_overview.jpg)

Same board, mounted, with all external connectors. The grey bar covers the serial number
of the unit.

## 4. Devices

| Ref | Marking on the part | Package | Function | Confidence |
|---|---|---|---|---|
| U2 | `LPC1768FBD100` + NXP logo | 100-pin LQFP | Main controller. Application firmware, display, CAN | Marking read |
| Y2 | `12.00000` | HC-49 | 12.000 MHz crystal for U2 | Marking read |
| OPT1 | `ADUM2201ARWZ` | 16-lead wide SOIC | 2-channel digital isolator between U2 and U22 | Marking read |
| U22 | `MC56F8...`, Freescale logo | 44-pin LQFP, 4x11 leads, 0.8 mm pitch | Motor controller | Marking and package agree |
| (2x) | `A 314J  0 1803  227` | 16-lead DIP-style | Gate-drive optocouplers of the motor bridge | Marking read |
| OPT3 | not readable | SOIC | Opto-isolator of the IN1 input | Position only |

### U2 — NXP LPC1768FBD100

The marking is readable in Figure 1. The LPC1768 is an ARM Cortex-M3 in a 100-pin LQFP,
with 512 kB flash, 64 kB RAM and a maximum clock of 100 MHz. The 12.000 MHz crystal Y2
sits beside it.

Why this device matters:

- It carried a yellow sticker `V.2.13`. The display reports software version 2.13.
  U2 therefore holds the application firmware.
- The LPC1768 has **two CAN controllers**. It is the only device on this board with a CAN
  interface. The CAN traffic on J1 is produced by U2.
- The part has a UART ISP bootloader and an SWD/JTAG port. Expect the code read
  protection to be set, so do not plan on a firmware dump.

### OPT1 — Analog Devices ADuM2201ARWZ

The marking is readable in Figure 1. The ADuM2201 is a two-channel digital isolator in the
16-lead wide-body package, with one channel in each direction. It sits between U2 and U22.

This is the most important finding for anybody who wants live values:

- One channel in each direction means a **two-wire serial link**, most probably an
  asynchronous UART.
- Every value that the display shows (frequency, current, power) comes from the motor
  side through this link.
- It is far easier to read than CAN, because there is no protocol handshake. Connect a
  logic analyser to the **U2 side only**, run the pump, and decode the bit rate.

### U22 — Freescale MC56F8025VLD, motor controller

![Close-up of the markings](../../media/hardware/markings_closeup.jpg)

The close-up shows U22, OPT1 and one gate driver together.

The marking carries the Freescale logo and three lines. The first line starts with
`MC56F8`. The last digits are blurred by the coating. The second line reads `4M37E`, which
is a mask-set code, and the third `XAA1319A`, which is a lot code.

The package settles the rest. It is an LQFP with **11 leads a side, 44 leads in all**, a
0.8 mm pitch and a 10 x 10 mm body. That is the VLD package of the MC56F8025. I measured
the pitch against U2 in the same photograph, because U2 is a 100-pin LQFP with a known
0.5 mm pitch:

| Measurement | Value |
|---|---|
| U2 lead pitch, known 0.5 mm | 18 px |
| Scale at that place | 36 px/mm |
| U22 lead pitch | 32 px = 0.89 mm, so 0.8 mm |
| 11 leads at 0.8 mm, predicted row | 288 px |
| U22 lead row, measured | 279 px |

The function also follows from the position: U22 sits between the isolator OPT1 and the
two gate-drive optocouplers of the power stage.

### A 314J — gate-drive optocouplers

Two cream-coloured parts, marked `A 314J`, `0 1803`, `227`. This marking belongs to the
Avago/Broadcom HCPL-314J, a **two-channel** 0.4 A gate-drive optocoupler.

Two dual drivers give four channels, which matches a four-switch bridge. That is what an
M/M model needs: single-phase in, single-phase out, with the run capacitor in the external
control box.

### Other parts

- `OPT3` sits next to J2. The IN1 input is opto-isolated.
- Silkscreen `NTC2`, `NTC3` and `NTC5` marks temperature sensors on the power section.
- `DL2` is a small LED next to J12. It is probably a status or debug LED.

## 5. Connectors

| Ref | Type | Fitted | Function |
|---|---|---|---|
| J1 | 3-pole green screw block | yes | CAN bus / multi-inverter / DConnect |
| J2 | 2-pole green screw block | yes | IN1 digital input (opto-isolated) |
| J3 | 7-way white connector | no | Unknown. Candidate service or ISP port of U2 |
| J6 | 4-way white connector | no | Unknown. Sits directly above J1 |
| J12 | 2x7 pin header, 2.54 mm | no | Candidate JTAG / OnCE port of U22 |
| J13 | ribbon connector | yes | To the display board |
| — | 3-wire white connector | yes | Pressure sensor, red / yellow / black, near R204 |

Notes:

- **J1.** The manual says to connect pin n to pin n, and the shield to the centre pin at
  both ends. The two outer pins are therefore the CAN pair. The manual does not say which
  is CAN-H and which is CAN-L. Measure it, or try both ways in listen-only mode.
- **J3.** Seven ways, with clean holes. It sits beside U2 and the display connector. A
  UART ISP or service port is the obvious guess, but nothing is traced yet.
- **J12.** The 56800E family uses a 14-pin 2x7 JTAG header, which is exactly what this
  footprint is, and it sits next to U22. Pin 1 is the square pad. A 2x7 pogo-pin clip
  gives access without soldering.
- **Pressure sensor.** Three wires, red, yellow and black. The colours suggest supply,
  signal and ground, but measure before you connect anything. The cable runs behind the
  board, so the sensor end was not traced.

## 6. Display board

![Rear of the display board](../../media/hardware/display_board_rear.jpg)

PCB `60182151 PB R6`, sticker `88002267 P 420 DSPL`, `d05035658 0192`, dated 17/06/19.

There is no controller on this board. The main board drives the display glass directly
over the J13 ribbon. The ribbon therefore carries pixel and driver signals, not values.
**Do not try to sniff J13 for telemetry.**

## 7. What the display offers

![User menu, page PO](../../media/hardware/display_user_menu.jpg)

The user menu shows FR (frequency), VP (pressure), C1 (current), PO (power), run hours,
number of starts, the software versions and the fault log. The photograph shows the PO
page in standby: `0.0 kW`, state `SB`, `0.0 Hz`, about 4 bar.

**There is no litre or flow-rate value anywhere in the menu.** The M/M model has a flow
switch, which is on or off, and not a flow meter. No amount of protocol work can make the
drive report consumed litres, because it never measures them.

## 8. Suggested next steps

1. **Logic analyser on OPT1, U2 side, pump running.** Decode the bit rate and the frame
   format, then match the fields to the display. This bypasses the whole CAN handshake
   problem.
2. **A CAN capture while the pump really runs**, with the display filmed at the same
   time, so the frames can be matched to FR, C1, PO and VP.
3. **J3**, to see whether a console or an ISP port is present.
4. **J12**, for the motor controller, with a pogo-pin clip. Debug only, low priority.

## 9. What is read and what is inferred

| Statement | Basis |
|---|---|
| U2 = LPC1768FBD100 | Marking read in the photograph. Only the `P` is hidden under coating |
| OPT1 = ADuM2201ARWZ | Marking read in full in the photograph |
| Gate drivers = A314J (HCPL-314J) | Marking read; the type behind the marking is from the Broadcom marking scheme |
| U2 is the CAN node | It is the only device on the board with a CAN controller |
| U2 <-> U22 link is serial, probably UART | The isolator has one channel in each direction |
| U22 is the motor controller | Position between the isolator and the gate drivers |
| U22 = Freescale MC56F8025VLD | `MC56F8` read in the photograph, and the 44-lead 0.8 mm package is the VLD package of that part |
| J3, J6, J12 functions | Footprint and position only. Not traced, not measured |
| Pressure sensor wire colours | Not measured |

## 10. Photographs

All photographs in this contribution are mine, taken on 2026-12-18 on the unit described
above. They may be used in this repository. The serial number of the unit is covered.
