# FAQ - Questions and Answers

## Are there any available IOs on ESPRanger board?

The ESPRanger is really compact and unfortunately, little opportunity for GPIOs, that said, where needed, GPIO expanders could, and have been used via the I2C header.

**Further details can be found** [**here**](https://github.com/DitroniX/DitroniX/discussions/12)


## What voltage does the ESPRanger operate from?

The ESPRanger operates from 5V via either USB Type C, or 5 to 60V DC via the external DC input.

Both can be powered up at the same time, for example when you have the computer plugged into a Type C and power the board externally from a higher voltage.

## What is the Maximum DC Voltage the ESPRanger can run from?

The SMPS (Switch Mode Power Supply), is rated at a absolutely maximum of 80V.  

With the Low Voltage Directive in mind, the maximum working voltage is 75V DC.

In order to provide, or maintain, some headroom, the ESPRanger is advertised from 5V to 60V DC.

## As the ESPRanger can operate from up to 60V, are the GPIO's capable of supporting this?

No.  The board MCU and interfaces all run at 3V3. 

## What voltage does the RS-485 Interface run at?

The RS-485 UART is powered from 3V3.  The [RS-485 Interface](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) itself, is capable of working with external devices from -7V to +12V.

## What is the RS-485 Ground for?

RS-485 operates on a 'floating' differential pair (A and B), which means it has no reference to ground.

The RS-485 ground is simply for connecting any cable shields to ground, where needed.  Typically this is for DMX for example.

## RGB LED Colours

The WS2812 RGB LED can be driven to provide a full colour range, not just Reg, Green and Blue.

## What is the User Button used for?

The User button is connected to a GPIO 9 and can be used to force the board into programming/flashing mode, or be used a general User Button.  

It can also be used for initiate OTA (Over The Air), updates, depending on the firmware flashed.

## Are the Mounting Holes Grounded?

All of the mounting holes are connected to the boards ground.

## Do I need an interface to connect my DMX lights to the board?

No you do not.  You can directly wire the RS-485 interface (A and B), to the DMX XLR Interface.  [Further information.](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/DMX-Lighting-Control)

## Can I power the ESPRanger from 3V3?

Yes you can power the board directly from an external 3V3, if you wanted too.

The only component which will not function, is the RGB LED, as this needs 5V power.

## Can I power the ESPRanger from 5V?

Yes you can power the board directly from 5V, to either:

 - The High Voltage DC input 
 - Either Type C USB inputs 

## How may SPI connections do I have?

The SPI interface uses MOSI, MISI, SCLK, and a separate Chip Select per device.

The ESPRanger uses TWO Chip Selects which are /CE0 and /CS1.  These are GPIO14 (CS_LoRa) and GPIO21 (CS_MEMS)

## Is the RS-485 ESD and Transient Voltage Protected?

The [RS-485 interface UART](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) is protected up to ± 20 kV.

It also has a secondary protection TVS (Transient Voltage Suppressor), connected directly across the A and B, to the Ground Connection.  This provides a current peak pulse protection of 17A at 10/1000us.

## Is the RS-485 Interface Short Circuit Protected?

The [RS-485 interface](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/ESPuno-Pi-Zero-RS%E2%80%90485) UART provides Open, Short and Idle Bus Protection.

## Can I Plug the USB into my computer and still power the ESPRanger from a higher voltage DC input?

You can safely use either, or both Type C USBs, and also power the board from an external higher voltage DC input.  Each DC path (5V), is protected via a Schottky barrier diode

## Will a U.FL version of the ESP32-C6 be available?

Currently No. 

## What makes this SDK stand-out from other dev kits?

* Ability to directly, and safely, power from High Voltage DC, other that having to be 3V3 or 5V
* A compact ESP32-C6 SDK with powerful Radio module
* Included LoRa Transceiver using SX1262 module for 868MHz through to 915MHz **E22-900MM22S** 
* Included High performance multi-constellation GNSS receiver for GPS, Galileo, QZSS and BDS **ATGM336H-5N**
* Included IMU with 3D Digital Accelerometer and 3D Digital Gyroscope **LSM6DSL**
* Included RS-485 Interface **CS48520D**
* Included TMP102 Digital Temperature
* High Voltage DC Power 5-60V

## The GPS Antennas Feature RHCP, What is this?

All antennas have an electromagnetic polarization, which is the formation of the RF signals.   This is normally horizontal (like TV Antennas) or vertical (like Collinears).  GNSS or GPS uses circular polarization.

Circularly polarized electromagnetic waves are only one type of spin, either right- or left-hand, this providing equal amplitude and phases synchronized to give oscillation in a plane.

GNSS or GPS uses RHCP, or Right-Hand Circular Polarization as this helps reduce signal interference from reflections.
