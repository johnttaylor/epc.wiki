The following tools are required for developing software for the GM6000.  In general the default install options are selected used - unless otherwise called out.

**NOTE:** See this [page](https://github.com/johnttaylor/epc/wiki/Tools) for the canonical version of each tool being installed.

## Python
1. Click [here](https://www.microsoft.com/en-us/p/python-311/9nrwmjp3717k) and then select the `Get in Store App` button the right to install Python using the Microsoft Store.  
   * Install version 3.11

## Git
Click [here](https://github.com/johnttaylor/epc/wiki/Developer---GIT-Install) for install instructions

## Jenkins
Click [here](https://github.com/johnttaylor/epc/wiki/All-Thinks-Jenkins) for install instructions

## Doxygen
1. Download Doxygen from [here](https://www.doxygen.nl/download.html) 
2. Run the installer and accept the default install options
3. Add the Doxygen executable (e.g. `C:\Program Files\doxygen\bin\doxygen.exe`) to the Windows command path.

**Note:** How Doxygen is used requires the additional tools to be installed
  * Graphviz - for drawing directed graphs
  * Microsoft Help Compiler - for compiling all of the HTML pages into a single `.chm` Windows help file.

## Graphviz
1. Download Graphviz from [here](https://graphviz.org/download/) 
2. Run the installer and accept the default install options

## Microsoft Help Compiler
1. Download the installer from [here](https://www.helpandmanual.com/downloads_mscomp.html) 
2. Run the installer and accept the default options
   * You will see a message that you "already have a newer version of HTML Help". **Ignore this message.** This message refers to the run-time components for displaying HTML Help on Windows, and on current computers the existing runtimes are always newer than those in the HTML Help Workshop package.

## Visual Studio.
1. Download the Visual Studio Installer from [here](https://visualstudio.microsoft.com/downloads/) and then launch the installer.

1. At minimum, the following options should be selected:
   * .NET desktop development
     
     ![image](https://github.com/johnttaylor/epc/assets/10332392/f138f3a5-80d8-4c72-a99b-86324094eb1c)

   * Desktop developmment with C++

     ![image](https://github.com/johnttaylor/epc/assets/10332392/eb93afb4-8d7f-48ec-9d65-99336c16e610)

## MinGW-w64 Compiler (aka GCC for Windows)
Click [here](https://github.com/johnttaylor/epc/wiki/Developer---MinGW-Install) for install instructions


[STM32 Cube IDE](https://www.st.com/en/development-tools/stm32cubeide.html) 
[STM32 Cube MX](https://www.st.com/en/development-tools/stm32cubemx.html) 
[JLink](https://www.segger.com/downloads/jlink/)
[Ozone debugger](https://www.segger.com/downloads/jlink/#Ozone) 
[SystemView](https://www.segger.com/downloads/systemview/) 
[Cadifra UML Editor](https://www.cadifra.com/) 
[SinelaboreRT UML State Diagrams](https://www.sinelabore.de/doku.php/start) 
