After plugging in the Wi-Fi Nugget, you should be able to locate it on Windows, MacOS, and Linux by searching for a new device connected to your computer's USB serial port.

To flash new sketches to the Wi-Fi Nugget, you'll need to use Esptool, a Python-based command line tool documented here: https://github.com/espressif/esptool

Once installed, you can use Esptool to flash compiled binaries for projects like the Wi-Fi Deauther, Micropython, and the Deauth Detector.

You can flash the Wi-Fi Nugget by running: 

`**esptool.py -p <PORT> -b 115200 write_flash 0 <BIN_FILE>**`

Be sure to replace <PORT> with the serial port the Nugget is connected to, and <BIN_FILE> with the path of the binary file you're flashing to the Nugget.
