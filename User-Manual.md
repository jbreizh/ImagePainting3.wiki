## Actions screen

![actions](https://github.com/jbreizh/imagepainting2/assets/2498942/ccce08ab-8c21-491a-872e-453c2d9c1a14)

* **File :** Select a Bitmap on the ESP8266 flash memory.

* **Actions :**
  * **Download :** Download selected file to your smartphone.
  * **Delete :** Delete selected file from ESP8266. "welcome.bmp" can't be erase as system files.

* **Options :**
  * **Start :** Select the beginning of your animation
  * **Stop :** Select the end of your animation
  * **Duration :** Show the estimated duration of the animation. If you change the duration, it will change the delay to fit your need.

* **Actions :**
  * **Light :** Set the LED Strip to **Color** to use it as a flashlight or for special effect. Stop your runnig animation.
  * **Burn :** Set the LED Strip to the first line of the Bitmap for special effect. Stop your animation.
  * **Play :** Play or pause your running animation
  * **Stop :** Turn off your LED Strip. Stop your running animation.

## Settings screen

![settings](https://github.com/jbreizh/imagepainting2/assets/2498942/70ec76de-319c-4442-aa0e-a37509a79aeb)

* **Delay :** Time between two frames in ms.
* **Brightness :** Brightness of the LED Strip. Value possible 0 (black) to 255 (full).

* **Countdown :** Time in ms before launching the animation. This value is use by this checkbox :
  * **Countdown ?** [x] The animation is start after **Countdown** ms.

* **Repeat :** Number of times the Bitmap is animate. This value is use by this three checkboxes :
  * **Invert ?** [x] The animation start with the end of the Bitmap
  * **Repeat ?** [x] Activate the repetition according to **Repeat**
  * **Bounce ?** [x] Activate the bounce (normal-invert-normal...etc) repetition according to **Repeat**

![help1](https://github.com/jbreizh/imagepainting2/assets/2498942/1e234318-8d18-45ab-a916-dd05e7d9e091)

* **Pause :** Number of line between two pause during the animation. This value is use by this two checkboxes :
  * **Pause?** [x] The animation is pause each **Pause** line(s)
  * **Cut?** [x] The animation is cut each **Pause** line(s)

![help2](https://github.com/jbreizh/imagepainting2/assets/2498942/48fb12ed-bfad-4305-a97a-603ee46b06a7)

* **Color :** Color use by **Light** and **Endcolor ?**. This value is use by this two checkboxes :
  * **Endoff ?** [x] Turn off the LED Strip when the animation is pause/stop or end. Usefull when the Bitmap doesn't end with a black line.
  * **Endcolor?** [x] Set the LED Strip to **Color** when the animation is pause/stop or end. Usefull for special effect.

* **Actions :**
  * **Save :** Save current settings to the ESP8266. This allow you to Restore your settings after a shutdown.
  * **Restore :** Restore current settings from the ESP8266.

## Upload screen

![upload](https://github.com/jbreizh/imagepainting2/assets/2498942/68e34657-a98b-4445-a984-21305a60d070)

* **File :** Select a file on your smartphone. Preview is for image only.

* **Options :**
  * **Gamma :** Apply Gamma to the Bitmap which will appear darker on the smartphone than on the LED strip.
  * **Bottom to top ?** [x] Change animation side from "Left to Right" to "Bottom to Top". Usefull for vertical Bitmap.
  * **Pixels :** Change the number of pixels. The Bitmap is put in the center of the LED strip.
  * **Line Cut :** Cut horizontal black line of the specify width in the Bitmap.

* **Actions :**
  * **Upload Original :** Upload directly selected file to the ESP8266.
  * **Upload Convert :** Convert and Upload selected image file to the ESP8266. 
  * **Download Convert :** Convert and Download selected image file to your smartphone.

## System screen

![system](https://github.com/jbreizh/imagepainting2/assets/2498942/4ca7e285-74c9-427f-88fe-bb88293bddb1)

* **Led :** Number of led attach to the ESP8266.
* **filesystem :** Memory use on the ESP8266.