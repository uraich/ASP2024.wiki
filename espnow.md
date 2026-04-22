# Communicating between two ESP32 boards
The ESP32 has a WiFi interface on chip, allowing it to connect to the Internet via WiFi and, doing so, communicating with the world. Communicating via WiFi requires an Internet connection through the local router with all its security constraints. 

Espressif, the maker of the ESP32, has designed **espnow**, a simple communication protocol, which makes use of the WiFi interface hardware, but which does not need any Internet connection. This allows a number of ESP32 devices to communicate with each other without going through the Internet protocol stack. The MicroPython firmware already provides the [interface to espnow](https://docs.micropython.org/en/latest/library/espnow.html).
## Demonstrating communication
We will develop a small project, demonstrating these communication facilities. It makes use of 2 programs running on 2 ESP32 boards:
* The sender reads the state of a push-button switch and sends it as a text message to the receiver program.
* The receiver reads the message and switches an LED depending on the state of the switch.

## Setting up the communication
In order for the sender to know, where it has to send the messages to, it must know the MAC address of the receiving ESP32. Of course the WiFi hardware must be switched on as well. Here is a code snippet showing how this is done:
```
import network

# A WLAN interface must be active to send()/recv()
sta = network.WLAN(network.WLAN.IF_STA)
sta.active()

mac = sta.config('mac')
print("My MAC address is: ",end="")
for i in range(len(mac)-1):
    print("{:02x}:".format(mac[i]),end="")
print("{:02x}".format(mac[len(mac)-1]))

# create an espnow object
e = ESPNow()
e.active(True)
```
This activates the network hardware, gets and prints the MAC address and enables espnow.