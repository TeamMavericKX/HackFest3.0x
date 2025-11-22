---
title: Solar-Doctor - Technical Architecture & Execution Strategy
project: Solar-Doctor
date: 2025-11-22
version: 2.0 (Final Release)
tags:
  - "#Solution"
  - "#Architecture"
  - "#IoT"
  - "#TinyML"
  - "#BusinessModel"
  - "#Engineering"
status: LOCKED
owner: mr.princetheprogrammerbtw
---

# The Solution: Solar-Doctor

## 1. Executive Summary & Elevator Pitch
**Solar-Doctor** is an industrial-grade, retrofit **Distributed IoT Controller** designed to eliminate mismatch losses in solar arrays. Unlike expensive micro-inverters that replace the entire infrastructure, Solar-Doctor utilizes a **"Retrofit Clip-on"** architecture. It attaches to existing solar strings (managing clusters of 4 panels), uses **Edge AI (TinyML)** to detect partial shading anomalies in real-time (<100ms), and utilizes **Active Solid-State Switching** to dynamically bypass faulty clusters. **The Result:** It restores the efficiency of the healthy panels instantly, delivering **90% of the benefits of micro-inverters at 10% of the cost.**

---

## 2. System Architecture (HLD)
### 2.1 Visual Architecture Map
We utilize an **Edge-Heavy** architecture where decisions are made locally on the node, ensuring operation even without Internet.

```mermaid
graph LR
    %% STYLING
    classDef hw fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:black;
    classDef sw fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:black;
    classDef cloud fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:black;

    subgraph FIELD ["SOLAR FIELD (Physical Layer)"]
        direction TB
        Panel["PV Panel Cluster"]:::hw ==> Sensors["Sensors V/I"]:::hw
        Sensors --> MCU["ESP32 Core"]:::hw
        MCU <--> TinyML["TinyML Model"]:::sw
        MCU -- "Trigger Bypass" --> Switch["MOSFET Switch"]:::hw
        Switch -- "Active Path" --> Grid["String Output"]:::hw
    end

    subgraph EDGE ["EDGE NETWORK"]
        direction LR
        MCU -. "ESP-NOW Mesh" .-> Node2["ESP32 Node"]:::hw
        Node2 -. "ESP-NOW Mesh" .-> Gateway["Raspberry Pi Gateway"]:::sw
    end

    subgraph CLOUD ["CLOUD BACKEND"]
        direction LR
        Gateway -- "MQTT/JSON" --> Broker["Mosquitto"]:::cloud
        Broker --> DB["InfluxDB (Time Series)"]:::cloud
        DB --> UI["Grafana Dashboard"]:::cloud
    end
```
### 2.2 The Tech Stack
| Layer | Component | Role | Justification |
| :--- | :--- | :--- | :--- |
| Controller | ESP32-S3 | Edge Compute | Dual-Core for running AI + Mesh concurrently. |
| AI Engine | TensorFlow Lite | Fault Detection | Distinguishes between "Night", "Cloud", and "Poop". |
| Sensors | ACS712 + Div | Data Acquisition | Isolated Hall Effect sensing for safety. |
| Switching | IRF540N | Actuation | Arc-Free DC switching (unlike relays). |
| Network | ESP-NOW | Local Comms | Router-less Mesh networking (Range: 200m). |
| Protocol | MQTT | Transport | Lightweight, works on poor 2G/4G signals. |
| Database | InfluxDB | Storage | Optimized for high-speed sensor logs. |
| Frontend | Grafana | Visualization | Industrial standard for O&M teams. |

## 3. Technical Implementation Deep Dive
### 3.1 Hardware Core: The "Active Bypass" Physics
Standard solutions use Passive Bypass Diodes which drop $0.7V$ and generate excessive heat. We replace this with Active Power Electronics.
*   **Switching Component:** IRF540N N-Channel MOSFET.
*   **Why MOSFET?**
    *   **Arc-Free:** Unlike relays, MOSFETs switch without mechanical contact, preventing DC Arcing at 40V.
    *   **Low Resistance:** $R_{DS(on)} = 0.044Ω$.
*   **Heat Dissipation Math:**
    *   **Passive Diode Loss:** $P = 0.7V 	imes 10A = 7.0 Watts$ (High Thermal Stress).
    *   **Solar-Doctor Loss:** $P = I^2 	imes R = (10A)^2 	imes 0.044Ω = 4.4 Watts$.
*   **Improvement:** 37% Reduction in Heat + Intelligent Control.

### 3.2 Firmware Core: TinyML Logic (Edge AI)
We employ TensorFlow Lite for Microcontrollers to prevent "False Positives" (e.g., mistakenly bypassing during sunset).
*   **Model Architecture:** Dense Neural Network (DNN).
*   **Input Features:**
    *   Voltage Magnitude ($V$).
    *   Current Magnitude ($I$).
    *   Rate of Change ($dV/dt$) - To detect sudden shadows vs. slow sunset.
*   **Classes:** NORMAL (Efficiency > 90%). SHADED_PARTIAL (Efficiency < 80% AND High Sun). NIGHT_MODE (Low Voltage AND Low Sun).
*   **Inference Speed:** < 10ms on ESP32-S3.

### 3.3 Connectivity: Self-Healing Mesh
Large solar farms (100+ Acres) lack Wi-Fi coverage.
*   **Protocol:** ESP-NOW.
*   **Topology:** Mesh (Peer-to-Peer).
*   **Logic:** Data hops from Node A $\to$ Node B $\to$ Node C $\to$ Gateway. If Node B fails, Node A automatically reroutes to Node C.
*   **Range:** 200 meters (Line of Sight) per hop.

## 4. Pin Mapping & Component Specifications (The "How-To")
| Component | Spec | ESP32 Pin | Role |
| :--- | :--- | :--- | :--- |
| Voltage Sensor | Voltage Divider (150k/10k) | GPIO 35 | Scales 0-50V down to 0-3.3V. |
| Current Sensor | ACS712 (20A Module) | GPIO 34 | Isolated Hall Effect Current Sensing. |
| Bypass Switch | IRF540N + PC817 Opto | GPIO 26 | Opto-isolated switching trigger. |
| Status LED | RGB Common Cathode | GPIO 13 | Red = Fault, Green = Healthy. |
| Communication | 2.4GHz Antenna | Internal | Mesh Network TX/RX. |

## 5. The 15-Phase Execution Roadmap
| Phase | Description | Output |
| :--- | :--- | :--- |
| P1-P2 | Research & Math | NREL Data validation & Heat Dissipation Calculation. |
| P3-P4 | Architecture & BOM | HLD Diagrams & Component Sourcing (Cost < ₹1000). |
| P5-P6 | Design & Sim | Kicad Schematic & Proteus Simulation verification. |
| P7 | Hardware Prototype | Breadboard assembly with Voltage Divider & Buck Converter. |
| P8-P9 | Firmware & AI | C++ Code with RTOS & Edge Impulse Model Training. |
| P10 | Networking | ESP-NOW Mesh setup (Master/Slave configuration). |
| P11-P12 | Backend & UI | Dockerized InfluxDB/Grafana stack setup. |
| P13 | Integration | Full loop testing (Sensor $\to$ AI $\to$ Switch $\to$ Cloud). |
| P14 | QA/Testing | Thermal Stress Test (30 mins) & Range Test. |
| P15 | Final Pitch | Box Packaging & Slide Deck preparation. |

## 6. Business Viability & ROI Analysis
### 6.1 Unit Cost Breakdown (BOM)
| Component | Prototype Cost (₹) | Mass Production Cost (₹) |
| :--- | :--- | :--- |
| ESP32 Microcontroller | 320 | 180 |
| Sensors (V + I) | 160 | 90 |
| Power (Buck + Opto) | 150 | 80 |
| MOSFET + Heatsink | 80 | 50 |
| PCB & Enclosure | 100 | 60 |
| **TOTAL** | **₹810** | **₹460** |

### 6.2 Return on Investment (For a 1 MW Solar Farm)
*   **Scenario:** 1 MW Farm generates ~15 Lakh Units (kWh) per year.
*   **Problem:** 15% loss due to soiling/mismatch = 225,000 Units lost.
*   **Recovery:** Solar-Doctor recovers ~150,000 Units (conservative estimate).
*   **Financial Gain:** 150,000 Units $\times$ ₹4.00/unit (Commercial Rate) = ₹6,00,000 / Year.
*   **Investment:** Retrofit Cost (approx 250 units): ~₹10 Lakhs.
*   **Payback Period:** $\frac{10,00,000}{6,00,000} \approx 1.67$ Years (Approx. 20 Months).
*   **Verdict:** Extremely attractive for Solar IPPs (Independent Power Producers).

## 7. Novelty & Competitive Advantage
| Feature | Solar-Doctor | Micro-Inverters | Drones |
| :--- | :--- | :--- | :--- |
| Cost Strategy | Low (Cluster Control) | High (Per Panel) | High (Service Based) |
| Action Type | Active Correction | Active Correction | Passive Detection |
| Retrofit? | YES (Universal) | NO (Needs Rewiring) | N/A |
| AI Capability | Edge (TinyML) | None (Logic based) | Cloud AI (Slow) |
| Hardware Life | High (Solid State) | High | N/A |

## 8. Future Scope
*   **Drone Auto-Dispatch:** Integrating the Node's GPS data with autonomous cleaning drones.
*   **Predictive Maintenance:** Using the AI model to detect aging of panels (degradation) before they fail completely.
*   **Blockchain Integration:** Creating a peer-to-peer energy trading ledger for the "recovered" excess energy.