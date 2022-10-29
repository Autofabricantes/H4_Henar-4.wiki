This section covers the 2 main SW of the System:

1. H4_MainController SW for Arduino Leonardo
2. H4_PadController SW for Arduino UNO / Arduino NANO (Documente on code, I'm really very tired)

# **Content:**
[H4_MainController](https://github.com/Autofabricantes/H4_Henar-4/wiki/04_H4_MainController-SW/_edit#h4_maincontroller)

[H4_MIDIController](https://github.com/Autofabricantes/H4_Henar-4/wiki/04_H4_MainController-SW/_edit#h4_midicontroller)

[H4_LEDSignal](https://github.com/Autofabricantes/H4_Henar-4/wiki/04_H4_MainController-SW/_edit#h4_ledsignal)

[H4_PADController](https://github.com/Autofabricantes/H4_Henar-4/wiki/04_H4_MainController-SW/_edit#h4_padcontroller)

[H4_MainController Functions & Structures](https://github.com/Autofabricantes/H4_Henar-4/wiki/04_H4_MainController-SW/_edit#h4_maincontroller-functions--structures)
***
# **H4_MainController**
## H4_MIDIController
This element has the following functions:

```
/**
 * @brief Sends a MIDI Message through Serial
 * @param MIDICHANNEL
 * @param MESSAGE
 * @param PITCH
 * @param VELOCITY
 */	
void H4_MIDIController::MIDI_TX(byte MIDICHANNEL, byte MESSAGE, byte PITCH, byte VELOCITY)
```

```
/**
 * @brief Sends a OFF Note signal from INIT_NOTE to END_NOTE
 * @param CHANNEL	The Channel in which to send the Note message
 * @param INIT_NOTE
 * @param END_NOTE
 */
void H4_MIDIController::MIDIOFF_FIX(byte CHANNEL, int INIT_NOTE, int END_NOTE)
```
***
## H4_LEDSignal
This element has the following functions:

```
/**
 * @brief Sets the whole Stripe Off
 */
void H4_LEDSignal::setOff()
```

```
/**
 * @brief Sets the whole Stripe to the selected color
 * @param colorCode Color to be set
 */
void H4_LEDSignal::setAllStripe(int colorCode)
```

```
/**
 * @brief Makes a blink in the whole Stripe for a selected color por a set duration and then goes for a permanent color
 * @param colorCode Color to be set
 * @param colorBlinkCode Color to blink
 * @param blinkDuration Duration of the blink in ms
 */
void H4_LEDSignal::blinkColorAndStay(int colorBlinkCode, int colorCode, int blinkDuration)
```
***
## H4_PadController
This element has the following functions:

```
H4_PadController(int controllerId, int i2cDir);
void recieveRequestResponse(int HowMany);
int get_padEvent(int CH_ID);
void set_padConfiguration(byte primaryColor, byte secondaryColor, byte disconnectedColor, byte connectedColor, byte blinkDuration, byte fadeDuration, bool CH_On_0, bool CH_On_1, bool CH_On_2, bool CH_On_3, byte CH_Thr_0, byte CH_Thr_1, byte CH_Thr_2, byte CH_Thr_3);
void set_padInstruction(byte channelCode, byte instructionCode_0, byte instructionCode_1, byte pitchCode, byte velocityCode_0, byte velocityCode_1);
void set_padLedActivity(byte ledActivity_id, byte ledActivity_primaryCode, byte ledActivity_secondaryCode, byte ledActivity_duration);
```

Additionally, the H4_PadController.h contains all the Default values for the Pad Configuration

```
const int SIGNATURE_ADDR = 0;  // EEPROM Signature Address
// Signature Value
const int SIGNATURE = 90;      // Signature 0x5A 0x01011010 -> Very hard to be random

// Color codes definition
#define  BLACK_OFF           0
#define  WHITE_BRIGHT        1
#define  WHITE_LOW           2
#define  RED_LOW             3
#define  RED_HIGH            4
#define  GREEN_LOW           5
#define  GREEN_HIGH          6
#define  BLUE_LOW            7
#define  BLUE_HIGH           8
#define  ORANGE_LOW          9
#define  ORANGE_HIGH         10
#define  PURPLE_LOW          11
#define  PURPLE_HIGH         12
#define  CYAN_LOW            13
#define  CYAN_HIGH           14
#define  YELLOW_LOW          15
#define  YELLOW_HIGH         16
#define  TURQOUISE_LOW       17
#define  TURQOUISE_HIGH      18
#define  ZIEL_LOW            19
#define  ZIEL_HIGH           20

const int INIT_ADDR = 1;  // EEPROM Init Address
// Default values for all the configuration parameters
const uint8_t DEFAULT_i2cDIR_Stored = 8;  // DEFAULT
const int DEFAULT_offColor = BLACK_OFF;      // BLACK_OFF
const int DEFAULT_primaryColor = TURQOUISE_HIGH;      // TURQOUISE_HIGH
const int DEFAULT_secondaryColor = WHITE_LOW;     // WHITE_LOW
const int DEFAULT_disconnectedColor = 4;  // RED_BRIGHT
const int DEFAULT_connectedColor = 8;     // BLUE_HIGH
const int DEFAULT_blinkDuration = 30;    // MS
const int DEFAULT_fadeDuration = 30;     // MS
const bool DEFAULT_CH_On_0 = 1;           // ON
const bool DEFAULT_CH_On_1 = 0;           // OFF
const bool DEFAULT_CH_On_2 = 0;           // OFF
const bool DEFAULT_CH_On_3 = 0;           // OFF
const int DEFAULT_CH_Thr_0 = 80;          // AVERAGE
const int DEFAULT_CH_Thr_1 = 80;          // AVERAGE
const int DEFAULT_CH_Thr_2 = 80;          // AVERAGE
const int DEFAULT_CH_Thr_3 = 80;          // AVERAGE

const bool CH_OFF           = 0;           // ON
const bool CH_ON            = 1;           // OFF
const byte CH_THR            = 40;          // AVERAGE
const int DISCONNECTEDCOLOR = RED_HIGH;
const int CONNECTEDCOLOR    = BLUE_HIGH;
const int OFFCOLOR          = BLACK_OFF; 
const int BLINKDURATION     = 30;     // MS
const int FADEDURATION      = 30;     // MS

// Pad Control values
const int NO_EVENT = 2;
const int EVENT_TO_ON = 1;
const int EVENT_TO_OFF = 0;

// I2C Values
const int SET_I2CDIR            = 1;
const int SET_COLOR             = 2;
const int GET_COLOR             = 3;
const int SET_CH                = 4;
const int GET_CH                = 5;
const int GET_PAD               = 6;
const int SET_DEFAULT           = 7;
const int SET_DEFAULT_NOI2CDIR  = 8;
const int SET_LEDACTIVITY       = 9;
const int SET_RESET             = 10;

// LED Activity IDs
const int LED_ID_ALLSTRIPE      = 0;
const int LED_ID_SETOFF         = 1;
const int LED_ID_BLINKCOLOR     = 2;
const int LED_ID_FADEFROMNUCLEO = 3;
const int LED_ID_FADEANDOFFCOLOR_FROMNUCLEO = 4;

// I2C Messages
const int getChMSSG[1] = {GET_PAD}; 
```
***
### H4_MainController Functions & Structures
#### Structures
The system configuration is mainly defined by the following global variables that represent all the possible options:

```
int octaveCorrector[6]              = {0, 1, 0, 0, 0, 1};
byte currentInstrument              = INSTRUMENT_MIN;   // Channel is also the Instrument
byte currentScale                   = SCALE_MIN;   // Channel is also the Instrument
int currentOctave                   = OCTAVE_MIN;   // Starting at value NOTE_C5 60
byte currentMode                    = MODE_MIN;
byte currentProNatural              = NATURAL;
byte currentVoiceDescription  = ON;
```

The H4_MainController is built mainly upon the data structures that contain the different H4_PadController Objects, each of the defined though
- Use: Defined by the PadController Array they are in.
- ID: Simple ID identification, secuential.
- I2C Direction: I2C Direction of the especific PadController

```
// Pad I2C Direction definition
H4_PadController PadNotes[qPadNotes] = {H4_PadController(0,14),
                                 H4_PadController(1,37),
                                 H4_PadController(2,29),
                                 H4_PadController(3,27),
                                 H4_PadController(4,36),
                                 H4_PadController(5,26),
                                 H4_PadController(6,43),
                                 H4_PadController(7,25),
                                 H4_PadController(8,24),
                                 H4_PadController(9,35),
                                 H4_PadController(10,23),
                                 H4_PadController(11,32),
                                 H4_PadController(12,22),
                                 H4_PadController(13,31),
                                 H4_PadController(14,21),
                                 H4_PadController(15,20),
                                 H4_PadController(16,34),
                                 H4_PadController(17,42)};
H4_PadController PadOctaver     = H4_PadController(0,10);
H4_PadController PadInstrument  = H4_PadController(0,39);
H4_PadController PadScaler      = H4_PadController(0,41);
H4_PadController PadMode        = H4_PadController(0,40);
H4_PadController PadProNatural  = H4_PadController(0,18);
H4_PadController PadVoiceDescription = H4_PadController(0,12);
H4_MIDIController MIDI          = H4_MIDIController();
```

To physically change a H4_Pad from one of the elements, simply change the I2C Address in the constructor:

![](https://github.com/Autofabricantes/H4_Henar-4/blob/master/01_Documentation/01_OtherImages/H4_ProgrammingGuide_02.png?raw=true)

#### Functions
The H4_MainController contaisn the following functions:

```
/**
 * @brief Groups all the H4_PadController initializations
 * @param proNatural current proNatural Mode
 */
void padInitialization(int proNatural)
```

```
/**
 * @brief Function to recieve the incoming I2C Message and store it into a input buffer (inMssg)
 * @param HowMany Unused
 */
void recieveRequestResponse(int HowMany)
```

```
/**
 * @brief I2C Command to H4_PadController to change the default I2C Direction (0x08) and store a new one in its EEPROM. It is mainly used during early configuration.
 * @param newDir  New I2C Direction
 */
void setNewI2cDirFromDefault(int newDir)
```

```
/**
 * @brief I2C Command to H4_PADController to change the I2C Direction and store a new one in its EEPROM. It is mainly used during early configuration.
 * @param oldDir  Old I2C Direction
 * @param newDir  New I2C Direction
 */
void change_i2cDir(int oldDir, int newDir)
```

```
/**
 * @brief Makes an I2C Polling of all the Note_PAD in PadNotes. If a ON/OFF Step is detected, launches the according MIDI Message
 */
void read_allPads()
```

```
/**
 * @brief Sets all the PadNotes to the according configuration regarding scale, instrument, and ProNatural mode
 */
void set_allPadNote(int scaleId, int instrumentId, boolean proNaturalMode)
```

```
/**
 * @brief Sets the PadInstrument according to the current instrumentId
 * @param instrumentId  current instrument ID
 */
void set_PadInstrument(int instrumentId)
```

```
/**
 * @brief Sets the PadMode according to the current PadMode (global) and proNatural Mode
 * @param proNatural  current proNatural Mode
 */
void set_PadMode(int proNatural)
```

```
/**
 * @brief Sets the PadScaler according to the current PadScale (global) and proNatural Mode
 * @param proNatural  current proNatural Mode
 */
void set_PadScaler(int proNatural)
```

```
/**
 * @brief Sets the PadOctaver according to the current PadOctaver (global) and proNatural Mode
 * @param proNatural  current proNatural Mode
 */
void set_PadOctaver()
```

```
/**
 * @brief Sets the PadVoiceDescription according to the current activeVoiceDescription Mode
 * @param activeVoiceDescription  current activeVoiceDescription Mode
 */
void set_PadVoiceDescription(bool activeVoiceDescription)
```

```
/**
 * @brief Sets the PadProNatural according to the current PadProNatural Mode
 * @param proNatural  current proNatural Mode
 */
void set_PadProNatural(int proNatural)
```

```
/**
 * @brief Makes a color swipe of all the PadNotes from beginning to end
 */
void swipeColor_allPads()
```

```
/**
 * @brief Makes a color swipe of a single Pad according to its stored parameters
 */
void individualSwipeColor_SinglePad(H4_PadController *padToPerform)
```

```
/**
 * @brief Makes a color swipe of all the PadNotes from beginning to end
 */
void individualSwipeColor_allPads()
```

```
/*
 * @brief Makes a read of the PadOctaver and performs actions if needed.
 */
void read_octaverPad()
```

```
/*
 * @brief Makes a read of the PadInstrument and performs actions if needed. Circular.
 */
void read_instrumentPad()
```

```
/*
 * @brief Makes a read of the PadScaler and performs actions if needed. Non Circular
 */
void read_scalerPad()
```

```
/*
 * @brief Makes a read of the PadMode and performs actions if needed. Non Circular
 */
void read_modePad()
```

```
/*
 * @brief Makes a read of the PadProNatural and performs actions if needed.
 */
void read_proNaturalPad()
```

```
/*
 * @brief Makes a read of the PadVoiceDescription and performs actions if needed.
 */
void read_voiceDescriptionPad()
```

```
/*
 * @brief Launches a succesion of MIDI voice command detailling the current situation of the system
 */
void voiceSituationReport()
```

```
/*
 * @brief Launches a MIDI voice command if currentVoiceDescription is ON
 */
void sendVoiceCommand(byte MIDICHANNEL, byte MESSAGE, byte PITCH, byte VELOCITY)
```

