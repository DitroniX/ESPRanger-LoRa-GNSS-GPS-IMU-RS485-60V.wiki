The **ESPRanger** uses both SPI and I2C for communications.

# SPI
* MOSI 18
* MISO 20
* SCLK 19

**Devices**

**E22-900MM22S** LoRa
* CS 14

**LSM6DSL** IMU
* CS 21
* INT 0

# I2C
 * SDA 6
 * SCL 7

**Devices**
 * **TMP102** - Temperature Sensor (0x4A) 
 * **EEPROM** - Storage (0x50) 


## Other
**RS485**
 * TXD 4
 * RXD 5
 * EN 23

 **ATGM336H**
 * TXD 4
 * RXD 5
 * 
 **UART Select**
 * TXD 15

**RED LED**
* LED 22

**WS2812B RGB LED**
* RGB 8

**Tactile Button** - User Programmable Button / PGM
* PGM 9

**Analogue In - DCV**
* ADC 3

**FET Output**
* GP 2

**User Solder Pad**
* GP 1

# GPIO Pin Matrix

![GPIO Matrix](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20Pin%20Matrix.png)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
