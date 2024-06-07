# The **I**nter-**I**ntegrated **C**ircuit (I2C) bus
The I2C bus was invented by Philips in the early 1980. It is used by a number of sensors and actuators to communicate between the CPU and the sensor. I2C provides synchronous serial communication and is a master-slave protocol. The master (usually the interface provided by the CPU) sends commands to its slaves which answer. Data may be written to the slave registers or read from them. Since the protocol is synchronous we need 4 connections:
* Vcc power
* GND
* SCL a clock signal
* SDA the data signal

The typical clock frequency is 400 KHz. For a detailed description please consult the "[Understanding the I2C bus](https://www.ti.com/lit/an/slva704/slva704.pdf)" tutorial.

## Typical I2C bus connections
The block diagram below shows a typical I2C arrangement with two I2C busses connected to a single master.
![I2C block diagram](images/i2c.png) 

Our ESP32 also provides two I2C interfaces of with I2C bus 0 is reserved for internal use while bus 1 can be used for sensor readout. We have 2 sensors:
* SHT30: temperature and humidity sensor
* BMP180: air pressure and temperature sensor

and the
* 128x64 pixel monochrome OLED display

all of which use the I2C bus.
## The I2C protocol
How can we distinguish the devices? Each I2C device has its specific _address_ on the I2C bus. Before sending data, the master will first emit a 7 bit devices address followed be a read/write bit, set to zero in case of a write command. This means that up to 127 I2C devices can be connected to a single bus. If an I2C slave with the corresponding address is connected to the bus it will answer with an acknowledge signal. Then the master sends a register address and finally the data to be written to that register. Each data byte is acknowledged by the slave.
![I2C write sequence](images/i2c_write.png)
In the diagrams, the grey bits are issued by the master, the white ones by the slave.

The read sequence follows a similar pattern. Again the master emits the slave's I2C address followed by a register address, this time with the read/write bit set to one, followed by the register address to be read. Then the master sends the I2C address a second time, on which the slave returns the data.

![I2C write sequence](images/i2c_read.png)
Such a read or write cycle is started with a _start condition_ (SDA high to low while SCL is high) and ended with a _stop condition_ (SDA low to high while SCL is high).
![I2C start stop conditions](images/i2c_start_stop.png)
The states of the SCL and SDA signals during a data transfer are shown in the following diagram.
![I2C write sequence](images/i2c_data_transfer.png)
## Programming the I2C bus
All this looks quite complex but fortunately most of the complexity is taken over by the I2C hardware interface and the 
[MicroPython I2C class](https://docs.micropython.org/en/latest/esp32/quickref.html#i2s-bus), which is part of the _machine_ module, already included in the interpreter on flash. See also the [general I2C description](https://docs.micropython.org/en/latest/library/machine.I2C.html#machine.I2C) from the MicroPython manual.
In contrast to the description there, the hardware I2C interface on our WeMos D1 bus uses 
* GPIO 22 for SCL and
" GPIO 21 for SDA

Creating an I2C object therefore takes the form:

    from machine import I2C, Pin
    i2c = I2C(1, scl=Pin(22), sda=Pin(21)) # create an I2C object on bus 1 with scl connected to GPIO 22 and SDA to GPIO 21

Once the i2c object is created you can use the methods scan, readfrom, writeto, readfrom_mem, writeto_mem ...
## Scanning the I2C bus
Before trying to read or write registers on the I2C slave it is useful to scan the I2C bus making sure the the slave address is recognized on the bus.

    addresses = i2c.scan() # this will return a list of I2C addresses of all I2C slaves seen on the bus.

When connecting the two sensors and the OLED display this is what we would see:

![simple i2cscan](images/i2c_addr_simple.png)

The I2C scanner program is used each time a new I2C module is worked with. Therefore it is worth the effort to put a bit of cosmetics around the output to make it look nicer.

![i2cscan](images/i2c_addresses.png)

As you can see from the output, I wrote the code back in 2019! You notice immediately if the new I2C slave is recognized and ready to be programmed. If its address is missing in the table, you know that something must be wrong on the hardware side.
Btw: these are slaves and their addresses:
* 0x45: SHT30 
* 0x77: BMP180 
* 0x3C: OLED display