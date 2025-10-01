## Interfaces

The **ESPRanger** uses a mix of I2C, SPI and UART for interfacing to the related devices.

[Pin Matrix](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Pin-Matrix)

## I2C

### GPIO Pin Mapping

I2C is connected to:

 - SDA - GPIO 06
 - SCL - GPIO 07

### Devices

 I2C is used for the following devices:

 - **EEPROM** 24C64 (Main MCU only)
 - **Temperature** Sensor TMP102


## SPI

### GPIO Pin Mapping

 - MOSI - GPIO 18
 - MISO - GPIO 20
 - SCLK - GPIO 19

### Devices

SPI  is used for the following devices:

 - **LoRa** E22-900MM225
	 - Chip Select - GPIO 14

 - **IMU** MEMS LSM6DSL
	 - Chip Select - GPIO 21
	 - /INT IMU - GPIO 0

## UART

### GPIO Pin Mapping

 - RXD - GPIO 4
 - TXD - GPIO 5
 - RS485 Enable - GPIO 23
 - UART Select - GPIO 15

'UART Select' is used to multiplex the single UART port to the below TWO devices.

### Devices

 - **GNSS** ATGM336H Receiver
 - **RS485** CS48520D  Interface

## RGB

### GPIO Pin Mapping

 - WS2812 - GPIO 8

## LED

### GPIO Pin Mapping

 - RED - GPIO 22
 - 
## FET

### GPIO Pin Mapping

 - FET - GPIO 2

## DC Voltage

### GPIO Pin Mapping

 - DCV - GPIO 3 (Analogue)