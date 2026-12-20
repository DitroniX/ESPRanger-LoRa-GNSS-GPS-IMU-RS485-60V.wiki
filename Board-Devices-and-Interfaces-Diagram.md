# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Schematics) provide the component-level wiring.

## ESPRanger — 1.2512.104

<a href="https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — ESPRanger — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r2.png" alt="ESPRanger board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- TS5A23159 selects GNSS or RS485 on UART.
- GNSS EEPROM uses its own SCL_GNSS/SDA_GNSS.
- SSP9481 → 5 V; NCP167 → 3.3 V.

Schematic source: **ESPRanger ESP32-C6 Production 1.2512.104.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 152 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| U4 | TMP102 | 1 | I²C devices |
| C11 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S1 | TS-1010 | 1 | Serial interfaces and programming |
| C14 | 100n 10V | 1 | Serial interfaces and programming |
| D12 | B140HW-7 | 1 | Supporting circuitry and interconnect |
| J5 | TYPE C | 1 | Serial interfaces and programming |
| R43 | 5K1 | 1 | Supporting circuitry and interconnect |
| R44 | 5K1 | 1 | Supporting circuitry and interconnect |
| U17 | UMH3N | 1 | Serial interfaces and programming |
| U14 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| C40 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C42 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C45 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U7 | P24C64C | 1 | Serial interfaces and programming |
| C18 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U3 | ESP32-C6 U.FL | 1 | Controller and host |
| U13 | SSP9481 | 1 | Supply and power distribution |
| L1 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| R47 | 124K | 1 | Supporting circuitry and interconnect |
| R49 | 23K7 | 1 | Supporting circuitry and interconnect |
| C35 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D15 | 150V 1A | 1 | Supporting circuitry and interconnect |
| C34 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R48 | 124K | 1 | Supporting circuitry and interconnect |
| TB2 | 12A-TB | 1 | Supporting circuitry and interconnect |
| C36 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C37 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D4 | Red | 1 | Supporting circuitry and interconnect |
| R4 | 5K1 | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| D13 | 150V 1A | 1 | Supporting circuitry and interconnect |
| U15 | CH343P | 1 | Serial interfaces and programming |
| R45 | 124K | 1 | Supporting circuitry and interconnect |
| R46 | 5K1 | 1 | Supporting circuitry and interconnect |
| D14 | Red | 1 | Supporting circuitry and interconnect |
| C31 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C32 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C33 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C41 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D3 | Red | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | Supporting circuitry and interconnect |
| C3 | 100n 10V | 1 | Supporting circuitry and interconnect |
| J2 | TYPE C | 1 | Controller and host |
| R5 | 5K1 | 1 | Supporting circuitry and interconnect |
| R6 | 5K1 | 1 | Supporting circuitry and interconnect |
| U2 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| D1 | B140HW-7 | 1 | Supporting circuitry and interconnect |
| D2 | WS2812B | 1 | GPIO, analogue, and local control |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S2 | TS-1010 | 1 | Serial interfaces and programming |
| C2 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C15 | 100n 10V | 1 | Serial interfaces and programming |
| C30 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C39 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C29 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C23 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C21 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C27 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R11 | 5K1 | 1 | I²C devices |
| U10 | CS48520AD | 1 | Serial interfaces and programming |
| R30 | 5K1 | 1 | Controller and host |
| R32 | 5K1 | 1 | Supporting circuitry and interconnect |
| R27 | 5K1 | 1 | Serial interfaces and programming |
| U16 | NCP167BMX330 | 1 | Supply and power distribution |
| R29 | 120R | 1 | Serial interfaces and programming |
| SJ1 | PAD-SJ1W-CLOSED | 1 | Serial interfaces and programming |
| R25 | 5K1 | 1 | Serial interfaces and programming |
| R31 | 5K1 | 1 | Serial interfaces and programming |
| D8 | SM712 | 1 | Serial interfaces and programming |
| R37 | 124K | 1 | I²C devices |
| R39 | DNP | 1 | I²C devices |
| R40 | DNP | 1 | I²C devices |
| R35 | 124K | 1 | Supporting circuitry and interconnect |
| R36 | 124K | 1 | Supporting circuitry and interconnect |
| R38 | 5K1 | 1 | Supporting circuitry and interconnect |
| 60V | TP | 1 | Supporting circuitry and interconnect |
| 5V | TP | 1 | Supporting circuitry and interconnect |
| D10 | Red | 1 | Serial interfaces and programming |
| VDC | TP | 1 | I²C devices |
| C24 | 100n 10V | 1 | I²C devices |
| R41 | 5K1 | 1 | Supporting circuitry and interconnect |
| D9 | Red | 1 | Supporting circuitry and interconnect |
| R26 | 5K1 | 1 | Controller and host |
| TB1 | KF350-2 | 1 | Serial interfaces and programming |
| U1 | E22-900MM22S | 1 | SPI, radio, and storage |
| U5 | ATGM336H-5N | 1 | Serial interfaces and programming |
| J1 | IPEX U.FL MHF1 | 1 | SPI, radio, and storage |
| J4 | IPEX U.FL MHF1 | 1 | Serial interfaces and programming |
| U9 | LSM6DSL | 1 | I²C devices |
| C43 | 22u 10V | 1 | Supporting circuitry and interconnect |
| JP3 | 2P | 1 | Supporting circuitry and interconnect |
| JP1 | 2P | 1 | Supporting circuitry and interconnect |
| JP4 | PINHD-1X4R | 1 | I²C devices |
| U8 | TS5A23159 | 1 | Serial interfaces and programming |
| R24 | DNP | 1 | Controller and host |
| R28 | 5K1 | 1 | Controller and host |
| C44 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C20 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C13 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C8 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C19 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R33 | 5K1 | 1 | Controller and host |
| R14 | 5K1 | 1 | Controller and host |
| R13 | 5K1 | 1 | Controller and host |
| R15 | 5K1 | 1 | Controller and host |
| R16 | 5K1 | 1 | Controller and host |
| R17 | 5K1 | 1 | I²C devices |
| R18 | 5K1 | 1 | I²C devices |
| R21 | 5K1 | 1 | Serial interfaces and programming |
| R22 | 5K1 | 1 | Serial interfaces and programming |
| R23 | 5K1 | 1 | Controller and host |
| R12 | 10R | 1 | Serial interfaces and programming |
| C12 | 22u 10V | 1 | Supporting circuitry and interconnect |
| C7 | 22u 10V | 1 | Supporting circuitry and interconnect |
| D7 | Red | 1 | Supporting circuitry and interconnect |
| R19 | 5K1 | 1 | Supporting circuitry and interconnect |
| J3 | Batt | 1 | Supporting circuitry and interconnect |
| C38 | 22u 10V | 1 | Supporting circuitry and interconnect |
| PPS | TP | 1 | Serial interfaces and programming |
| JP5 | DNP | 1 | Supporting circuitry and interconnect |
| R34 | 5K1 | 1 | Controller and host |
| D11 | Red | 1 | Supporting circuitry and interconnect |
| C26 | 100n 10V | 1 | Controller and host |
| C22 | 100n 100V | 1 | Supporting circuitry and interconnect |
| D6 | TPNSR02L30NXT5G | 1 | Supporting circuitry and interconnect |
| R7 | 5K1 | 1 | Controller and host |
| U6 | P24C64C | 1 | I²C devices |
| C16 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C17 | 22u 10V | 1 | Supporting circuitry and interconnect |
| H1 | DNP | 1 | Supporting circuitry and interconnect |
| H2 | DNP | 1 | Supporting circuitry and interconnect |
| H3 | DNP | 1 | Supporting circuitry and interconnect |
| H4 | DNP | 1 | Supporting circuitry and interconnect |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R8 | 5K1 | 1 | Controller and host |
| D5 | TPNSR02L30NXT5G | 1 | Supporting circuitry and interconnect |
| R20 | 5K1 | 1 | Serial interfaces and programming |
| R2 | 5K1 | 1 | SPI, radio, and storage |
| R1 | 5K1 | 1 | Supporting circuitry and interconnect |
| U11 | 2N7002DW | 1 | GPIO, analogue, and local control |
| R9 | 5K1 | 1 | SPI, radio, and storage |
| C10 | 100n 10V | 1 | SPI, radio, and storage |
| R10 | 124K | 1 | SPI, radio, and storage |
| C28 | 22u 10V | 1 | Supporting circuitry and interconnect |
| U12 | TLA2024 | 1 | I²C devices |
| C25 | 100n 10V | 1 | Supporting circuitry and interconnect |
| JP2 | DNP | 1 | I²C devices |
| 3V3 | TP | 1 | Supporting circuitry and interconnect |
| C1 | DNP | 1 | I²C devices |
| C5 | DNP | 1 | I²C devices |
| C6 | DNP | 1 | I²C devices |
| ALM | TP | 1 | I²C devices |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Schematics)
- [GPIO Pin Matrix](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/GPIO-Pin-Matrix)
