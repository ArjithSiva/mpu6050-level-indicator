# 03 — MPU-6050 Digital Level / Tilt Alarm

Shows live tilt angle (pitch/roll) on the OLED, like a phone's bubble-level app, and beeps
the buzzer if the tilt goes past a threshold (e.g. for a "is this shelf level" tool, or a
simple tamper/tip-over alarm).

## Parts used
- Arduino Uno R3
- MPU-6050 accelerometer/gyro module
- 0.96" I2C OLED
- Piezo buzzer

## Libraries
- `Adafruit MPU6050`
- `Adafruit Unified Sensor`
- `Adafruit SSD1306`
- `Adafruit GFX Library`

## Wiring
MPU-6050 and the OLED are both I2C — they share the same SDA/SCL bus.

| MPU-6050 | Arduino Uno |
|---|---|
| VCC | 5V (most breakout boards have a regulator; if yours says 3.3V only, use 3.3V) |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

| OLED | Arduino Uno |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | A4 (same wire as MPU-6050 SDA) |
| SCL | A5 (same wire as MPU-6050 SCL) |

| Buzzer | Arduino Uno |
|---|---|
| + | D8 |
| − | GND |

## How it works
We read the accelerometer's X/Y/Z gravity components and use `atan2` to compute pitch and
roll angles (this is the same math phone "bubble level" apps use). If either angle exceeds
`TILT_THRESHOLD_DEG`, the buzzer sounds. Adjust the threshold constant in the sketch.

## Upload
Select Board: "Arduino Uno", upload, then place the sensor flat and slowly tilt it to watch
the numbers change.
