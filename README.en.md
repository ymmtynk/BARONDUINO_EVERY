# BARONDUINO Every

[日本語](README.md) · [English website](https://baronduino.uk/en/every/) · [Getting Started](https://baronduino.uk/en/every/start/) · [Q&A](https://baronduino.uk/en/every/faq/)

BARONDUINO Every is a compact Arduino Nano Every derivative for embedding inside a device. HEAD is the ATmega4809 board that runs the sketch. BODY provides USB-C, SerialUPDI programming and a USB serial connection. One BODY can program multiple HEAD boards in turn.

| | HEAD Rev.A11 | BODY Rev.A4 |
| --- | --- | --- |
| Board size | 25.40 × 10.16 mm | 31 × 28 mm |
| Assembled thickness (design estimate) | Approximately 1.8 mm | Approximately 8 mm with pedestal, excluding protrusions and mounting spacers |
| Main connections | 24 edge terminals, five rear contacts and four top-side debug terminals | USB-C, five pogo pins and J2 |

HEAD uses the Nano Every core and Arduino pin numbering (D0–D13 and A0–A7). HEAD uses its own footprint. Its edge terminals provide D0–D13, A0–A7, 5 V and GND. HEAD operates from 5 V.

## First upload

1. In Arduino IDE, add `https://baronduino.uk/package_baronduino_index.json` to **Additional Boards Manager URLs**.
2. Install **Arduino megaAVR Boards**, followed by **BARONDUINO Boards 0.1.1**.
3. Seat HEAD in BODY, connect BODY with a USB-C data cable, select **BARONDUINO Every** and the connected port, then upload **Blink**. The blue M LED on HEAD should blink.

## Embedded use

With HEAD powered from the host device, connect GND and UPDI between HEAD’s top-side debug port and BODY J2. Remove J2’s 5V EN jumper (pins 6–7) and leave BODY’s 5 V line disconnected. For serial monitoring add HEAD RX to J2 pin 3 (RXout) and HEAD TX to J2 pin 4 (TXin). Use `Serial` through BODY and `Serial1` on D0/D1. Disconnect BODY from HEAD before turning off the host device’s supply. Keep externally powered HEAD boards out of the BODY pedestal.

## Project files

- [Hardware reference (Japanese)](hardware/README.md)
- [Software and board definition (Japanese)](software/README.md)
- [BODY hardware and firmware](https://github.com/ymmtynk/BARONDUINO_EVERY_BODY/blob/main/README.en.md)
- [Project licensing](LICENSING.md)

Final board validation is in progress. Arduino is a trademark of Arduino S.r.l.
