## Arduino IDE

You need to install the following board/tool/library :

* [ESP8266](https://github.com/esp8266/Arduino) - The ESP8266 core for Arduino

* [arduino-esp8266littlefs-plugin](https://github.com/earlephilhower/arduino-esp8266littlefs-plugin) - The Arduino plugin to upload LittleFS filesystems to ESP8266
 
* [NeoPixelBus](https://github.com/Makuna/NeoPixelBus) - The Adafruit enhanced NeoPixel support library

* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) - The JSON library for Arduino

## Choose your frontend

There is two frontend call **Simple** and **Smartphone** that can be find inside "/FrontEnd" :

* **Simple :** This is a basic frontend that take less memory space on the ESP8266 (60ko/4Mo).

* **Smartphone :** This is a nicer frontend for smartphone screen that use [Onsen Ui](https://onsen.io/) but it take more memory space on the ESP8266 (500ko/4Mo).

To change the frontend, simply copy the content of "/FrontEnd/Simple" or "/FrontEnd/Smartphone" inside "/ESP8266/imagePainting2/data" and upload the data by clicking to "ESP8266 LittleFS Data Upload". 

## Flash instruction

![help1](https://github.com/jbreizh/imagepainting2/assets/2498942/685a13d7-a0cf-4b02-a2d4-7ff717e639ef)

* Tweak the code for your hardware and wifi.

* Tweak the ESP8266 to max out its possibility. For exemple, for the Wemos D1, the CPU can be set to 160Mhz and the FS to 3MB.

* Flash ImagePainting2 from the Arduino IDE.

* Upload the data by clicking to "ESP8266 LittleFS Data Upload". 