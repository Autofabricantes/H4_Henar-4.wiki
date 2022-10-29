This section covers the Programming if the H4_PadController_Rev_1 and Rev_2
# 1. Differences between Rev_1 and Rev_2

THe only difference between both elements is the Pad of the _WS2812B_ LED. In _Rev_2 _is bigger, to facilitate manual soldering

# 2. How to program the H4_Padcontroller

To porgram the H4_PadController, you must provide and **Arduino UNO as an SPI programmer**, as described in:

[https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP)

In new ATM328 microcontrollers, you may need to install the _Bootloader _first.

### 3. Configuration in code

The _H4_PadController _SW must not be heavily configured, due to it being managed through I2C from the _H4_MainBoard_ for configuration.

Please only change this line to set an I2C direction:

_**const byte FixedI2cDIR           = 10;**_

There is an experimental EEPROM developped way to change the I2C direction through a default I2C 0x08 Direction. However at some point something failed an it tended to lose the direction by EEPROM corruption. No further inquiries where done.
