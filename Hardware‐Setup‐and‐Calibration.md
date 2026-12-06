# Hardware Setup & Field Calibration Guide

## 1. Prototype Wiring Pinout (ESP32 + MPU6050 + MAX6675)

| **Sensor Module** | **Pin** | **ESP32 GPIO** | **Notes** |
| :--- | :--- | :--- | :--- |
| **MPU6050 (Vibration)** | VCC | `3V3` | 3.3V Regulated Power |
| | GND | `GND` | Common Ground |
| | SCL | `GPIO 22` | I2C Clock |
| | SDA | `GPIO 21` | I2C Data |
| **MAX6675 (Temp)** | VCC | `3V3` | 3.3V Regulated Power |
| | GND | `GND` | Common Ground |
| | SCK | `GPIO 18` | SPI Clock |
| | CS | `GPIO 5` | SPI Chip Select |
| | SO | `GPIO 19` | SPI Data Out |

## 2. Field Mounting Best Practices
1. **Clean the Surface:** Wipe away thick grease, mud, or loose paint from a flat steel boss near the main crankshaft bearing or gearbox output shaft.
2. **Ensure Flush Magnetic Contact:** Place the sensor pod flat so both N52SH magnets make full metal-to-metal contact (air gaps attenuate frequencies above 1 kHz).
3. **Attach Thermocouple Probe:** Bolt the K-Type ring thermocouple under an adjacent housing bolt or clamp it against the bearing cap.
4. **Run 15-Second Baseline Calibration:** Start the vehicle at normal operating idle/cruise RPM, open the diagnostic console, and click **Calibrate & Start Monitoring**.
