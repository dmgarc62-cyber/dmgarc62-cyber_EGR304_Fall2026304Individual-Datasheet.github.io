---
title: 07-Code
tags:
  - code
  - software
  - embedded
---

## Overview

This page documents the firmware for the environmental sensing board and its communication with the motor board.

## System Role

The code reads environmental sensor data, processes the measurements, and sends the relevant data to the motor board. The sensors support the system's control and monitoring functions.

## Hardware Interfaces

- Microcontroller: Microchip nano
- Inputs: 2 heat sensors, 1 humidity sensor, and 1 light sensor
- Output: Communication link to the motor board
- Power: 9 V system supply

## Firmware Responsibilities

- Initialize and configure the microcontroller
- Read and convert the heat, humidity, and light sensor signals
- Filter or scale sensor readings where needed
- Send sensor data to the motor board
- Detect sensor or communication faults

## Code Structure

```text
main
├── Sensor initialization
├── Sensor measurement loop
├── Data formatting
└── Board-to-board communication
```

## Sensor Measurement

The firmware should periodically read each sensor and convert the raw readings into engineering units. Measurement intervals and scaling factors should match the characteristics of the selected sensors.

## Motor Board Communication

The sensing board sends formatted sensor data to the motor board over the selected electrical interface. Both boards should use a consistent message format and include a means of detecting invalid or missing data.

## Test Procedure

1. Verify sensor power and ground connections.
2. Upload the firmware to the Microchip nano.
3. Open the serial monitor or debugging interface.
4. Confirm that each sensor produces a valid reading.
5. Verify that transmitted sensor data is received by the motor board.
6. Test communication loss and invalid sensor conditions.

## Design Summary

The firmware was organized around four main tasks: initializing hardware, sampling sensors, formatting data, and communicating with the motor board. This structure keeps sensor handling separate from communication and makes the system easier to test and modify.
