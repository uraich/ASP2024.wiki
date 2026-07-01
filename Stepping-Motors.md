# Motors
## Introduction
In experiments often sensors must be moved to a particular position to make measurements. This is accomplished with electric motors. Depending on the application different types of motors are used:
* DC motors for continuous movements
* Servo motors, if you must move to a predefined angle
* Stepping motors, if movement to a predefined position is needed

Even though any on the above motor types can be controlled with our micro-controller, we will concentrate on the stepper motor during our workshop. There is a very nice [tutorial](https://www.youtube.com/watch?v=Dc16mKFA7Fo&t=3s) on YouTube by Gaven MacDonald who explains the functioning of exactly the motor we are using. 
## The stepping motor
While the DC motor simply spins when it is powered, the stepping motor moves in defined steps and thus can be positioned very precisely. It contains 2 coils which can be powered in positive or negative direction making the current flow in normal or reverse direction
and thus creating magnetic fields of opposite polarity.

The rotor has a series of magnets (16 in case of the 28BYJ-48 which we are using) with alternating opposite polarization.
A north pole followed by a south pole followed by a north pole and so on.
The motor base has 2*16 teeth which can be polarized as north or south poles depending on the direction of the coil current.

![stepper motor](images/stepping.png)

Here is the data sheet of the [28BYJ-48](https://robocraft.ru/files/datasheet/28BYJ-48.pdf)

The motor would take 32 steps for a full revolution. To increase the angular resolution an associated gear box multiplies the number of steps by 64. A full 360° revolution therefore takes 64*32 = 2048 steps.

## The driver card
The maximum current that a GPIO pin on the Raspberry Pi can deliver is 40 mA, which is insufficient to power the motor coils. In fact it is recommended not to exceed 20 mA. We therefore need a driver circuit (Darlington stage) to amplify this current. In our case we use the 
[ULN-2803](https://www.sparkfun.com/datasheets/IC/uln2803a.pdf) chip. 

The little driver PCB has 4  on it to show which of the 2 coils is powered and in which direction. This is very useful to demonstrate which signals are sent to the motor and it illustrates nicely the functioning of the motor.

![driver](images/stepping_controller.png)

## Connecting the driver card to the motor
The motor is connected to the driver card through the white connector. The connections are shown on the diagram below.

![motor connections](images/stepper_connections.png)

We can see from the connections that when powering the pink line the coil current is flowing in one direction while when powering the orange line it is flowing in the opposite direction.

## Connecting the driver card to the WeMos D1 mini bus
Here is the connection table for the stepping motor driver card

| Driver Card | WeMos D1 mini bus | GPIO number |
|:-----------:|:----------------:|:------------:|
| - (5--12V)  | GND              |              |
| + (5--12V)  | 5V               |              |
| IN1         | D8               | 5            |
| IN2         | D7               | 23           |
| IN3         | D6               | 19           |
| IN4         | D5               | 18           |
 
## Motor movement (single step forward)
First we power the first coil in such a way that the first tooth has a south pole and the second one a north pole, which
makes the rotor (whose north magnet is considered, indicated by the red vertical line) move to the first tooth.

Then we switch off the first coil and power the second coil such that the first tooth of the lower row has a south pole.
This makes the rotor move to this tooth.

Now we switch off the second coil and switch the first one on again, however this time with reverse current. The second tooth of the upper row now has the south pole (the poles are inverted with respect to the first step).

Now we switch on only the second coil with inverse current to make the rotor move to the forth tooth. From now on the whole cycle repeats.

| ![step1](images/step1.png) | ![step2](images/step2.png) | ![step3](images/step3.png) | ![step4](images/step4.png) |
|:--------------------------:|:--------------------------:|:--------------------------:|:--------------------------:| 

## Signal table for single phase forward mode
We have seen in the last section how we have to power the coils to make the stepping motor move by 1 cycle, which is 4 steps in case of _single phase forward_ stepping

How does this translate into a program? We connect the 4 phases (coil 1 forward, coil 2 backward, coil 1 backward, coil 2 forward) to 4 GPIO pins as described in the driver connection table.
Then we create the following signal table, which is a 2-dimensional array of zeros and ones:

| driver card signal | coil | step 1 | step 2 | step 3 | step 4 |
|:------------------:|:----:|:------:|:------:|:------:|:------:|
| In 1               | coil 1 + | 1 | 0 | 0 | 0 |
| In 2               | coil 2 - | 0 | 1 | 0 | 0 |
| In 3               | coil 1 - | 0 | 0 | 1 | 0 |
| In 4               | coil 2 + | 0 | 0 | 0 | 1 |

    singlePhaseForwardSequence= [[1,0,0,0],
                                 [0,1,0,0],
                                 [0,0,1,0],
                                 [0,0,0,1]]

In order to move the motor by 1 cycle, we must send the first value of the first column to coil 1 +, the second one to coil 2 - etc. and do this for each of the 4 columns (4 steps).

If, instead of moving forward (clockwise), you want to move backward (anti-clockwise), all you need to do is to run through the above table backwards, starting from 

    0,0,0,1

and ending with 

    1,0,0,0

## Other modes of operation
Single step forward (and backward) works fine but we can do better. Up to now we have always powered only one coil at a time. It is however possible to power both coils at the same time. This will draw of course more current but the motor will get a higher torque and can therefore handle bigger loads.

| ![step1](images/doubleStep1.png) | ![step2](images/doubleStep2.png) | ![step3](images/doubleStep3.png) | ![step4](images/doubleStep4.png) |
|:--------------------------:|:--------------------------:|:--------------------------:|:--------------------------:| 

Of course our signal table must change correspondingly. The program to send out the signals for one full cycle can stay the same however.

| driver card signal | coil | step 1 | step 2 | step 3 | step 4 |
|:------------------:|:----:|:------:|:------:|:------:|:------:|
| In 1               | coil 1 + | 1 | 1 | 0 | 0 |
| In 2               | coil 2 - | 0 | 1 | 1 | 0 |
| In 3               | coil 1 - | 0 | 0 | 1 | 1 |
| In 4               | coil 2 + | 1 | 0 | 0 | 1 |

## Half step mode
An important point to note is that the rotor moves half a step further than in single Step Forward because its north pole is now attracted by the top and the bottom south poles. By first powering only the upper coil, then powering both coils
then powering again only one pole of the lower coil it should be possible to move the motor by half steps only and by doing so increase its resolution.

This is what we call half step mode and it is a combination of single and double step forward modes. The torque of the motor is less than in double step forward and the speed is only about half because now we need 8 steps for a full cycle.

| ![step1](images/step1.png) | ![step2](images/doubleStep1.png) | ![step3](images/step2.png) | ![step4](images/doubleStep2.png) |
|:--------------------------:|:--------------------------------:|:--------------------------:|:------------------------------:|
| ![step5](images/step3.png) | ![step6](images/doubleStep3.png) | ![step7](images/step4.png) | ![step4](images/doubleStep4.png) |

| driver card signal | coil     | step 1 | step 2 | step 3 | step 4 | step 5 | step 6 | step 7 | step 8 |
|:------------------:|:--------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|
| In 1               | coil 1 + | 1      | 1      | 0      | 0      | 0      | 0      | 0      | 1      |
| In 2               | coil 2 - | 0      | 1      | 1      | 1      | 0      | 0      | 0      | 0      |
| In 3               | coil 1 - | 0      | 0      | 0      | 1      | 1      | 1      | 0      | 0      |
| In 4               | coil 2 + | 0      | 0      | 0      | 0      | 0      | 1      | 1      | 1      |


Again, apart from the fact that we must now pass through a table of 8 entries instead of 4, the program does not change. If we use the signature of all bits being zero as end of table indicator then no change at all is required.

## The stepper motor driver class
Like for the sensors and the OLED display, the driver class _steppingMotor_ is included in the MicroPython firmware. It provides the following methods:
* steppingMotor(): the constructor method defines the GPIO pins to be used and creates the tables explained above for the different stepping modes. "Single Step Forward" is selected as default mode and the wait time between steps is set to 2 ms.
* clrAll(): sets all 4 phase pins to GND.
* stepMode(mode): sets the stepping mode (or returns the currently set mode if mode == None). The modes can be
   + SINGLE_PHASE_FORWARD
   + SINGLE_PHASE_BACKWARD
   + DOUBLE_PHASE_FORWARD
   + DOUBLE_PHASE_BACKWARD
   + HALF_STEP_FORWARD
   + HALF_STEP_BACKWARD
* waitAfterSteps(no_of_ms): read (if no_of_steps==None) or write the wait time between steps. Possible values: 2 .. 1000
* move(no_of_steps): Move the no of steps using the currently set mode and wait time between steps.
