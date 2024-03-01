The following tools are required for developing software for the GM6000, and they should be installed on both the development machine and the build server.

* [Python](#installing-python)
* [Git](https://github.com/johnttaylor/epc/wiki/Developer-GIT-Install)
* [GNU Tools for Windows](#installing-gnu-tools)
* [Doxygen](#installing-doxygen)
* [Graphviz](#installing-graphviz)
* [Microsoft Help Compiler](#installing-the-microsoft-help-compiler)
* [gcovr](#installing-gcovr)
* [pexpect](#installing-pexepect)
* [MinGW-w64 Compiler (aka GCC for Windows)](#installing-mingw-w64-compiler-aka-gcc-for-windows)
* [Visual Studio](#installing-visual-studio)
* [7-Zip](#installing-7-zip)

**Note**: Refer to the [canonical tool version page](https://github.com/johnttaylor/epc/wiki/Tools) for the required version of each tool being installed.

# Installing Python
1. Download [Python 3.11](https://www.python.org/downloads/).
1. Run the **python-3.11.•-amd64.exe** install program.
1. Select **Add python.exe to PATH**.
1. Select **Customize installation**.
![image](https://github.com/johnttaylor/epc/assets/10332392/0ec36dc2-11b8-4b72-b3e7-3741d8ccdd00)

1. On the Optional Features page, select all available options and then select **Next**.
![image](https://github.com/johnttaylor/epc/assets/10332392/2a9f5a0f-6c45-4802-9931-d07ad56a64b5)

1. On the Advanced Options page, select **Install Python 3.11 for all users**.

    This selects the first five advanced options. Downloading debugging symbols and binaries is optional.

1. Leave the default installation location.
1. Select **Install**.
![image](https://github.com/johnttaylor/epc/assets/10332392/adcb95a8-9be0-458a-bbf6-9c38b672888c)

1. Select **Close**.
1. Verify the installation by opening Command Prompt and entering `python --version`.

**Note**: In some cases, the installation program may not set the application association correctly, and Windows will open the Microsoft store when you try to run Python from a command prompt. Refer to this [link](https://stackoverflow.com/questions/58754860/cmd-opens-windows-store-when-i-type-python) for information on how to correct the application association.

## Installing Git
Here are the [Developer Git Install](https://github.com/johnttaylor/epc/wiki/Developer-GIT-Install) instructions.

## Installing GNU tools
For Windows host, the basic GNU tools (e.g. `ls`, `rm`, `grep`, etc.) need to be installed.  These tools are installed as part of the Windows GIT Client software. To 'enable' these tool add the GIT Client's '`usr\bin`' directory to the command path.  If you installed GIT in the default location, then add the following directory to the system environment variables Path.

  * `C:\Program Files\Git\usr\bin`

## Installing Doxygen
1. Go to the [Doxygen > Downloads](https://www.doxygen.nl/download.html) page and download the latest binary distribution for Windows. Later versions, like `doxygen-1.9.•-setup.exe` support 64-bit Windows distributions.
1. Run the installer, and select **Yes** to allow the installation program to make changes to your machine.
1. Accept the license agreement and select **Next**.
1. Accept the default install options by selecting **Next**.
1. Select **Install**.
1. Select **Next** and then select **Finish**.
1. From a command prompt enter `doxygen -v` to verify that Doxygen is installed.

If the installer did not do so, add the path to `doxygen.exe` to the system environment variables Path (e.g., "C:\Program Files\doxygen\bin\").

**Note:** You will need to install the following tools to use Doxygen:
  * Graphviz &mdash; for drawing directed graphs
  * Microsoft Help Compiler &mdash; for compiling all of the HTML pages into a single `.chm` Windows help file.

## Installing Graphviz
1. Download the latest 64-bit [Graphviz installer](https://graphviz.org/download/). 
2. Run the installer and accept the default install options

## Installing the Microsoft Help Compiler
1. Download the [Microsoft HTML Help Workshop compiler](https://www.helpandmanual.com/download/htmlhelp.exe). 
2. Run the installer and accept the default options. You will see a message that you "already have a newer version of HTML Help". Ignore this message. This message refers to the run-time components for displaying HTML Help on Windows, and on current computers, the existing runtimes will always newer than those in the HTML Help Workshop package.
1. From a command prompt enter `hhw` to verify that help compiler is installed.

If the installer did not do so, add the path to `hhw.exe` to the system environment variables Path (e.g., "C:\Program Files (x86)\HTML Help Workshop").

## Installing gcovr
`gcovr` is a Python library for generating code coverage metrics.
1. To install `gcovr` enter the following in a command prompt window:
   `pip install gcovr`

## Installing pexepect
`pexpect` is a Python library that is needed by the automated test tool `ratt`. 
1. To install `pexpect`enter the following in a command prompt window:
   `pip install pexpect`

## Installing MinGW-w64 Compiler (aka GCC for Windows)
To install the MinGW-w64 compiler, follow the [Installing the MinGW Compiler](https://github.com/johnttaylor/epc/wiki/Developer---MinGW-Install) instructions.

## Installing Visual Studio.
1. Download and run the latest [Visual Studio Community Installer](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&passive=false&cid=2030).
1. Select **Yes** to allow the Visual Studio Installer to make changes to your machine.
1. Select **Continue**.
1. From the Workloads tab select the following:

   * .NET desktop development
     
     ![image](https://github.com/johnttaylor/epc/assets/10332392/f138f3a5-80d8-4c72-a99b-86324094eb1c)

   * Desktop developmment with C++

     ![image](https://github.com/johnttaylor/epc/assets/10332392/eb93afb4-8d7f-48ec-9d65-99336c16e610)

1. Select **Install**.
1. After the installation completes, click **OK**.
1. In a command prompt window, enter `dotnet --version` to verify the installation completed successfully.

## Installing 7-Zip
7 Zip is used to package up build artifacts into ZIP files. While it is technically not required to be installed on the developer machine, it is still a very handy tool to have available.
 
1. Download the latest [64-bit 7-Zip](https://www.7-zip.org/download.html) installer.
1. Run the installer and accept the default options.
1. Add the 7-Zip directory (e.g. `C:\Program Files\7-Zip`) to the Windows command path 
1. In a command prompt window, enter `7z -h` to verify the installation completed successfully.

<!---
If you are installing on a virtual machine, now is the time to clone this VM. Or, if the hardware of your development machine and build machine are similar enough, you might be able to image this machine and restore it to your other machine.
-->

<img align="left" width="300" height="275" src="https://github.com/johnttaylor/epc/assets/67554839/6bf23197-6b28-456c-a1f7-267ca4f50626">


