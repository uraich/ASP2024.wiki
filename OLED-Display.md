# A 128x64 pixel OLED Display
While it is possible to transfer data, like measurement results from the sensors to a PC for visualization, it is often more convenient to display these data locally. Like this, communication between the micro-controller and the PC is not needed.
Several display modules are available for the WeMos D1 mini bus, from a simple 64x48 pixel mono-chrome display to a 320x240 pixel color display with touch screen, suitable for local GUI (**G**raphical **U**ser **I**nterface) applications.
Of course the price is aligned with the performance.
The 64x48 pixel display is a bit too limited but a 128x64 pixel monochrome display is available, unfortunately not as a WeMos D1 shield. 
The 128x64 display uses an [SSD1306](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf) display controller, which has an I2C interface and as we have seen, discussing the I2C bus, only 4 connections to the CPU are needed. It is therefore not particularly difficult to mount such a display onto a prototype shield and make the necessary connections there.
|  128x64 display module | prototype shield front view | prototype shield back view |
|:----------------------:|:---------------------------:|:--------------------------:|
| ![128x64 oled](images/oled_front.png) | ![oled proto front](images/oled_proto_front.png) | ![oled proto back](images/oled_proto_back.png) |

When connecting the OLED (**O**rganic **LED**) module to the WeMos D1 bus and running the I2C scanner program we will see its I2C address 0x3c appear.
## Programming the display
As this is a pixel based display, the pixels must be set individually for any graphics or text to be shown. This is particularly difficult when it comes to text. Fortunately we have a again a [SSD1306 driver](https://docs.micropython.org/en/latest/esp8266/tutorial/ssd1306.html) at our disposal, which relieves us from this complexity.
When using the I2C interface, this is how we can create a display object:

    from machine import I2C,Pin
    from ssd1306 import SSD1306_I2C

    # using the default I2C address, which is 0x3c
    i2c = I2C(1,scl=Pin(22),sda=Pin(21))
    display = SSD1306_I2C(128, 64, i2c) # create a display object of 128x64 pixels with I2C interface

After this we can use the drawing functions like

    display.text("Hello World!",0,0,1) # write Hello World! to position 0,0 (top left), 1 means pixel is on 
    display.fill(0)                    # writes zeroes (dark) onto all pixels and therefore clears the screen
    display.line(x1,y1,x1,y2,1)        # draw a line from x1,y1 to x2,y2, the coordinates must be defined before of course
    display.show()                     # copy the image in memory to the display
etc.

In fact the driver is a sub-class of framebuf which reserves a memory region with the same size as the display (128x64 bits). Drawing is done into this memory region (the framebuffer) and not onto the display directly. You must call 

    display.show()
 
to copy the framebuffer to the display module.

framebuf provides a big number of drawing primitives and since it is the super class of SSD1306, all these primitives are available to the SSD1306 class as well. Please consult the [framebuf description ](https://docs.micropython.org/en/latest/library/framebuf.html) in the MicroPython manual for details.


## Writing text
In order to write text, the driver uses a _font_ table containing the pixel values for each character. The ASCII code is used as an index into this font table. The standard font uses 8x8 pixels for each character where horizontally the space between the characters is already included. This means that horizontally we can write a maximum of 16 characters (16*8 = 128 which is the horizontal resolution)
Vertically we should leave a space of 2 pixels between each text line. This leaves us with 6 lines and therefore 16*6 = 96 characters total.

![characters in pixels](images/charPixels.png)

When placing a character we have to specify its pixel coordinates, where the top left pixel has the coordinates (0,0). The last possible character should therefore be placed at (15*8=120,50). 