## Arduino IDE

**WARNING :** I still use the old Arduino 1 IDE as there is no littlefs plugin for the Arduino 2 IDE at the moment.

You need to install the following board/tool/library :

* [ESP8266](https://github.com/esp8266/Arduino) - The ESP8266 core for Arduino

* [arduino-esp8266littlefs-plugin](https://github.com/earlephilhower/arduino-esp8266littlefs-plugin) - The Arduino plugin to upload LittleFS filesystems to ESP8266
 
* [NeoPixelBus](https://github.com/Makuna/NeoPixelBus) - The Adafruit enhanced NeoPixel support library

* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) - The JSON library for Arduino


## Flash instruction

[[/images/FlashInstruction/FlashInstruction01.png|FlashInstruction01]]

* Tweak the code for your hardware and wifi.

* Tweak the ESP8266 to max out its possibility. For exemple, for the Wemos D1, the CPU can be set to 160Mhz and the FS to 3MB.

* Flash ImagePainting3 from the Arduino IDE.

* Upload the data by clicking to "ESP8266 LittleFS Data Upload". 
