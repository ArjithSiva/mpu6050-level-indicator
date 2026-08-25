# 03 — ADXL335 Digital Level / Tilt Alarm

Shows live tilt angle (**pitch/roll**) on a 0.96" I2C OLED, similar to a phone's bubble-level app, and sounds a buzzer if the tilt goes past a configurable threshold.

This version uses the **GY-61 ADXL335 3-axis analog accelerometer** instead of the MPU-6050.

It can be used as a simple:

* Shelf/table level indicator
* Tilt detector
* Tip-over alarm
* Tamper alarm

## Parts used

* Arduino Uno R3
* GY-61 ADXL335 3-axis accelerometer module
* 0.96" I2C OLED
* Piezo buzzer

## Libraries

Install these libraries through the Arduino IDE Library Manager:

* `Adafruit SSD1306`
* `Adafruit GFX Library`

**Note:** The `Adafruit MPU6050` and `Adafruit Unified Sensor` libraries are **not required** for the ADXL335 version.

## Wiring

The GY-61 ADXL335 provides **analog X/Y/Z outputs**, which connect to the Arduino Uno's analog inputs.

### GY-61 ADXL335

| GY-61 | Arduino Uno |
| ----- | ----------- |
| VCC   | 3.3V        |
| GND   | GND         |
| X     | A0          |
| Y     | A1          |
| Z     | A2          |

> **Important:** The ADXL335 is a 3.3V sensor. Power the GY-61 from the Uno's **3.3V pin**.

### OLED

| OLED | Arduino Uno |
| ---- | ----------- |
| VCC  | 5V*         |
| GND  | GND         |
| SDA  | A4          |
| SCL  | A5          |

* Check the voltage requirements of your particular OLED module.

### Buzzer

| Buzzer | Arduino Uno |
| ------ | ----------- |
| +      | D8          |
| −      | GND         |

## How it works

The ADXL335 measures acceleration on three axes:

* **X** — left/right
* **Y** — forward/back
* **Z** — up/down

When the sensor is stationary, gravity provides a reference that can be used to determine its orientation.

The Arduino reads the three analog outputs and calculates pitch and roll using `atan2()`.

```text
pitch = atan2(Y, sqrt(X² + Z²))

roll = atan2(-X, Z)
```

The resulting values are converted from radians to degrees and displayed on the OLED.

If either angle exceeds:

```cpp
const float TILT_THRESHOLD_DEG = 20.0;
```

the buzzer turns on and `TILT!` is shown on the OLED.

You can change the threshold to suit your application.

For example:

```cpp
const float TILT_THRESHOLD_DEG = 10.0;
```

will trigger the alarm at approximately 10° of tilt.

## Calibration

The ADXL335 is an analog accelerometer, so its zero-g output and sensitivity can vary between modules.

The sketch initially uses typical ADXL335 values:

```cpp
const float VCC = 3.3;
const float ZERO_G = 1.65;
const float SENSITIVITY = 0.330;
```

These values may need to be adjusted for accurate angle readings.

If the displayed angle is not close to zero when the sensor is placed level, calibrate the sensor's X/Y/Z readings.

## Display

The OLED shows:

```text
Digital Level
----------------
P:  2.3°
R: -1.1°
```

When the configured threshold is exceeded:

```text
Digital Level TILT!
----------------
P: 23.5°
R:  1.2°
```

The buzzer also sounds.

## Upload

1. Connect the GY-61, OLED, and buzzer according to the wiring tables.
2. Open `03_ADXL335_Digital_Level_Tilt_Alarm.ino` in the Arduino IDE.
3. Select **Board: Arduino Uno**.
4. Select the correct COM/serial port.
5. Upload the sketch.
6. Place the GY-61 flat on a level surface.
7. Slowly tilt the sensor and watch the pitch/roll values change.
8. Tilt beyond the configured threshold to test the buzzer.

## Serial Monitor

Open the Serial Monitor at **9600 baud** to see the raw acceleration and calculated angles:

```text
X: 0.02  Y: -0.01  Z: 0.98  Pitch: -0.6  Roll: -1.2
```

This is useful when calibrating the GY-61.
