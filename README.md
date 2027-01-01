# 86Deck

A programmable desk control surface built on an ESP32-S3. A 4-inch touchscreen, keys and rotary encoders control Windows audio, media and apps, and the screen shows live system stats. It pairs with **86 Studio**, a Windows companion app, over USB.

![Finished 86Deck with keycaps and knobs on my desk](images/86deck-finished.jpg)
*The finished 86Deck: custom PCB, 3D-printed case, and a headphone DAC built into the base.*

![Pressing keys on the 86Deck to change pages](images/86deck-pages.webp)
*Changing pages with the keys. [Watch as video](images/86deck-pages.mp4)*

https://github.com/user-attachments/assets/d3a598ad-997a-4332-89db-cc75ba1bbbb1

*Changing the deck's layout live from the 86 Studio app.*

> **About the source code:** 86Deck is being developed as a product, so its firmware, app and PCB files are kept private. I am happy to walk through the design in an interview.

## What I built

- **Custom input PCB in KiCad.** I designed the schematic and the 2-layer board for the keys and encoders, then built it.
- **Enclosure** modeled in Onshape and 3D printed.
- **Bring-up and testing** of every firmware release on the ESP32-S3 board, including performance measurements.
- **Debugging** of a boot loop found during bring-up.
- **Firmware and desktop app**, written from my requirements.

## Hardware

| Part | Role |
|---|---|
| ES3C40P ESP32-S3 board (240 MHz dual core, 8 MB PSRAM, 16 MB flash) | Main controller |
| ST7796S 4.0-inch 480x320 display (SPI) | Screen |
| FT6336U capacitive touch controller (I2C) | Touch input |
| MCP23017 I/O expander (I2C) | Reads the keys and encoders |
| 8 mechanical MX keys (hot-swap), 2 rotary encoders with push switches | Physical controls |
| USB-C (native USB on the ESP32-S3) | Power and data link to the PC |

### Custom input PCB (Rev 1.0)

| Block | Circuit |
|---|---|
| Board | 120 × 80 mm, 2 layers |
| Inputs | 8 keys and 2 encoders wired to the MCP23017, with 4.7 kΩ I2C pull-ups |
| Connection | One 4-wire cable (3.3 V, GND, SCL, SDA) to the touchscreen board |
| Overcurrent protection | TPS2553 current-limited load switch |
| Power filtering | 10 µF and 100 nF capacitors |

The first board is built and working.

![The assembled PCB inside the 3D-printed case](images/86deck-pcb-in-case.jpg)
*The assembled Rev 1.0 board in the case, before the top goes on.*

### Case

![Exploded view of the case parts in Onshape](images/86deck-case-cad.jpg)
*The case in Onshape: back panel, top, tray and base.*

![The assembled deck before the keycaps were added](images/86deck-assembled.jpg)
*First full assembly, before the keycaps.*

## Testing

Performance was measured on the hardware with an early firmware release (December 2026). The automated test count is from app version 0.17.0.

| Measurement | Result |
|---|---|
| Dashboard rendering | 59.8 fps, 7.9 ms per frame |
| USB round trip (median) | 0.8 ms |
| Heartbeats lost in test run | 0 of 115 |
| Boot to ready | 1.2 s |
| Automated tests (desktop app) | 357 passed, 0 failed |

During bring-up the board went into a boot loop. The core dump showed the display buffers could not fit in the chip's internal RAM, so they were moved to the external PSRAM.

## Firmware and desktop app

![Dashboard with keys, GPU, memory, CPU, music and a visualizer](images/86deck-dashboard.jpg)
*A dashboard page: key labels, GPU, memory and CPU, the song playing, and a visualizer.*

![Switching to a page with two audio visualizers](images/86deck-visualizers.webp)
*Key labels on the screen, then two audio visualizers on one page. [Watch as video](images/86deck-visualizers.mp4)*

![24 of the audio visualizer styles](images/86deck-visualizer-styles.png)
*24 of the 85 visualizer styles, drawn on a PC by the deck's own screen code.*

![An earlier prototype showing the mixer](images/86deck-on-desk.jpg)
*An earlier prototype: the app mixer, album art, the date and live audio level meters.*

![86 Studio overview page](images/86studio_overview.png)
*86 Studio, the Windows companion app: the deck's screen, keys and knobs, with a simulated deck.*

![Display Studio page editor](images/86studio-display-studio.png)
*Display Studio, where the touchscreen pages are designed.*

The device firmware is written in C on ESP-IDF 5.5 with FreeRTOS and LVGL 9. The 86 Studio app is written in C# with WPF on .NET 10. Features:

- Per-app volume control with an on-screen mixer, media info with album art, and CPU and GPU gauges.
- 85 audio visualizers and 34 animated wallpapers.
- Customizable themes, layouts, macros and profiles.
- A live preview in the app that runs the deck's own screen code.
- A framed binary protocol over USB: each message has a sequence number and a CRC32 checksum, and both sides exchange heartbeats so the app detects an unplug and reconnects.

## Limitations

- Development version: the newest firmware (0.16.0) has been tested on a PC but not on the deck yet.
- microSD file transfer and sleep/wake have not been tested on the hardware yet.
