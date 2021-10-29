The application uses the Windows programming interface (WinAPI) to interact with serial devices labelled `COM` 0 through 9 in Microsoft Windows®. N2D22 uses [esptool.py](https://github.com/espressif/esptool) as the backend utility for interacting with [Espressif](https://www.espressif.com) devices (esp8266 and esp32). If you're installing the [esp8266_deauther](https://github.com/spacehuhntech/esp8266_deauther) package, please refer to their respective compatibility guide [here](https://github.com/SpacehuhnTech/esp8266_deauther/wiki/Supported-Devices).
***
### Driver Guide
Depending on your device and model you may need to install a specific driver if Windows cannot automatically install it for you. The table below is aimed to help you identify which of the 3 common UART (Universal Asynchronous Receiver/Transmitter) chips your device is likely to have and their corresponding Virtual COM port (VCOM/VCP) drivers. If in doubt, you can install all 3, the correct driver will take control when accessed by N2D22.
|CP210x UART|CH340(G) UART|FTDI UART|
|---|---|---|
|![CP210x](https://raw.githubusercontent.com/pseudo8086/n2d/master/github/cp210x.png)|![CH340G](https://raw.githubusercontent.com/pseudo8086/n2d/master/github/ch340g.png)|![FTDI](https://raw.githubusercontent.com/pseudo8086/n2d/master/github/ftdi.png)   |
|SILABSER (Silicon Labs)|CH34SER (WCH-IC)|FTDI (FTDIChip)|
|[Direct Download (for Windows)](https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip)|[Direct Download (for Windows)](https://sparks.gogo.co.nz/assets/_site_/downloads/CH34x_Install_Windows_v3_4.zip)|[Direct Download (for Windows)](https://ftdichip.com/wp-content/uploads/2021/08/CDM212364_Setup.zip)|

