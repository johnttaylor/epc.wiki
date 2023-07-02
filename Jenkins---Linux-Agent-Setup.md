The code base supports compiling the platform independent code for a Linux target.  Our Jenkins installation (aka the master Jenkins controller) is a Windows box.  For supporting Linux builds there are two options:
1. Setup an Linux PC/VM as a Jenkins slave build agent
1. Install WSL on the Windows build machine and have the 'build all script' invoke a WSL session to perform the Linux builds.
   * This is the preferred option because is simplifies the Jenkins build jobs - **HOWEVER** there is a [bug](https://github.com/microsoft/WSL/issues/9231) in WSL that prevents it from being called from a Windows Service (and our build machine is Windows 11 and the suggested work-around do not work  :( ).

## Linux Agent
One option for a Linux based slave build agent - is to have Jenkins simply SSH into the Linux box.  This requires:
1. Linux box (or VM)
1. The GCC compiler toolchain installed on the Linux box
1. Python 3.x installed on the box **and** an alias setup for `python` so that it calls the `python3` executable
1. SSH Daemon running on the Linux box.