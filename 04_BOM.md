---
title: Component Selection (BOM)
project: Solar-Doctor
phase: 04 - Component Selection (BOM)
status: LOCKED
tags: [BOM, Electronics, Sensors, CostAnalysis]
aliases: ["Phase 4 BOM", "Bill of Materials", "Component Selection"]
date: 2025-11-21
owner: mr.princetheprogrammerbtw
---

# PHASE 4: COMPONENT SELECTION (BOM)

## 4.1 The Core Controller
Component: ESP32-WROOM-32D (DevKit V1).
Rationale:
*   Dual Core: Core 0 handles Wi-Fi/Mesh; Core 1 handles Sampling & TinyML, providing better performance than single-core microcontrollers.
*   12-bit ADC: Offers higher precision for voltage reading.
*   Cost: ₹280 - ₹350.
*   Alternative Considerations: ESP8266 (insufficient for TinyML). Raspberry Pi Pico W (good, but ESP32 has more extensive community support for Mesh networking).

## 4.2 The Current Sensor
Component: ACS712-20A (Hall Effect Module).
Rationale:
*   Isolated: Provides electrical isolation from the high-voltage wire through magnetic sensing, ensuring safety for the ESP32.
*   Range: -20A to +20A, suitable for the target 10A current.
*   Cost: ₹150.
*   Production Note: For prototype development, ACS712 is utilized. For production, a Shunt Resistor combined with an OpAmp would be considered for 0.1% accuracy.

## 4.3 The Voltage Sensor
Component: Custom Voltage Divider (Using Metal Film Resistors).
Parts:
*   R1: 150kΩ (1% Tolerance, 1/4 Watt).
*   R2: 10kΩ (1% Tolerance).
Rationale:
*   Modules like "ZMPT101B" are designed for AC voltage. For DC applications, a simple resistor network offers an accurate and cost-effective solution.
*   Cost: ₹5.

<h2>4.4 The Switch</h2>
Component: IRF540N (N-Channel MOSFET) + PC817 (Optocoupler).
Rationale:
*   MOSFET: Capable of handling 100V / 33A with fast switching speeds.
*   Optocoupler: Crucial for safety, providing galvanic isolation between the 40V solar side and the 3.3V ESP32 side. This protects the ESP32 in case of MOSFET failure.
*   Heatsink: A TO-220 Aluminium Heat Sink is essential for loads exceeding 3A to manage thermal dissipation.
*   Cost: ₹80 (MOSFET + Opto + Heatsink).

## 4.5 Power Supply
Component: LM2596HVS (High Voltage Buck Converter).
Rationale:
*   "HVS" designation: The High Voltage (HV) version is critical as a standard LM2596 would fail at 40V. This version safely handles inputs up to 60V.
*   Output: Regulates power down to 5V/3A for the ESP32.
*   Cost: ₹120.

## 4.6 Bill of Materials (BOM)

| Category    | Component              | Qty | Unit Price (₹) | Total (₹) | Role                       |
| :---------- | :--------------------- | :-- | :------------- | :-------- | :------------------------- |
| Controller  | ESP32-WROOM DevKit     | 1   | 320            | 320       | The Brain & Mesh Node      |
| Sensor      | ACS712 (20A) Module    | 1   | 150            | 150       | Measures Current           |
| Sensor      | Resistors (150k, 10k)  | Set | 10             | 10        | Measures Voltage           |
| Switching   | IRF540N MOSFET         | 2   | 25             | 50        | Active Bypass Switch       |
| Isolation   | PC817 Optocoupler      | 2   | 10             | 20        | Protects ESP32             |
| Power       | LM2596HVS Buck         | 1   | 130            | 130       | Power from Solar           |
| Misc        | PCB / Wires / Heatsink | Set | 200            | 200       | Assembly                   |
| **TOTAL**   |                        |     |                | **₹880**  | **Under ₹1000 Target!**    |

Note: The BOM cost is calculated per node. A minimum of two nodes is recommended for demonstrating Mesh networking capabilities, though a single node is sufficient to showcase core logic.

## 4.7 Schematic Concept
Before proceeding with the detailed schematic design in Phase 5, the following conceptual connections are envisioned:

*   Solar (+) → Current Sensor → Panel → Solar (-)
*   Solar (+) → Buck Converter Input
*   Buck Converter Output (5V) → ESP32 (Vin)
*   ESP32 (GPIO) → Optocoupler → MOSFET Gate
*   MOSFET Drain/Source → Parallel to Panel (Bypass Path)

## Phase 4 Checklist
- [x] Selected ESP32 for Dual Core processing power.
- [x] Chose ACS712 (Hall Effect) for current measurement with isolation.
- [x] Incorporated PC817 Optocoupler for logic protection and safety.
- [x] Picked LM2596HVS (High Voltage) specifically for robust power conversion.
- [x] Total BOM cost verified to be under ₹1000.

This component selection offers a cost-effective, robust, and technically sound foundation for the project.

[[05_Circuit_Design]]