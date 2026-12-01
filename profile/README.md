# <img src="https://pinout.cc/images/site/logo_256.png" width="40" height="40" alt=""> PinOut.cc

We build interactive pinouts for development boards, shields, and sensor breakouts. Start with the label printed on your board, select the pin on a photo, and follow the signal to the chip. You can explore alternate pin functions, identify power rails, and check the wiring against the manufacturer's schematics and datasheets.

<p align="center">
  <a href="https://pinout.cc/boards/"><img src="https://img.shields.io/badge/Browse%20the%20board%20library-075985?style=for-the-badge" alt="Browse the board library"></a>
  <a href="https://pinout.cc/search/"><img src="https://img.shields.io/badge/Search%20by%20board%2C%20chip%2C%20or%20manufacturer-115E59?style=for-the-badge" alt="Search by board, chip, or manufacturer"></a>
</p>

[![Arduino UNO R3 pinout showing its power rails, digital and analog headers, and ATmega328P pin functions](./arduino-uno-r3-pinout.png)](./arduino-uno-r3-pinout.svg)

*Arduino UNO R3 pinout exported from [PinOut.cc Studio](https://pinout.cc/studio/). Select the diagram to open the full-size SVG.*

## On the workbench

| Board | What the pinout tells you |
| --- | --- |
| [Arduino UNO R4 WiFi](https://pinout.cc/arduino/arduino-uno-r4-wifi/) | The `Wire` I²C bus uses `A4` (SDA) and `A5` (SCL). The 3.3 V Qwiic connector is on a separate bus, `Wire1`. |
| [Raspberry Pi Pico 2 W](https://pinout.cc/raspberry-pi/raspberry-pi-pico-2-w/) | The three debug contacts are `SWCLK`, `GND`, and `SWDIO`. Switch to the rear view to locate test pads `TP1` through `TP6`. |
| [Adafruit BME280 breakout](https://pinout.cc/adafruit/adafruit-bme280-breakout/) | `SDO` carries data out in SPI mode. In I²C mode, grounding that same pin changes the sensor address from `0x77` to `0x76`. |

## Draw your own pinout

[PinOut.cc Studio](https://pinout.cc/studio/) lets you document a board in your browser. Load a board image, mark the pins and components, and add labels. Export an **SVG diagram** for your project's README or **viewer JSON** for an interactive pinout.

<p align="center">
  <a href="https://pinout.cc/studio/"><img src="https://img.shields.io/badge/Open%20PinOut.cc%20Studio-4338CA?style=for-the-badge" alt="Open PinOut.cc Studio"></a>
</p>

![PinOut.cc Studio with the Arduino Nano FTDI sample loaded and pin D13 (PB5) selected in the inspector](./studio-nano-ftdi.png)
