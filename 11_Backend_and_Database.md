---
title: Backend & Database
project: Solar-Doctor
phase: 11 - Backend & Database
status: DEPLOYING
tags: [Docker, InfluxDB, NodeRED, MQTT, Backend]
aliases: ["Phase 11 Backend", "Database"]
date: 2025-11-22
owner: mr.princetheprogrammerbtw
---

# PHASE 11: BACKEND & DATABASE
The Vault: Storing History to Predict the Future.

## 11.1 The Technology Stack
*   **MQTT Broker (Mosquitto):** Acts as the central message bus. It receives sensor data from the gateway and forwards it for processing.
*   **Node-RED:** A low-code, visual programming tool that serves as the "glue" for the backend. It subscribes to MQTT topics, parses data, and routes it to the database.
*   **InfluxDB:** A high-performance time-series database (TSDB) optimized for storing and querying timestamped IoT data. It significantly outperforms traditional SQL databases for this use case.

## 11.2 Step 1: Docker Deployment
To streamline setup, all backend services are deployed as containers using Docker Compose.

Create a file named `docker-compose.yml` on the server or Raspberry Pi:

```yaml
version: '3.7'
services:
  # MQTT Broker for message ingestion
  mosquitto:
    image: eclipse-mosquitto
    ports:
      - "1883:1883"  # Standard MQTT port
      - "9001:9001"  # MQTT over WebSockets
    volumes:
      - ./mosquitto:/mosquitto/config

  # Time-Series Database for sensor data
  influxdb:
    image: influxdb:1.8
    ports:
      - "8086:8086"
    environment:
      - INFLUXDB_DB=solar_db

  # Visual data flow programming
  nodered:
    image: nodered/node-red
    ports:
      - "1880:1880"
    volumes:
      - ./nodered_data:/data # Persist Node-RED flows
    links:
      - mosquitto
      - influxdb
```

**Run Command:**
```sh
docker-compose up -d
```
This single command instantiates the entire IoT backend infrastructure.

## 11.3 Step 2: Node-RED Logic Flow
Open a web browser and navigate to `http://<your_server_ip>:1880`.

The logic is built by dragging, configuring, and connecting nodes on the canvas:

1.  **Input:** Use a `Serial In` node to read data from the USB port where the Master ESP32 is connected.
2.  **Process:** Connect a `JSON` node to parse the incoming text string (e.g., `{ "id": 1, "v": 30 }`) into a structured JavaScript object.
3.  **Storage:** Wire the output of the JSON node to an `InfluxDB Out` node.
    *   **Database:** `solar_db`
    *   **Measurement:** `panel_metrics` (This is like a table name in SQL).
4.  **Alerting:** Add a `Switch` node to inspect the payload.
    *   **Rule:** Check if `msg.payload.fault == true`.
    *   **Action:** If true, route the message to a `Debug` node for now. This can be replaced with an email, SMS, or push notification node later.

## 11.4 Step 3: Database Verification
Use a command-line tool or a GUI like Chronograf to query the database and verify data is being stored.

**Example Query:**
```sql
SELECT * FROM panel_metrics
```

**Expected Result:**
```
time                id  voltage  current  fault
----                --  -------  -------  -----
1700001234000000    1   32.5     8.1      false
1700001239000000    1   20.1     2.5      true  -- The fault event is successfully logged.
```

## 11.5 API Endpoint (Optional)
To fulfill the "API Integration" requirement from the system architecture, an HTTP endpoint can be created in Node-RED.

*   **Input:** Use an `HTTP In` node.
    *   **Method:** `GET`
    *   **URL:** `/api/status`
*   **Logic:** This node can be connected to the InfluxDB node to query the latest status.
*   **Output:** Use an `HTTP Response` node to send the latest data as a JSON response.

## Phase 11 Checklist
- [x] Installed Docker and Docker Compose.
- [x] Deployed Mosquitto, InfluxDB, and Node-RED containers.
- [x] Connected the Master ESP32 to Node-RED via Serial/USB.
- [x] Successfully parsed the incoming JSON data in a Node-RED flow.
- [x] Verified that sensor data is being correctly stored in InfluxDB.

The data backend is secure and operational. A historical record of every volt is being maintained.

[[12_Frontend_Dashboard]]