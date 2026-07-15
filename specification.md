# RTSIP: Real-Time Signal Identification & Processing Engine
## Project Specification & Learning Guide

Welcome to the **RTSIP** project. This document serves as a step-by-step guide to building a real-time signal analysis pipeline while learning the fundamental concepts of Digital Signal Processing (DSP), radar analysis, and modern C++.

---

## The Big Picture: How Radar Signals Work

A radar system transmits short bursts of electromagnetic energy called **pulses**. An intercept receiver captures these pulses. To identify the radar, we analyze three layers of the signal:
1. **Interpulse (Between-Pulse) Level:** Timing patterns of when pulses arrive.
2. **Intrapulse (Within-Pulse) Level:** The internal structure of a single pulse.
3. **Spectral (Frequency) Level:** The frequency spectrum of the pulse.

```
       Pulse 1                     Pulse 2
     ┌─────────┐                 ┌─────────┐
     │  Intra  │                 │  Intra  │
 ────┴─────────┴─────────────────┴─────────┴────► Time
     ◄───PW────►                 ◄───PW────►
     ◄───────────────PRI───────────────────►
```

---

## Core Concepts Explained

### 1. Interpulse Analysis (Between Pulses)
*   **What it is:** Analyzing parameters that occur *between* consecutive pulses.
*   **Key Parameters:**
    *   **TOA (Time of Arrival):** The exact timestamp when a pulse is detected.
    *   **PRI (Pulse Repetition Interval):** The time gap between two consecutive pulses ($PRI_i = TOA_i - TOA_{i-1}$).
    *   **PRF (Pulse Repetition Frequency):** How many pulses are sent per second ($PRF = 1 / PRI$).
*   **Goal:** Radars change their PRI patterns to avoid jamming or detection. We will write algorithms to detect:
    *   **Constant PRI:** Static interval (e.g., $1000\mu s, 1000\mu s, 1000\mu s$).
    *   **Staggered PRI:** Alternating patterns (e.g., $1000\mu s, 1500\mu s, 1000\mu s$).
    *   **Jittered PRI:** Randomized intervals (e.g., $980\mu s, 1015\mu s, 990\mu s$).

### 2. Intrapulse Analysis (Inside the Pulse)
*   **What it is:** Analyzing the modulation *within* a single pulse's duration (Pulse Width - PW).
*   **Key Waveforms:**
    *   **Unmodulated CW (Continuous Wave):** A pure sine wave at a single frequency.
    *   **Linear Frequency Modulation (LFM / Chirp):** The frequency sweeps up or down linearly over time.
    *   **Phase-Coded (e.g., Barker Code):** The phase shifts by $180^\circ$ at specific intervals to encode a binary signature.

### 3. Fullpulse Spectrum (The Frequency Domain)
*   **What it is:** Converting the time-domain signal (amplitude over time) into the frequency-domain (amplitude over frequency) using a **Fast Fourier Transform (FFT)**.
*   **Goal:** By analyzing the spectrum of the pulse, we extract features like:
    *   **Bandwidth:** The range of frequencies the pulse occupies.
    *   **Center Frequency:** The peak frequency.
    *   **Spectral Centroid / Skewness:** The shape of the spectrum, which helps distinguish noise from active signals.

### 4. Modulation Identification (Classification)
*   **What it is:** Combining the spectral features and intrapulse features to classify what type of modulation is used (e.g., CW, LFM, or PSK).

### 5. Ensemble Decision Maker (The Emitter Library)
*   **What it is:** A database of known emitter signatures. We combine (ensemble) the Interpulse pattern (PRI) + Intrapulse modulation + Spectrum profile to make a final prediction of the exact emitter name (e.g., "S-Band Airport Radar", "X-Band Missile Seeker").

---

## Project Roadmap

We will implement the project in 5 logical modules:

### Module 1: Ingestion & Pulse Generation
*   **Goal:** Simulate a pulse emitter that generates mock radar data streams.
*   **C++ Concepts:** `struct`, `std::vector`, `std::string_view`, `std::optional`.

### Module 2: Interpulse Processor
*   **Goal:** Calculate PRI and detect the PRI pattern (Constant, Staggered, Jittered).
*   **C++ Concepts:** Algorithms (`std::adjacent_difference`), basic statistics.

### Module 3: Intrapulse Simulator & Waveform Analyzer
*   **Goal:** Generate raw mathematical values for CW and LFM pulses and verify their frequency slope.
*   **C++ Concepts:** Math functions, vectors, template programming.

### Module 4: Spectral Analyzer (FFT & Feature Extraction)
*   **Goal:** Implement a simple DFT/FFT to extract bandwidth and peak frequency.
*   **C++ Concepts:** Complex numbers (`std::complex`), arrays.

### Module 5: Real-Time Event loop & Callbacks
*   **Goal:** Run receiver and analyzer concurrently, triggering alarms on specific emitters.
*   **C++ Concepts:** `std::thread`, `std::mutex`, `std::condition_variable`, Lambdas, `std::function`.
