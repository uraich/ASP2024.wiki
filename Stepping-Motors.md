# Motors
## Introduction
In experiments often sensors must be move to a particular position to make measurements. This is accomplished with electric motors. Depending on the application different types of motors are used:
* DC motors for continuous movements
* Servo motors if you must move to a predefined angle
* Stepping motors if movement to a predefined position is needed
Even though any on the above motor types can be controlled with our micro-controller we will concentrate on the stepper motor during our workshop. There is a very nice [tutorial](https://www.youtube.com/watch?v=Dc16mKFA7Fo&t=3s) on YouTube by Gaven MacDonald who explains the functioning of exactly the motor we are using. 
## The stepping motor
While the DC motor simply spins when it is powered, the stepping motor moves in defined steps and thus can be positioned very precisely. It contains 2 coils which can be powered in positive or negative direction making the current flow in normal or reverse direction
and thus creating magnetic fields of opposite polarity.

The rotor has a series of magnets (16 in case of the 28BYJ-48 which we are using) with alternating opposite polarization.
A north pole followed by a south pole followed by a north pole and so on.
The motor base has 2*16 teeth which can be polarized as north or south poles depending on the direction of the coil current.

![stepper motor](images/stepping.png)

Here is the data sheet of the [28BYJ-48￼](https://robocraft.ru/files/datasheet/28BYJ-48.pdf)