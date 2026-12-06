# Field Deployment & Troubleshooting Guide

This guide provides standardized mounting rules and quick diagnostic troubleshooting steps for field technicians deploying **RAKSHAK-HUMS** on military vehicles and diesel power generators.

---

## 1. Sensor Placement Guidelines by Vehicle Subsystem

To capture clean high-frequency mechanical vibrations without structural damping, mount the sensor pod directly onto rigid load-bearing housings:

| **Target Subsystem** | **Recommended Mounting Point** | **Avoid Mounting On** |
| :--- | :--- | :--- |
| **Diesel Engine Block** | Flat machined steel boss near the main crankshaft front/rear bearing housing | Thin sheet-metal valve covers, plastic air intake manifolds, or radiator shrouds |
| **Gearbox / Transmission** | Lower cast-iron casing adjacent to the input/output shaft bearings | Gearshift linkage brackets or rubber-isolated mounting crossmembers |
| **Turbocharger** | Compressor-side bearing housing (using M6 bolt flange + thermal pad) | Exhaust turbine volute (> 500°C exceeds magnetic Curie limits) |
| **Tactical Field Generator** | Drive-end (DE) alternator bearing bracket | Outer acoustic canopy sheet metal |

---

## 2. Pre-Deployment Checklist (2-Minute Field SOP)
1. **Surface Prep:** Scrape off thick dried mud, flaking rust, or heavy grease using a wire brush so the base plate sits flush.
2. **Magnetic Engagement:** Press the sensor pod firmly onto the steel surface until both **N52SH magnets** lock completely flat with zero wobble.
3. **Cable Strain Relief:** Route the M12 armored cable away from exhaust manifolds and moving fan belts; secure with high-temp stainless steel zip ties every 30 cm.
4. **EMCON Verification:** Confirm the physical RF toggle switch is set to **SILENT (OFF)** before entering forward operational zones.
5. **Baseline Calibration:** Run the engine at normal operating idle/cruise RPM for 15 seconds to lock in the healthy vibration baseline.

---

## 3. Field Troubleshooting Matrix

| **Symptom / Alert** | **Likely Root Cause** | **Corrective Action** |
| :--- | :--- | :--- |
| **False `WARNING` immediately after mounting** | Sensor pod tilted on a curved surface or sitting on thick paint/mud | Clean mounting surface and re-seat magnets flat; re-run 15s baseline calibration |
| **High `Anomaly Score` only on rough terrain** | Sensor mounted on a flexible bracket instead of rigid engine casting | Relocate pod directly onto heavy cast-iron engine/gearbox housing |
| **Thermocouple reads `0.0°C` or `NaN`** | Loose M12 connector pin or broken K-type thermocouple junction | Inspect M12 locking ring and verify continuity across thermocouple leads |
| **Serial Port Connection Error on Workshop Tablet** | Background terminal or serial monitor holding the COM port lock | Close other serial apps, unplug/replug USB-C cable, and restart dashboard |
| **Repeated `EARLY_WEAR` at `1X` RPM after maintenance** | Coupling or belt misalignment introduced during recent servicing | Inspect shaft alignment and check engine mounting bolts for looseness |
