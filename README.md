# CovidGate

An embedded entrance monitoring system built with **Arduino and C++**, designed to support COVID-19 safety protocols through temperature sensing, occupancy tracking and inter-device serial communication.

The system uses two dedicated microcontrollers to monitor access conditions, providing real-time feedback through LCD displays.

## Features

- Analog temperature measurement
- Configurable temperature threshold through firmware
- PIR-based motion detection
- Available capacity tracking
- Inter-device serial communication
- Real-time LCD feedback
- Temperature threshold alerts
- Maximum capacity notifications

## Architecture

The system consists of two Arduino units, each responsible for a dedicated monitoring function.

```text
 Temperature Sensor          PIR Motion Sensor
         │                          │
         ▼                          ▼
    Arduino 1                  Arduino 2
 Temperature Monitor        Occupancy Monitor
         │                          │
         │   Serial Communication   │
         ◄──────────────────────────┘
         │                          │
         ▼                          ▼
    LCD Display                LCD Display
```

### Temperature Monitoring Unit

The first Arduino is responsible for:

- Reading analog temperature sensor measurements.
- Converting sensor voltage into Celsius values.
- Comparing the measured temperature against a predefined threshold.
- Displaying temperature values and warning messages.
- Receiving maximum capacity notifications from the second Arduino.

### Occupancy Monitoring Unit

The second Arduino is responsible for:

- Detecting movement through a PIR sensor.
- Updating the available capacity counter.
- Displaying the remaining capacity.
- Transmitting a notification when maximum capacity is reached.

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino × 2 | Embedded processing and control |
| Analog temperature sensor | Temperature measurement |
| PIR sensor | Motion detection |
| 16×2 LCD × 2 | Status and measurement visualization |
| Serial interface | Inter-device communication |

## Technology Stack

| Technology | Purpose |
|---|---|
| C++ | Embedded application logic |
| Arduino | Microcontroller platform |
| LiquidCrystal | LCD management |
| UART | Serial communication |
| Analog and digital I/O | Sensor integration |

## Default Configuration

| Parameter | Value |
|---|---|
| Temperature threshold | 37°C |
| Initial capacity counter | 3 |
| Serial baud rate | 9600 bps |
| Temperature sensor input | Analog input 1 |
| PIR sensor input | Digital pin 10 |
| LCD resolution | 16×2 characters |

## Hardware Schematic

![Hardware schematic](schema.png)

## Project Structure

```text
.
├── arduino-1.cc
├── arduino-2.cc
├── schema.png
└── relazione_progetto_mangano.pdf
```

## Getting Started

### Prerequisites

- Arduino-compatible microcontrollers
- Arduino IDE
- Temperature sensor
- PIR motion sensor
- LCD displays
- Wiring components

### Setup

1. Connect the hardware components according to the provided schematic.
2. Create two separate Arduino sketches using the provided firmware source files.
3. Select the corresponding board and serial port.
4. Compile and upload each firmware to its dedicated microcontroller.
5. Establish the serial connection between the two units.
6. Verify sensor readings, LCD output and capacity notifications.

## Documentation

The technical report provides additional information about the system architecture, hardware configuration and implementation.

[Technical Report](relazione_progetto_mangano.pdf)

## Project Background

CovidGate was developed during the COVID-19 pandemic to address entrance monitoring and occupancy restrictions through an embedded system integrating sensors, microcontrollers and distributed monitoring logic.

## Limitations

The current implementation uses motion detection for entry counting and does not provide bidirectional occupancy tracking or physical access enforcement.

The occupancy counter requires further validation to prevent repeated counting during a single motion detection event.

Temperature measurements and threshold alerts cannot determine whether an individual has COVID-19 and should not be considered diagnostic tools.

## Author

**Fabio Mangano**

[GitHub](https://github.com/fabiomangano)
