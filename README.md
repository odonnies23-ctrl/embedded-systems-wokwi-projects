# ESP32-S3 Industrial Sensor Data Logger

## Overview
This project is an ESP32-S3-based embedded monitoring and data logging system built in Wokwi. It reads sensor data from an MPU6050 over I2C, displays system status and live readings on an SSD1306 OLED, logs sensor data to a microSD card over SPI, and accepts serial commands for system control and logging.

## Features
- Reads accelerometer and temperature data from an MPU6050 sensor
- Displays live sensor values and current system mode on an OLED screen
- Logs sensor data to a microSD card
- Supports serial commands for status checks, sensor reads, and logging control
- Uses an LED to indicate system state
- Implements multiple operating modes: IDLE, MONITORING, and LOGGING
- Demonstrates integration of multiple communication protocols in one embedded system

## Hardware Used
- ESP32-S3
- MPU6050 motion sensor
- SSD1306 OLED display
- microSD card module
- LED
- Serial Monitor (for command input in Wokwi)

## Communication Protocols
- **I2C**: MPU6050 and OLED display
- **SPI**: microSD card
- **UART / USB Serial**: serial command interface and debugging output

## Serial Commands
The system supports the following commands through the Serial Monitor:

- `status` → Displays system mode and device health
- `readsensor` → Prints current sensor values
- `ledon` → Turns LED on / sets monitoring behavior
- `ledoff` → Turns LED off / sets idle behavior
- `startlog` → Enables logging mode
- `stoplog` → Disables logging mode

## System Modes
- **IDLE**: LED off
- **MONITORING**: LED on, live monitoring active
- **LOGGING**: LED blinks, sensor data is appended to `log.txt` on the microSD card

## Skills Demonstrated
- Embedded C/C++ programming
- ESP32-S3 firmware development
- I2C, SPI, and UART/serial communication
- Sensor integration and data acquisition
- OLED display control
- SD card file handling and data logging
- State-based system design
- Non-blocking timing using `millis()`
- Debugging and step-by-step peripheral integration

## What I Learned
Through this project, I learned how to design and integrate a multi-protocol embedded system using one microcontroller. I practiced working with I2C sensors and displays, SPI-based storage, serial command handling, mode-based firmware logic, and non-blocking timing for responsive system behavior. I also learned the importance of testing each subsystem separately before integrating the full system.

## Development Environment
- Arduino
- Wokwi Simulator
- ESP32-S3 platform

## Future Improvements
- Add more sensors for expanded monitoring
- Add a `readlog` command to display saved log data
- Add stronger fault handling and error recovery
- Port the project from simulation to physical ESP32-S3 hardware

