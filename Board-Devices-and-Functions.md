# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/1f610d134aa1422760eb858ff1b6c9d6f6409482/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.pdf?v=785519beb84e7019" target="_blank" rel="noopener noreferrer">Printable PDF — ESPRanger — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/1f610d134aa1422760eb858ff1b6c9d6f6409482/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.png?v=00fdcf07bf800049" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/1f610d134aa1422760eb858ff1b6c9d6f6409482/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.png?v=00fdcf07bf800049" alt="ESPRanger board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **ESPRanger**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **ESPRanger ESP32-C6 Production 1.2512.104 Schematic.pdf** (1 sheet).

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| SX1262 radio module | Provides the LoRa radio interface. LoRaWAN requires the corresponding firmware stack and network settings. | SPI plus reset, busy, and interrupt signals; module-specific radio configuration |
| ATGM336H GNSS module | Provides position and navigation data through the selected GNSS connection. | UART navigation stream; parser and module commands selected by the application |
| LSM6DSL IMU | Measures acceleration and angular rate, with interrupt signals available to the MCU. | I2C; LSM6DSL-specific driver or register access |
| TLA2024 ADC | Provides the auxiliary 12-bit analogue measurement interface shown in this schematic. | I2C; use the actual ADC register protocol and driver supported by the project |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| RS-485 transceiver | Connects the MCU serial interface to the differential RS-485 bus. Modbus and DMX are application protocols, not functions implemented by the transceiver alone. | UART plus transmit/receive direction GPIO; protocol code when required |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |
| TS5A23159 UART selector | Selects the MCU UART connection between the GNSS and RS-485 paths. | GPIO selection; the application must select the intended UART destination before communicating |

## Interface and component references

- [ESPRanger RS‐485](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/ESPRanger-RS%E2%80%90485)
- [Firmware Development Drivers Framework](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Firmware-Development-Drivers-Framework)
- [GPIO Configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/GPIO-Configuration)
- [GPIO Pin Matrix](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/GPIO-Pin-Matrix)
- [Pin Matrix](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Pin-Matrix)
- [Schematics](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Schematics)
- [TMP102 Temperature Sensor](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/TMP102-Temperature-Sensor)
- [What is RS‐485](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/What-is-RS%E2%80%90485)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### Bring Up Test WithTX

[Build configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/Bring%20Up%20Test%20WithTX/platformio.ini) · [Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/Bring%20Up%20Test%20WithTX/README.md)

- `gyverlibs/GyverOLED@^1.6.1`
- `adafruit/Adafruit NeoPixel @ ^1.15.2`
- `sparkfun/SparkFun TMP102 Breakout @ ^1.1.2`
- `jgromes/RadioLib @ ^7.4.0`
- `robtillaart/I2C_EEPROM @ ^1.9.4`
- `adafruit/Adafruit Unified Sensor @ ^1.1.15`

### E22-900MM22S PingPong

[Build configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20PingPong/platformio.ini) · [Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20PingPong/README.md)

- `jgromes/RadioLib @ ^7.4.0`

### E22-900MM22S RTTY

[Build configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20RTTY/platformio.ini) · [Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20RTTY/README.md)

- `jgromes/RadioLib @ ^7.4.0`

### E22-900MM22S TX APRS

[Build configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20TX%20APRS/platformio.ini) · [Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20TX%20APRS/README.md)

- `jgromes/RadioLib @ ^7.4.0`

### E22-900MM22S TX Carrier Only

[Build configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20TX%20Carrier%20Only/platformio.ini) · [Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20TX%20Carrier%20Only/README.md)

- `jgromes/RadioLib @ ^7.4.0`

### E22-900MM22S TX Packet Test

[Build configuration](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20TX%20Packet%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Code/PlatformIO/E22-900MM22S%20TX%20Packet%20Test/README.md)

- `jgromes/RadioLib @ ^7.4.0`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
