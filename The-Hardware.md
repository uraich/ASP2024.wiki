## The CPU card
In order to read out sensors and to control the actuators, programs must be written, which are executed by a micro-controller. We will use the Espressif ESP32 micro-controller and the (Micro)Python language, which is an interpreted high level computer language. As it is particularly easy to learn, it is well suited for this workshop. Interpreted languages need an interpreter installed on the micro-controller card.
The most important element in our laboratory system is therefore the **CPU** (**C**entral **P**rocessing **U**nit) card, whose main element is the micro-controller. This chip provides not only the processor but also **RAM** (**R**andom **A**ccess **M**emory) into which the programs will be loaded, and flash memory, containing the MicroPython interpreter. In addition we find a series of interfaces allowing to easily connect the sensors and actuators, as well as WiFi and BlueTooth interfaces for network access.
The CPU card also provides a user programmable **LED** (**L**ight **E**mmitting **D**iode), which we will use  in order to understand how external devices can be controlled.

![esp32V1.png](images/esp32V1.png)

On the bottom right of the photo, you see 2 LEDs. The lower one marked ON (upside down) shows if power is supplied to the board, the upper one is the user programmable one. There is a push button marked RST, which resets the ESP32.

The pinout of the CPU card as well as the names of the WeMos D1 mini bus (see below) are shown on this diagram.

![ESP32WROOM pinout](images/esp32_wroom32_pinout.png)  

## The backplane
In addition to the micro-controller card we have a series of external devices:
* a simple push button switch, simulating digital input signals
* a rgb LED ring
* 10 k&Omega; potentiometer simulating analogue signals
* temperature and humidity sensor
* barometric pressure sensor
* OLED 128x64 pixel display
* a stepping motor with controller/driver card

In order to connect these devices to the micro-controller card a bus system (WeMos D1 mini) is used providing 3 slots for the CPU card and 2 external cards (shields). The shields can also be vertically stacked, thus providing more slots for extension cards.

![tripler base](images/triple_base.png)

The photo below shows the base board with the CPU card on the left the push button switch on the right.

![mounted_backplane.png](images/mounted_backplane.png)

## The Micro-controller kit used at ASP2022
During the 2022 edition of the African School of Physics the "small physics lab" and "IoT workshop" was introduced. During that workshop we only had simulated sensors and actuators.
A simple push button shield was used to simulate digital input signals.

![push button](images/push_button.png)

The ESP32 has a 12 bit **A**nalogue to **D**igital **C**onverter (ADC) on chip and we used a 10 k&Omega; linear potentiometer to demonstrate how to read and convert analogue signals.

![linear potentiometer](images/slider.png)

Finally we used an LoLin rgb (red, green, blue) LED ring with 7 addressable LEDs as a simple display device.

![LED ring](images/lolin_led_ring_front.png)

## The extended Micro-controller lab
### The new LED ring
Unfortunately the LoLin RGB LED shield is no longer available and our kits cannot be stocked up with this module. It is however possible to create a similar module, using an LED ring together with a WeMos D1 mini prototype board. This is quite a bit of work and the LED addressing is different. The LoLin board addresses its LEDs in a clock-wise manner while the LED ring does this counter-clock-wise. With a [mapping table](Exercises#a-mapping-table), this problem can easily be resolved and the two versions will react the same way.
| front view of the LED ring prototype board| back view of the LED ring prototype board |
|:-----------------------------------------:|:-----------------------------------------:|
| ![led ring prototype board](images/led_ring_front_small.png) | ![led ring prototype back side](images/led_ring_back_small.png) |

## Temperature, humidity and barometric pressure sensor
For the 2024 edition of the ASP the IoT workshop has been extended and real sensors have been added to the kit. The SHT30 measures air temperature and relative humidity, while the BMP180 measures barometric pressure. With these devices it is possible to create a simplistic weather station.
| SHT30 | BMP180 |
|:-----:|:------:|
| ![SHT30](images/sht30-1.png) | ![BMP180](images/bmp180shield.png) |

## The OLED display
Often it is desirable to have a local display to show results without having to transfer data to a remote machine. A cheap monochrome OLED (Organic LED) display is available for the WeMos D1 mini bus but its resolution of 64x48 pixels is a bit too limited.

![oled 64x48](images/oled_64x48.png)

It is however easily possible to put an OLED with 128x64 pixels onto a prototype board, which I did for this workshop.
| 128x64 pixel monochrome OLED display | display prototype board (front) | display prototype board (back) |
|:------------------------------------:|:-------------------------------:|:------------------------------:|
| ![oled 128x64](images/oled_front.png) | ![oled proto front](images/oled_proto_front.png) | ![oled proto back](images/oled_proto_back.png) |

## Stepping Motor
Many experiments require movement, which is accomplished with electric motors. Depending on the application, different types of motors are employed:
* DC motors, for continuous movement 
* Servo motors for movement to a predefined angle
* Stepping motors for movement to a precise position

For the micro-controller kit we acquired a cheap stepping motor with its driver card, that can be easily controlled from the ESP32. It is not very powerful but the programming needed to make a stepping motor move, can be demonstrated. Stepping motors have different modes of movement:

* single phase
* double phase
* half step

and all of these modes can be programmed with the motor of our kit.

![stepping motor](images/stepping.png)