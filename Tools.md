The following tools are required/used to when developing the software for the GM6000.  See the [Developer Environment](https://github.com/johnttaylor/epc/wiki/Development-Environment) page for install instructions.

| Tool  | Source/Vendor| Version |Notes |
| ----- | ------ | ------ | ------ |
| [python](https://www.python.org/downloads/) | [Python.org](https://www.python.org/) | 3.11.4| |
| [git](https://git-scm.com/downloads) | [Software Freedom Conservancy](https://en.wikipedia.org/wiki/Software_Freedom_Conservancy)| 2.41.0 | |
| [Jenkins](https://www.jenkins.io/) | [Kohsuke Kawaguchi, Et al](https://www.jenkins.io/project/board/) | 2.401.1 | |
| [doxygen](https://www.doxygen.nl/download.html) | [Dimitri van Heesch](mailto:doxygen@gmail.com)| 1.9.7 | |
| [graphviz](https://graphviz.org/download/) | [Stephen North, Et al](https://graphviz.org/credits/)| 8.0.5 | |
| [Microsoft Help Compiler](https://www.helpandmanual.com/downloads_mscomp.html) | Microsoft | 1.3 | |
| [Cadifra UML Editor](https://www.cadifra.com/) | [Adrian & Frank Buehlmann](https://www.cadifra.com/contact/) | 1.3.4 | Requires a paid license |
| [SinelaboreRT UML State Diagrams](https://www.sinelabore.de/doku.php/start) | [Peter Mueller](https://www.sinelabore.de/doku.php/wiki/terms_of_use) | 6.0.2 | Requires a paid license |
| gcc-arm | [GNU](https://www.gnu.org/)| 10.3-2021.10 | No install required, i.e. contained within the source code repository |
| [Visual Studio, Community edition](https://visualstudio.microsoft.com/downloads/)| Microsoft| 17.3.6 | |
| [MinGW-w64](https://jmeubank.github.io/tdm-gcc/download/) | [GNU](https://www.gnu.org/)| 10.3.0-2 | |
| [STM32 Cube IDE](https://www.st.com/en/development-tools/stm32cubeide.html) |[ST Microelectronics](https://www.st.com/content/st_com/en.html) | 1.12.0 | |
| [STM32 Cube MX](https://www.st.com/en/development-tools/stm32cubemx.html) | [ST Microelectronics](https://www.st.com/content/st_com/en.html)| 6.8.0| |
| [JLink](https://www.segger.com/downloads/jlink/) | [Segger](https://www.segger.com/) | v7.86h |
| [Ozone debugger](https://www.segger.com/downloads/jlink/#Ozone) | [Segger](https://www.segger.com/) | v3.20c| |
| [SystemView](https://www.segger.com/downloads/systemview/) | [Segger](https://www.segger.com/) | v3.50a | |
| [Outcast](https://github.com/johnttaylor/Outcast) | [J. Taylor](https://github.com/johnttaylor) | v2.1.0 | |
| [Catch2](https://github.com/catchorg/Catch2/tree/v2.x) | | 2.13.7 | No install required, i.e. contained within the source code repository |
| [gcovr](https://gcovr.com/en/stable/installation.html) | | 6.0 | |
| [pexpect](https://pexpect.readthedocs.io/en/stable/install.html) | | 4.8.0 | |
| [nqbp2](https://github.com/johnttaylor/nqbp2) | [J. Taylor](https://github.com/johnttaylor) | v0.1.5 | No install required, i.e. contained within the source code repository |
| [ninja](https://ninja-build.org/) | [Evan Martin](https://neugierig.org/) | 1.11.1 | No install should be required, i.e. contained within the source code repository |
| [ratt](https://github.com/johnttaylor/ratt) | [J. Taylor](https://github.com/johnttaylor) | v2.0.0 | No install required, i.e. contained within the source code repository |
| [cloc](https://github.com/AlDanial/cloc) | [Al Danial](https://github.com/AlDanial) | v1.96 |  |
https://github.com/AlDanial/cloc
| [7-Zip](https://www.7-zip.org/download.html) for Windows | [7-Zip.org](https://www.7-zip.org/) | v23.01 | |
| [wsl](https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-1---enable-the-windows-subsystem-for-linux) | Microsoft | wsl2 or wsl1 | If the build machine is a VM and the VM platform does not supported nested virtualization you will need to install wsl1 |