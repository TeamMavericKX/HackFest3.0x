---
title: Circuit Design (Schematic)
project: Solar-Doctor
phase: 05 - Circuit Design
status: DRAFTING
tags: [Schematic, Kicad, Electronics, Optocoupler, Protection]
aliases: ["Phase 5 Circuit Design", "Schematic Design"]
date: 2025-11-21
owner: mr.princetheprogrammerbtw
---

# PHASE 5: CIRCUIT DESIGN (SCHEMATIC)
Mapping the Electrons: The Electrical Blueprint.

## 5.1 Critical Sub-Circuits
The design is divided into three distinct functional blocks.

### A. The Sensing Block (Voltage & Current)
*   **Current (ACS712):**
    *   `VCC` → ESP32 5V
    *   `GND` → ESP32 GND
    *   `OUT` → GPIO 34 (Input-Only Pin)
    *   **Note:** The ACS712 outputs a baseline of 2.5V at 0A, which requires software calibration.
*   **Voltage (Divider):**
    *   Solar Positive (+) → R1 (150kΩ)
    *   R1 → GPIO 35 (Input-Only Pin)
    *   GPIO 35 → R2 (10kΩ) → GND
    *   **Safety:** A 5.1V Zener Diode should be placed in parallel with R2. In case of a voltage spike, the Zener will clamp the voltage and protect the ESP32's ADC pin.

### B. The Switching Block
This block handles the high-power switching with galvanic isolation.

*   **Trigger:** ESP32 GPIO 26 outputs a 3.3V signal.
*   **Optocoupler (PC817):**
    *   Pin 1 (Anode) ← GPIO 26 (via a 220Ω current-limiting resistor)
    *   Pin 2 (Cathode) ← GND
    *   Pin 3 (Emitter) → Solar Ground (-)
    *   Pin 4 (Collector) → MOSFET Gate
*   **MOSFET (IRF540N):**
    *   **Gate** ← Pulled up to 12V (tapped from the Buck converter input) via the Optocoupler's collector.
    *   **Drain** → Solar Positive (+)
    *   **Source** → Solar Negative (-)
    *   **Note:** This configuration creates a "Short Circuit" Bypass, which is a standard and valid method for bypassing current-source devices like PV panels.

### C. The Power Block (Parasitic Power)
*   **Input:** Solar (+) and Solar (-)
*   **Module:** LM2596HVS (High Voltage Buck Converter)
*   **Output:** 5V regulated power.
*   **Connection:** Output 5V → ESP32 `Vin` pin.
*   **Grounding Strategy:** A Common Ground architecture is adopted for simplicity. The Solar (-) terminal is connected to the ESP32's GND. This is feasible due to the isolation provided by the PC817 optocoupler in the switching circuit while providing a necessary common reference for the voltage divider.

## 5.2 ASCII Schematic
This text-based schematic provides a visual guide for component interconnections.

```text
       [ SOLAR PANEL ]
       |           |
      (+)         (-)
       |           |
       |----[ ACS712 Current Sensor ]----|
       |                                 |
       |----[ Buck Converter (HVS) ]-----|----> 5V --> ESP32 Vin
       |                                 |
       |                                (GND)--> ESP32 GND
       |
       |----[ 150k Resistor ]----(GPIO 35)--[ 10k Resistor ]--(GND)
       |      (Voltage Sense)
       |
       |
   [ MOSFET DRAIN ] <--------------------|
       |                                 |
   [ MOSFET SOURCE ] >-------------------| (Bypass Path)
       |
   [ MOSFET GATE ]
       ^
       |
    (PC817 Optocoupler)
       ^
       |
   (GPIO 26) -- [ 220 Ohm ] -- (ESP32)
```

## 5.3 Circuit Design Tool
For official documentation and presentation, a professional schematic is required.
*   **Recommended Tools:** EasyEDA or KiCad.
*   **Contingency:** If software is unavailable, an online tool like CircuitDiagram.org can be used. A neatly hand-drawn schematic is also acceptable if scanned clearly.

## Phase 5 Checklist
- [x] Designed Sensing Circuit with Zener diode protection.
- [x] Designed Isolated Switching Circuit using an Optocoupler.
- [x] Resolved the grounding strategy by adopting a Common Ground architecture.
- [x] Mapped specific GPIO pins for sensing and control (34, 35, 26).

The electrical blueprint is complete.

[[06_Simulation]]