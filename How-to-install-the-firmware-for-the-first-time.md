## Install the ST-LINK software
Before connecting the ST-LINK to your machine (Windows or Linux), [download the driver here](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html). Scroll down to the bottom of the page to the "GET SOFTWARE" section and download "STSW-LINK009".

## Install the OpenOCD software
After installing the ST-LINK driver, we need OpenOCD. OpenOCD is a great free tool that we will use to talk to the BLE with the ST-LINK. [Download the binaries here](http://gnutoolchains.com/arm-eabi/openocd/).

We will use version 20190715, extract the files to a folder.

## Install sw102-full-xxx.hex
Of course, you need our firmware.  Download the latest version from [here](https://github.com/OpenSource-EBike-firmware/SW102_LCD_Bluetooth/releases).  You will only need the sw102-full-0.19.xxx.hex file for now.  For any later updates you'll just use our bluetooth bootloader and update the software via your Android or iOS phone.

## Test your electrical connection to the SW102
It's time to connect your ST-LINK, your SW102 and your machine! Your SW102 will turn on and it will take Windows a minute to install the drivers.

Open a terminal and navigate to the openocd/bin/ folder (tip: open the folder from the explorer and in the path bar type "cmd", a command prompt opens located on the folder directly). Run the following command to start OpenOCD and connect the ST-LINK:

```
openocd -f ..\share\openocd\scripts\interface\stlink.cfg -f ..\share\openocd\scripts\target\nrf51.cfg
```

You should then see something like this:

``` 
Open On-Chip Debugger 0.9.0 (2019-02-10)
[...]
Info: STLINK V2J17S4 (API V2) VID:PID 0483:3748
Info: Target voltage: 3.237541
Info: nrf51.cpu: hardware has 4 breakpoints, 2 watchpoints
```

If it instead says:

> Error: open failed

That means your ST-LINK is not found via USB

If it says:

> Error: init mode failed (unable to connect to the target)

That means there is something wrong with the four wires from the ST-LINK to the SW-102.

After confirming OpenOCD can see your board, press ctrl-C to exit.

