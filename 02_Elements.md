his sections covers a description for each of the elements that have been developped for the **_Henar#4_** project (both final prototype and intermediate versions). This elements can be _HW_, _SW_ or _Mechanical_. The references used in this Wiki match the present files in the _GitHub_ repository.

## **Content:**

* [H4_MainController](https://github.com/Autofabricantes/Henar-3/wiki/02_Elements/_edit#h3_midicontroller_rev_3_mainboard)
* [H4_Pad](https://github.com/Autofabricantes/Henar-3/wiki/02_Elements/_edit#h3_midicontroller_rev_3_pzboard)
* [H4_RPI3_OSImage](https://github.com/Autofabricantes/Henar-3/wiki/02_Elements/_edit#h3_midismallcontroller_rev_1)

***

Each element is described following a fixed structure. If one element does not apply for one of the regarded fields, this field appears empty.

* **General Description:** Contains a summary of the Element characteristics, purpose and task within the system.
* **Change Log:** Contains a simple description of the changes towards the previous versions of the element (if any).
* **Detected Problem os Improvement:** Contains a list and description of any problems or improvements detected, and their fix (if any).
* **Bill of Materials:** Contains a simplified version of the BOM (Bill of Materials), regardless most have a formal one in their Element folder in the repository.
* **Symbol:** Contains a renderized symbol of the Element, in order to identify it in diagrams or schematic representations.
* **Mechanical Information:** Contains a description of the most relevant mechanical aspects of the Element.

If necessary, an elemente may add more fields or subfields, but it is unlikely.

***

## H4_MainController
### General Description
The _H4_MainController_ is the main control board of the _Henar#4_. It covers the following functions:
* Control of the whole controller through the _Arduino Leonardo_ Microcontroller.
* Management of the HMI Elements and MIDI Messages (forwarded to the MIDI Executer) through the _Arduino Leonardo_ Microcontroller.
* Power supply input and power regulation of the whole MIDI Controller (Through **_J_PW_**).
* Connection of up to 256x _H4_PadControllers_ (Through **_J_I2C_**).
* Connection of up to 01x _PadSensor (Through PadConnectors in the side).
* Connection of up to 01x **_MIDI Jack_** (Through **_J_MIDI_**). This feature has not yet been tested.
* Connection of up to 03x Switches for miscellanious use (Through **J_SW**). This feature has not yet been tested.
* Possible Bluetooth connection through auxiliary ESP32 I2C Slave. This feature has not yet been tested.

To summarize with, the _H4_MainController_ is the brain and main board of the MIDIController.

![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_MainController_Rev_1/00_Documentation/H4_MainController_Rev_1_3DModel_TOP.png?raw=true)

### Change Log
* H4_MainController_Rev_1: First release.

### Detected Problems or Improvements
The detected problems and improvements detected for this element are:
#### Power Supply Problem of J_I2C
A wire must be taken from J_PW o J_I2C_0, J_I2C_1 in VCC Pin (9-12V):
![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_MainController_Rev_1/00_Documentation/H4_MainController_Fix_01.png?raw=true)
#### Arduino Leonardo Power Supply Problem
To correctly connect the Arduino to the RPI while powering the board with 12V, isolate the RAW/5V Signal from VCC_IN by a quirurgic cut as shown in the image:
![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_MainController_Rev_1/00_Documentation/H4_MainController_Fix_00.png?raw=true)
### Bill of Materials BOM
A detailled BOM can be found in the Element files of the repository.

***

## H3_PadController
### General Description
The H3_PadController is the electronic pat of a  Pad unit controller. It covers the following functions:
* Connection of up to 04x Velostat analogic Pads.
* An array of 6 RGB LEDs
* Connection to an I2C Bus trough two sides.

To summarize with, the _H4_padController_ is an auxiliary board for the _H4_PadController_ used to work in an autonomous way to ensure low lag while making the instrument expresive.

![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_PadController_Rev_1/00_Documentation/H4_PadController_Rev_1_3DModel/H4_PadController_Rev_1_3DModel_FULL.png?raw=true)

![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_PadController_Rev_2/00_Documentation/H4_Pad_01.png?raw=true)

### Change Log
H4_PadController_Rev_1: First release.
H4_PadController_Rev_2: Increased Pads for WS2812B LEDs, just for ease of soldering.

### Detected Problems or Improvements
No problems have been detected on this board.

### Bill of Materials BOM
A detailled BOM can be found in the Element files of the repository.

