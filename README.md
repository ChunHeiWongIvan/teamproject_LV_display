# Formula Student EV Battery Charger

A fourth-year MEng team project at the University of Manchester developing a wide-range Li-ion battery charger for a Formula Student electric vehicle. The charger was designed for a 200–600 V DC battery output from a 230 V AC supply, with galvanic isolation and CC/CV charging. 

We also made a promotional video for it! Check it out [here.](https://youtu.be/2YaHZw0y_pA)

My work focused on the low-voltage control and Human-Machine Interface (HMI) system, including embedded firmware, communications, touchscreen GUI development, and PCB design.

## Low-Voltage Control & HMI

The low-voltage system is based around an STM32G474RE microcontroller and provides:

- Embedded charger monitoring and control
- CAN communication with the Battery Management System (BMS)
- UART communication with the high-voltage controller
- Real-time voltage, current, power and temperature monitoring
- Charger state and fault monitoring
- LVGL touchscreen Human-Machine Interface
- Physical control and status interfaces
- Low-voltage power distribution and PCB integration

## Project Repositories

The low-voltage system is divided into three repositories:

### Firmware

[**teamproject_LV_display_firmware →**](https://github.com/ChunHeiWongIvan/teamproject_LV_display_firmware)

Embedded C firmware for the STM32G474RE, including peripheral drivers, charger state logic, CAN and UART communications, diagnostics, touchscreen integration, and LVGL application code.

### GUI Design

[**teamproject_LV_display_GUI →**](https://github.com/ChunHeiWongIvan/teamproject_LV_display_GUI)

EEZ Studio project used to design and generate the LVGL touchscreen interface for real-time charger monitoring, parameter configuration, system status and fault display.

### PCB Design

[**teamproject_LV_display_PCB →**](https://github.com/ChunHeiWongIvan/teamproject_LV_display_PCB)

KiCad schematic and PCB design for integrating the low-voltage electronics, including the STM32 controller, power distribution, communications interfaces, display and charger connections.

## System Overview

The low-voltage controller acts as the interface between the charger subsystems, BMS and user.

```text
                         ┌──────────────────┐
                         │       BMS        │
                         └────────┬─────────┘
                                  │ CAN
                                  │
┌───────────────┐        ┌────────▼─────────┐
│ Touchscreen   │◄──────►│   STM32G474RE    │
│   LVGL HMI    │ SPI/I²C│  LV Controller   │
└───────────────┘        └────────┬─────────┘
                                  │ UART
                                  │
                         ┌────────▼─────────┐
                         │ High-Voltage     │
                         │   Controller     │
                         └──────────────────┘
