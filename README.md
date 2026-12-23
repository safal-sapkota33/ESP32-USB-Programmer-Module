# ESP32 USB-to-UART Programmer

A compact, reusable USB-to-UART programming module for ESP32-based development boards and custom PCBs.

Built around the **CP2102N**, the module provides serial communication and automatic BOOT/RESET control for convenient firmware uploading.

## Features

- USB Type-C interface
- CP2102N USB-to-UART bridge
- AP2112K-3.3 voltage regulator
- Automatic BOOT and RESET control using MMBT3904 transistors
- 2×3 target programming header
- Status LED indicators

## Hardware

| Component | Part |
|---|---|
| USB-to-UART | CP2102N |
| Voltage Regulator | AP2112K-3.3 |
| Transistors | MMBT3904 |
| USB Connector | USB Type-C |
| Programming Header | 2×3, 2.54mm |

## Programming Interface

Connect the programmer to the target ESP32:

| Programmer | ESP32 |
|---|---|
| TX | GPIO3 (RX0) |
| RX | GPIO1 (TX0) |
| BOOT | GPIO0 |
| RESET | EN |
| GND | GND |
| 3V3 | 3V3 (optional) |

**Note:** TX and RX must be crossed. Avoid connecting 3V3 when the target board has its own supply unless the power arrangement supports it.

## How to Use

1. Connect the programmer's 2×3 header to the corresponding ESP32 programming pins.
2. Connect the programmer to your computer using a USB Type-C data cable.
3. Install the CP210x USB-to-UART driver if required.
4. Open Arduino IDE or another compatible ESP32 flashing tool.
5. Select the appropriate ESP32 board and COM port.
6. Click **Upload**.

The onboard automatic BOOT/RESET control circuit uses the CP2102N control signals and transistor switching circuitry to automatically place the ESP32 into download mode and reset it during firmware uploading.

No manual BOOT or RESET button operation is required.

## Design Tools

- **KiCad** – Schematic capture and PCB design.
- **Git** – Version control.

## Project Status

Hardware design and documentation in progress.

## License

Open-source hardware. License to be specified.
