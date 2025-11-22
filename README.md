# Solar-Doctor: Active String Balancer for Solar Arrays

![Project Status](https://img.shields.io/badge/status-LOCKED-green.svg)
![Version](https://img.shields.io/badge/version-2.0-blue.svg)

> Saving Solar, One String at a Time.

Solar-Doctor is an industrial-grade, retrofit IoT device that acts as an Active String Balancer. It uses Edge AI (TinyML) to detect partial shading anomalies in real-time and utilizes Active MOSFET Switching to bypass only the faulty cluster, restoring the rest of the string to 100% efficiency instantly.

## The Core Problem: "The Christmas Light Effect"

India's solar infrastructure suffers from a critical, silent efficiency killer: **Mismatch Loss**. Due to the series connection architecture of standard solar strings, a performance drop in a single panel (caused by partial shading, bird droppings, or soiling) disproportionately reduces the output of the entire array. This results in an estimated **₹400+ Crores** of annual revenue loss in Telangana alone.

For a detailed analysis, see [[00_Problem_DeepDive.md]].

## The Solution: Active, AI-Powered String Balancing

Solar-Doctor is a "Retrofit Clip-on" IoT controller that attaches to existing solar strings. It delivers **90% of the benefits of micro-inverters at 10% of the cost.**

*   **Real-time Anomaly Detection:** Uses an Edge AI (TinyML) model to detect partial shading events in under 100ms.
*   **Active Bypass:** Employs solid-state MOSFETs to dynamically bypass only the faulty cluster of panels.
*   **Restored Efficiency:** Immediately restores the efficiency of the healthy panels in the string.

For more details, see our [[00_Solution_MasterPlan.md]].

## System Architecture

We utilize an **Edge-Heavy** architecture where decisions are made locally on the node, ensuring operation even without Internet connectivity.

```mermaid
graph LR
    %% STYLING
    classDef hw fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:black;
    classDef sw fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:black;
    classDef cloud fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:black;

    subgraph FIELD ["📍 SOLAR FIELD (Physical Layer)"]
        direction TB
        Panel["PV Panel Cluster"]:::hw ==> Sensors["Sensors V/I"]:::hw
        Sensors --> MCU["ESP32 Core"]:::hw
        MCU <--> TinyML["🧠 TinyML Model"]:::sw
        MCU -- "Trigger Bypass" --> Switch["MOSFET Switch"]:::hw
        Switch -- "Active Path" --> Grid["String Output"]:::hw
    end

    subgraph EDGE ["📡 EDGE NETWORK"]
        MCU -. "ESP-NOW Mesh" .-> Node2["Node 2"]
        Node2 -. "ESP-NOW Mesh" .-> Gateway["Raspberry Pi Gateway"]:::sw
    end

    subgraph CLOUD ["☁️ CLOUD BACKEND"]
        Gateway -- "MQTT/JSON" --> Broker["Mosquitto"]:::cloud
        Broker --> DB["InfluxDB (Time Series)"]:::cloud
        DB --> UI["Grafana Dashboard"]:::cloud
    end
```
## Tech Stack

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

## Project Documentation

This project is organized into a series of documents outlining the entire development process from research to final product.

**See the [[00_Index.md]] for a full roadmap.**

## Getting Started

The backend infrastructure is containerized using Docker for easy deployment.

1.  **Prerequisites:**
    *   Docker
    *   Docker Compose

2.  **Deployment:**
    Clone the repository and run the following command from the root directory:
    ```sh
    docker-compose up -d
    ```
    This will launch the Mosquitto (MQTT), InfluxDB (Database), and Grafana (Dashboard) services.

    *   **Grafana:** `http://localhost:3000`
    *   **Node-RED:** `http://localhost:1880`
    *   **InfluxDB:** `http://localhost:8086`

## Business Viability

*   **Unit Cost:** Approx. **₹460** in mass production.
*   **Payback Period:** For a 1 MW Solar Farm, the payback period is less than **2 years** (approx. 20 months).
*   **Competitive Advantage:** Offers the core benefits of expensive micro-inverters at a fraction of the cost, and is designed as a universal retrofit for existing infrastructure.

## Future Scope

*   **Drone Auto-Dispatch:** Integrating the Node's GPS data with autonomous cleaning drones.
*   **Predictive Maintenance:** Using the AI model to detect aging of panels (degradation) before they fail completely.
*   **Blockchain Integration:** Creating a peer-to-peer energy trading ledger for the "recovered" excess energy.
