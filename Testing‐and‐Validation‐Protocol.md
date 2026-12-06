# Benchtop & Field Testing Validation Protocol

This document defines the standardized testing, fault-injection, and environmental validation procedures used to benchmark **RAKSHAK-HUMS** from TRL-4 benchtop prototypes to TRL-7 military field trials.

---

## 1. Controlled Benchtop Fault-Injection Matrix
Before deploying onto operational military vehicles, every firmware and AI model build must pass four reproducible fault scenarios on the physical motor test rig:

| **Test ID** | **Simulated Mechanical Fault** | **Physical Injection Method** | **Expected DSP / AI Signature** | **Pass Criteria** |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Nominal Baseline** | Run motor at steady rated RPM (1500–1800 RPM) for 15 mins | Clean `1X` fundamental peak; stable housing temp (< 45°C) | False alarm rate **0%** over 1,000 frames |
| **TC-02** | **Rotor Imbalance** | Attach 2g–5g eccentric mass to rotor hub/fan blade | Sharp amplitude spike at `1X` shaft frequency (`25–30 Hz`) | Triggers ** WARNING** within **< 1.5 seconds** |
| **TC-03** | **Bearing Wear / Spalling** | Run dry ungreased bearing or lightly scored outer race | High Kurtosis (`> 4.5`) + Hilbert Envelope peak at `BPFO` | Triggers ** CRITICAL** within **< 1.0 second** |
| **TC-04** | **Cooling / Lubrication Loss** | Apply controlled external heat gun to thermocouple block (`> 85°C`) | Thermal gradient slope exceeds `3°C/min` threshold | Triggers ** CRITICAL (Thermal Overload)** |

---

## 2. Dataset Benchmarking Protocol
All updates to `src/signal_processing.py` and `src/ai_models.py` are validated against two industry-standard open datasets before merging:
* **CWRU Bearing Dataset:** Evaluates multi-class fault separation (Inner Race vs. Outer Race vs. Ball defect) across 0 HP to 3 HP motor loads. Target detection accuracy: **≥ 95%**.
* **NASA IMS Run-to-Failure Dataset:** Measures early-warning lead time on continuous degradation logs. Target: Anomaly score must cross the `2.5×` warning threshold at least **24 hours prior** to physical bearing failure.

---

## 3. Environmental & MIL-STD Qualification Roadmap
For NABL-accredited laboratory testing under iDEX SPARK Milestone 3, hardware units undergo four core qualification tests:

1. **High-Temperature & Solar Radiation (MIL-STD-810H Method 501.7):** Continuous operation at **+70°C ambient** (simulating Thar Desert summer engine bays) with internal PCB temperatures maintained below **+85°C**.
2. **Low-Temperature Cold Soak (MIL-STD-810H Method 502.7):** Cold start and continuous operation after a 4-hour soak at **-40°C** (simulating high-altitude Ladakh winter deployment).
3. **Dust & Water Ingress (IEC 60529 IP67):** 8-hour fine talcum/silica dust chamber exposure followed by 30-minute water immersion at **1 meter depth** with zero moisture ingress past the Viton O-ring or M12 connector.
4. **Random Vibration & Gunfire Shock (MIL-STD-810H Method 514.8):** Swept-sine and random off-road tracked-vehicle vibration testing to confirm zero magnetic detachment and uninterrupted SPI sensor streaming.

---

## 4. Contributing & Code Hygiene Guidelines
For team members and collaborators adding new sensor drivers or AI architectures:
* **Modular Separation:** Keep all hardware serial/SPI logic inside `src/serial_ingestion.py` and never mix UI code into `src/ai_models.py`.
* **Offline Guarantee:** Pull requests introducing external cloud API calls, telemetry trackers, or internet dependencies will be rejected to preserve **EMCON silent-mode** compliance.
* **Simulation Parity:** Any new fault detector added to `src/ai_models.py` must have a matching synthetic fault generator in `src/simulator.py` so automated tests can run without physical hardware.
