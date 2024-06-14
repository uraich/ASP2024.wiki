# The SHT30 temperature and humidity sensor
For a weather station, air temperature and relative humidity are key parameters to be measured. The SHT30 is an I2C based sensor measuring these parameters. Its I2C slave address is 0x45.
The SHT30 can run on I2C clock speeds up to 1 MHz and it can work in single shot or periodic mode. It uses 16 bit command codes, which include a 3 bit CRC (**C**yclic **R**edundancy **C**heck) checksum. There are several commands allowing to start a measurement, depending if _clock stretching_ is enabled and depending on the _repeatability mode_ selected. After the _start measurement_ command has been received, a measurement on both, temperature and humidity, is executed. The results are recuperated by a _fetch data_ command which returns a 16 bit value for the temperature, followed by a CRC byte and a 16 bit humidity value, again followed be a CRC byte.

As you can see, programming the SHT30 is again quite a complex task. For all details please consult [the SHT30 data sheet](https://sensirion.com/media/documents/213E6A3B/63A5A569/Datasheet_SHT3x_DIS.pdf). It explains the different measurement modes, clock stretching, and alert modes allowing to trigger interrupts if the measured values exceed certain programmable limits.

![SHT30](images/sht30-1.png)

## The SHT3X class
Like for the BPM180, a driver class for the SHT30 is already available in the MicroPython firmware. This driver gives access to all the different SHT30 modes and therefore has a big number of functions. The driver is described in the IoT course description at the University of Cape Coast, Ghana [https://afnog.iotworkshop.africa/do/view/IoT_Course_English/SHT30NopI2CTemperatureAndHumiditySensor](https://afnog.iotworkshop.africa/do/view/IoT_Course_English/SHT30NopI2CTemperatureAndHumiditySensor)

For our purpose we only need a limited number of calls:

First the class must be imported and an SHT3X object must be created:

    # import the SHT3X class
    from sht3x import SHT3X,SHT3XError
    import sys,time
    
    # create a SHT3X object
    try:
        sht30 = SHT3X()
    except SHT3XError as exception:
        if exception.error_code == SHT3XError.BUS_ERROR:
            print("SHT30 module not found on the I2C bus, please connect it")
            sys.exit(-1)
        else:
            raise exception

The constructor already checks if a SHT30 module is connected and raises an error if this is not the case. The try .. except clause allows to capture this error and treat it.

Once the sht30 object has been successfully created we can use its methods. The getTempAndHumi() method will 
* start the measurement (you can select the measurement modes using its parameters, but for us the defaults will do)
* get the results
* calculate the check-sums and verify they are correct.

Here we just read the SHT30 serial number (not really needed) and then make measurements, at a frequency of 1 Hz.

    # read out the serial number
    print("Serial number: 0x{:02x}".format(sht30.serialNumber()))

    # demonstrate a single shot measurement with clock-stretching
    print("Measure with clock stretching")
    while True:
        tempC, humi = sht30.getTempAndHumi()
        print("Temperature: ",tempC,"°C, Humidity: ",humi,"%")
        time.sleep(1)


