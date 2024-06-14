# The SHT30 temperature and humidity sensor
For a weather station, air temperature and relative humidity are key parameters to be measured. The SHT30 is an I2C based sensor measuring these parameters. Its I2C slave address is 0x45.
The SHT30 can run on I2C clock speeds up to 1 MHz and it can work in single shot or periodic mode. It uses 16 bit command codes, which include a 3 bit CRC (**C**yclic **R**edundancy **C**heck) checksum. There are several commands allowing to start a measurement, depending if _clock stretching_ is enabled and depending on the repeatability mode selected. After the _start measurement_ command has been received, a measurement on both, temperature and humidity, is executed. The results are recuperated by a _fetch data_ command which returns a 16 bit value for the temperature, followed by a CRC byte and a 16 bit humidity value, again followed be a CRC byte.

As you can see, programming the SHT30 is again quite a complex task. For all details please consult [the SHT30 data sheet](https://sensirion.com/media/documents/213E6A3B/63A5A569/Datasheet_SHT3x_DIS.pdf).

![SHT30](images/sht30-1.png)

## Like for the BMZ180, a driver class for the SHT30 is already available in the MicroPython firmware. 