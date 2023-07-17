## Introduction

The following assembly are 100% working for me, but could be improve by adding a capacitor to filter the power and a level schifter to convert the 3.3v logic to 5v for the LEDs.

![wemosD1](https://github.com/jbreizh/imagepainting2/assets/2498942/b381618d-2e9f-49a7-a13b-a27542d11f57)

All the drawing/information are for the Wemos D1 mini and clone, if you use an other ESP8266 board read carefully its spec.

## Supplies

![hardware](https://user-images.githubusercontent.com/2498942/68552594-e7a07400-0418-11ea-9d8a-11a54ea146d7.jpg)

* **USB Battery bank :** I use sony CP-V3A for 119 LEDS. Take care of the output amps and use regular USB.

* **ESP8266 Board :** I use Wemos D1 mini clone, but it should work on other ESP8266 board.

* **LED Strip :** I use APA102 (Dotstars) but it also work with WS2812 (Neopixels).

* **Push Button (optional) :** I use push button from arduino starter kit, but any push button should be good.

## Wiring

### WS2812(Neopixels)

![help6](https://github.com/jbreizh/imagepainting2/assets/2498942/1aa6b137-1185-404d-8f85-e662ab6b1607)

* **LED Strip :** You must use GPIO3 PIN as specify [here](https://github.com/Makuna/NeoPixelBus/wiki/ESP8266-NeoMethods#neoesp8266dma800kbpsmethod)(label RX on Wemos D1 mini).

* **Push Button :** You must use GPIO0 and GPIO2 internal Pull-Up PIN (label D3 and D4 on Wemos D1 mini).

### APA102 (Dotstars)

![help5](https://github.com/jbreizh/imagepainting2/assets/2498942/93eb70e1-864a-4fa1-8a69-c538de8c8732)

* **LED Strip :** You must use the hardware SPI pin from your board (DATA = MOSI and CLOCK = SCLK). For the Wemos D1 mini MOSI is D7 and SCLK is D5.

* **Push Button :** You must use GPIO0 and GPIO2 internal Pull-Up PIN (label D3 and D4 on Wemos D1 mini).

## USB plug

![help4](https://github.com/jbreizh/imagepainting2/assets/2498942/43aec3fe-0abb-4169-9c70-96156f9ad114)

* Take care of the polarity to avoid drama.

* Each LED need around 50mA full brightness, so 3A max for 60 LEDs and 7.2A max for 144 LEDS !

## Examples for APA102 and Wemos D1 mini

* **Front :**

![help7](https://github.com/jbreizh/imagepainting2/assets/2498942/34187778-65a2-4fae-929d-930e747e8898)

* **Back :**

![help8](https://github.com/jbreizh/imagepainting2/assets/2498942/7f7b91f8-858e-4c70-9553-46976f937714)

