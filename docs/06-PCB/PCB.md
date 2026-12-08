---
title: 06-PCB
tags:
  - pcb
  - hardware
  - design
---

## Overview

This page documents the PCB design for the project. Use it to summarize the board purpose, major subsystems, and key layout decisions.

## PCB Description
<img width="920" height="924" alt="image" src="https://github.com/user-attachments/assets/715309d5-04e1-4186-be80-389fdfaa9410" />
<img width="910" height="903" alt="image (2)" src="https://github.com/user-attachments/assets/a0855d2e-4623-4085-b5e3-e1fec04a0a5f" />

- Board function: senses heat, humidity, and light, and sends it to the other baord for the mototr, sensors are useless essentially
- Power source: 9v power
- Major components: op amp, Microchip nano, 2 heat sensors, 1 humidity sensor, 1 light sensor
- Board size and mounting:100mm*100mm

## Layout Notes

- high power stuff near the edge

## Schematic / Fabrication Considerations
- Connector placement and accessibility: near the edge and spaced out
- Testing points: 3 spaced out
- Assembly notes or manufacturability concerns: hard to solder humidity sensor
## HARDWARE V2
<img width="3000" height="4000" alt="20261202_141010" src="https://github.com/user-attachments/assets/9137eae6-fc08-484c-9122-ddfc2d2dc3f6" />
<img width="3000" height="4000" alt="20261202_153950" src="https://github.com/user-attachments/assets/c0ad73f8-907f-4041-b3ff-68b701df7205" />
<img width="3000" height="4000" alt="20261202_141456" src="https://github.com/user-attachments/assets/f9b8219c-b975-493b-83fd-434ac9e49c7d" />

## Design Summary

Use this section to explain why the PCB was designed this way and how it supports the overall system goals.

