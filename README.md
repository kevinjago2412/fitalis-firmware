# FITALIS: Smart Medicine Monitoring Box

ESP32 based medicine reminder and monitoring prototype with a color TFT interface, physical buttons, medicine stock tracking, heart rate and SpO2 sensing, GPS location sharing, a local web dashboard, Telegram control, and an optional AI assistant.

![FITALIS smart medicine monitoring box prototype](docs/images/fitalis-prototype.jpg)

FITALIS was mentored for SMP Al Azhar Syifa Budi Cibinong at I-Rotation Malaysia in November 2026, where it won **2nd Place, Best Future Technology**.

## Current firmware: V5.1

The main sketch is [`FITALIS/FITALIS.ino`](FITALIS/FITALIS.ino), a single file Arduino sketch for ESP32 DevKit V1.

### Features

- Up to 10 medicine schedules with name, dose, time, day selection, quantity per dose, stock, and minimum stock threshold
- Schedules, stock, confirmation state, and health records persisted in ESP32 NVS flash
- ST7735S 128x160 TFT interface in landscape mode, with dashboard, menus, medicine list, stock list, health page, pharmacy page, and device status pages
- Flicker reduced partial screen updates and paginated medicine lists with stock bars
- Three physical buttons handled with GPIO interrupts, so button events are captured even while HTTPS requests block the main loop
- Non blocking four second reminder melody on a passive buzzer
- Local web dashboard with live status cards, schedule editing, stock bars, day selection, buzzer test, and web dose confirmation
- Access point setup mode at `http://192.168.4.1`, while station mode connects to home WiFi for NTP, Telegram, and AI requests
- MAX30102 finger detection, BPM and SpO2 measurement, repeated result windows, and median based final readings
- NEO-6M GPS parsing, fix status, coordinate display, and Telegram location sharing with a maps link for finding nearby pharmacies
- Telegram boot report, device status, medicine and stock lists, location command, dose confirmation flow, and low stock alerts
- Telegram access restricted to one authorized chat ID
- Optional AI assistant through an OpenAI compatible chat completions endpoint, configured for a GLM model in this version
- WiFi reconnect handling and reminder operation designed to keep working locally when cloud features are unavailable

## Hardware and wiring

| Module | ESP32 connection | Notes |
| --- | --- | --- |
| ST7735S TFT SCK | GPIO18 | SPI clock |
| ST7735S TFT MOSI | GPIO23 | SPI data |
| ST7735S TFT CS | GPIO5 | Chip select |
| ST7735S TFT DC | GPIO26 | Data or command |
| ST7735S TFT RST | GPIO4 | Reset |
| OK button | GPIO27 | Other side to GND |
| Right button | GPIO33 | Other side to GND |
| Left button | GPIO32 | Other side to GND |
| MAX30102 SDA | GPIO21 | I2C data |
| MAX30102 SCL | GPIO22 | I2C clock |
| NEO-6M GPS TX | GPIO16 | GPS transmit to ESP32 receive |
| NEO-6M GPS RX | GPIO17 | ESP32 transmit to GPS receive |
| Passive buzzer | GPIO25 | PWM melody output |

Board target: **ESP32 DevKit V1, ESP32-WROOM-32**.

## Libraries

Install these libraries in Arduino IDE:

- Adafruit GFX Library
- Adafruit ST7735 and ST7789 Library
- SparkFun MAX3010x Pulse and Proximity Sensor Library
- TinyGPSPlus
- UniversalTelegramBot
- ArduinoJson v7

The sketch also includes `spo2_algorithm.h` from the SparkFun MAX3010x examples. Place that header next to `FITALIS.ino` before compiling if your library installation does not already provide it.

## Configuration

Open [`FITALIS/FITALIS.ino`](FITALIS/FITALIS.ino) and replace the placeholder values near the top of the sketch:

```cpp
const char* WIFI_SSID = "YOUR_WIFI_SSID";
const char* WIFI_PASS = "YOUR_WIFI_PASSWORD";
const char* BOT_TOKEN = "YOUR_TELEGRAM_BOT_TOKEN";
const char* AUTHORIZED_CHAT_ID = "YOUR_CHAT_ID";
const char* AI_BASE_URL = "https://api.example.com/v1/chat/completions";
const char* AI_API_KEY = "YOUR_AI_API_KEY";
```

The public repository contains placeholders only. Never commit real WiFi passwords, Telegram bot tokens, chat IDs, or AI API keys.

Change the default access point password before real use.

## Upload

1. Install the ESP32 board package and the libraries above.
2. Open `FITALIS/FITALIS.ino` in Arduino IDE.
3. Fill in the configuration placeholders.
4. Select **ESP32 Dev Module** and the correct serial port.
5. Upload and open Serial Monitor at **115200 baud**.
6. Connect to the `FITALIS-SETUP` access point for local setup at `http://192.168.4.1`, or use the station mode IP address printed on Serial.

## Repository structure

```text
fitalis-firmware/
├── FITALIS/
│   └── FITALIS.ino          Main V5.1 single file firmware
├── include/                 Legacy modular core headers
├── src/                     Legacy modular core source
├── build_ino.py             Regenerates the legacy core sketch
├── platformio.ini           Legacy core PlatformIO environment
└── .github/workflows/
    └── firmware.yml         CI build for the legacy modular core
```

The `src/` and `include/` folders contain the earlier modular core reminder firmware, kept as a smaller reference build with PlatformIO and GitHub Actions verification. The V5.1 competition firmware is the single file sketch in `FITALIS/`.

## Engineering notes

- Button interrupts use a critical section and event flags, then debounce and menu handling run in the main loop.
- The buzzer melody, GPS parsing, health sensing, Telegram polling, stock alerts, and reminder checks are split into cooperative tasks inside `loop()`.
- Health results use multiple measurement windows and median selection to reduce one off sensor spikes.
- Medicine confirmation and stock deduction are tied to a per dose key, which prevents the same scheduled dose from being confirmed repeatedly.
- Telegram commands check the authorized chat ID before executing.

## Limitations and safety

- This is a student competition and education prototype, not a certified medical device.
- BPM and SpO2 readings are prototype estimates and must not be used for medical decisions.
- The local web dashboard has no user authentication. Use it only on a trusted local network.
- Telegram and AI HTTPS clients currently use insecure TLS mode for prototype simplicity. Certificate validation should be added before production use.
- GPS pharmacy support shares the device location through Telegram. It does not yet query a pharmacy database directly on the ESP32.
- Hardware status should be verified on the physical unit before relying on GPS, MAX30102, TFT, or button behavior.

## Roadmap

- Certificate validated HTTPS for Telegram and AI requests
- Authenticated local dashboard
- Direct nearby pharmacy search from GPS coordinates
- Dose history export and adherence reporting
- Per compartment taken detection
- Modular refactor of the V5.1 sketch into PlatformIO source files with CI coverage

## Author

Built by **Kevin Alfiqih**, robotics educator and embedded systems builder specializing in Arduino and ESP32 systems.
