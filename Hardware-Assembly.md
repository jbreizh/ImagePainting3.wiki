## Hardware Assembly

The following hardware assembly are 100% working for me, but could be improve by adding a capacitor to filter the power and a level schifter to convert the 3.3v logic to 5v for the LEDs. The best option will be this shield [Hex Wemos D1 Mini Wi-Fi LED Controller](https://www.evilgeniuslabs.org/hex-wemos-d1-mini-wifi-led-controller) from Evil Genius. All the drawing i give are for the Wemos D1 mini and clone, if you use an other ESP8266 board read carefully her spec.

### Hardware Prerequisites

![hardware](https://user-images.githubusercontent.com/2498942/68552594-e7a07400-0418-11ea-9d8a-11a54ea146d7.jpg)

* **USB Battery bank :** I use sony CP-V3A for 60 LEDS. Take care of the output amps and use regular USB.

* **ESP8266 Board :** I use Wemos D1 mini clone, but i should work on other ESP8266 base board like NodeMCU.

* **LED Strip :** I use APA102. It could work on others LEDS like WS2812, but APA102 are better and faster.

* **Push Button (optional) :** Any Push button should be good.

### LED Strip connection

I have test with success Dotstars (aka APA102) and Neopixels (aka WS2812B). I have selected the fastest METHOD for this two type of LED, but you can find more options at the [NeoPixelBus](https://github.com/Makuna/NeoPixelBus/wiki/NeoPixelBus-object#neo-methods) dedicated page. If you have a problem with color try to select the rigth FEATURE : Brg, Grb, Rgb... are the order of the Red, Green and Blue componement inside each LED which can vary. So FEATURE and METHOD are define by this two macro at the beginning of the sketch :

```
#define FEATURE DotStarBgrFeature // Neopixels : NeoGrbFeature / Dotstars : DotStarBgrFeature
#define METHOD DotStarSpiMethod // Neopixels :Neo800KbpsMethod / Dotstars : DotStarSpiMethod
```

![help6](https://user-images.githubusercontent.com/2498942/69486316-7c0fcb00-0e4a-11ea-962f-718bfbf4173d.png)

* **Neopixels :** FEATURE : Neo###Feature and METHOD : Neo800KbpsMethod. You must use RDX0/GPIO3 PIN (label RX on Wemos D1 mini) as specify [here](https://github.com/Makuna/NeoPixelBus/wiki/ESP8266-NeoMethods#neoesp8266dma800kbpsmethod).


![help5](https://user-images.githubusercontent.com/2498942/69486235-0c99db80-0e4a-11ea-9101-3f5566b0bd12.png)

* **Dotstars :** FEATURE : DotStar###Feature and METHOD : DotStarSpiMethod. You must use the hardware SPI pin from your board (DATA = MOSI and CLOCK = SCLK). For the Wemos D1 mini MOSI is D7 and SCLK is D5.

### Push button connection

```
#define BUTTON      // Decomment this to use BUTTON
```

The 2 push buttons are optionals. ImagePainting2 always work from the webpage and you still need your smartphone to upload Bitmap or tweak parameters. However, it's more convenient to launch your animation with a button than clicking on a touch screen.

By default, ImagePainting2 handle the 2 push buttons (BTNA and BTNB) like this :

* **BTNA :** "short click" --> Play/Pause and "long click" --> Burn

* **BTNB :** "short click" --> Stop and "long click" --> Light

This section of the code define the push button :

```
// BUTTON --------------
long DEBOUNCETIME = 50; //Debouncing Time in Milliseconds
long HOLDTIME = 500; // Hold Time in Milliseconds
const int BTNA_PIN = D3; //PIN for the button A
const int BTNB_PIN = D4; //PIN for the button B
long BTNATIMER = 0;
long BTNBTIMER = 0;
boolean ISBTNA = false;
boolean ISBTNB = false;
boolean ISBTNAHOLD = false;
boolean ISBTNBHOLD = false;
// end BUTTON-----------
```

* **Change the PIN :** I use D3 and D4 on purpose for my Wemos D1. This is internal Pull-Up Pin, so check the specification of your board before changing those PIN.

* **HOLDTIME :** HOLDTIME can be tweak to have a shorter/longer "long click".

* **DEBOUNCETIME :** DEBOUNCETIME can be tweak to have a good button response without false detection.

### USB battery bank connection

![help4](https://user-images.githubusercontent.com/2498942/69486213-b036bc00-0e49-11ea-9d6a-fb457f67a59a.png)

Take care of the polarity to avoid drama. Each LED need around 50mA full brightness, so 3A max for 60 LEDs and 7.2A max for 144 LEDS !!! So USB battery bank are enough and simple for 60 LEDs, but not for 144 LED. In any case, check the output amps of your battery bank and ajust the brightness wisely.