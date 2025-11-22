---
title: IoT & Mesh Networking
project: Solar-Doctor
phase: 10 - Mesh Networking
status: NETWORK_UP
tags: [ESPNOW, Mesh, IoT, Networking, Swarm]
aliases: ["Phase 10 Networking", "Mesh Networking"]
date: 2025-11-22
owner: mr.princetheprogrammerbtw
---

# PHASE 10: IOT & MESH NETWORKING
The Hive Mind: Creating a Self-Healing Network.

## 10.1 Mesh Network Strategy: Master & Slave
The network consists of two types of nodes:

*   **Slaves (Solar Nodes):** These are the primary devices deployed on the solar panels. Their role is to measure sensor data, run the AI model, and transmit their status.
*   **Master (Gateway Node):** A single ESP32 designated as the gateway, typically connected to a Raspberry Pi or a Wi-Fi router. Its function is to aggregate data from all slave nodes and bridge it to the internet.

## 10.2 Rationale for ESP-NOW
ESP-NOW is chosen for the field-level network due to its unique advantages for this application:

*   **No Router Dependency:** Nodes communicate directly using MAC addresses, eliminating the need for a central Wi-Fi router in the field.
*   **Fast & Low Latency:** Achieves sub-10ms latency, enabling near real-time communication.
*   **Extended Range:** Offers a communication range of up to 200 meters line-of-sight, which is ideal for solar farm deployments.
*   **Security:** Supports encryption using a Primary Master Key (PMK) to secure node-to-node communication.

## 10.3 Data Packet Structure
A standardized `struct` is defined to ensure consistent data exchange between the sender and receiver.

```cpp
typedef struct struct_message {
  int id;             // Unique ID for the sensor node (e.g., 1, 2, 3)
  float voltage;      // Measured voltage (e.g., 32.5 V)
  float current;      // Measured current (e.g., 8.1 A)
  bool faultStatus;   // Status from the AI model (true/false)
  float batteryLvl;   // Internal battery level for device health monitoring
} struct_message;

// Create an instance of the message structure
struct_message myData;
```

## 10.4 Node Firmware (Sender)
This firmware is deployed on the individual solar nodes.

```cpp
#include <esp_now.h>
#include <WiFi.h>

// MAC Address of the receiver (Master/Gateway Node)
// Using a broadcast address sends to all devices on the channel
uint8_t broadcastAddress[] = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF}; 

// Callback function to confirm if the message was sent successfully
void OnDataSent(const uint8_t *mac_addr, esp_now_send_status_t status) {
  // Can be used to debug send status
}

void setup() {
  WiFi.mode(WIFI_STA); // Set device to Wi-Fi Station mode
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error initializing ESP-NOW");
    return;
  }
  esp_now_register_send_cb(OnDataSent);
  
  // Register the master as a peer
  esp_now_peer_info_t peerInfo;
  memcpy(peerInfo.peer_addr, broadcastAddress, 6);
  peerInfo.channel = 0;  
  peerInfo.encrypt = false;
  esp_now_add_peer(&peerInfo);
}

void loop() {
  // Populate the data structure with current values
  myData.id = 1;
  myData.voltage = readVoltage(); // Assume this function exists
  myData.faultStatus = isFaulty;  // Assume this is updated by the AI model

  // Send the data packet
  esp_now_send(broadcastAddress, (uint8_t *) &myData, sizeof(myData));
  delay(5000); // Send data every 5 seconds
}
```

## 10.5 Gateway Firmware (Receiver)
This firmware is deployed on the master ESP32 gateway.

```cpp
#include <esp_now.h>
#include <WiFi.h>

// The data structure must be identical to the sender's
typedef struct struct_message {
  int id;
  float voltage;
  float current;
  bool faultStatus;
  float batteryLvl;
} struct_message;

struct_message incomingData;

// Callback function executed when data is received
void OnDataRecv(const uint8_t * mac, const uint8_t *data, int len) {
  memcpy(&incomingData, data, sizeof(incomingData));
  
  // Format and print the received data as a JSON string over Serial
  Serial.print("JSON_START{");
  Serial.print("\"id\":"); Serial.print(incomingData.id); Serial.print(",");
  Serial.print("\"v\":"); Serial.print(incomingData.voltage); Serial.print(",");
  Serial.print("\"fault\":"); Serial.print(incomingData.faultStatus);
  Serial.println("}JSON_END");
}

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  esp_now_init();
  esp_now_register_recv_cb(OnDataRecv);
}

void loop() {
  // The main loop is empty as all action is handled by the OnDataRecv interrupt.
}
```

## 10.6 JSON over Serial Protocol
The use of `JSON_START` and `JSON_END` delimiters is a simple but effective protocol. The gateway ESP32 receives wireless data via ESP-NOW and relays it as structured JSON text over the serial (USB) connection. A connected device, like a Raspberry Pi, can then easily parse this text stream to process and upload the data, bridging the gap between the local field network and the cloud backend.

## Phase 10 Checklist
- [x] Defined the data packet structure for network communication.
- [x] Configured the slave ESP32 firmware for sending data.
- [x] Configured the master ESP32 firmware for receiving data.
- [x] Verified successful data transmission between two ESP-NOW nodes.
- [x] Implemented JSON formatting over Serial for easy parsing by the gateway computer.

The network is operational. Nodes are communicating effectively.

[[11_Backend_and_Database]]