### Flashing via browser

First, download the [Google Chrome browser](https://www.google.com/chrome/). 

Plug in your Wi-Fi Nugget, and then navigate to the following website in Chrome:
[https://adafruit.github.io/Adafruit_WebSerial_ESPTool/](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/)

Set the baud rate to 115200 from the drop-down menu, and then select "Connect" and select the connected Nugget.

If you don't see your Nugget listed, check your USB cable to make sure it supports data. If you're on Windows, you may need to install the [CH340 serial driver](https://docs.wemos.cc/en/latest/ch340_driver.html) to communicate with the Nugget. 

![Select the nugget](https://i.imgur.com/DJBVnBA.png)

Next, click "Erase" to clear the flash memory on your Nugget. You should see the following output:

`Uploading stub...`
`Running stub...`
`Stub is now running...`
`Erasing flash memory. Please wait...`
`Finished. Took 8838ms to erase.`

![Press erase to flash the nugget](https://i.imgur.com/QsFPsaq.png)

Next, click "Choose a file" and select the .BIN file you want to upload. You can download .BIN files from the [Wi-Fi Nugget repository](https://github.com/skickar/WiFiNugget). 

Set the flash offset to **0x000** and then click "Program" 

![Set the flash offset and then hit program](https://i.imgur.com/zwEiEJL.png)

When your board is done flashing, you should see the following output:

`Writing data with filesize: 837264`
`Erase size 837264, blocks 52, block size 16384, offset 0x0000, encrypted no`
`Took 82863ms to write 837264 bytes`
`To run the new firmware, please reset your device.`

Unplug your Wi-Fi Nugget and then plug it back in. The new firmware should be loaded and ready to use!





### Flashing via command line

Flashing via command line requires more steps but is faster and more reliable. To do so, make sure Python3 is installed on your computer and you know how to find the location of a serial device (see below).

After plugging in the ESP8266 Wi-Fi Nugget, you should be able to locate it on Windows, MacOS, and Linux by searching for a new device connected to your computer's USB serial port.

On MacOS in terminal: ls /dev/cu*
On Linux in terminal: ls /dev/ttyUSB*
On Windows, open the device manager and look for the serial port the device is attached to

To flash new sketches to the Wi-Fi Nugget, you'll need to use Esptool, a Python-based command line tool documented here: https://github.com/espressif/esptool

Once installed, you can use Esptool to flash compiled binaries for projects like the Wi-Fi Deauther, Micropython, and the Deauth Detector.

You can flash the Wi-Fi Nugget by running: 

`**esptool.py -p <PORT> -b 115200 write_flash 0 <BIN_FILE>**`

Be sure to replace <PORT> with the serial port the Nugget is connected to, and <BIN_FILE> with the path of the binary file you're flashing to the Nugget.
