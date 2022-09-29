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
![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_MainController_Rev_1/00_Documentation/H4_MainController_Rev_1_3DModel_TOP.png?raw=true)
#### Arduino Leonardo Power Supply Problem
To correctly connect the Arduino to the RPI while powering the board with 12V, isolate the RAW/5V Signal from VCC_IN by a quirurgic cut as shown in the image:
![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/02_Elements/H4_MainController_Rev_1/00_Documentation/H4_MainController_Rev_1_3DModel_TOP.png?raw=true)
### Bill of Materials BOM
A detailled BOM can be found in the Element files of the repository.

***

## H3_MIDIController_Rev_3_PZBoard
### General Description
The H3_MIDIController_Rev_3_PZBoard is a pheripheric board of the H3_MIDIController_Rev_3. It covers the following functions:
* Connection of up to 08x _H3_PZPad_Rev_1, Rev_2 (Through **_J_PZ[00:07]_**).
* Connection of up to 08x _H3_POTPad_Rev_1, Rev_2 (Through **_J_POT[00:07]_**).
* Connection of up to 01x _H3_MIDIController_Rev_3_MainBoard_ (Through **_J_PZBoard_**).

To summarize with, the _H3_MIDIController_Rev_3_PZBoard_ is an auxiliary board for the _H3_MIDIController_Rev_3_MainBoard_ used to distirbute connection both in an electrical and physical way.

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_MIDIController_Rev_3_PZBoard/00_Documentation/H3_MIDIController_Rev_3_PZBoard_2DRender.png?raw=true)

### Change Log
The main changes of this version of this element compared to the previous versions are:
* _H3_MIDIController_Rev_3_PZBoard_ is designed and prepared to be manufactured at factory (It contains serigraphy and vias under component footprints).

### Detected Problems or Improvements
The detected problems and improvements detected for this element are:
* _C_PZ[00:07]_ do not seem necessary, a further study on the piezoelectric use of PZPad should be conducted.

### Bill of Materials BOM
A detailled BOM can be found in the Element files, this is a simplified text summary:

[HERE THE BOM]

### Symbol
This element can be identified in documentation through the following symbol:

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_MIDIController_Rev_3_PZBoard/00_Documentation/H3_MIDIController_Rev_3_PZBoard_Symbol.png?raw=true)

***

## H3_MIDISmallController_Rev_1
### General Description
The H3_MIDISmallController_Rev_1 is a independent board from the **_Henar#3_** project. It covers the following functions:

* Control of the whole controller through the _Arduino Leonardo_ Microcontroller.
* Management of the HMI Elements and MIDI Messages (forwarded to the MIDI Executer) through the _Arduino Leonardo_ Microcontroller.
* Connection of up to 08x _H3_PZPad_Rev_1, Rev_2 (Through **_J_PZ[00:07]_**).
* Connection of up to 04x _H3_POTPad_Rev_1, Rev_2 (Through **_J_POT[00:03]_**).
* Connection of up to 04x _H3_SWPad_Rev_1, Rev_2, Rev_3 (Through **_J_SW[00:03]_**).
* Connection of up to 01x _Neopixel Stripe_ (Through **_J_LED_**).
* Power supply input and power regulation of the whole MIDI Controller (Through **_J_PW_**).
* Connection of up to 01x **_MIDI Jack_** (Through **_J_MIDI_**). This feature has not yet been tested.

To summarize with, the _H3_MIDISmallController_Rev_1_ is an autonomous board from the **_Henar#3_** project whose aim is to provide with a training platform and the possiblity to design and build a reduced version of the main instrument (portable and cheaper).

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_MIDISmallController_Rev_1/00_Documentation/H3_MIDISmallController_Rev_1_2DRender.png?raw=true)

### Change Log
This is the first version of this board, therefore no _Change Log_ is avalaible.

### Detected Problems or Improvements
The detected problems and improvements detected for this element are:

### Bill of Materials BOM
A detailled BOM can be found in the Element files, this is a simplified text summary:

[HERE THE BOM]

### Symbol
This element can be identified in documentation through the following symbol:

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_MIDISmallController_Rev_1/00_Documentation/H3_MIDISmallController_Rev_1_Symbol.png?raw=true)

***

## H3_SWPad_Small_Rev_3
### General Description
The _H3_SWPad_Small_Rev_3_ is the main HMI element of the _H3_MIDIController_Rev_3_. It has the following characteristics:
* RGB LED Backlight
* Configurable Swicth size and form.
* Logic Tactile Switch
* Connection of up to 01x _H3_SWPad_Wire_ (Through **_J_MAIN_**).

The common structure of a _H3_SWPad_Small_Rev_3_ is shown in the following diagram with the mechanical parts:

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_SWPad_Small_Rev_3/00_Documentation/H3_SWPad_Small_Rev_3_Diagram_A.png?raw=true)

The electronic board of the device is named the same way as the full assembled element, because it is the common part in any configuration of the _H3_SWPad_Small_Rev_3_:

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_SWPad_Small_Rev_3/00_Documentation/H3_SWPad_Small_Rev_3_Board_2DRender.png?raw=true)

### Change Log
The main changes of this version of this element compared to the previous versions are:
* _H3_SWPad_Small_Rev_3_ is designed and prepared to be manufactured at factory (It contains serigraphy and vias under component footprints).
* The distance between the Tactile Switch (SW[00:03]) is fixed, allowing any position of the mechanical part of the switch.

### Detected Problems or Improvements
This element is considered optimal, therefore no further improvements are needed to perfom the aimed functionality.

### Bill of Materials BOM
A detailled BOM can be found in the Element files, this is a simplified text summary:

[HERE THE BOM]

### Symbol
This element can be identified in documentation through the following symbol:

#### Fully assembled:

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_SWPad_Small_Rev_3/00_Documentation/H3_SWPad_Small_Rev_3_A_Symbol.png?raw=true)

#### Electronic Board:

![](https://github.com/Autofabricantes/Henar-3/blob/master/02_Elements/H3_SWPad_Small_Rev_3/00_Documentation/H3_SWPad_Small_Rev_3_Board_Symbol.png?raw=true)

***

## NEW ELEMENT TEMPLATE
### General Description
The NEW ELEMENTis the main control board of the NEW ELEMENT. It covers the following functions:

### Change Log
The main changes of this version of this element compared to the previous versions are:

### Detected Problems or Improvements
The detected problems and improvements detected for this element are:

### Bill of Materials BOM
A detailled BOM can be found in the Element files, this is a simplified text summary:

[HERE THE BOM]

### Symbol
This element can be identified in documentation through the following symbol:

[HERE AN IMAGE OF THE SYMBOL]

***