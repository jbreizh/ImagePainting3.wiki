## Action screen

[[/images/FrontendManual/action.png|ACTION]]

* **OPTIONS :**
  * **Playlist ?** [x] ImagePainting will render the playlist
  * **Trigger ?** [x] After rendering an element of the playlist, you need to hit Play/Pause to render the next element.

* **Light :** Set the LED Strip to **Color** to use it as a flashlight or for special effect. Stop your running animation. If Playlist? is true if will take the parameter of its first element, else it would take the current parameter from the Parameter screen.
* **Burn :** Set the LED Strip to the first column of the Bitmap for special effect. Stop your running animation. If Playlist? is true if will take the parameter of its first element, else it would take the current parameter from the Parameter screen
* **Play/Pause :** Play or pause your running animation. If Playlist? is true if will render it, else it would render the current parameter from the Parameter screen
* **Stop :** Turn off your LED Strip and Stop your running animation in any case.

## Playlist screen

[[/images/FrontendManual/playlist.png|PLAYLIST]]

* **PLAYLIST :** Select a saved playlist on the ESP8266 flash memory.
  * **Restore :** Restore the saved playlist from the ESP8266 flash memory.
  * **Delete :** Delete the saved playlist on the ESP8266 flash memory.

* **PARAMETER LIST :** The parameter with render duration in the current playlist. Give the render duration of the playlist.

* **BOTTOM MENU :**
  * **Save :** Save playlist on the ESP8266 flash memory.
  * **Default :** Blank the playlist.
  * **Fill :** Quick link to parameter screen to add a new element in the playlist. 
 
## Parameter screen

[[/images/FrontendManual/parameter.png|PARAMETER]]

* **PARAMETER :** Select a saved parameter on the ESP8266 flash memory.
  * **Restore :** Restore the saved parameter from the ESP8266 flash memory.
  * **Delete :** Delete the saved parameter on the ESP8266 flash memory.

* **BITMAP :** Select a Bitmap on the ESP8266 flash memory. Give the render duration of the parameter.
  * **Warning :** In reality the Bitmap is turn +90° and render from top to bottom.
  * **Start :** Select the beginning of your animation
  * **Stop :** Select the end of your animation

* **BASIC :**
  * **Delay :** Time between two frames in ms.
  * **Brightness :** Brightness of the LED Strip. Value possible 0 (black) to 255 (full).
  * **Color :** Color use by **Wait ?** ; **Vertical Cut Color ?** ; **Horizontal Cut Color ?** ; **Endcolor ?** and the **Light** button.
  * **Invert ?** [x] The animation start with the end of the Bitmap

* **END :**
  * **Endoff ?** [x] Turn off the LED Strip when the animation is wait, pause/stop or end. Useful when the Bitmap doesn't end with a black line.
  * **Endcolor ?** [x] Set the LED Strip to **Color** when the animation is wait, pause/stop or end. Useful for special effect.

* **CUT :**
  * **Warning :** Horizontal cut always render above Vertical cut.
  * **Vertical Cut :** Number of column between two vertical cut during the animation.
  * **Vertical Cut Off ?** [x] The animation is vertical cut to blank each **Vertical Cut** column(s)
  * **Vertical Cut Color ?** [x] The animation is vertical cut to color each **Vertical Cut** column(s)
  * **Horizontal Cut :** Number of line between two horizontal cut during the animation.
  * **Horizontal Cut Off ?** [x] The animation is horizontal cut to blank each **Horizontal Cut** line(s)
  * **Horizontal Cut Color ?** [x] The animation is horizontal cut to color each **Horizontal Cut** line(s)
  * **Alternate ?** [x] Alternate horizontal cut according to vertical cut (mosaic effect) 

* **REPEAT :**
  * **Repeat :** Number of times the animation is render.
  * **Repeat ?** [x] Activate the repetition according to **Repeat**
  * **Bounce ?** [x] Activate the bounce (normal-invert-normal...etc) repetition according to **Repeat**
  * **Wait :** Wait in pixels(frame) between repeat.
  * **Wait ?** [x] The repeat is done after **Wait** px.
 
* **BOTTOM MENU :**
  * **Save :** Save current parameters on the ESP8266 flash memory.
  * **Default :** Blank the parameter.
  * **Add :** Add current parameter to the Playlist and link to playlist screen.

## Convert screen

[[/images/FrontendManual/convert.png|CONVERT]]

* **FILE :** Select a file on your smartphone. Preview is for image only.
  * **Warning :** This is normal that the default angle is +90°. ImagePainting will render it from top to bottom.

* **OPTIONS :**
  * **Gamma :** Apply Gamma to the Bitmap which will appear darker on the smartphone than on the LED strip.
  * **Orientation :** Change the orientation of the Bitmap. Useful for vertical Bitmap.
  * **Pixels :** Change the number of pixels. The Bitmap is put in the center of the LED strip.

* **BOTTOM MENU :**
  * **Upload :** Convert and Upload selected image file to the ESP8266 flash memory. 
  * **Download :** Convert and Download selected image file to your smartphone.

## Generate screen

[[/images/FrontendManual/generate.png|GENERATE]]

* **EFFECT :** Select an effect to generate.
  * **Warning :** This is normal that the default angle is +90°. ImagePainting will render it from top to bottom.

* **OPTIONS :**
  * **Gamma :** Apply Gamma to the Bitmap which will appear darker on the smartphone than on the LED strip.
  * **Orientation :** Change the orientation of the Bitmap. Useful for vertical Bitmap.
  * **Pixels :** Change the number of pixels. The Bitmap is put in the center of the LED strip.

* **BOTTOM MENU :**
  * **Upload :** Convert and Upload selected effect to the ESP8266 flash memory. 
  * **Download :** Convert and Download selected effect to your smartphone.
  * **Refresh :** Refresh the effect.
  
## System screen

[[/images/FrontendManual/system.png|SYSTEM]]

* **ESP8266 UPLOAD :** Select a file on your smartphone.
  * **Upload :** Upload the selected file to the ESP8266 flash memory.
  
* **ESP8266 PIXELS :**
  * **Pixels :** Number of pixels attach on the ESP8266. 
  
* **ESP8266 FILELIST :** Select a file on the ESP8266 flash memory.
  * **Size :** Size in byte of the selected file on the ESP8266 flash memory.
  * **Download :** Download the selected file to your smartphone.
  * **Delete :** Delete the selected file from the ESP8266 flash memory..

* **ESP8266 FILESYSTEM :** Memory use on the ESP8266 flash memory.
