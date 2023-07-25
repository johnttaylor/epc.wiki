The table below listed all of the third-party software/packages that get compiled into the released executables for the GM6000 project.

| Item | Version | Description | Source Location | Notes |
| ---- | ------- | ----------- | --------------- | ----- |
| FreeRTOS | 10.4.3-LTS-Patch1 | [Real Time operating System](https://www.freertos.org/) | `xsrc/freertos` | The official LTS version has been locally patched to support integration with the Segger SystemView tool |
| colony.core | 4.4.1 | [CPL C++ Class Library](https://github.com/johnttaylor/colony.core)| under the `src/` tree| The `Outcast` tool is used overlay the package into the `src/` tree|
| ArduinoJson| 6.10.0| [JSON parser and formatter](https://github.com/bblanchon/ArduinoJson) that does not require dynamic memory allocation| `src/Cpl/Json/Ardunio.h` | Is included as part of the `colony.core` package.|
| STM32F4-SDK| 1.27.1 | ST Electronics [SDK](https://www.st.com/en/embedded-software/stm32cubef4.html) for the STM32F4 microcontroller family | `xsrc/stm32F4-sdk` | |
| docopt-cpp | 0.6.3 | [C++ Command Line argument parser](https://github.com/docopt/docopt.cpp) | `xsrc/docopt-cpp` | This code is only used for Windows and Linux executables.|
| BetterENUM | 0.11.3 | [Reflective compile-time enum library with clean syntax, in a single header file, and without dependencies.](https://github.com/aantron/better-enums)| `src/Cpl/Type/enum.h` | Is included as part of the `colony.core` package. |
| pimoroni-pico | 1.19.7-1 | [Graphics Libraries and supporting drivers](https://github.com/pimoroni/pimoroni-pico) | `xsrc/pimoroni` | The library has been ported to be platform independent.|