## Action screen

[[/images/UserManual/action.png|ACTION]]

* **Options :**
  * **Playlist?** ImagePainting3 will render the playlist
  * **Trigger?** After rendering an element of the playlist, you need to hit Play/Pause to render the next element.

* **Light :** Set the LED Strip to **Color** to use it as a flashlight or for special effect. Stop your running animation. If Playlist? is true if will take the parameter of its first element, else it would take the current parameter from the Parameter screen.
* **Burn :** Set the LED Strip to the first column of the Bitmap for special effect. Stop your running animation. If Playlist? is true if will take the parameter of its first element, else it would take the current parameter from the Parameter screen
* **Play/Pause :** Play or pause your running animation. If Playlist? is true if will render it, else it would render the current parameter from the Parameter screen
* **Stop :** Turn off your LED Strip and Stop your running animation in any case.

## Playlist screen

[[/images/UserManual/playlist.png|PLAYLIST]]

* **Playlist :** Select a saved playlist on the ESP8266 flash memory.
  * **Restore** Restore the saved playlist from the ESP8266 flash memory.
  * **Delete** Delete the saved playlist on the ESP8266 flash memory.

* **Parameter list :** The content of the playlist

* **BOTTOM MENU :**
  * **Save :** Save playlist on the ESP8266 flash memory.
  * **Default** Blank the playlist.
  * **Fill** Quick link to parameter screen to add a new element in the playlist. 
 
## Parameter screen

[[/images/UserManual/parameter.png|PARAMETER]]

* **PARAMETER :** Select a saved parameter on the ESP8266 flash memory.
  * **Restore** Restore the saved parameter from the ESP8266 flash memory.
  * **Delete** Delete the saved parameter on the ESP8266 flash memory.

* **BITMAP :** Select a Bitmap on the ESP8266 flash memory.
  * **Start :** Select the beginning of your animation
  * **Stop :** Select the end of your animation

* **BASIC :**
  * **Delay :** Time between two frames in ms.
  * **Brightness :** Brightness of the LED Strip. Value possible 0 (black) to 255 (full).
  * **Color :** Color use by **Vertical Cut Color?** ; **Horizontal Cut Color?** ; **Endcolor ?** and the **Light** button.
  * **Invert ?** [x] The animation start with the end of the Bitmap

  * **Wait :** Time in ms before launching the animation.
  * **Countdown ?** [x] The animation is start after **Countdown** ms.

  [[/images/UserManual/parameterRepeat.png|PARAMETERREPEAT]]
  
* **REPEAT :**
  * **Repeat :** Number of times the animation is render.
  * **Wait :** Pause in pixels between repeat.
  * **Repeat ?** [x] Activate the repetition according to **Repeat**
  * **Bounce ?** [x] Activate the bounce (normal-invert-normal...etc) repetition according to **Repeat**
  * **Wait ?** [x] The animation is start after **Wait** px.
  
* **END :**
  * **Endoff ?** [x] Turn off the LED Strip when the animation is pause/stop or end. Useful when the Bitmap doesn't end with a black line.
  * **Endcolor?** [x] Set the LED Strip to **Color** when the animation is pause/stop or end. Useful for special effect.

[[/images/UserManual/parameterVerticalCut.png|PARAMETER]]

* **VERTICAL CUT :**
  * **Vertical Cut :** Number of column between two vertical cut during the animation.
  * **Vertical Cut Off?** [x] The animation is vertical cut to blank each **Vertical Cut** column(s)
  * **Vertical Cut Color?** [x] The animation is vertical cut to color each **Vertical Cut** column(s)

* **HORIZONTAL CUT :**
  * **Horizontal Cut :** Number of line between two horizontal cut during the animation.
  * **Horizontal Cut Off?** [x] The animation is horizontal cut to blank each **Horizontal Cut** line(s)
  * **Horizontal Cut Color?** [x] The animation is horizontal cut to color each **Horizontal Cut** line(s)
  
* **BOTTOM MENU :**
  * **Save :** Save current parameters on the flash ESP8266.
  * **Default :** Blank the parameter.
  * **Add :** Add current parameter to the Playlist and link to playlist screen.

## Convert screen

[[/images/UserManual/convert.png|CONVERT]]

* **FILE :** Select a file on your smartphone. Preview is for image only.

* **OPTIONS :**
  * **Gamma :** Apply Gamma to the Bitmap which will appear darker on the smartphone than on the LED strip.
  * **Orientation :** Change the orientation of the Bitmap. Useful for vertical Bitmap.
  * **Pixels :** Change the number of pixels. The Bitmap is put in the center of the LED strip.

* **BOTTOM MENU :**
  * **Upload :** Convert and Upload selected image file to the ESP8266. 
  * **Download :** Convert and Download selected image file to your smartphone.

## Generate screen

[[/images/UserManual/generate.png|GENERATE]]

* **EFFECT :** Select a effect to generate.

* **OPTIONS :**
  * **Gamma :** Apply Gamma to the Bitmap which will appear darker on the smartphone than on the LED strip.
  * **Orientation :** Change the orientation of the Bitmap. Useful for vertical Bitmap.
  * **Pixels :** Change the number of pixels. The Bitmap is put in the center of the LED strip.

* **BOTTOM MENU :**
  * **Upload :** Convert and Upload selected effect to the ESP8266. 
  * **Download :** Convert and Download selected effect to your smartphone.
  * **Refresh :** Refresh the effect.
  
## System screen

[[/images/UserManual/system.png|SYSTEM]]

* **ESP8266 UPLOAD :** Select a file on your smartphone.
  * **Upload :** Upload the selected file to the ESP8266.
  
* **ESP8266 PIXELS :**
  * **Pixels :** Number of pixels attach to the ESP8266. 
  
* **ESP8266 FILELIST :** Select a file on the ESP8266.
  * **Size :** Size in byte of the selected file.
  * **Download :** Download the selected file to your smartphone.
  * **Delete :** Delete the selected file from ESP8266.

* **ESP8266 FILESYSTEM :** Memory use on the ESP8266.
