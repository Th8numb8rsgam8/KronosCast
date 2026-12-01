# KronosCast — Edge Device Fleet Management

KronosCast is a mobile-first edge device fleet management platform built to provision, monitor, and remotely control Raspberry Pi 5 edge nodes running **StreamSwitch** (real-time on-device ad detection and TV input switching). Through a private overlay network and MQTT broker messaging, users can onboard new edge devices over Bluetooth Low Energy (BLE), toggle ad detection remotely, push custom ad-break videos via cloud storage, and monitor real-time telemetry and playback state from their phone.

---

## System Architecture

![KronosCast Architecture Diagram](docs/architecture.jpg)

### End-to-End Workflow

1. **BLE Provisioning & Onboarding:**
   * Using the **KronosCast Mobile App**, the user discovers an unconfigured **Edge Device (Raspberry Pi 5)** via Bluetooth Low Energy (**BLE Provisioning Service**) and transmits local Wi-Fi credentials along with a single-use **Tailscale/Headscale pre-authentication key**.
2. **Server Registration & Private Mesh Tunnel:**
   * The user registers the device with the **Kronos-IoT Server**, which coordinates authentication and mesh enrollment.
   * The edge device's **Tailscale Client** uses the preauth key to automatically establish an encrypted private tunnel (**Tailscale / Headscale Private Tunnel**) back to the cloud infrastructure without exposing public ports.
3. **Remote Control & Telemetry over MQTT:**
   * Over the private tunnel, the edge device's **MQTT Client** connects to the **MQTT Broker (Mosquitto)**.
   * **Mobile $\rightarrow$ Edge:** Users can remotely enable or disable **StreamSwitch (Ad Detector)** in real time via MQTT commands from their phone.
   * **Edge $\rightarrow$ Mobile:** The edge device continuously publishes system telemetry, the active video filename, and live playback state (`playing` / `paused`) back to the mobile app.
4. **Custom Ad-Break Video Distribution:**
   * Users upload custom videos from the KronosCast Mobile App directly to **DigitalOcean Spaces (Custom Video Storage)**.
   * Edge devices automatically pull down assigned videos and render them locally through the **MPV Video Player** whenever StreamSwitch detects a commercial break.

---

## Architecture Components

| Layer | Component | Responsibility |
| :--- | :--- | :--- |
| **Mobile Client** | **KronosCast Mobile App** | Handles BLE onboarding, device registration, StreamSwitch remote toggles, custom video uploads, and live telemetry/playback monitoring. |
| **Cloud & Network** | **Kronos-IoT Server** | Manages user/device ownership, fleet metadata, and Headscale coordination. |
| **Cloud & Network** | **Tailscale / Headscale Tunnel** | Provides zero-config encrypted WireGuard mesh connectivity between edge nodes, the broker, and the server. |
| **Cloud & Network** | **MQTT Broker (Mosquitto)** | Routes low-latency control commands (`StreamSwitch On/Off`) and real-time telemetry/playback state messages over the private network. |
| **Cloud & Network** | **DigitalOcean Spaces** | S3-compatible object storage hosting user-uploaded custom videos for edge synchronization. |
| **Edge Node (RPi 5)** | **BLE Provisioning Service** | Listens for initial mobile onboarding payloads (`Wi-Fi SSID/PSK` + `Preauth Key`) to bring the device online. |
| **Edge Node (RPi 5)** | **Tailscale & MQTT Clients** | Maintains private tunnel connectivity and handles bidirectional MQTT command/telemetry pub-sub topics. |
| **Edge Node (RPi 5)** | **MPV Video Player** | Pulls custom videos from DigitalOcean Spaces and renders them over HDMI during ad breaks, reporting playback state (`playing`/`paused`). |
| **Edge Node (RPi 5)** | **StreamSwitch (Ad Detector)** | Executes local multimodal ad detection and HDMI-CEC TV input switching, controlled remotely via MQTT. |
| **Edge Node (RPi 5)** | **Geolocation** | Device periodically scans Wi-Fi beacon frames of surrounding Access Points and sends the data to Google Geolocation API to estimate its own location and store it on the server.
---

## Mobile App

<p align="center">
  <img src="docs/devices_screen.jpg" alt="System Architecture Diagram" width="250">
</p>

## MQTT Topic Overview

| Direction | Topic Pattern | Payload / Purpose |
| :--- | :--- | :--- |
| **Mobile $\rightarrow$ Edge** | `/users/<user_id>/devices/<device_id>/commands` | Toggle StreamSwitch ad detection `ON` or `OFF` remotely or reboot device. |
| **Edge $\rightarrow$ Mobile** | `/users/<user_id>/devices/<device_id>/telemetry` | System health, current track name and status (`playing` / `paused`), and active StreamSwitch state. |
| **Edge $\rightarrow$ Mobile** | `/users/<user_id>/devices/<device_id>/status` | Edge device online status. |

---

## Getting Started

### Prerequisites
* **Server Infrastructure:**
  * Running instance of **Kronos-IoT Server** with **Headscale** 
  * **NodeJS Express** server bound to a **Tailscale** client instance
  * **Mosquitto MQTT Broker** bound to a **Tailscale** client instance
  * **Nginx** API Gateway handles network traffic between mobile app and server
  * **DigitalOcean Spaces** bucket with API credentials configured for upload/download
  * **PostgreSQL** database stores user and device details
* **Edge Hardware:**
  * Raspberry Pi 5 configured with the **StreamSwitch** runtime and KronosCast edge daemons (`ble_service`, `mqtt_service`, `mpv_service`, `geolocation_service`)
  * Communicates with the server over a private tunnel setup by **Headscale** preauth key
* **Mobile:**
  * KronosCast Mobile App installed on iOS or Android with Bluetooth permission enabled

### Device Onboarding Flow
1. Power on a fresh **Raspberry Pi 5** edge node; the **BLE Provisioning Service** starts advertising automatically.
2. Open the **KronosCast Mobile App**, scan for nearby devices, and select your edge node.
3. Enter your **Wi-Fi credentials**; the app requests a **preauth key** from the **Kronos-IoT Server** and provisions the Pi over BLE.
4. Once the Pi joins the **Tailscale/Headscale** tunnel and registers with the server, it appears online in your fleet dashboard with live MQTT telemetry.
5. Upload a custom video in the app (stored in **DigitalOcean Spaces**) and toggle **StreamSwitch** on to begin automated ad replacement. The devices automatically query for your uploaded videos with **MPV Service** to play on the television screen.