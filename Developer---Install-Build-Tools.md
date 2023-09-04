The following tools are required for developing software for the GM6000.  All of these tools should be installed on the **build server** and the developers' PC

**NOTE:** See this [page](https://github.com/johnttaylor/epc/wiki/Tools) for the canonical version of each tool being installed.

## Python
1. Download python from [here](https://www.python.org/downloads/)
2. Run the Installer
   * Install version 3.11
   * Note: After you installed python: If when you start python from a terminal window and it launches the browser to Microsoft Store web page see this [link](https://stackoverflow.com/questions/58754860/cmd-opens-windows-store-when-i-type-python) on how to correct the application association.

   1. Select `Customize installation` and select `Add python.exe to PATH`

      ![image](https://github.com/johnttaylor/epc/assets/10332392/0ec36dc2-11b8-4b72-b3e7-3741d8ccdd00)

   1. Select all check boxes
      
      ![image](https://github.com/johnttaylor/epc/assets/10332392/2a9f5a0f-6c45-4802-9931-d07ad56a64b5)

   1. Accept the default and select `Install Python 3.11 for all users`

      ![image](https://github.com/johnttaylor/epc/assets/10332392/adcb95a8-9be0-458a-bbf6-9c38b672888c)





## Git
Click [here](https://github.com/johnttaylor/epc/wiki/Developer---GIT-Install) for install instructions

## Jenkins
Click [here](https://github.com/johnttaylor/epc/wiki/All-Thinks-Jenkins) for install instructions.

**NOTE:** Jenkins is **not** required for the local developer environment.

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
3. Verify that the help compiler was added to the command path, i.e. the path should contain `C:\Program Files (x86)\HTML Help Workshop`

## gcovr
1. Python library for generating code coverage metrics.  To install run from the terminal window
   * `pip install gcovr`

## pexepect
1. Python library that is needed by the `ratt` test tool.  To install run from the terminal window
   * `pip install pexpect `

## Cloc
`Cloc` is used to provide Lines-of-Source-code metrics for the builds.
* **NOTE**: The cloc executable is **not** signed.  You have the option of not install it (and not use the SLOCCount Jenkins plug-in) or you will need to make an exception/exclusion for in with Windows Defender and/or anti-virus software.
1. Download the executable from [here](https://github.com/AlDanial/cloc/releases/tag/v1.96)
   * The executable can be located anywhere, **however** you need to remember where you located the file - you will need to enter full path information when running the SLOCCount pluggin in Jenkins.


**NOTE:** Cloc is **not** required for the local developer environment.

## 7-Zip
7 Zip is used to package up build artifacts into ZIP files. 
1. Download the installer from [here](https://www.7-zip.org/download.html)
2. Run the installer and accept the default options.
3. Add the 7-Zip directory (e.g. `C:\Program Files\7-Zip`) to the Windows command path 


**NOTE:** 7-Zip is **not** required for the local developer environment.

## MinGW-w64 Compiler (aka GCC for Windows)
Click [here](https://github.com/johnttaylor/epc/wiki/Developer---MinGW-Install) for install instructions

## Visual Studio.
1. Download the Visual Studio Installer from [here](https://visualstudio.microsoft.com/downloads/) and then launch the installer.

1. At minimum, the following options should be selected:
   * .NET desktop development
     
     ![image](https://github.com/johnttaylor/epc/assets/10332392/f138f3a5-80d8-4c72-a99b-86324094eb1c)

   * Desktop developmment with C++

     ![image](https://github.com/johnttaylor/epc/assets/10332392/eb93afb4-8d7f-48ec-9d65-99336c16e610)

