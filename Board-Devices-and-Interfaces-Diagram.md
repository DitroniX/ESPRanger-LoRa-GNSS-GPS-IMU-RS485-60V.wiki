# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Schematics) provide the component-level wiring.

## ESPRanger — 1.2512.104

<a href="https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.pdf?v=1f0c9a66e2ff7a52" target="_blank" rel="noopener noreferrer">Printable PDF — ESPRanger — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.svg?v=c92d687c33ad1e0a" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.png?v=b22141b7ff7ae223" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/main/Datasheets%20and%20Information/Diagrams/espranger-Board-Devices-and-Interfaces-1.2512.104-r3.png?v=b22141b7ff7ae223" alt="ESPRanger board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- TS5A23159 selects GNSS or RS485 on UART.
- GNSS EEPROM uses its own SCL_GNSS/SDA_GNSS.
- SSP9481 → 5 V; NCP167 → 3.3 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Schematics)
- [GPIO Pin Matrix](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/GPIO-Pin-Matrix)
