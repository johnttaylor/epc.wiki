## MinGW-w64 Compiler (aka GCC for Windows)
**Note**: The TDM build of the MinGW compiler is used because the build supports building both 32-bit and 64-bit applications using a single toolchain.

1.  Download and run the latest [MinGW tdm64 installer](https://jmeubank.github.io/tdm-gcc/download/).
1.  Select **Yes** to allow the installer to make changes to your machine.
1.  Select **Create**. 

    ![image](https://github.com/johnttaylor/epc/assets/10332392/336edadc-d6e2-40be-9dcb-a395b7c38a3a)

1.  Select **MinGW-W64/TDM64 (32-bit and 64-bit)** and select **Next**.

    ![image](https://github.com/johnttaylor/epc/assets/10332392/c6e6e194-9b29-4d51-92b0-f005ed523b9e)

1.  Leave the default installation directory and select **Next**. \

    Note that the build scripts expect the compiler to be at `c:\TDM-GCC-64`.  If you install the compiler to a different location, you will need to create a symbolic link to the install directory (See [Windows support for symbolic links](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mklink) for additional information.)

    ![image](https://github.com/johnttaylor/epc/assets/10332392/3b295d6b-c0bb-46d7-8c86-ace0210b9eaf)

1. In the *Select the type of install* drop-down menu, choose the **TDM-GCC Recommended, C/C++** option and select **Install**.

    ![image](https://github.com/johnttaylor/epc/assets/10332392/c27c89a3-12b3-4482-921a-4671a32c4432)

1. Select **Next** and then select **Finish**.
1. In a command prompt window enter `gcc-v` to verify the compiler installed correctly.