# 86Deck

A programmable desk control surface built on an ESP32-S3. A 4-inch touchscreen, keys and rotary encoders control Windows audio, media and apps, and the screen shows live system stats. It pairs with **86 Studio**, a Windows companion app, over USB.

![86Deck running on my desk](images/86deck-on-desk.jpg)
*86Deck on my desk: the app mixer, the song playing with album art, the date, and live audio level meters.*

https://github.com/user-attachments/assets/d3a598ad-997a-4332-89db-cc75ba1bbbb1

*Changing the deck's layout live from the 86 Studio app.*

> **About the source code:** 86Deck is being developed as a product, so its firmware, app and PCB files are kept private. I am happy to walk through the design in an interview.

## What I built

- **Custom input PCB in KiCad.** I designed the schematic for the keys, encoders and USB power input.
- **Enclosure** modeled in Onshape for 3D printing.
- **Bring-up and testing** of every firmware release on the ESP32-S3 board, including performance measurements.
- **Debugging** of a boot loop found during bring-up.
- **Firmware and desktop app**, developed with AI-assisted coding using Claude.

## Hardware

| Part | Role |
|---|---|
| ES3C40P ESP32-S3 board (240 MHz dual core, 8 MB PSRAM, 16 MB flash) | Main controller |
| ST7796S 4.0-inch 480x320 display (SPI) | Screen |
| FT6336U capacitive touch controller (I2C) | Touch input |
| MCP23017 I/O expander (I2C) | Reads the keys and encoders |
| 8 push-button keys, 2 rotary encoders with push switches | Physical controls |
| USB-C (native USB on the ESP32-S3) | Power and data link to the PC |

### Custom input PCB (Rev 1.0)

| Block | Circuit |
|---|---|
| Inputs | 8 keys and 2 encoders wired to the MCP23017, with 4.7 kΩ I2C pull-ups |
| USB power | USB-C receptacle with 5.1 kΩ CC resistors so the host supplies 5 V |
| Overcurrent protection | TPS2553 current-limited load switch, limit set by a resistor |
| ESD protection | USBLC6-2SC6 on the USB data lines |
| Power filtering | LC filter with 47 µF, 10 µF and 100 nF capacitors |

The schematic is finished; the board has not been built yet.

## Testing

I flashed each release to the board and measured it on the hardware:

| Measurement | Result |
|---|---|
| Dashboard rendering | 59.8 fps, 7.9 ms per frame |
| USB round trip (median) | 0.8 ms |
| Heartbeats lost in test run | 0 of 115 |
| Boot to ready | 1.2 s |
| Automated tests (desktop app) | 253 passed, 0 failed |

During bring-up the board went into a boot loop. The core dump showed the display buffers could not fit in the chip's internal RAM, so they were moved to the external PSRAM.

## Firmware and desktop app

![86 Studio overview page](images/86studio_overview.png)
*86 Studio, the Windows companion app, showing a preview of the deck's dashboard, keys and encoder.*

The device firmware is written in C on ESP-IDF 5.5 with FreeRTOS and LVGL 9. The 86 Studio app is written in C# with WPF on .NET 10. Both were written with Claude from my requirements, and I tested them on the hardware. Features:

- Per-app volume control with an on-screen mixer, media info with album art, and CPU and GPU gauges.
- Customizable themes, layouts, macros and profiles.
- A framed binary protocol over USB: each message has a sequence number and a CRC32 checksum, and both sides exchange heartbeats so the app detects an unplug and reconnects.

## Next step: building the PCB

Order and assemble the Rev 1.0 input board, confirm its pin assignments, then turn on the key and encoder firmware, which is already written but disabled until the board exists.

## Limitations

- The keys and encoders run in the desktop app's simulator today; they work on the device only once the custom PCB is built.
- Development release: microSD file transfer and sleep/wake have not been tested on the hardware yet.
