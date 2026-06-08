# PI-Controlled Phase Locked Loop (PLL) for GPS Doppler Tracking and Noise-Robust Synchronization

![MATLAB](https://img.shields.io/badge/MATLAB-Simulink-orange)
![Control Systems](https://img.shields.io/badge/Domain-Control%20Systems-blue)
![Communication Systems](https://img.shields.io/badge/Application-GPS%20Frequency%20Tracking-green)

---

## Project Overview

This project presents the design, implementation, and analysis of a Phase Locked Loop (PLL) using MATLAB Simulink for frequency synchronization, dynamic frequency tracking, GPS-inspired Doppler tracking, and noise robustness evaluation.

The PLL architecture consists of a Phase Detector (PD), a Proportional-Integral (PI) Loop Filter, and a Voltage Controlled Oscillator (VCO) connected in a closed feedback loop.

The system was analyzed under multiple operating conditions, including:

- Lock acquisition
- Frequency step tracking
- Doppler frequency tracking
- Noise robustness analysis

The project demonstrates how PLLs are used in real-world GPS receivers, wireless communication systems, radar systems, clock recovery circuits, and frequency synthesizers.

---

# Motivation

In modern communication systems, the receiver must remain synchronized with incoming signals even when:

- Carrier frequency changes
- Doppler shifts occur
- Noise corrupts the received signal
- Oscillator mismatch exists

A Phase Locked Loop (PLL) is one of the most widely used synchronization techniques for solving these problems.

This project investigates the ability of a PI-controlled PLL to maintain synchronization under realistic operating conditions.

---

# System Architecture

The complete PLL consists of the following blocks:

1. Reference Signal Generator
2. Phase Detector
3. PI Loop Filter
4. Voltage Controlled Oscillator (VCO)
5. Feedback Path

```text
Reference Signal
       │
       ▼
 ┌────────────┐
 │ Phase      │
 │ Detector   │
 └─────┬──────┘
       │ Phase Error
       ▼
 ┌────────────┐
 │ PI Loop    │
 │ Filter     │
 └─────┬──────┘
       │ Control Voltage
       ▼
 ┌────────────┐
 │ VCO        │
 └─────┬──────┘
       │
       └────────── Feedback
```

---

# Mathematical Model

## Phase Detector

The phase detector compares the reference signal and VCO output.

\[
e(t)=V_{ref}(t)\times V_{vco}(t)
\]

where:

- \(V_{ref}\) = Reference signal
- \(V_{vco}\) = VCO output

---

## PI Loop Filter

The loop filter used in this project is:

\[
G(s)=1+\frac{5}{s}
\]

Equivalent Transfer Function:

\[
G(s)=\frac{s+5}{s}
\]

Controller Parameters:

| Parameter | Value |
|------------|--------|
| Kp | 1 |
| Ki | 5 |

Purpose:

- Eliminate steady-state error
- Improve lock performance
- Reduce phase fluctuations

---

## Voltage Controlled Oscillator (VCO)

The VCO frequency is controlled by the loop filter output.

\[
\omega_{vco}=\omega_0+K_{vco}V_c
\]

where:

| Parameter | Value |
|------------|--------|
| \(K_{vco}\) | 10 |
| \(\omega_0\) | 6283 rad/s |

Corresponding free-running frequency:

\[
f_0 = 1000Hz
\]

---

# Simulation Parameters

| Parameter | Value |
|------------|--------|
| Reference Frequency | 1000 Hz |
| Frequency Step | 1000 → 1200 Hz |
| Doppler Tracking Range | 1000 → 1050 Hz |
| Ramp Slope | 2.5 Hz/s |
| Simulation Time | 20 s |
| Kp | 1 |
| Ki | 5 |
| VCO Gain | 10 |
| Initial Frequency | 1000 Hz |

---

# Experiment 1: Lock Acquisition

## Objective

Verify whether the PLL can achieve synchronization with a reference signal.

### Input

Reference Frequency:

\[
1000Hz
\]

### Observations

- Phase error reduced and stabilized
- Loop filter output settled
- VCO synchronized with reference

### Result

✔ Successful Lock Acquisition

---

# Experiment 2: Frequency Tracking

## Objective

Evaluate PLL performance when the reference frequency changes abruptly.

### Frequency Change

| Time | Frequency |
|--------|--------|
| 0-10 s | 1000 Hz |
| 10-20 s | 1200 Hz |

### Observations

- Phase error increased temporarily
- Loop filter adjusted control voltage
- VCO frequency corrected automatically
- Synchronization re-established

### Result

✔ Successful Frequency Tracking

---

# Experiment 3: Noise Robustness Analysis

To evaluate PLL stability under noisy conditions, Band-Limited White Noise was added to the reference signal.

### Noise Cases Tested

| Case | Noise Power |
|--------|--------|
| Case 1 | 0 |
| Case 2 | 0.001 |
| Case 3 | 0.01 |

---

## Results

| Noise Power | Phase Error Ripple | Lock Status |
|------------|-------------------|-------------|
| 0 | Very Low | Locked |
| 0.001 | Moderate | Locked |
| 0.01 | High | Locked |

### Observations

- Increased noise resulted in higher phase jitter.
- Loop filter ripple increased with noise power.
- PLL remained stable and synchronized in all cases.

### Result

✔ Noise Robust Operation Demonstrated

---

# Experiment 4: GPS Doppler Tracking

## Objective

Simulate realistic Doppler frequency shifts observed in GPS systems.

### Doppler Model

Reference frequency was varied using a Ramp block:

| Parameter | Value |
|------------|--------|
| Initial Frequency | 1000 Hz |
| Final Frequency | 1050 Hz |
| Ramp Slope | 2.5 Hz/s |
| Simulation Duration | 20 s |

### Frequency Profile

| Time | Frequency |
|--------|--------|
| 0 s | 1000 Hz |
| 5 s | 1012.5 Hz |
| 10 s | 1025 Hz |
| 15 s | 1037.5 Hz |
| 20 s | 1050 Hz |

### Observations

- PLL continuously tracked changing frequency.
- No loss of synchronization observed.
- Phase error remained bounded.
- Stable Doppler compensation achieved.

### Result

✔ Successful GPS Doppler Tracking

---

# Overall Results

| Performance Metric | Status |
|-------------------|---------|
| PLL Stability | ✔ Pass |
| Lock Acquisition | ✔ Pass |
| Frequency Tracking | ✔ Pass |
| Noise Robustness | ✔ Pass |
| Doppler Tracking | ✔ Pass |
| Synchronization Accuracy | ✔ Pass |

---

# Applications

This PLL architecture can be applied to:

- GPS Receivers
- Satellite Communication Systems
- Radar Tracking Systems
- Wireless Communication Receivers
- Clock Recovery Circuits
- Frequency Synthesizers
- Software Defined Radio (SDR)
- 5G Synchronization Systems

---

# Future Work

Potential enhancements include:

- Adaptive PLL Design
- Digital PLL Implementation
- FPGA Deployment
- Kalman Filter Assisted Tracking
- Multi-Satellite GPS Synchronization
- Carrier Recovery for Wireless Receivers

---

# Software and Tools

| Tool | Purpose |
|--------|--------|
| MATLAB | Modeling and Analysis |
| Simulink | System Simulation |
| Scope Blocks | Signal Visualization |
| Transfer Function Blocks | PI Controller Design |

---

# Repository Structure

```text
PLL-GPS-Doppler-Tracking/
│
├── README.md
├── Simulink_Model/
│   └── PLL_GPS_Doppler_Tracking.slx
│
├── Results/
│   ├── Lock_Acquisition.png
│   ├── Frequency_Tracking.png
│   ├── Noise_0_001.png
│   ├── Noise_0_01.png
│   └── Doppler_Tracking.png
│
└── Report/
    └── PLL_Project_Report.pdf
```

---

# Author

**Ashima Bakshi**

Electronics and Communication Engineering

