Most Arduino boards.

## Confirmed
* Arduino Due
* Arduino Uno
* Arduino Mega

* STM32 Using https://www.stm32duino.com/
* STM32 Using Sparkfun BSP - As of 0.3.7
Note: STM32 Requires `#define DCSBIOS_FOR_STM32` before #include <DCSBios.h>

## DCSBIOS_DEFAULT_SERIAL only
* Arduino Teensy++2.0
* ESP32 (Requires #define DCSBIOS_DISABLE_SERVO)
  * ESP32 WIFI by `#define DCSBIOS_ESP32_WIFI` (see https://github.com/DCS-Skunkworks/dcs-bios-arduino-library/pull/83)
* Probably lots more…

## Not Supported


