In addition to the [common developer tools](https://github.com/johnttaylor/epc/wiki/Installing-Developer-Tools:-Common), the following tools need to be installed on the **development machine**. 

* [STM32 Cube IDE](#stm32-cube-ide)
* [STM32 Cube MX](#stm32-cube-mx)
* [Outcast](#outcast)
* [Segger J-Link Tools](#segger-j-link-tools)
* [Segger Ozone Debugger](#segger-ozone-debugger)
* [Segger SystemView](#segger-systemview)
* [Cadifra UML Editor](#cadifra-uml-editor)
* [SinelaboreRT UML State Diagrams](#sinelaborert-uml-state-diagrams)
* [Putty](#putty)
* [Tera Term](#tera-term)

**NOTE:** Refer to the [canonical tool version page](https://github.com/johnttaylor/epc/wiki/Tools) for the required version of each tool being installed.

## STM32 Cube IDE
The IDE is only needed if you plan on programming and debugging the Nucleo-F413ZH development board using the ST tools.  Note: The recommendation is to **Segger tools** (J-Link & Ozone) instead of the ST tools.

1. Download the installer from [here](https://www.st.com/en/development-tools/stm32cubeide.html) and run the installer
1. Accept the default install options.

## STM32 Cube MX
This GUI application is used for the low-level MCU configuration, i.e. it is needed when creating and updating the BSPs for the target hardware

1. Download the installer from [here](https://www.st.com/en/development-tools/stm32cubemx.html) and run the installer
1. Accept the default install options.

## Outcast
[Outcast](https://github.com/johnttaylor/Outcast) is used to manage incorporating third-party repositories into a single repository
1. Pre-requisites:
   * python 3.8.5 or higher 
   * git client
1. Clone the Outcast GitHub repo to the PC.  The clone can be located anywhere on your hard drive
   * `c:\tools> git clone https://github.com/johnttaylor/Outcast.git`
1. Add the Outcast bin directory to the command path
   * `c:\tools> set PATH=%PATH%;\tools\Outcast\bin`

## Segger J-Link tools
Segger's tools for programming ARM7 Cortex-M microcontrollers.  **Note:** The on-board ST-LINK chip on the Nucleo-F413ZH can be reprogrammed to be compatible with the Segger tools.

**Note:** If you plan on using the ST tools for programming and debugging - you skip install all of the Segger tools

1. Download the J-Link tool suite from [here](https://www.segger.com/downloads/jlink/) and run the installer
1. Accept the default install options.
1. Download the 'ST-LINK Re-flash Utility` application from [here](https://www.segger.com/products/debug-probes/j-link/models/other-j-links/st-link-on-board/)
1. Follow the instruction on the Segger web site to re-flash the ST-LINK chip on your Nucleo-F413ZH development board for use with the Segger tools.

## Segger Ozone Debugger
1. Download Ozone from [here](https://www.segger.com/downloads/jlink/#Ozone) 
1. Accept the default install options.

## Segger SystemView
SystemView is a real-time recording and visualization tool for embedded systems that reveals the true runtime behavior of an application.  Or said another way, it is handy-dandy tool for evaluating and troubleshooting CPU usage and performance.

1. Download SystemView from [here](https://www.segger.com/downloads/systemview/) 
1. Accept the default install options.

## Cadifra UML Editor
The Cadifra tool is used for drawing State Machine diagrams that are then converted to source code using the SinelaboreRT application.  
* Cadifra is *not* a free tool - a license is required.  The Cadifra tool is **only** required when creating and edit State Machine diagrams that subsequently use the SinelaboreRT application for code generation.

1. Download SystemView from [here][(https://www.cadifra.com/) 
1. Accept the default install options.
1. Place the purchased license file in the same directory as the `Cadrifa.exe` executable.

## SinelaboreRT UML State Diagrams
The SinelaboreRT application auto-generates code for State Machines that where drawn using UML notation.  SinelaboreRT supports numerous tools for drawing the diagrams - for our usage we use the Cadifra tool.
* SinelaboreRT is *not* a free tool - a license is required.  The SinelaboreRT tool is **only** required when auto-generating source code from State Machine diagrams.

1. SinelaboreRT is JAVA application and requires the Java runtime environment version 11 or higher. 
   * If JAVA is not already installed (or an older version is installed) - download and install JAVA from [here](https://jdk.java.net).
1. Download SinelaboreRT from [here](https://www.sinelabore.de/doku.php/start).
1. Follow the instruction on the web page for installing SinelaboreRT.  There are two options for installing under Windows.
1. Place the purchased license file in the same directory as the `codegen.jar` JAR file.

## Putty
1. Download the latest [64-bit Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) installer.
1. Run the installer.
1. Select all the defaults.

## Tera Term
1. Download the latest version of [Tera Term](https://github.com/TeraTermProject/teraterm/releases/tag/v5.0) from the Assets section at the bottom of the main github repo page.
1. Run the installer.
1. Select all the defaults.
