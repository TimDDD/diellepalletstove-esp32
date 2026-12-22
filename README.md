Dielle Maestrale 60 - ESP32 Home Assistant Integration

This repository contains the ESPHome configuration and hardware setup to connect a Dielle Maestrale 60 pellet stove to Home Assistant using an ESP32.

Features

• Full local control and status monitoring of the Dielle Maestrale 60 in Home Assistant via ESPHome.
• Custom PCB/wiring interface for safe communication with the stove's mainboard.

Hardware & Wiring

Below is an overview of the working board setup:

Components Used

• Microcontroller: ESP32 (d1 mini)
• Additional parts: (rs 232 to ttl)

Installation

1. Make sure you have the ESPHome add-on installed in Home Assistant.
2. Create a new device in ESPHome and copy the contents of the esphomecode file into your YAML configuration.
3. Update the Wi-Fi credentials, API encryption key, and OTA password to match your setup.
4. Flash the firmware to your ESP32 and connect it to the stove according to the hardware setup above.

Disclaimer

Modifying or connecting third-party hardware to a pellet stove is done entirely at your own risk. Always disconnect the stove from mains power before wiring anything to the control board.

![Printplaat](20261215_123611.jpg)
