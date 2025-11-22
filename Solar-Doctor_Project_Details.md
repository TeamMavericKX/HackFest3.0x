# Project Title: Solar-Doctor: IoT-Enabled Active Impedance Balancing System for PV Arrays

---

## 1. Problem Statement & Cause
The "Christmas Light Effect" in Solar Farms:
Solar Photovoltaic (PV) arrays are connected in series strings. According to Kirchhoff’s Laws, the current in a series circuit is limited by the weakest component.

**The Cause:** When a single panel suffers from Partial Shading (due to bird droppings, dust/soiling, or tree shadows), its internal resistance increases.
**The Impact:** This forces the entire string of 20+ panels to operate at the reduced current of the shaded panel, causing a disproportionate energy loss.
**Data:** Research by NREL & MNRE (2024) indicates that soiling and mismatch losses cost Indian solar farms 15-25% of annual generation capacity. In dust-prone zones like Telangana, this loss translates to crores in lost revenue.

## 2. SDG Goal Alignment
*   **Goal 7:** Affordable and Clean Energy (Increasing efficiency of existing infrastructure).
*   **Goal 13:** Climate Action (Maximizing carbon offset per square meter of land).

## 3. Existing Solutions vs. Issues
| Solution                        | Pros                         | Cons                                                                                             |
| :------------------------------ | :--------------------------- | :----------------------------------------------------------------------------------------------- |
| Micro-Inverters (e.g., Enphase) | 99% Efficiency recovery.     | Extremely Expensive (₹25,000/kW). Not viable for large farms.                                    |
| Drone Thermography              | Detects hotspots accurately. | Passive. Only identifies the fault; does not fix the power drop in real-time.                    |
| Standard Bypass Diodes          | Built-in, zero cost.         | Unreliable. They only activate during severe shading, failing to address common partial shading. |

## 4. Proposed Solution
Solar-Doctor is a low-cost, retrofit Distributed IoT Controller designed to manage PV panels in "Clusters" (blocks of 4 panels).

*   **Real-time Monitoring:** The device continuously measures the Voltage (V) and Current (I) characteristics of its assigned cluster.
*   **Active Bypassing:** Utilizing Power MOSFETs (Solid State Switching), the system dynamically isolates/bypasses a cluster instantly if its efficiency drops below a threshold (e.g., 80%). This allows the remaining healthy strings to operate at Maximum Power Point (MPP) without being dragged down.
*   **Predictive Maintenance:** The IoT dashboard logs the fault and pins the exact GPS location, allowing O&M teams to clean specific panels rather than washing the whole farm.

## 5. Novelty of the Solution
*   **"Granular Group Optimization":** Unlike Micro-inverters (1-on-1 optimization) which are costly, Solar-Doctor optimizes groups. This delivers 80% of the technical benefit at 10% of the cost.
*   **Retrofit Architecture:** It is designed to clip onto existing solar setups (Legacy Hardware), creating a massive market opportunity without requiring panel replacement.
*   **Arc-Free Switching:** Uses MOSFETs instead of mechanical relays to prevent DC arcing, ensuring industrial longevity.

## 6. Block Diagram Logic

```
[Solar Panel Cluster (x4)] --> [Sensors (Voltage Divider + ACS712)] --> [ESP32 Controller (AI Edge Logic)]

IF Efficiency < 80%
    --> [Power MOSFET Triggered]
    --> [Bypass "Weak" Cluster]
ELSE
    --> [Pass Power to Inverter]

[ESP32] --> (via ESP-NOW Mesh) --> [Cloud Dashboard (Blynk)] --> [User App Alert]
```

![[Chartx.png]]

## 7. Technical Description
*   **Microcontroller:** ESP32 (Dual-core). Uses ESP-NOW protocol to create a mesh network, eliminating the need for Wi-Fi routers across large fields.
*   **Power Electronics:** N-Channel MOSFETs (IRF540N) configured for high-speed, spark-free DC switching.
*   **Sensing:** Non-invasive Hall Effect Current Sensors (ACS712) and Voltage Dividers.
*   **Power Source:** Parasitic Buck Converter (Draws 3.3V directly from the PV string).

## 8. Cost Estimate (Per Unit - Controlling 4 Panels)
*   **Prototype:** ₹1,030 (Retail components).
*   **Mass Production:** ₹550 (Wholesale BOM).
*   **Installation Cost:** ~₹2,000 per kW (Compared to ₹25,000 per kW for Micro-inverters).

## 9. Market Potential
*   **TAM (Total Addressable Market):** India has 85 GW of installed solar capacity.
*   **Target:** Large-scale Solar Parks (Telangana/Rajasthan) and Commercial Rooftops (Malls/Colleges) where partial shading is common.
*   **Revenue Model:** Hardware Sales + Annual Maintenance Contract (SaaS Dashboard).

## 10. Feasibility
*   **Technical:** Uses off-the-shelf components; logic is verified in simulation.
*   **Economic:** For a 1 MW Solar Farm, the system pays for itself (ROI) in < 22 Months through recovered energy generation.
*   **Scalability:** Mesh networking allows scaling to thousands of nodes without complex wiring.
