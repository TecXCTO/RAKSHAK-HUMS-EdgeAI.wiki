# Signal Processing & Edge-AI Algorithms

**RAKSHAK-HUMS** combines classical mechanical vibration physics with lightweight deep learning so models generalize across diverse vehicle fleets without massive labeled failure datasets.

## 1. Bearing Fault Kinematics
The system monitors four fundamental rolling-element fault frequencies derived from shaft rotational speed ($f_r = \text{RPM}/60$):

* **BPFO (Ball Pass Frequency Outer):** $\frac{N_b}{2} f_r \left(1 - \frac{B_d}{P_d}\cos\theta\right)$
* **BPFI (Ball Pass Frequency Inner):** $\frac{N_b}{2} f_r \left(1 + \frac{B_d}{P_d}\cos\theta\right)$
* **BSF (Ball Spin Frequency):** $\frac{P_d}{2B_d} f_r \left(1 - \left(\frac{B_d}{P_d}\cos\theta\right)^2\right)$
* **FTF (Fundamental Train Frequency):** $\frac{1}{2} f_r \left(1 - \frac{B_d}{P_d}\cos\theta\right)$

## 2. Hilbert Envelope Demodulation (`src/signal_processing.py`)
Off-road terrain impacts occur at low frequencies (`5–50 Hz`), while early bearing spalling excites high-frequency structural resonances (`> 500 Hz`).
1. **Band-Pass Filtering:** A 3rd-order Butterworth filter strips low-frequency road rumble.
2. **Hilbert Transform:** Computes the analytical signal $z(t) = x(t) + j\mathcal{H}\{x(t)\}$ and extracts the amplitude envelope $|z(t)|$.
3. **Envelope FFT:** Reveals repeating bearing impact harmonics buried inside loud diesel engine noise.

## 3. Dual-Stage Neural Architecture (`src/ai_models.py`)
* **Stage 1 — `VibrationAutoencoder`:** Trained exclusively on 20 frames (~15 seconds) of healthy engine operation. Any mechanical degradation increases reconstruction MSE error above dynamic thresholds (`2.5×` baseline for Warning, `5.0×` for Critical).
* **Stage 2 — `TransformerFaultClassifier`:** Uses multi-head self-attention across spectral frequency bins and thermal gradients to classify specific failure modes and estimate Remaining Useful Life (RUL).
