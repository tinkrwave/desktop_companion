# DeskBuddy

A touch and motion-reactive desk companion built on an ESP32-C3, by [tinkrwave](https://youtube.com/@tinkrwave).

DeskBuddy has a small blob-eyed face on a 0.96" OLED, reacts differently depending on how you touch or move it, shows the time and weather, pings you with phone notifications and Google Maps directions over Bluetooth, and reminds people to subscribe. Everything is hand-wired into a brass frame - no PCB.

## Features

- **Bold, expressive eyes** - simple rounded-rectangle "blob" eyes (Dasai Mochi / RoboEyes style) that blink, glance around idly, and follow the accelerometer's tilt
- **Touch-cycled screens** - Logo, live time, live weather, face, live YouTube subscriber count, and a QR code linking to the channel
- **Gesture reactions** - hold, shake, lift, or flip the device for a different expression each time (see table below)
- **Sleep mode** - dims and drifts off after 25 seconds of stillness, wakes with its own animation
- **Sound** - a passive piezo buzzer gives every screen and gesture its own short tune
- **Bluetooth notifications + navigation** - pairs with the free [Chronos](https://chronos.ke/app?id=esp32) app to forward phone notifications and live Google Maps turn-by-turn directions, no extra hardware required (the ESP32-C3's built-in BLE radio handles it)

## Gesture reference

| Do this | DeskBuddy does this |
|---|---|
| Short tap | Cycles to the next screen |
| Hold touch 800ms+ | Love (heart eyes) |
| Shake it | Fade - eyes flicker out and back in |
| Lift it quickly | Frightened - wide trembling eyes, sweat drop |
| Flip it upside down | Dizzy - X eyes, wobbly stars |
| New phone notification | Interrupts the screen for ~4.5s, then resumes |
| Active Google Maps navigation | Takes over the display until navigation ends |

Orientation for the flip/shake/lift gestures is **self-calibrated at boot** against however DeskBuddy happens to be sitting - so it works no matter which way the MPU6050 ends up mounted inside your frame. Power-cycle it if you remount it somewhere meaningfully different.

## Hardware

| Part | Notes |
|---|---|
| ESP32-C3 Super Mini | main board |
| 0.96" SSD1306 OLED (I2C, yellow/blue) | 128x64 |
| TTP223 capacitive touch sensor | |
| MPU6050 accelerometer | shares the OLED's I2C bus |
| Passive piezo buzzer | not an active buzzer - needs `tone()` support for melodies |

### Wiring

```
OLED     SDA -> GPIO8        TOUCH OUT   -> GPIO3
OLED     SCL -> GPIO9        MPU6050 SDA -> GPIO8 (shared bus)
                              MPU6050 SCL -> GPIO9 (shared bus)
Piezo buzzer + -> GPIO4      MPU6050 AD0 -> unconnected (address 0x68)
Piezo buzzer - -> GND
VCC -> 3.3V, GND -> GND on every module
Bluetooth needs no wiring - built into the ESP32-C3
```

## Software setup

1. Install these libraries via Arduino IDE's Library Manager:
   - Adafruit GFX Library
   - Adafruit SSD1306
   - ArduinoJson (by Benoit Blanchon)
   - Adafruit MPU6050 (pulls in Adafruit Unified Sensor + BusIO automatically)
   - ChronosESP32 (pulls in ESP32Time + NimBLE-Arduino automatically)

2. Open `deskbuddy_channel.ino` and fill in the placeholders near the top:
   - `WIFI_SSID` / `WIFI_PASSWORD`
   - `OWM_API_KEY` - free key from [OpenWeatherMap](https://openweathermap.org/api)
   - `CITY_NAME` / `COUNTRY_CODE`
   - `YOUTUBE_API_KEY` / `YOUTUBE_CHANNEL_ID` - optional, leave the API key blank to skip the subscriber count screen
   - `BLE_DEVICE_NAME` - what shows up in the Chronos app's watch list

3. If you hit `Sketch too big` on compile: **Tools -> Partition Scheme** and pick one with more app space (e.g. "No OTA (2MB APP/2MB SPIFFS)"). The default scheme reserves space for a second OTA partition this project doesn't use.

4. Flash over USB, then pair with the [Chronos app](https://chronos.ke/app?id=esp32) if you want notifications/navigation - Watches → pair "DeskBuddy" (or whatever you set `BLE_DEVICE_NAME` to) → enable notification access for the apps you want forwarded.

## Tuning the gesture thresholds

`SHAKE_JERK_THRESHOLD`, `LIFT_MAG_THRESHOLD`, and `FLIP_DOT_THRESHOLD` near the top of the motion code are starting points, not final values. A DeskBuddy sitting loose on a desk and one fixed rigidly into a brass frame will need different numbers - watch Serial Monitor while testing and adjust from there.

## License

Open source - build one, remix it, tag [@tinkrwave](https://youtube.com/@tinkrwave) if you do.
