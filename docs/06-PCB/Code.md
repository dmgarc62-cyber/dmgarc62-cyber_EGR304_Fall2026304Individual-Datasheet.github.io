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

sends something to tell the motor to turn off for a bit, and then turn on

## Hardware Interfaces

- Microcontroller: Microchip nano
- Output: Communication link to the motor board
- Power: 9 V system supply

## Firmware Responsibilities

- send something to the board to turn off and on the motor with a pause

## Code Structure

```text
#include "mcc_generated_files/system/system.h"

int main(void)
{
    SYSTEM_Initialize();


    while (1)
    {
        
    IO_RC1_SetLow();
    for (int i = 0; i < 5; i++) delay_ms(1000);

    IO_RC1_SetHigh();
    for (int i = 0; i < 5; i++) delay_ms(1000);

    IO_RC1_SetLow();
    }
}
```

## Motor Board Communication

The sensing board sends data to the motor board over the selected electrical interface. 

## Code
```text
main
└── Board-to-board communication
```
