## Arduino IDE

You need to install the following board/tool/library :

* [ESP8266](https://github.com/esp8266/Arduino) - The ESP8266 core for Arduino

* [arduino-esp8266littlefs-plugin](https://github.com/earlephilhower/arduino-esp8266littlefs-plugin) - The Arduino plugin to upload LittleFS filesystems to ESP8266
 
* [NeoPixelBus](https://github.com/Makuna/NeoPixelBus) - The Adafruit enhanced NeoPixel support library

* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) - The JSON library for Arduino

## Choose your front end

![help2](https://github.com/jbreizh/imagepainting2/assets/2498942/90b8742d-5d97-4274-b537-94194841f862)

There is two fron tend call **Simple** and **Smartphone** that can be find inside "/FrontEnd" :

* **Simple :** This is a basic front end that take less ESP8266 memory space (75ko/4Mo).

* **Smartphone :** This is a nicer front end for smartphone screen that use [Onsen Ui](https://onsen.io/) that take more ESP8266 memory space (550ko/4Mo).

To change the front end, simply copy the content of "/FrontEnd/Simple" or "/FrontEnd/Smartphone" inside "/ESP8266/imagePainting2/data".

## Flash instruction

![help1](https://github.com/jbreizh/imagepainting2/assets/2498942/685a13d7-a0cf-4b02-a2d4-7ff717e639ef)

* Tweak the code for your hardware and wifi.

* Tweak the ESP8266 to max out its possibility. For exemple, for the Wemos D1, the CPU can be set to 160Mhz and the FS to 3MB.

* Flash ImagePainting2 from the Arduino IDE.

* Upload the data by clicking to "ESP8266 LittleFS Data Upload". 