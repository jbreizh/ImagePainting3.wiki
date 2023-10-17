## Delay

**INFO :** I call delay the time in ms between the render of two consecutive line of the bitmap.

The "ideal delay" only depend on the density of your LED strip (30, 60 or 144 pixels per meter) and your speed.
You can have a 3m long assembly or a 1m long, it's the same "ideal delay" as long as the LED strip have the same density and you keep the same speed.

I will consider a standard walking speed at 4 km/h = 1.11... m/s.

* **30 pixels/m :** You need to anime (30 pixels/m) * (1.11... m/s) = 33.33... pixels/s. So the "ideal delay" would be (1000 ms) / 33.33... = **30 ms**

* **60 pixels/m :** You need to anime (60 pixels/m) * (1.11... m/s) = 66.66... pixels/s. So the "ideal delay" would be (1000 ms) / 66.66... = **15 ms**

* **144 pixels/m :** You need to anime (144 pixels/m) * (1.11... m/s) = 129.6 pixels/s. So the "ideal delay" would be (1000 ms) / 129.6 = **7.7 ms**

Those "ideal delay" are good starting value to find your own "ideal delay"

## Performance

**INFO :** I call performance fastest time in ms the bitmap can be render and precision the strict timing between the render of two consecutive line of the bitmap.

I try my best to keep the best performance and precision while adding lot of feature for a small ESP8266.
The library [NeoPixelBus](https://github.com/Makuna/NeoPixelBus) was a game changer with good performance and an inbuild animator for precision.

I have run some test with 200 pixels (APA102) ; delay = 0 ms (full speed) and the ESP8266 at 160Mhz : ImagePainting render a 200x360 bitmap in 540ms. So 1.5 ms per frame, when the "ideal delay" would be 7.7ms...

So i suppose that ImagePainting is fast and precise enough even for this assembly of nearly 1.40 m with 144 pixels/m (upper limit for practicability) or 3.30m with 60 pixels/m (a monster).

## Shooting preparation

**Light :** I find the best photo are done during the dusk just when you barely see anything but the detail of the scene will still appear on the result.
Unfortunately it only last a few minutes... Artificial light tend to give a yellow light not so pretty.

**The scene :** I also find that putting object/people before the animation is nice. It give a reality of the picture. Animation on full dark seems artificial.
If you you want to make something/somebody to appear, do the animation behind him and after light it/him with a flash light.

**Organization :** I like to put landmark to know when get in/out of the photo frame. One in the middle is also useful to center the animation.
ImagePainting give you the duration of the animation, it's very useful to know what going to happen. I also like to walk a little before launching the animation to have a steady speed.

Good luck.
