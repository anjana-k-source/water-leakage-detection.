# Non-Invasive Underground Water Leakage Detection System Using Sensor Analytics

An ESP32-based prototype that detects possible underground pipe leaks **without excavation**. It combines a vibration sensor (MPU6050) and a soil moisture sensor, and raises an alert only when **both** indicate a leak (sensor fusion), which helps reduce false alarms.

> Mini Project, B.Tech Electronics and Communication Engineering
> Cochin University College of Engineering Kuttanad (CUSAT), 2025-2026

![Prototype](Images/prototype.jpg)

## Why this project?

Leaks in underground pipelines often go unnoticed for a long time. This causes water loss, soil erosion, and costly repairs. Traditional detection needs digging or manual inspection. This project explores a low-cost, non-destructive way to spot leaks early using sensors and embedded analytics.

## How it works

1. The **MPU6050** (accelerometer) measures vibration. The code calculates a *vibration delta*: the change in acceleration between two consecutive readings on the X, Y and Z axes.
2. The **capacitive soil moisture sensor** reads the moisture of the surrounding soil (a lower analog value means wetter soil).
3. The **ESP32** compares both readings with preset thresholds.
4. If **vibration and moisture are both abnormal**, a leak is reported: the LED and buzzer turn on, and the result is printed on the Serial Monitor.
5. The loop repeats every 200 ms for continuous monitoring.

![Flowchart](images/flowchart.png)

## Components

| Component | Purpose |
|---|---|
| ESP32 Dev Module | Main controller, reads sensors and runs the detection logic |
| MPU6050 (GY-521) | 3-axis accelerometer and gyroscope, used for vibration sensing (I2C) |
| Capacitive soil moisture sensor v2.0 | Measures soil moisture (analog output) |
| LED + 330 Ω resistor | Visual leak alert |
| Buzzer | Audible leak alert |
| Breadboard and jumper wires | Connections |

Datasheets: see [`docs/COMPONENT_DATASHEETS.md`](docs/COMPONENT_DATASHEETS.md)

## Pin connections

| Device | ESP32 pin |
|---|---|
| Soil moisture sensor (analog out) | GPIO 34 |
| MPU6050 SDA | GPIO 21 |
| MPU6050 SCL | GPIO 22 |
| LED | GPIO 2 |
| Buzzer | GPIO 15 |

Power (VCC) and GND connections are shown in the circuit diagram.

![Circuit diagram](images/circuit_diagram.png)

## Getting started

1. Install the **Arduino IDE** and add ESP32 board support.
2. Install the **MPU6050** library (by Electronic Cats / Jeff Rowberg) from the Library Manager.
3. Wire the circuit as shown above.
4. Open [`code/leak_detection.ino`](code/leak_detection.ino.), select **ESP32 Dev Module** and the correct COM port, then upload.
5. Open the Serial Monitor at **115200 baud**.

### Tuning the thresholds

```cpp
#define MOISTURE_THRESHOLD 2000   // below this = soil is wet (tune using your dry/wet readings)
#define VIBRATION_THRESHOLD 800   // lower = more sensitive
```

Measure the sensor values in dry and wet soil first, then set the thresholds to suit your setup.

## Sample output

```
Moisture: 1617 | Vibration Delta: 4548 | Leak: YES
Moisture: 1639 | Vibration Delta: 328  | Leak: NO
Moisture: 1637 | Vibration Delta: 232  | Leak: NO
Moisture: 1633 | Vibration Delta: 3072 | Leak: YES
```

## Demo

Demo video: **

## Challenges and how we handled them

| Challenge | Approach |
|---|---|
| Weak vibrations from small leaks are hard to detect | Threshold tuning and filtering in software; a more sensitive sensor or signal conditioning is a possible upgrade |
| Rain and external vibrations (traffic, machinery) add noise | Sensor fusion (both sensors must agree) and averaging/filtering |
| A single sensor covers a small area | Multiple sensor nodes networked over ESP32 Wi-Fi |

## Limitations

- This is a bench-scale prototype that uses simple threshold-based logic.
- Detection range and accuracy have not been quantified.
- Rain and nearby vibrations can still affect readings.

## Future enhancements

- IoT dashboard and cloud storage (Blynk, ThingSpeak)
- Mobile app alerts
- Machine learning for better detection accuracy
- GPS-based leak localisation
- Acoustic or pressure sensors for added reliability
- Solar power for remote sites
- Automatic valve shut-off when a leak is detected

## Repository structure

```
├── code/         Arduino (ESP32) source code
├── circuit/      Circuit diagram
├── images/       Prototype photos and flowchart
├── docs/         Project report and component datasheets
└── README.md
```

## Team

- Sreejith M
- Anjana K
- Abhiram Chand M T

**Guide:** Mrs. Sheeba C D, Div. of ECE, CUCEK
**Coordinator:** Dr. Gopakumar V T

## License

This project was developed for academic purposes. Add a license (for example MIT) if you want others to reuse it.
