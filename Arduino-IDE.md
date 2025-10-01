Configuration and setup of the **ESPRanger** to **Arduino IDE** is straight forward.

### Configuration

The Arduino IDE does not auto detect the connected board but easily allows you to manually set the board.

![](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20-%20Arduino%20IDE%20Board%20and%20Port.png)

### COM Serial Port Monitor

_NB. A super Windows utility can be found [here](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/COM-Serial-Port-Monitor), which will automatically monitor the com serial port(s) and display any changes._

### Powering the Board

The **ESPRanger** board maybe powered from either USB, so simply connect your board.  

You may also power the board from the external DC input 5-60V, and safely plug in the USB at the same time.   These are all diode protected.

### Connect the Board

Select the COM Serial port and then Search the ESP32-C6 device.

Normal use is the right hand Type C USB.  This is connected to the on-board UART.  The port will provide both a COM port and allow you to display the serial print output with Arduino IDE.

### Select the Board

Set the BOARD to any **ESP32-C6**.  Example board options include:
	 
 1. Adafruit Feather ESP32-C6
 2. DFRobot Beetle ESP32-C6

![](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20-%20Arduino%20IDE%20Board.png)

### Good to start coding

You are now ready to start flashing existing code examples, or developing your own.

