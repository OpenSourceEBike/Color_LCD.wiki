Installation of the ST-LINK software
Before connecting the ST-LINK to your machine (Windows or Linux), [download the driver here](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html). Scroll down to the bottom of the page to the "GET SOFTWARE" section and download "STSW-LINK009".

After installing the ST-LINK driver, we need OpenOCD. OpenOCD is a great free tool that we will use to talk to the BLE with the ST-LINK. [Download the binaries here](http://gnutoolchains.com/arm-eabi/openocd/).

We will use version 20190715, extract the files to a folder.

Of course, you need our firmware.  Download the latest version from [here](https://github.com/OpenSource-EBike-firmware/SW102_LCD_Bluetooth/releases).  You will only need the sw102-full-0.19.xxx.hex file for now.  For any later updates you'll just use our bluetooth bootloader and update the software via your Android or iOS phone.


