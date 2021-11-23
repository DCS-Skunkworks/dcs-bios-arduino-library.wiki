## Class Name 
SwitchMultiPosT

## Description
Common N position switch.

![](https://github.com/talbotmcinnis/dcs-bios-arduino-library/blob/master/documentation/images/SwitchMultiPos-DCS.png)
![](https://github.com/talbotmcinnis/dcs-bios-arduino-library/blob/master/documentation/images/SwitchMultiPos-Physical.png)

## Standard Template Name
SwitchMultiPos

## Constructor
`SwitchMultiPosT(const char* msg, const byte* pins, char numberOfPins, bool reverse = false)`
* msg - The message to send to DCS when the switch position is changed.
* pins - An array of pin numbers representing the pin connected to each position in the DCS switch.
* reverse - Set to TRUE if the inactive positions are pulled down to ground and the active position is HIGH.

## Template

`template <unsigned long pollIntervalMs = POLL_EVERY_TIME>`
* pollIntervalMs - Time in milliseconds between times this control should be sampled.  Increase for less time sensitive controls to lower the CPU load required for this control.

### Example 1
`const byte tacanModePins[5] = {8, 9, 10, 11, 12};`

`DcsBios::SwitchMultiPos tacanMode("TACAN_MODE", tacanModePins, 5);;  // A 5 position rotary switch


### Example 2
`typedef DcsBios::SwitchMultiPosT<200> LowPrioritySwitchMultiPos; // A custom switch that will use less cpu on each loop`

`const byte aapPagePins[4] = {1, 2, 3, 4};`

`LowPrioritySwitchMultiPos("AAP_PAGE", aapPagePins, 5);`