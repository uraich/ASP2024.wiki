# The exercise sheet
## Exercise session on basic Python programming 
### A bit of programming
Connect your ESP32 to the PC using the micro USB cable and start thonny. Locate the shell window and check if you see the REPL prompt ">>>". If not, try to press \<enter\>. Make sure the shell window has the input focus. If this does not work, press the stop button. If this also doesn't help, press the reset button on the ESP32 CPU board.

### Playing with REPL
* print "Hello World!"
* calculate 127.9 * 157.6 * 17.2 /(3.5*2\*\*4), 2\*\*4 means 2 to the power of 4.<br>
You may try to calculate e.g 2**4 separately first and check that you get the result expected
* continue experimenting with REPL
### Hello World
Instead of working on the shell window, we will now write a Python script (a small program). For this to work, select 'File -> New'. This will create an editor window named \<untitled\>. Save this empty program to the disk on your PC. Select 'File -> Save', select "This Computer" give it a file name (e.g. hello.py) and press "OK". The window title changes to hello.py.

Now enter

    print("Hello World!")

Finally, run the program by pressing the green button with the white triangle. You should see "Hello World!" printed in the shell window. This is what you should get:

![hello world](images/helloWorld.png)

### Some Arithmetic
Assign 2 values to 2 variables a and b. Calculate the sum, the difference, the product and the division and print the results. Start assigning integer values. Try integer and float division.

Then assign float values and try again.

### Conditions
Assign again 2 values to 2 variables a and b with a being bigger than b . In your program, check if a is equal, bigger or smaller than b. Modify the values you assign to a and b, with b now bigger than a and try again.

In the lectures, we used the "<" and the ">" conditions to find out, if the value in the variable a is bigger, smaller or equal to the value in variable b. Can you modify the program using "<" and "!=" to find out?

What happens if you test:

    if a:
       print("yes")
    else:
       print("No")

Try this with a being assigned to zero and a being assigned to 7. What do you conclude?

Loops
Write a script that prints "Hello World!" forever. You can stop the program with the red Stop button.

Write a program that prints "Hello World!" 7 times. Do this using a while loop and in a second program, using a for loop, Which of the programs is more elegant?

Too easy? Calculate the Fibonacci numbers
The Fibonacci numbers are defined as follows:

    F(0) = 0
    F(1) = 1
    F(n) = F(n-1) + F(n-2)

Write a program that prints the Fibonacci series of numbers for n=10, n=20, n=30.
This is the end of the first exercise session

## Exercise on Python modules

### MicroPython modules
Modify the loop program in such a way that "Hello World!" is printed only every second. Import the time module and make the program sleep for 1s after each print statement.

Import the sin function and the value of pi from the math module

    from math import sin,pi

Remember that the sin function takes its values in units of radians. The angle values for a complete sin period will range 0 .. 2*pi. Print the angles and the sin values for a full sin period using 36 equidistant angle values. (x and sin(x)).

Creating and using your own function
Create a sin_deg function which takes angles in units of degrees instead of radians. Print the angles and the sin values for 36 equidistant angle values.

You may copy/paste the result to a new editor window in _**thonny**_ and save them to a file on the PC. Then you can plot the function using _**gnuplot**_.

* run guplot
* in gnuplot enter:

     plot "your_data_file.dat" with lines

![sin.png](images/gnuplot_sin.png)

### Too easy? Calculate the throwing parabola
If the above is too simple for you, you may try to calculate the throwing parabola. Let's say, a stone is thrown at a speed of 30m/s and an angle of 30° with respect to ground. Calculate the trajectory of the stone until it hits the ground. You may define a function trajectory, taking as parameters the initial speed, the angle and the time resolution for which you want to calculate the stone positions.

    v_hor = v_initial * cos(angle)
    v_ver = v_initial * sin(angle)
    x(t) = v_hor * t
    y(t) = v_ver * t - 1/2 * g * t**2

Like this, you can easily calculate the trajectories for different angles and different initial speeds.

![trajectories](images/trajectories.png)

tp_10 is the trajectory for 10 degrees.

tp_45 is the trajectory for 45 degrees.

Plotting is done as described above. When plotting several data files, use

    replot "data_file.dat" with lines

in order to avoid deleting the previous plot.

### Improving the program
This program can further be improved by plotting the same number of points for each parabola. To achieve this, we can first calculate the total flight duration until the object hits the ground again:

    vt = 1/2*g*t**2, v => 1/2*g*t, t= 2*v/g

Then we calculate a fixed number of points (e.g. 50) for each parabola in a for loop.

Like this, we can easily see that for an angle of 30° and 60° the distance covered is the same. This is also true for 10° and 80° or 20° and 70°.

![trajectories_V2](images/trajectories_V2.png)

## Exercises on the user LED on the CPU card
Switch the Led on and off using the REPL (shell window on thonny).

Write a program that blinks the user programmable LED on the CPU card at a frequency of 1 Hz (500 ms on, 500 ms off).

Write a function that blinks the LED once with a delay that is passed as a parameter:

    def blink_once(delay): 

Test the function with a main program calling it with different delays.

Use the function to implement a program that blinks an SOS: 3 short pulses, followed by 3 long pulses, followed by 3 short pulses, followed by a 2s pause. You may use a 200 ms delay for the short pulses and 700 ms delay for the long ones.

### Reading the pushbutton
Write a program that reads the push button state every 100 ms and prints its state (pressed or released)

Improve the program printing the state only when there was a state change.

### Too easy? Change the light intensity on the LED using PWM
Write a program that linearly increases the light intensity of the user programmable LED using Pulse Width Modulation ([PWM](https://docs.micropython.org/en/latest/esp32/quickref.html#pwm-pulse-width-modulation)).

## Exercise on analogue signals and the neopixel

### Reading an analogue signal level from the slider potentiometer
* Read the documentation of the [ADC driver](https://docs.micropython.org/en/latest/esp32/quickref.html#adc-analog-to-digital-conversion) in the MicroPython manual
* Connect the potentiometer to the triple base according to the table in [Analogue Signals](analogue-signals#the-analogue-to-digital-converter)
* Create an ADC object and make sure you set the attenuator to 11 dB
* Read the slider value every 100 ms and print its raw 12 bit value
* Move the slider and observe the changes in the value

### Controlling the rgb LED ring
The LED ring consists of 7 WS2812B addressable and cascadable LEDs. Each rgb LED consists of 3 tiny single color LEDs emitting red, green and blue light. The color you finally see is the mixture between these color components. The MicroPython driver for this type of LED is called [NeoPixel](https://docs.micropython.org/en/latest/esp32/quickref.html#neopixel-and-apa106-driver). The color is defined as a tuple with three 8 bit color component intensities. 8 bits means that you can have values in the range 0..255. Since the LEDs are extremely bright, please restrict the values to 0..31.

* Write a program trying to find out to which physical LED an LED number corresponds to. Where on the LED ring is LED0, LED1 ...? Do this by lighting the LEDs one by one with only the red color component switched on. The green and blue are set to zero.

### A mapping table
Create a mapping table _pixelMap_ such that pixelMap[0] points to the top LED, pixelMap[1] points to the first LED to the right, the following LEDs are addressed in clockwise order and pixelMap[6] points to the central LED.

    from neopixel import NeoPixel
    neopixel = NeoPixel(Pin(26),7)     # ws2812 neopixel is connected to GPIO 26 and has 7 LEDs
    pixelMap = [0,5,4,3,2,1,6]         # pixelMap[0] points to the physical LED with address 0
                                       # pixelMap[1] points to the physical LED with address 5 ...
    neopixel(pixelMap[0]) = (0x1f,0,0) # set top LED to red

Of course the mapping table for the LED ring on the prototype board is going to be different from the one for the original LoLin shield. Passing through the table however will fix the problem of different LED addressing of the two boards.

* Then change the color and use the mapping to light the LEDs in clockwise order with the top LED first and the center LED last. Try all color combinations (31,0,0), (0,31,0), (0,0,31) but also (31,31,0), (31,0,31) ... Which colors do you get?

You can further modify the colors by changing the intensity values. For example: (12,27,5) Play around trying to generate as many different colors as you like.

You may have a look at the small project below and light the LEDs in the colors required by the project.

### Too easy? Program the Color Wheel
Write a program that shows all the colors of the color wheel on the LEDs of the rgb LED ring. The color on the LEDs will slowly change from red to yellow to green … to magenta to red.

![color wheel](images/led_color_wheel.png)

## A small project
As a small project, we are going to combine the reading of the ADC and the control of the rgb LED ring. As we saw, the ADC delivers values between 0 and 4095 (12 bits). We can divide this range in 7 slices, corresponding to the 7 LEDs in the ring. For the lowest slice, the top LED will be lit. Then we go clockwise around the ring: the next LED lit will be to the right of the first one. For the highest slice, the middle LED will be lit.

In a first version, write a program that prints the LED number corresponding to the signal level on the slider. Make sure you get a value between 0 and 7.

Then light the LED you found with a single color (e.g. green)

Very often, the color indicates the signal level: For low signal levels, we use "cold" colors (blue, cyan) for higher levels we use "hot" colors (magenta, red, white). The color for the top LED will therefore be blue, the color for the middle LED will be white.

Here is the color sequence:

| LED number|	color | color components (r,g,b) |
|:---------:|:-------:|:------------------------:|	 
| 1 |	blue |	(0,0,31) |
| 2 |	cyan |	(0,31,31) |
| 3 |	green |	find the |
| 4 |	yellow | other |
| 5 |	magenta	| colors |
| 6 |	red |	yourself |
| 0 |	white |
	 
When lighting the LED, use the color from the color table.

##  Exercises on the I2C bus
### Finding I2C addresses
Connect the BMP180 temperature and air pressure sensor to the WeMos D1 mini bus.
Find the addresses of all I2C slaves connected to the bus and print them. Use the ESP32 hardware interface of the I2C bus connected to bus no. 1. The I2C interface uses the following pins:

|      |  Bus number   | SCL  |  SDA  |
|:----:|:-------------:|:----:|:-----:|
|      |      1        |      |       |
| GPIO |               |  22  |   21  |

You can find the MicroPython functions to be used with the I2C bus on
[https://docs.micropython.org/en/latest/esp32/quickref.html#hardware-i2c-bus](https://docs.micropython.org/en/latest/esp32/quickref.html#hardware-i2c-bus) and
[https://docs.micropython.org/en/latest/library/machine.I2C.html#machine.I2C](https://docs.micropython.org/en/latest/library/machine.I2C.html#machine.I2C)
i2c.scan returns an address list of all I2C slaves found on the bus. With just the SHT30 connected you should see:

Write a script which creates on I2C object on bus 1 with SCL=22, SDA=21 and scan the bus. Print the I2C addresses of all modules found.
You may connect all three I2C modules in the kit (BMP180, SHT30 and SSD1306 OLED display) and verify that you get the 3 I2C addresses
(0x3c, 0x45 and 0x77) corresponding to these devices.

![i2c scan simple](images/i2c_addr_simple.png)

**Too easy?** 
The I2C scanner program is extremely useful whenever a new I2C module is being worked on. It allows to make sure that the connection is correct hardware wise and that possible problems are only related to software. For this reason we can improve the program visually representing the I2C addresses found in a nice table.

![i2c addresses](images/i2c_addresses.png)

## The SSD1306 display driver and the 128x64 pixel OLED display
Instead of reading and writing the SSD1306 registers directly, we will rely on a software module, the SSD1306 class, which is already included in the MicroPython firmware. In fact, the SSD1306 class is a sub-class of [framebuf](https://docs.micropython.org/en/latest/library/framebuf.html#module-framebuf) and inherits all its methods. 
The SSD1306 class does not write into the display's pixel memory directly, but uses a memory buffer on the ESP32 RAM, having the same size as the display.
The [SSD1306 documentation](https://docs.micropython.org/en/latest/esp8266/tutorial/ssd1306.html) shows how to use the driver and also provides simple example code. Just remember that on our ESP32, I2C is connected to the I2C hardware interface on bus 1, with SCL on GPIO 21 and SDA to GPIO 22.
* Modify the example code correspondingly and try the "Hello World!" example.
* Then copy/paste the example code showing the MicroPython logo and some text.
* Try the graphics primitives to draw lines, rectangles, circles, text, triangles (there is no primitive to draw triangles but you can easily draw them by drawing 3 lines). You may also experiment with filling these graphics elements.

Here is how the result may look like:

| ![lines](images/lines.png) | ![rectangles](images/rectangles.png) |
|:--------------------------:|:------------------------------------:|
| ![text](images/text.png)   | ![circles](images/circles.png)       |

The text examples shows all ASCII characters from 0x20 to 0x7e. The other codes are command codes and are not visible.

## The BMP180 air pressure sensor
In order to further explore I2C access we want to try reading and writing a register on the BMP180 air pressure sensor. Please consult the [https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf](BMP180 data sheet) for details. 
The BMP180 has an ID register which returns a constant value (0x55) when read. The register has the address 0xd0.

* Write a program that reads the BMP180 ID register and returns its value. Use the method _readfrom_mem_ of the MicroPython I2C class to accomplish this.
* Write the value 0xC0 to the BMP180 ctrl_meas register (method _writeto_mem_) and read the register back. Make sure you read the same value that you have written.
* You may also try to start a measurement and check if the conversion has been accomplished by looking at the sco bit in the ctrl_meas register.

For programming details please refer to [BMP180 programming](BMP180#programming-the-bmp180).
## Using the Bmp180Class
Write a program that reads temperature and air pressure using the [Bmp180Class](BMP180#the-bmp180-class).

You must first create a Bmp180Class object, then start a measurement and finally read the temperature (in °C) and pressure (in hPa) values.

## The SHT30
The SHT30 is a temperature and relative humidity sensor with an I2C interface. Just like the BMP180 programming it can be rather difficult for a beginner. However, again a driver class is available in the MicroPython interpreter making temperature and humidity measurements very easy.
* Write a program that makes a temperature and humidity measurement at a frequency of 1 Hz. Print the results onto the serial monitor.

## A Weather Station
In the previous exercises we have learned how to get at temperature, relative humidity and air pressure, which are the main parameters needed for a weather station. We have also learned how to write text to the OLED display.
In this exercise we will combine the previous exercises in a way to implement a simple weather station.
* First write a program that prints a frame of the following shape:
    Weather Station

    + Temp:           C        # the ° character does not exist on the OLED display
    + Humidity:       %
    + Press:        hPa
* Write a program that prints temperature, relative humidity and air pressure to the serial terminal
* add the measured values into the frame on the OLED display

![weather app](images/weather.png)

On our display we will get no colors, but only a white on black image.

## Exercise on the stepping motor
Before you start programming, the stepper motor driver card must be connected to the WeMos D1 mini bus. Please make the connections as described in the [connection table](Stepping-Motors#connecting-the-driver-card-to-the-wemos-d1-mini-bus). Please double check the connections before powering the micro-controller.

A stepping motor driver implemented as a Python class and is already available in the MicroPython firmware. The module name is _stepper_, the class name is _steppingMotor_. You can therefore create an object of the steppingMotor class with the following code:

    from stepper import steppingMotor
    stepper = steppingMotor()           # this creates an object of class steppingMotor named stepper

Here are the features of the class:
### Methods:
    move(noOfSteps)  # move noOfSteps using the current stepping motor mode (default: single step forward)
    clrAll()         # sets all four coil signals to GND
    stepMode(mode)   # if mode == None: returns the current mode else: sets the stepping mode to "mode"
                     # mode can be:
                     #     stepper.SINGLE_PHASE_FORWARD
                     #     stepper.SINGLE_PHASE_BACKWARD
                     #     stepper.DOUBLE_PHASE_FORWARD
                     #     stepper.DOUBLE_PHASE_BACKWARD
                     #     stepper.HALF_STEP_FORWARD
                     #     stepper.HALF_STEP_BACKWARD
    waitAfterSteps(ms__wait) # wait for for ms_wait [ms] after each step (if ms_wait != None). ms_wait must be in the range 2..1000
                             # else return the current ms_wait value
* Write a program that makes use of the steppingMotor class. Try the different stepping modes and change the movement speed.
* Write a program to move the stepping motor in single phase forward mode, without passing through the driver. 

## espnow

As we will have to write 2 programs, we can split into 2 sub-groups: One group implementing the servers and the other one implementing the clients.

For all:
- Write a program printing the MAC address of your ESP32 in standard MAC format.

For the server group:
- recover the program reading switches (the one that only prints change of states)
- Integrate this into your server program:
  - setup the network
  - setup espnow
  - configure the clients MAC address in espnow
  - read the switch and if you see a state change, communicate the new state to the client in a text message.  

For the client group:
- recover the program that lights the user LED on the CPU card
- integrate this into your client code
- setup the network
- setup espnow
