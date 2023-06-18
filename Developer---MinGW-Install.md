## MinGW-w64 Compiler (aka GCC for Windows)
Note: The TDM build of the MinGW compiler is used because the their build supports building both 32-bit and 64-bit applications using a single toolchain

1. Download the MinGW installer from [here](https://jmeubank.github.io/tdm-gcc/download/) and run the installer.

1. Select `Create`
   ![image](https://github.com/johnttaylor/epc/assets/10332392/336edadc-d6e2-40be-9dcb-a395b7c38a3a)

1. Select `MinGW-W64/TDM64 (32-bit and 64-bit)`
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/c6e6e194-9b29-4d51-92b0-f005ed523b9e)

1. Set the install directory
   * **NOTE** The build scripts expect the compiler to be at `c:\TDM-GCC-64`.  If you install the compiler to a different location, you will need to create symbolic link to the install directory (Windoze does support [symbolic links](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mklink))

   ![image](https://github.com/johnttaylor/epc/assets/10332392/3b295d6b-c0bb-46d7-8c86-ace0210b9eaf)

1. Select the `TDM-GCC Recommended, C/C++` option and click `Install`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/c27c89a3-12b3-4482-921a-4671a32c4432)

