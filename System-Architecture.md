# System Architecture & Data Pipeline

**RAKSHAK-HUMS** is designed around a deterministic four-stage cyber-physical pipeline that separates low-frequency terrain shock from high-frequency internal mechanical wear.

## 1. End-to-End Block Diagram

```text
[Engine / Gearbox Surface]
       │ (Mechanical Vibration + Heat + Acoustic Waves)
       ▼
┌─────────────────────────────────────────────────────────┐
│ STAGE 1: MULTI-MODAL SENSING LAYER                      │
│ • 3-Axis MEMS Accelerometer (Up to 6 kHz Bandwidth)     │
│ • K-Type Industrial Thermocouple (-20°C to +600°C)      │
│ • Ultrasonic / Acoustic MEMS Microphone                 │
└─────────────────────────────────────────────────────────┘
       │ (SPI / I2C High-Speed Acquisition @ 200–4000 Hz)
       ▼
┌─────────────────────────────────────────────────────────┐
│ STAGE 2: EDGE DSP & FEATURE EXTRACTION                  │
│ • Gravity DC Offset Removal & Butterworth Band-Pass     │
│ • Hanning-Windowed Real FFT & Power Spectral Density    │
│ • Hilbert Transform Envelope Demodulation               │
│ • Statistical Indicators (RMS, Kurtosis, Crest Factor)  │
└─────────────────────────────────────────────────────────┘
       │ (68-Dimensional Normalized Feature Vector)
       ▼
┌─────────────────────────────────────────────────────────┐
│ STAGE 3: SOVEREIGN OFFLINE EDGE-AI                      │
│ • Stage A: Unsupervised Autoencoder (15s Baseline)      │
│ • Stage B: Lightweight Transformer Fault Classifier     │
│ • Remaining Useful Life (RUL) Degradation Estimator     │
└─────────────────────────────────────────────────────────┘
       │ (Deterministic State Classification)
       ▼
┌─────────────────────────────────────────────────────────┐
│ STAGE 4: TACTICAL HMI & WORKSHOP DIAGNOSTICS            │
│ • Cabin LED Indicator (Green / Amber / Red)             │
│ • Local Streamlit Tactical Dashboard (USB / Wi-Fi Direct│
└─────────────────────────────────────────────────────────┘
```

## 2. Electronic Emission Control (EMCON) Security
Forward-deployed military vehicles cannot emit wireless RF signals that reveal GPS coordinates to enemy Electronic Warfare (EW) units.
* **Combat Mode:** All Wi-Fi and Bluetooth transceivers are physically disconnected via a hardware toggle switch. Telemetry is encrypted onto local flash storage, and alerts are delivered exclusively via wired cabin LEDs.
* **Workshop Mode:** Inside rear Corps of EME maintenance bays, technicians connect via USB-C or local Wi-Fi Direct to inspect spectral plots and download spare-part requisition logs.
