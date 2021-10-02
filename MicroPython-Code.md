To get started with MicroPython, load the MicroPython binary onto your Wi-Fi Nugget using esptool (see flashing instructions).

Install [Mu Editor](https://codewith.mu). Download and install the library for the SH1106 screen from here: https://github.com/robert-hh/SH1106

In Mu editor, move the sh1106.py file to the Wi-Fi Nugget. 

Next, download the MicroOLEDPixelTest.py from https://github.com/skickar/WiFiNugget and rename it main.py. Next, save the file. 

Now, transfer main.py to the Wi-Fi Nugget using Mu, and reboot. The test sketch should run!

Current MicroPython Code for the Wi-Fi Nugget:

* MicroOLEDPixelTest.py - Micropython test of SH1106 screen & built in neopixel (requires SH1106 library installed - https://github.com/robert-hh/SH1106) - https://github.com/skickar/WiFiNugget/blob/main/MicroOLEDPixelTest.py
