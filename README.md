# ESP32-CAM Live Video Streaming Web Server

A lightweight real-time MJPEG live video streaming project built using the **AI Thinker ESP32-CAM** module and the built-in **ESP-IDF HTTP server** (`esp_http_server`). The camera connects to a local Wi-Fi network and serves a live stream accessible from any web browser, VLC player, or OpenCV script on the same network.

## Features
- Live MJPEG video streaming over HTTP (`multipart/x-mixed-replace`)
- Automatic PSRAM detection (uses `UXGA` with dual frame buffers if PSRAM is found, or `SVGA` with a single buffer otherwise)
- Brownout detector disabled in software for stability during Wi-Fi/camera peak loads
- Zero external Arduino libraries required (uses built-in ESP32 core components)

## Hardware Requirements
- **AI Thinker ESP32-CAM** (OV2640 camera module)
- **FTDI USB-to-TTL Programmer** (or ESP32-CAM-MB shield) for flashing
- Jumper wires and a stable **5V power supply** (recommended >= 1A for reliable streaming)

## Software & Tools
- **Arduino IDE** (tested on v2.3.11)
- **ESP32 Board Package** installed via Boards Manager
- Board selected: `AI Thinker ESP32-CAM`

## Wiring for Flashing (FTDI Programmer)
| ESP32-CAM Pin | FTDI Programmer Pin |
| :--- | :--- |
| `5V` | `VCC (5V)` |
| `GND` | `GND` |
| `U0R (RX)` | `TX` |
| `U0T (TX)` | `RX` |
| `IO0` | `GND` *(only while uploading)* |

> **Note:** After uploading finishes, disconnect `IO0` from `GND` and press the onboard **RST** button.

## How to Use
1. Clone or download this repository.
2. Open the `.ino` sketch in Arduino IDE.
3. Update your Wi-Fi credentials in the code:
   ```cpp
   const char* ssid = "YOUR_WIFI_NAME";
   const char* password = "YOUR_WIFI_PASSWORD";
