## Folders:
* firmware_touchpad
  * 2D project for QT8 w/ low power enabled
  * 2D low power project not supported in START, can’t easily change oscillator speeds
* firmware_buttons_dv
  * 10 button project for use with data visualizer to debug cap touch sensors and comp caps
  * Supported by START so can easily change between oscillator speeds to compare current in sleep

## Measuring Power
* Set power measurement jumpers on SAML10 XPRO
  * MCU = enabled
  * I/O = disabled
* Verify peripherals are disabled to lower power usage on firmware_touchpad project
  * `#define ENABLE_LED 0u`
  * `#define KRONOCOMM_UART 0u`
  * `#define KRONOCOMM_ENABLE 0u`
  * `#define KRONO_GESTURE_ENABLE 0u`
