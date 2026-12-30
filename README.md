# ESP32 Bluetooth Speaker

A minimal Bluetooth A2DP speaker: an ESP32-WROOM-32 dev board receives audio over Bluetooth and streams it as I2S to a PCM5102A DAC breakout, which drives a 3.5 mm line-out / headphones.

![ESP32 wired to PCM5102A DAC](docs/esp32-pcm5102-wiring.jpg)

![ESP32 and PCM5102A powered up with 3.5 mm plug](docs/esp32-pcm5102-powered.jpg)

## Hardware

- ESP32-WROOM-32 dev board (30-pin "esp32dev" board)
- PCM5102A I2S DAC breakout (purple board; PCM5102 and PCM5102A are pin-compatible here)
- A few jumper wires and a 3.5 mm TRS plug
- USB power for the ESP32 (5 V)

No external amplifier is needed for headphones or a line-level input; the PCM5102A has a built-in output stage.

## Wiring

The sketch uses the default I2S pins of the `arduino-audio-tools` library for ESP32. Match the DAC labels to the ESP32 pins:

| PCM5102A | ESP32 pin | Notes |
|----------|-----------|-------|
| VIN      | 3V3       | 3.3 V in from the dev board |
| GND      | GND       | common ground |
| BCK      | GPIO 14   | bit clock |
| LRC (LCK)| GPIO 15   | word select / left-right clock |
| DIN      | GPIO 22   | serial audio data out |
| SCK      | GND       | tied low on the DAC (see below), **not** to an ESP32 GPIO |

The ESP32 does not supply an MCLK; the PCM5102A generates its own clock from BCK.

### Configuring the PCM5102A jumper pads

The purple breakout has four pairs of solder-jumper pads on the back that set the chip's mode pins (`FMT`, `DEMP`, `FLT`, `XSMT`):

![PCM5102A jumper pads on the back of the board](docs/esp32-pcm5102-jumpers.jpg)

For an ESP32 A2DP sink, leave them bridged as the board's factory markings show: `FMT` low (standard I2S), `DEMP` low (de-emphasis off), `FLT` low (normal filter), `XSMT` high (output unmuted — if it is low the board pairs and the LED lights, but the jack is silent).

Also tie the **SCK** pin to **GND**. SCK is on the front header next to BCK; pulling it low selects the PCM5102A's internal PLL so the DAC runs from BCK alone, with no MCLK needed from the ESP32.

## Build and flash

The project uses [PlatformIO](https://platformio.org/):

```bash
pio run -t upload
pio device monitor
```

Then pair your phone or computer to **"ESP32 Bluetooth Speaker"** and play some audio.

`platformio.ini` pulls in the two libraries, sets the serial monitor to 115200, and uses the `huge_app.csv` partition table, which is required because Bluetooth plus audio overflows the default app partition.

## How it works

`src/main.cpp` is deliberately short:

- `I2SStream` writes I2S audio on the default ESP32 pins (14 / 15 / 22).
- `BluetoothA2DPSink` in the ESP32-A2DP library receives the A2DP stream and forwards decoded PCM into the I2S stream.
- `BluetoothA2DPSink::start()` advertises the speaker name and starts the Bluetooth stack.

## Credits

- [ESP32-A2DP](https://github.com/pschatzmann/ESP32-A2DP) and [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools) by Phil Schatzmann — the Bluetooth A2DP sink and I2S streaming.
- [Espressif Arduino core](https://github.com/espressif/arduino-esp32) and [PlatformIO](https://platformio.org/).
- Texas Instruments [PCM5102A datasheet](https://www.ti.com/lit/ds/symlink/pcm5102a.pdf) — the mode-pin settings in the jumper table come from here.

Photos and code by Keith E. Henry.
