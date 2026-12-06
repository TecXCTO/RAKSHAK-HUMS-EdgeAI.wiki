Welcome to the RAKSHAK-HUMS-EdgeAI wiki!

# RAKSHAK-HUMS Technical Wiki

Welcome to the official engineering documentation for **RAKSHAK-HUMS (Health & Usage Monitoring System)**—an indigenous, 100% offline Edge-AI predictive maintenance platform engineered for Indian military land systems and heavy industrial machinery.

## Documentation Index
1. **[System Architecture & Data Pipeline](System-Architecture)** — End-to-end signal flow from MEMS sensing to tactical EME alerts.
2. **[Mechanical Packaging & MIL-STD Specs](Mechanical-and-Environmental-Specs)** — CNC Aluminum 6061-T6 housing dimensions, N52SH magnetic coupling, and thermal management.
3. **[Signal Processing & AI Algorithms](Signal-Processing-and-AI-Pipeline)** — Mathematical equations for Bearing Kinematics, Hilbert Envelope Analysis, and PyTorch neural models.
4. **[Hardware Setup & Calibration Guide](Hardware-Setup-and-Calibration)** — ESP32
pinouts, sensor wiring, and field calibration procedures.
5. **[Field Deployment & Troubleshooting](Field-Deployment-and-Troubleshooting)** — Mounting guidelines for diesel engines, gearboxes, and tactical generators.
6. **[Testing & Validation Protocol](Testing-and-Validation-Protocol)** — Benchtop fault-injection matrix, dataset benchmarks, MIL-STD qualification plan, and contribution rules.


---

## Core Operational Metrics
* **Installation Time:** < 30 seconds (non-invasive magnetic mount)
* **Inference Latency:** < 15 ms per frame on local Edge compute
* **Connectivity:** 100% Offline / EMCON Silent Mode (Zero RF/Cloud dependency)
* **Early Warning Window:** 24 to 72 hours prior to catastrophic mechanical seizure
* **Operating Envelope:** -40°C to +85°C internal electronics | IP67 Ingress Protection
