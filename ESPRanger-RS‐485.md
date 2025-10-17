[Skip to content](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/ESPRanger-RS%E2%80%90485/_edit#start-of-content)

## Navigation Menu

[](https://github.com/)

[DitroniX](https://github.com/DitroniX)[ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V)

Type  /  to search

[](https://github.com/notifications)

-   [Code](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V)
-   [Issues](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/issues)
-   [Pull requests](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/pulls)
-   [Discussions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/discussions)
-   [Actions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/actions)
-   [Projects](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/projects)
-   [Wiki](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki)
-   [Security](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/security)
-   [Insights](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/pulse)
-   [Settings](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/settings)

# Editing ESPRanger RS‐485

WritePreview

Edit mode:  AsciiDoc  Creole  Markdown  MediaWiki  Org-mode  Pod  RDoc  Textile  reStructuredText

## [RS-485](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/What-is-RS%E2%80%90485)  Controller

[](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/ESPRanger-RS%E2%80%90485/_edit#rs-485-controller)

The  **ESPRanger**  uses a ChipAnalog CS485 device, which supports the following features:

-   Half-duplex RS-485 transceiver
-   3V3 operation and interface
-   Current limited driver
-   Thermal shutdown
-   ± 20 kV ESD Protection
-   Open, short, and idle bus failure protection
-   Extended industrial operating temperature range: –40°C to 125°C
-   Very low standby current of <5µA
-   Glitch-free powerup and power-down

## RS-485 UART

[](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/ESPRanger-RS%E2%80%90485/_edit#rs-485-uart)

The ESP32-C6 chip has 2 UART controllers (also referred to as port), each featuring an identical set of registers to simplify programming and for more flexibility. One of these is used for RS-485 or Raspberry Pi header TXD/RXD. One is used for Type C Communications.

The ESP32-C6 UART 1 is used on the  **ESPuno Pi Zero**  to interface to the ChipAnalog CS485 for RS-485 communications. This UART is standard 3V3 TTL levels.

Connections for the RS-485 control are:

-   RS-485 RXD > ESP32-C6 GP04
-   RS-485 TXD > ESP32-C6 GP05

_Example config code for this could be:_

> #define RXLP 4

> #define TXLP 5

> ....

> Serial1.begin(9600, SERIAL_8N1, RXLP, TXLP);

**RS-485 Select**

GPIO 15 is used to configure the UART Multiplexer, which is shared with the LSM6DSL IMU.

## RS-485 Interface

The  **ESPRanger**  features a two-pin header. This includes the standard RS-485 A and B terminals.

All two connections are protected via a dual TVS 7A 150W Bidirectional ESD and Surge Protection diode, SM712. This device provides additional protection for long distance cables and industrial use, of up to 30 kV.

**Half and Full Duplex**

Half Duplex essentially means that data can only pass in one direction at a time. In this configuration both TX and RX signals share a single pair of wires. This can save in installation costs and is the most popular method used.

Full Duplex essentially means that data can pass simultaneously both to, and from, the connected devices. In this configuration, it requires two pairs (4 wires). One pair to Transmit and one pair to Receive. The computer, or master, alone controls the TX transmit line. It sends out a message which includes a 'device address'. The addressed device alone replies by driving the RX line.

## RS-485 Line Termination

[](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/ESPRanger-RS%E2%80%90485/_edit#rs-485-line-termination)

**Cable reflections**

When a signal is sent down a cable there will be a reflection voltage which returns along the cable. This reflection increases in level as signal edges get faster and cable lines get longer. This can be minimised by terminating the ends of the line with the characteristic impedance of the system. This is 120 ohm at each end, for RS485.

**Terminating Resistor**

The  **ESPRanger**  has a built-in end of line 120-ohm termination resistor, fitted as standard.

In normal operation, the  **ESPRanger**  would be expected to be at one end of the line. However, if this is not the case, you may make use of a PCB Pad jumper, to disable the line resistor. Simply cut the jumper pad track to disable the resistor, or solder the jumper pad to re-enable the termination resistor.