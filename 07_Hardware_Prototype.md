---
title: Hardware Prototype (Breadboard)
project: Solar-Doctor
phase: 07 - Hardware Prototype
status: ASSEMBLING
tags: [Breadboard, Wiring, Prototype, Hardware]
aliases: ["Phase 7 Prototype", "Breadboard Prototype"]
date: 2025-11-22
owner: mr.princetheprogrammerbtw
---

# PHASE 7: HARDWARE PROTOTYPE (BREADBOARD)
The Wire Jungle: Bringing the design to life.

## 7.1 The Wiring Plan (Step-by-Step)
Follow this assembly guide precisely to avoid component damage.

### Step 1: Power the Controller
1.  Connect the `LM2596HVS` input to a Bench Power Supply (set to 12V or 24V to simulate a solar panel).
2.  **CRITICAL:** Use a multimeter to measure the `LM2596HVS` output voltage. Adjust the onboard potentiometer until the output reads exactly 5.0V. Supplying a higher voltage will permanently damage the ESP32.
3.  Connect the `LM2596` Out (+) to the ESP32 `VIN` pin.
4.  Connect the `LM2596` Out (-) to the ESP32 `GND` pin.
5.  **Test:** The red power LED on the ESP32 DevKit should illuminate.

### Step 2: Connect the Sensors
*   **Voltage Divider:**
    1.  Place the 150kΩ and 10kΩ resistors in series on the breadboard.
    2.  Connect the top of the 150kΩ resistor to the Power Supply (+).
    3.  Connect the bottom of the 10kΩ resistor to the Power Supply (-).
    4.  Connect the junction point between the two resistors to ESP32 GPIO 35.
*   **Current Sensor (ACS712):**
    *   `VCC` → ESP32 5V
    *   `GND` → ESP32 GND
    *   `OUT` → ESP32 GPIO 34

### Step 3: Wire the Switching Circuit
*   **Optocoupler (PC817):**
    *   Pin 1 (Anode) → GPIO 26 (via a 220Ω current-limiting resistor).
    *   Pin 2 (Cathode) → GND.
*   **MOSFET (IRF540N):**
    *   **Gate** → Connect to a 10kΩ pull-up resistor leading to a 12V source (from the power supply).
    *   **Gate** → Also connect to the PC817 Pin 4 (Collector).
    *   **Emitter (Pin 3 of PC817)** → GND.
    *   **Logic Check:** This configuration is an inverted logic setup. When the GPIO is HIGH, the optocoupler turns ON, which pulls the MOSFET Gate LOW, turning the MOSFET OFF. This inversion must be handled in the firmware.

## 7.2 Initial Power-On ("Smoke Test")
1.  Turn on the Power Supply (12V).
2.  Carefully touch the MOSFET and ESP32. They should be cold or slightly warm, not hot.
3.  Open the Serial Monitor and verify that sensor data is being received (e.g., `Voltage: 12.1V, Current: 0.0A`).

## 7.3 Troubleshooting Common Issues
*   **Issue:** Voltage readings fluctuate erratically.
    *   **Fix:** Add a 0.1µF ceramic capacitor between GPIO 35 and GND to filter high-frequency noise.
*   **Issue:** The current sensor reports a non-zero value (e.g., 0.1A) with no load.
    *   **Fix:** This "zero drift" is common. It must be calibrated in the firmware by reading the baseline value at startup and subtracting it from subsequent measurements.
*   **Issue:** The ESP32 reboots when the bypass is triggered.
    *   **Fix:** This often indicates an unstable power supply. Add a large electrolytic capacitor (e.g., 470µF) across the 5V power rail of the breadboard to stabilize the voltage.

## 7.4 "Proof of Concept" Video
*   **Action Item:** Once the breadboard prototype is functional, record a short (10-20 second) video demonstrating its operation.
*   The video should clearly show the hardware setup, a manual trigger of the bypass mechanism, and the corresponding change in an indicator LED. This serves as essential proof for hackathon submissions.

## Phase 7 Checklist
- [x] Calibrated Buck Converter to 5V before connecting the ESP32.
- [x] Wired sensor circuits (Voltage Divider and ACS712).
- [x] Wired the isolated switching logic (Optocoupler + MOSFET).
- [x] Addressed potential noise issues by adding filter capacitors.
- [x] Recorded a video demonstrating basic functionality.

The hardware is alive. It's messy, but it works.

[[08_Firmware_Development]]