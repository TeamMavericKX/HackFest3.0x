---
title: Feasibility & Physics Math
project: Solar-Doctor
phase: 02 - Feasibility & Math
status: IN PROGRESS
tags: [Engineering, Calculations, ThermalAnalysis, VoltageDivider, MOSFET]
aliases: ["Phase 2 Feasibility", "Physics Math", "Feasibility & Calculations"]
date: 2025-11-21
owner: mr.princetheprogrammerbtw
---

# PHASE 2: FEASIBILITY & PHYSICS MATH

## 2.1 The Input Power Analysis
We are designing for a standard "Commercial Solar Panel" (Reference: 350W Poly-crystalline).

*   Max Open Circuit Voltage (Voc): 46V DC
*   Max Short Circuit Current (Isc): 9.5A DC
*   Our Target: The device must handle 50V and 10A to be safe.

## 2.2 The Switching Math (MOSFET Selection)
This is the heart of the project. We need to bypass 10A of current.

*   Component Choice: IRF540N (N-Channel MOSFET).
*   Specs: VDSS = 100V, ID = 33A.
*   Safety Factor: 33A / 10A = 3.3x.

### Thermal Calculation
Judges love this calculation.

Formula:
```
P_heat = I^2 × R_DS(on)
```

Values:
*   Current (I) = 10 Amps (Max Load).
*   On-Resistance (R_DS(on)) = 0.044 Ω (from Datasheet).

Calculation:
```
P_heat = 10^2 × 0.044 = 100 × 0.044 = 4.4 Watts
```

Verdict: 4.4W is significant heat. A bare MOSFET can only dissipate ~1W.
Engineering Fix: We must use a small Aluminium Heatsink (5°C/W).
Judge Answer: "Sir, we calculated 4.4W dissipation, so we added a TO-220 Heatsink to keep the junction temperature below 60°C."

<h2>2.3 Powering the ESP32 (Buck Converter)</h2>
The ESP32 needs 3.3V. The Panel gives 40V.

Can we use LDO (AMS1117)?
*   Drop = 40V - 3.3V = 36.7V.
*   Current = 0.1A (WiFi Active).
*   Heat = 36.7 × 0.1 = 3.6W. This will cause immediate failure due to overheating.

Solution: LM2596 HV (High Voltage Version) Buck Converter.
*   Input: Up to 60V.
*   Efficiency: ~90%.
*   Heat: Negligible. This is a suitable solution.

<h2>2.4 Sensor Calibration (Voltage Divider)</h2>
The ESP32 ADC pin is rated for a maximum of 3.3V. We need to scale a 50V input down to 3.3V.

Formula:
```
V_out = V_in × R2 / (R1 + R2)
```

Target: 50V Input → 3.3V Output.

Selection:
Let R2 = 10k Ω.
```
3.3 = 50 × 10000 / (R1 + 10000)
```

Solving for R1...
R1 ≈ 150kΩ.

Resolution:
*   ESP32 ADC is 12-bit (4096 steps).
*   Range 0-50V.
*   Accuracy = 50V / 4096 ≈ 0.012V. This offers high precision.

<h2>2.5 The Logic Level Trap</h2>
Issue: ESP32 GPIO provides 3.3V, but the IRF540N MOSFET requires 10V at its Gate to fully turn on. Supplying only 3.3V will cause the MOSFET to operate in its linear region, leading to significant power dissipation and potential failure.

The Fix: We need a Gate Driver Circuit.
*   Utilize a small PC817 Optocoupler or a 2N2222 Transistor to switch a higher voltage (12V-40V, derived from the panel) to the MOSFET's Gate.
*   Circuit Note: We will tap into the Buck Converter's input to trigger the Gate.

<h2>Phase 2 Deliverable: Feasibility Chart</h2>
Visualizing the System Safety Margins (Engineering Limits).

```mermaid
gantt
    title System Safety Margins (Engineering Limits)
    dateFormat X
    axisFormat %s
    
    section Voltage (V)
    Panel Output (46V) :active, 0, 46
    Device Limit (100V) :crit, 0, 100
    Safety Margin (+54V) :done, 46, 100

    section Current (A)
    Max Load (10A) :active, 0, 10
    MOSFET Limit (33A) :crit, 0, 33
    Safety Margin (+23A) :done, 10, 33

    section Temp (C)
    Operating Temp (60C) :active, 0, 60
    Melting Point (175C) :crit, 0, 175
    Safety Margin (+115C) :done, 60, 175
```

<h2>Phase 2 Checklist</h2>
- [x] Calculated Max Heat Dissipation (4.4W).
- [x] Selected Heatsink (Required).
- [x] Validated Voltage Divider Resistors (150k / 10k).
- [x] Confirmed Logic Level Driver logic (Need Optocoupler).
- [x] Verified Buck Converter limits (LM2596HV).
Physics is on our side. We have proven this can work and won't fail under standard conditions.

[[03_Architecture]]