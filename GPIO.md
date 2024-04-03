# Hardware access, the General Purpose Input Output (GPIO) pins.
## Running the programs on the PC
Up to now, all programs we have written can be executed on the ESP32 but also on the PC. Make sure you import time and not utime and do not use sleep_ms, but use sleep instead. So... instead of sleep_ms(100) use sleep(0.1) and you will be able to run the programs on your PC with

    python3 name_of_your_program.py

Please give it a try.

## Accessing the hardware
The connection of digital input or output signals is made through **G**eneral **P**urpose **I**nput **O**utput pins. These pins can be programmed to output (control) a signal level or to input (acquire) a signal level.

The base board and the back of the CPU card look like this (the pins on the ESP32 CPU are mirrored with respect to the base board):

| The triple base board	| The back of the ESP32 CPU board |
|:---------------------:|:-------------------------------:|

￼	￼
