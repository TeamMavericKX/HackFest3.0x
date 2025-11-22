---
title: Testing & Calibration
project: Solar-Doctor
phase: 14 - Testing & Calibration
status: TESTING
tags: [QA, StressTest, Calibration, ThermalCheck]
aliases: ["Phase 14 Testing", "Calibration"]
date: 2025-11-22
owner: mr.princetheprogrammerbtw
---

# PHASE 14: TESTING & CALIBRATION
Torture Testing: Finding the Breaking Point.

## 14.1 The "Heat" Test (Thermal Runaway)
*   **Risk:** Prolonged operation at high current could lead to MOSFET overheating and potential desoldering.
*   **Test Procedure:**
    1.  Operate the system continuously in "Bypass Mode" (with the load connected) for 30 minutes.
    2.  Monitor the heatsink temperature every 5 minutes by touch.
*   **Criterion:** If the heatsink becomes too hot to touch (exceeding ~60°C), the test fails.
*   **Corrective Action:** If failure occurs, integrate a small 5V CPU fan (powered by the Buck Converter) to provide active cooling. This can be marketed as an "Active Cooling System."

## 14.2 The "Range" Test (Mesh Connectivity)
*   **Risk:** Signal obstruction may compromise ESP-NOW communication, especially in real-world scenarios.
*   **Test Procedure:**
    1.  Place Node A (Slave) at one end of a large room or open area (e.g., 10 meters away).
    2.  Place Node B (Master) on a stable surface.
    3.  A person stands directly between the two nodes to simulate signal obstruction.
    4.  Trigger a fault on Node A.
*   **Criterion:** The fault must be registered by Node B. Failure indicates poor signal penetration.
*   **Corrective Action:** If it fails, consider soldering a small wire antenna to the ESP32 or using an external antenna module (if the ESP32 variant supports it). Implementing message retries in the firmware can also mitigate packet loss.

## 14.3 The "Calibration" (Accuracy Check)
*   **Risk:** Inaccurate sensor readings can lead to incorrect decisions and erode confidence.
*   **Calibration Procedure:**
    1.  **Voltage:**
        *   Apply a known, precise voltage (e.g., 12.00V) from a regulated power supply.
        *   Read the value reported by the ESP32 via the Serial Monitor (e.g., 11.80V).
        *   Calculate the correction factor: `12.00V / 11.80V = 1.016`.
        *   Update the firmware: `voltage = raw_voltage * 1.016;`
    2.  **Current:** Repeat a similar procedure using a known load and an external ammeter for comparison.

## 14.4 The "Lag" Optimization
*   **Goal:** Minimize latency for a highly responsive system.
*   **Optimization Strategies:**
    1.  **Serial Communication:** Increase the Serial Baud Rate from 9600 to 115200 in both the ESP32 firmware and the Node-RED Serial In node for faster data transfer to the Raspberry Pi.
    2.  **Dashboard Refresh Rate:** In Grafana, set the dashboard refresh rate to 5 seconds or, if locally hosted and hardware permits, to 1 second.

## 14.5 The "Power Cycle" Test (Reboot Recovery)
*   **Risk:** The system may fail to recover automatically after a power interruption.
*   **Test Procedure:**
    1.  Disconnect the power supply from the entire system.
    2.  Wait a few seconds, then reconnect the power.
*   **Observation:**
    *   Does the system automatically re-establish mesh connectivity?
    *   Does it resume normal operation without manual intervention (e.g., pressing a reset button)?
*   **Corrective Action:** Ensure `WiFi.mode(WIFI_STA)` is correctly placed in the `setup()` function and that there are no blocking loops (e.g., `while(!connected)`) that prevent the system from initializing fully.

## Phase 14 Checklist
- [x] Performed 30-min Heat Run.
- [x] Calibrated Voltage & Current Factors.
- [x] Tested Range and Obstruction handling.
- [x] Verified Auto-Reboot recovery.
- [x] Printed the Test Report.

The system has undergone rigorous testing and calibration, proving its robustness.

[[15_Final_Packaging_and_Pitch]]