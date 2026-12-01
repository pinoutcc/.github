# <img src="https://pinout.cc/images/site/logo_256.png" width="40" height="40" alt=""> PinOut.cc

We build interactive pinouts for development boards, shields, and sensor breakouts. Start with the label printed on your board, select the pin on a photo, and follow the signal to the chip. You can explore alternate pin functions, identify power rails, and check the wiring against the manufacturer's schematics and datasheets.

**[Browse the board library](https://pinout.cc/boards/)** · [Search by board, chip, or manufacturer](https://pinout.cc/search/)

## On the workbench

| Board | What the pinout tells you |
| --- | --- |
| [Arduino UNO R4 WiFi](https://pinout.cc/arduino/arduino-uno-r4-wifi/) | The `Wire` I²C bus uses `A4` (SDA) and `A5` (SCL). The 3.3 V Qwiic connector is on a separate bus, `Wire1`. |
| [Raspberry Pi Pico 2 W](https://pinout.cc/raspberry-pi/raspberry-pi-pico-2-w/) | The three debug contacts are `SWCLK`, `GND`, and `SWDIO`. Switch to the rear view to locate test pads `TP1` through `TP6`. |
| [Adafruit BME280 breakout](https://pinout.cc/adafruit/adafruit-bme280-breakout/) | `SDO` carries data out in SPI mode. In I²C mode, grounding that same pin changes the sensor address from `0x77` to `0x76`. |

## Draw your own pinout

PinOut.cc Studio lets you document a board in your browser. Load a board image, mark the pins and components, and add labels. Export an **SVG diagram** for your project's README or **viewer JSON** for an interactive pinout.

**[Open PinOut.cc Studio](https://pinout.cc/studio/)**
