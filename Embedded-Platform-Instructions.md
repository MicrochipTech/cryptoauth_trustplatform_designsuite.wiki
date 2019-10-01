## MPLAB Installation
MPLAB is required to run the C examples on the Trust Platform Hardware. Refer to the below link for the user guide for installing the IDE. It is recommended to use the [Latest version](https://microchipdeveloper.com/mplabx:installation) of the MPLAB IDE.

 - XC32 compiler installation
    - Steps for installing the XC32 are available in Microchip Developer Help [link](https://microchipdeveloper.com/xc32:installation)

 - ARM GNU toolchain installation
    - Download the ARM compiler from [here](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers), you will see download links for your operating system under ARM GNU Toolchain for 32-bit Devices section. After the download you should have a .zip file. Extract the .zip file. You can move this folder if you want to.
   - Now open MPLAB, then go to **Tools->Options**
   ![](images/arm_gnu_options.png)
   - In Options window, go to **Embedded->Build Tools**, Click on Add…
   ![](images/arm_gnu_embedded.png)
   - Clicking on **Add** button will now open ‘Add New Toolchain’ window. Click on **Browse** and navigate to the extracted folder, then click ok.
   ![](images/arm_gnu_add_toolchain.png)

## Atmel Studio Installation
Atmel Studio can be used to run Usecase examples on the Trust Platform Hardware. Refer [UserGuide](https://www.microchip.com/webdoc/GUID-ECD8A826-B1DA-44FC-BE0B-5A53418A47BD/index.html?GUID-8F63ECC8-08B9-4CCD-85EF-88D30AC06499) for installing the IDE.

It is recommended to use the latest version of the Atmel Studio.
