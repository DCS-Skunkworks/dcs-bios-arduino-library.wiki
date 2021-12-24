## Class Name 
RotaryEncoderT

## Description
A rotating control (incremental quadrature encoder) where the turning action generates a signal CW (Clockwise) or CCW (Counter clockwise).  Note that although the rotating knob is similar, this is not to be confused with a rotating potentiometers (absolute positioning) or a multi-position switch.  Common examples of rotary encoders are HSI Course knobs, altimeter pressure settings and tacan digit selectors.

![](https://github.com/DCSFlightpanels/dcs-bios-arduino-library/blob/master/documentation/images/RotaryEncoder-DCS.png)
![](https://github.com/DCSFlightpanels/dcs-bios-arduino-library/blob/master/documentation/images/RotaryEncoder-Physical.png)

## Standard Template Name
RotaryEncoder

## Constructor
`RotaryEncoderT(const char* msg, const char* decArg, const char* incArg, char pinA, char pinB)`
* msg - The message to send to DCS when the encoder is turned.
* decArg - The argument to send to DCS when the encoder is decremented (turned CCW).
* incArg - The argument to send to DCS when the encoder is increments (turned CW).
* pinA - The pin connected to rotary quadrature signal pin A.
* pinB - The pin connected to rotary quadrature signal pin B.

## Template

`template <unsigned long pollIntervalMs = POLL_EVERY_TIME, StepsPerDetent stepsPerDetent = ONE_STEP_PER_DETENT>`
* pollIntervalMs - Time in milliseconds between times this control should be sampled.  Increase for less time sensitive controls to lower the CPU load required for this control.
* stepsPerDetent - Number of steps signaled by your encoded per physical position detent.  Match this to your hardware to avoid experiencing multiple "turns" in DCS when your rotary is turned.  Constants ONE_STEP_PER_DETENT, TWO_STEPS_PER_DETENT, FOUR_STEPS_PER_DETENT and EIGHT_STEPS_PER_DETENT are defined.

### Example 1
`DcsBios::RotaryEncoder hsiCrsKnob("HSI_CRS_KNOB", "-3200", "+3200", 1, 2);`


### Example 2
`typedef DcsBios::RotaryEncoderT<POLL_EVERY_TIME, FOUR_STEPS_PER_DETENT> FourStepRotaryEncoder; // A custom rotary encoder with four quadrature steps per physical detent.

`FourStepRotaryEncoder tacan1("TACAN_1", "DEC", "INC", 0, 1);`