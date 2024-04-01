## The CPU card
In order to read out sensors and to control the actuators, programs must be written, which are executed by a micro-controller. We will use the (Micro)Python language, which is an interpreted high level computer language. As it is particularly easy to learn, it is well suited for this workshop. Interpreted languages need an interpreter installed on the micro-controller card.
The most important element in our laboratory system is therefore the **CPU** (**C**entral **P**rocessing **U**nit) card whose main element is the micro-controller. This chip provides not only the processor but also **RAM** (**R**andom **A**ccess **M**emory) into which the programs will be loaded, and flash memory, containing the MicroPython interpreter. In addition we find a series of interfaces allowing to easily connect the sensors and actuators, as well as WiFi and BlueTooth interfaces for network access.
The CPU card also provides a user programmable **LED** (**L**ight **E**mmitting **D**iode) which we will use  in order to understand how external devices can be controlled.

![esp32V1.png](images/esp32V1.png)

On the bottom right of the photo, you see 2 LEDs. The lower one marked ON (upside down) shows if power is supplied to the board, the upper one is the user programmable one.  

## The backplane
In addition to the micro-controller card we have a series of external devices:
* a simple push button switch, simulating digital input signals
* a rgb LED ring
* 10 k&Omega; potentiometer simulating analogue signals
* temperature and humidity sensor
* barometric pressure sensor
* OLED 128x64 pixel display
* a stepping motor with controller/driver card

These devices will be described as soon as we will use them

