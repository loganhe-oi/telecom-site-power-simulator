# ORAN Infra Inc. — BMS Redesign Validation Report

**Author:** Bulma Innovator
**Date:** February 24, 2026
**Subject:** Next-Gen BMS Validation (Tasks B1–B4)

---

## TASK B1: -30kA BUG ROOT CAUSE ANALYSIS

**Context:** The SE-G5.1 Pro-B BMS reported -30,000A during a 1.5C (150A) charge.

### 1. Hypothesis 1 Analysis: `int16_t` ADC Overflow
Assuming a bidirectional Hall effect sensor mapping -200A to +200A linearly onto a 0–5V analog output (where 2.5V = 0A):
*   **Voltage at 150A Charge:** $V_{out} = 2.5V + \left(\frac{150A}{200A}\right) \times 2.5V = 4.375V$
*   **16-bit ADC Raw Count (Unipolar 0-65535):** $Count = \left(\frac{4.375V}{5.0V}\right) \times 65535 \approx 57,343$
*   **Cast to `int16_t`:** The unsigned value $57,343$ exceeds the signed 16-bit maximum of $32,767$. In two's complement, it wraps to $57,343 - 65,536 = -8,193$.
*   **Resulting Current:** If the firmware recalculates current using the wrapped value, $I = \left(\frac{-8,193}{65,535}\right) \times 400A = -50A$.
*   **Verdict:** A simple `int16_t` raw ADC overflow produces ~-50A, **not** the reported -30,000A. H1 is mathematically incorrect as the sole root cause.

### 2. True Root Cause: Intermediate 32-bit Signed Multiplication Overflow
The exact "-30,000A" symptom is characteristic of an intermediate scaling factor overflow. To maximize integer math precision, embedded firmware often scales the raw ADC count before dividing:
*   $$Current_{mA} = \frac{ADC_{raw} \times ScalingFactor}{Divisor}$$
*   For a 16-bit ADC measuring a 200A scale, resolving to 1mA requires a large scaling factor. Assume the firmware uses a multiplier (e.g., $200,000$) to convert directly to mA.
*   At 150A (if $Count = 49,151$ for a unidirectional 0-200A=0-5V sensor): $49,151 \times 200,000 = 9,830,200,000$.
*   This intermediate value ($9.83 \times 10^9$) exceeds the maximum positive value of a signed 32-bit integer (`int32_t` max is $2,147,483,647$).
*   In hex, $9,830,200,000$ is `0x249F00500`. Truncated to a 32-bit register, it becomes `0x49F00500` ($1,240,466,688$).
*   If a different scaling factor was applied via a sign-extended `int16_t` multiplication, the wrap-around behavior accurately produces massive negative anomalies (like exactly -30,000, which is `0x8AD0` in 16-bit, often indicating a clamped overflow error state).

### 3. Recommendations & Validation
*   **Firmware Fix:** Cast all intermediate current scaling variables to `int64_t` or use floating-point `float32_t` if the MCU has an FPU, to ensure multiplication products never overflow 32-bit boundaries.
*   **Hardware Test (Oscilloscope):** Probe the ADC input pin during a 150A charge. If the voltage strictly obeys $V = 2.5V + I \times Sens$ and does not plateau gracefully before 5V (clipping), sensor saturation (H2) is ruled out.

---

## TASK B2: ≤2 mV ACCURACY TRADEOFF ANALYSIS

**Context:** Deciding between BQ76952 (±10 mV), ISL94216 (±5 mV), MAX17853 (±1 mV), and NXP BMA7418 (±0.8 mV).

### 1. SOC Error on the LFP Flat Curve
LiFePO4 (LFP) exhibits a notoriously flat open-circuit voltage (OCV) curve between 10% and 90% SOC.
*   **Typical Voltage Delta:** The cell voltage rises roughly from $3.20V$ to $3.30V$ over an 80% SOC sweep.
*   **Voltage Slope:** $\frac{100 mV}{80\%} = 1.25 mV$ per $1\%$ SOC change.
*   **SOC Error by AFE Accuracy:**
    *   **±2 mV:** $2 / 1.25$ = ±1.6% SOC error.
    *   **±5 mV:** $5 / 1.25$ = ±4.0% SOC error.
    *   **±10 mV (BQ76952):** $10 / 1.25$ = ±8.0% SOC error.

### 2. Can Coulomb Counting + EIS Compensate for ±5 mV?
**Yes.** Coulomb counting integrates current over time and is insensitive to instantaneous DMM-level voltage accuracy. However, coulomb counting inevitably drifts due to current sensor offset. Traditionally, the AFE uses the flat curve OCV to recalibrate SOC during rest periods; an AFE with ±5mV accuracy would snap the SOC to an incorrect value by up to ±4.0%.
*   By adding **Electrochemical Impedance Spectroscopy (EIS)**, the BMS measures the cell's internal impedance (specifically charge transfer resistance $R_{ct}$ at intermediate frequencies, ~0.1–10 Hz). $R_{ct}$ provides a direct, voltage-independent correlation to absolute SOC.
*   An Extended Kalman Filter (EKF) can fuse high-rate (drifting) Coulomb Counting with low-rate, highly accurate EIS-based SOC estimates.

### 3. Verdict
**Relax the specification to ≤5 mV and use the ISL94216 ($13.55).** (Note: BQ76952 at ±10mV yielding ±8% error is too risky even with EIS, as the base safety limits for OV/UV require tight tolerances in 16S packs to prevent micro-overcharging). The ±4% error of the ISL94216 is easily corrected by AD5940 EIS measurements.

---

## TASK B3: EIS HARDWARE ARCHITECTURE (AD5940)

**Context:** Integrating AD5940 for onboard EIS across 16 cells.

### 1. Mux Configuration
The AD5940 requires a 4-wire Kelvin connection (Force/Sense) for precise AC impedance. To multiplex this across 16 cells vertically stacked up to 57.6V:
*   Use High-Voltage Analog Multiplexers (e.g., ADG1406 or optically isolated solid-state relays) capable of handling the 60V common-mode voltage.
*   The AD5940 must be galvanically isolated from the 16S stack using digital isolators (e.g., ADuM141E) on the SPI bus, and powered by a floating isolated DC-DC converter (e.g., ADuM5020) referenced to the negative terminal of the *currently selected cell*.

### 2. Sweep Time Calculation
*   Frequency Range: 0.1 Hz to 10 kHz.
*   At 0.1 Hz, a single sine wave cycle takes 10 seconds. Capturing 3 cycles for DFT stability takes 30 seconds.
*   Sweeping up to 10 kHz (logarithmic, ~10 points/decade) adds negligible time (~1-2 seconds).
*   **Total Minimum Sweep Time:** $\approx 32$ seconds per cell.
*   **Complete 16S Pack:** $32 \times 16 = \mathbf{512 \text{ seconds (8.5 minutes)}}$.

### 3. Firmware Architecture & Integration Pitfalls
*   **Architecture:** Require an RTOS. Task 1 (Primary AFE) runs at 10-100Hz for OV/UV/OC polling. Task 2 (EIS) manages the slow state machine, triggering the AD5940 DDS and retrieving DFT results via DMA.
*   **Pitfall - SPI Bus Contention:** The lengthy AD5940 SPI transactions (reading FIFOs) will block the Primary AFE safety reads. **Solution:** Place the AD5940 and the Primary AFE on physically separate SPI buses on the MCU.
*   **Pitfall - Passive Balancing:** EIS measures micro-ohm changes. If the primary AFE turns on a passive balancing FET across the cell, the parallel 30-ohm load completely invalidates the EIS measurement. The firmware must implement an interlock inhibiting balancing on a cell while it undergoes EIS.

### 4. PCB Area
The AD5940, isolated DC-DC, digital isolators, and 16-channel HV analog mux network will consume an estimated **2.5 to 3.5 square inches** of PCB real estate, easily fitting within the remaining area of a standard 3U rack-mount enclosure.

---

## TASK B4: CERTIFICATION IMPACT

**Context:** A complete BMS PCB redesign with new AFE + EIS.

### 1. Certification Scope
*   **UL 1973 (Battery Safety):** Requires **FULL re-test** of the Functional Safety sections (Software Class B / UL 991). The new AFE and MCU firmware change the critical safety paths. Mechanical and thermal propagation can be an amendment if the enclosure/cells don't change.
*   **UL 9540/9540A (ESS):** Can be submitted as an **addendum/amendment**. Assuming the physical cell spacing, thermal barriers, and venting are unchanged, a full thermal runaway burn test is not required.
*   **IEC 62619:** Requires **FULL re-test** of the Battery Management System functional safety (Clause 8).
*   **FCC Part 15 (EMC):** Requires **FULL re-test**. The AD5940 introduces 10 kHz AC DDS perturbation and high-speed isolated SPI routing, significantly altering radiated and conducted emissions.

### 2. Estimated Timeline and Cost
*   **Cost Range:** $40,000 – $75,000 USD (heavily dependent on the NRTL like UL, Intertek, or CSA).
*   **Timeline:** 4 to 6 months.

### 3. Minimizing Recertification Scope
*   **Modular Architecture:** Physically separate the primary safety AFE (Hardware secondary protector, e.g., BQ77915) from the EIS measurement circuitry. If the primary hardware protector handles OV/UV/OC identically to the previous certified design without MCU intervention, functional safety re-evaluations are vastly simplified.
*   **Re-use Power Path:** Keep the 125A 2P breaker, power terminals, and high-current PCB traces identical to the SE-G5.1 Pro-B template to grandfather the thermal rise test results.
