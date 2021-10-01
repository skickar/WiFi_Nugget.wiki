Welcome to the WiFiNugget wiki!

The Wi-Fi Nugget is a Wi-Fi hacking toolkit designed to be soldered by beginners and easily flashed with different useful projects.

![](https://cdn.shopify.com/s/files/1/2779/8142/products/brightnug_1024x1024.png?v=1633047837)

If you're assembling a Wi-Fi Nugget for the first time, be sure to pay careful attention to the steps documented on the silkscreen and [the assembly guide](https://github.com/skickar/WiFiNugget/wiki/Assembly-Quickstart)!

Once your Wi-Fi Nugget is assembled, make sure you have a micro USB cable that supports data. If you're using Windows, you may need to install a driver to see the Wi-Fi Nugget appear on your serial port when it's plugged in.

After plugging in the Wi-Fi Nugget, you should be able to locate it on Windows, MacOS, and Linux by searching for a new device connected to your computer's USB serial port.

To flash new sketches to the Wi-Fi Nugget, you'll need to use Esptool, a Python-based command line tool documented here: https://github.com/espressif/esptool

Once installed, you can use Esptool to flash compiled binaries for projects like the Wi-Fi Deauther, Micropython, and the Deauth Detector.

You can flash the Wi-Fi Nugget by running: 

`**esptool.py -p <PORT> -b 115200 write_flash 0 <BIN_FILE>**`

Be sure to replace <PORT> with the serial port the Nugget is connected to, and <BIN_FILE> with the path of the binary file you're flashing to the Nugget.

