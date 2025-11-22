---
title: Frontend Dashboard
project: Solar-Doctor
phase: 12 - Frontend Dashboard
status: DESIGNING
tags: [Grafana, Dashboard, UI, UX, Visualization]
aliases: ["Phase 12 Dashboard", "Frontend Visualization"]
date: 2025-11-22
owner: mr.princetheprogrammerbtw
---

# PHASE 12: FRONTEND DASHBOARD
The Cockpit: Visualizing the Invisible.

## 12.1 Grafana Setup
Grafana will be used for building interactive dashboards. Integrate Grafana into the existing Docker Compose setup by adding the following service to your `docker-compose.yml` file from Phase 11:

```yaml
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    links:
      - influxdb # Link to the InfluxDB service
```

**Execution:**
1.  Navigate to the directory containing your `docker-compose.yml` file.
2.  Run the command: `docker-compose up -d`
3.  Access Grafana: Open your web browser and go to `http://localhost:3000`.
4.  **Initial Login:** Use `User: admin / Pass: admin`. You will be prompted to change the password on first login.

## 12.2 Connecting Data Source
Grafana needs to connect to the InfluxDB instance to retrieve data.

1.  In Grafana, go to `Configuration` (gear icon) → `Data Sources`.
2.  Click `Add data source` and select `InfluxDB`.
3.  **Configuration:**
    *   **URL:** `http://influxdb:8086` (This uses the Docker service name for InfluxDB).
    *   **Database:** `solar_db` (As defined in `docker-compose.yml`).
4.  Click `Save & Test`. A "Data source is working" message should appear.

## 12.3 Building Dashboard Panels
The dashboard will consist of several key panels to provide a comprehensive overview of the solar array's performance.

### Panel A: "Live Power Output" (Gauge)
*   **Type:** `Gauge` visualization.
*   **Query:**
    ```sql
    SELECT last("voltage") * last("current") FROM "panel_metrics"
    ```
*   **Thresholds:** Define visual thresholds to indicate status.
    *   Red: 0 - 100W (Indicates a fault condition).
    *   Yellow: 100 - 200W (Medium performance).
    *   Green: 200 - 350W (Healthy operation).
*   **Visual:** A speedometer-like gauge displaying the current power output.

### Panel B: "String Health Status" (Stat Table)
*   **Type:** `Table` or `Stat` visualization.
*   **Query:**
    ```sql
    SELECT last("fault") FROM "panel_metrics" GROUP BY "id"
    ```
*   **Value Mapping:** Apply custom value mappings for clear visual representation.
    *   `0` (False) → Text: "HEALTHY" (Green text color).
    *   `1` (True) → Text: "CRITICAL FAULT" (Red blinking text color).
*   **Visual:** A list of panels showing their individual health status (e.g., "Panel 1: HEALTHY", "Panel 2: CRITICAL FAULT").

### Panel C: "Performance History" (Time Series Graph)
*   **Type:** `Time Series` graph.
*   **Query:**
    ```sql
    SELECT "voltage" FROM "panel_metrics" WHERE "id" = '1' // Example for a specific panel
    ```
*   **Visual:** A line graph illustrating the historical voltage readings over time. This can clearly show dips in voltage due to shading or faults.
*   **Presentation Tip:** Use this graph to demonstrate system response to simulated faults, highlighting the "dip" and subsequent system action.

### Panel D: "ROI Calculator" (The Money Shot)
*   **Type:** `Stat` visualization.
*   **Query:** To display the "₹ Saved Today", a calculation for energy saved must be performed and stored in the database. This can be achieved in Node-RED by calculating `Energy_Saved = (Time_Bypassed * 50W)` and writing this value to InfluxDB.
*   **Visual:** A prominent display of the monetary value saved, reinforcing the project's economic benefits.

## 12.4 Mobile App Alternative (Blynk)
For mobile demonstrations or personal monitoring, Blynk IoT can be used as an alternative or supplementary interface.

*   **Setup:**
    1.  Install the Blynk App on your smartphone.
    2.  Add `Gauge` and `LED` widgets in the Blynk app. Assign them to virtual pins (e.g., `V1` for voltage, `V2` for fault status).
    3.  In the ESP32 Master Node's firmware, integrate the Blynk library and use `Blynk.virtualWrite(V1, voltage)` to update the gauge, and `Blynk.virtualWrite(V2, faultStatus)` to control the LED.
*   **Strategy:** Utilize Grafana on a projector for a comprehensive main display during presentations, and use the Blynk app on a phone for dynamic, on-the-go control and personal monitoring, demonstrating versatility in user interaction.

## Phase 12 Checklist
- [x] Installed Grafana via Docker Compose.
- [x] Connected Grafana to the InfluxDB data source.
- [x] Created the "Live Power Output" Gauge panel.
- [x] Created the "String Health Status" Table/Stat panel.
- [x] Created the "Performance History" Time Series Graph panel.
- [ ] (Optional) Configured Blynk for a mobile demonstration.

The frontend dashboard now provides comprehensive visualization, making the system's performance and benefits clear.

[[13_System_Integration]]