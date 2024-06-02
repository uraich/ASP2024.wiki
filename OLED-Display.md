# A 128x64 pixel OLED Display
While it is possible to transfer data, like measurement results from the sensors, to a PC for visualization, it is often more convenient to display these data locally. Like this, communication between the micro-controller and the PC is not needed.
Several display modules are available for the WeMos D1 mini bus, from a simple 64x48 pixel mono-chrome display to a 320x240 pixel color display with touch screen, suitable for local GUI (**G**raphical **U**ser **I**nterface) applications.
Of course the price is aligned with the performance.
The 64x48 pixel display is a bit too limited but a 128x64 pixel monochrome display is available, unfortunately not as a WeMos D1 shield. 
The 128x64 display uses an [SSD1306](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf) display controller, which has an I2C interface and as we have seen, discussing the I2C bus, only 4 connections to the CPU are needed. It is therefore not particularly difficult to mount such a display onto a prototype shield and make the necessary connections there.
|  128x64 display module | prototype shield front view | prototype shield back view |
|:----------------------:|:---------------------------:|:--------------------------:|
| ![128x64 oled](images/oled_front.png) | ![oled proto front](images/oled_proto_front.png) | ![oled proto back](images/oled_proto_back.png) |