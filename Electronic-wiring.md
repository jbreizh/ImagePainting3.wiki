## Introduction

![wemosD1](https://github.com/jbreizh/imagepainting2/assets/2498942/b381618d-2e9f-49a7-a13b-a27542d11f57)

* All the drawing/information are for the Wemos D1 mini and clone, if you use an other ESP8266 board read carefully its spec.

* The following assembly are 100% working for me, but take note that LED strip need 5V logic and ESP8266 provide 3.3V logic. So you may need a level schifter to convert the 3.3v logic to 5v logic.

## Supplies

![hardware](https://user-images.githubusercontent.com/2498942/68552594-e7a07400-0418-11ea-9d8a-11a54ea146d7.jpg)

* **USB Battery bank :** I use sony CP-V3A for 119 LEDS. Take care of the output amps.

* **ESP8266 Board :** I use Wemos D1 mini clone, but it should work on other ESP8266 board.

* **LED Strip :** I use APA102 (Dotstars) but it also work with WS2812 (Neopixels).

* **Capacitor (optional) :** I use a capacitor 16V 100uF from arduino starter kit, but other "big" capacitor should be good.

* **Push Button (optional) :** I use two push button from arduino starter kit, but any push button should be good.

## Wiring

### WS2812(Neopixels)

![help6](https://github.com/jbreizh/imagepainting2/assets/2498942/a2ed1ca7-012d-44b5-bde1-299c55649747)

* **LED Strip :** You must use GPIO3 PIN as specify [here](https://github.com/Makuna/NeoPixelBus/wiki/ESP8266-NeoMethods#neoesp8266dma800kbpsmethod)(label RX on Wemos D1 mini).

* **Push Button :** You must use GPIO0 and GPIO2 internal Pull-Up PIN (label D3 and D4 on Wemos D1 mini).

* **Capacitor :** Its goal is to filter the power. Take care of the polarity to avoid drama.

### APA102 (Dotstars)

![help5](https://github.com/jbreizh/imagepainting2/assets/2498942/16a1b05c-293e-483c-9605-0149d23bc5c7)

* **LED Strip :** You must use the hardware SPI pin from your board (DATA = MOSI and CLOCK = SCLK). For the Wemos D1 mini MOSI is D7 and SCLK is D5.

* **Push Button :** You must use GPIO0 and GPIO2 internal Pull-Up PIN (label D3 and D4 on Wemos D1 mini).

* **Capacitor :** Its goal is to filter the power. Take care of the polarity to avoid drama.

## USB plug

![help4](https://github.com/jbreizh/imagepainting2/assets/2498942/e6e390c3-ab58-4e18-b6b0-9ea38d1ecbb6)

* Take care of the polarity to avoid drama.

* Each LED need around 50mA full brightness, so 3A max for 60 LEDs and 7.2A max for 144 LEDS !

## Examples for APA102 and Wemos D1 mini

* **ESP8266 board :**

![help7](https://github.com/jbreizh/imagepainting2/assets/2498942/7d19f3d7-2997-4f83-a00f-31140ee73c26)

![help8](https://github.com/jbreizh/imagepainting2/assets/2498942/627c7ee6-5947-41cf-978c-95f79ce37025)

* **Button board :**

![help9](https://github.com/jbreizh/imagepainting2/assets/2498942/7db456f6-80e9-446e-93a0-c7682d5683ad)
