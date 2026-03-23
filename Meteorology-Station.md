# A simple meteorology station
Since we now know how to get at measurement data for temperature, humidity and barometric pressure and we also know how to write text to the small TFT display, we are ready to program a simple weather station.

The text on the screen consists of a constant part and the changing data from the measurements. First we write a fixed frame with a title and some text explaining the meaning of the measurements that will follow. The units are also written.

![weather station frame](images/meteo_frame.png)

After that we make a temperature, humidity and pressure measurement every second and we add the result to the screen, overwriting the previous measurements.
On the photo you see the CPU, the SHT30 and the TFT display. The BMP180 sits under the SHT30 shield.

![weather station](images/meteo.png)