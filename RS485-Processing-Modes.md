# Alternative RS485 Processing Mode
RS485 slaves can drop incoming export data if your sketch runs too slow. It can happen when drawing to a slow display, but also in cases where it should work a lot faster, such as writing to a Nextion display (UART2, 250000 baud). Additionally, if you map 48LEDs on an Arduino Mega, even with [direct register writes](https://github.com/maciekish/warthogathome/blob/master/Arduino/23_Caution_Panel/23_Caution_Panel.ino), it triggers the same issue.

If you experience any issues like the examples below, try the alternative RS485 processing mode by adding `#define DCSBIOS_DEFER_RS485_PROCESSING` before `#include "DcsBios.h"`

### Examples of the data dropping
<details>
  <summary>Expand</summary>

https://github.com/user-attachments/assets/94937fb0-1a20-446a-8c0b-1b3cc8392211

https://github.com/user-attachments/assets/80086d38-1e93-4172-8ffc-a7dfdafdccf5

</details>

More details can be found in the original PR https://github.com/DCS-Skunkworks/dcs-bios-arduino-library/pull/52