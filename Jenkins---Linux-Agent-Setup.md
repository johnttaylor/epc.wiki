The code base supports compiling the platform independent code for a Linux target.  There are two options:
1. Setup an Linux PC/VM as a Jenkins build agent
1. Install WSL on the Windows build machine.  
   * This is the preferred option because is simplifies the Jenkins build jobs - **HOWEVER** there is a [bug](https://github.com/microsoft/WSL/issues/9231) in WSL that prevents it from being called from a Windows Service (and the build machine is Windows 11 and the suggested work-around do not work  :( ).