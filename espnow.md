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
## The server (sender)
```
# espnow.py: This simple communication program demonstrates the use of espnow
# It uses 2 esp32 boards, one of which is equipped with a push button switch
# When the button is pushed, a message is sent to the other esp32 and its
# user LED goes on
# This is the server part reading the switch and sending the message
# Copyright (c) U. Raich, 22.4.2026
# The program is part of the IoT workshop at the African School of Physics
# It is released under the MIT license

import network
import sys
from espnow import ESPNow
from machine import Pin, Signal
from micropython import const
from time import sleep_ms

SWITCH = const(22)

def print_switch_state(state):
    if state:
        print("Switch is closed")
    else:
        print("Switch is open")
        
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
peer = b'\xb4\xe6\x2d\xe9\x3d\x01' # MAC address of the device to connect to
e.add_peer(peer)

print("The peer's MAC address is: ",end="")
for i in range(len(peer)-1):
    print("{:02x}:".format(peer[i]),end="")
print("{:02x}".format(peer[len(peer)-1]))
      
switch_pin = Pin(SWITCH,Pin.IN, Pin.PULL_UP)
switch = Signal(switch_pin,invert=True)

old_state = switch.value()
print_switch_state(old_state)
e.send(peer,"Starting ...")
       
while True:
    try:
        new_state = switch.value()
        if new_state != old_state:
            old_state = new_state
            print_switch_state(old_state)
            if new_state:
                e.send(peer,"Switch closed")
            else:
                e.send(peer,"Switch open")
        sleep_ms(100)
    except KeyboardInterrupt:
        break
```
First the network and espnow is set up and the client's MAC address is configured in espnow. The switch is configured making use of the MicroPython _Signal_ module taking care of the fact, that the switch delivers an active low signal. Doing this, we receive a '1', when the switch is pressed.
We set up 2 messages, one for the case that the switch is closed, and the other one for the case where it is open.
Then we periodically read the switch and we communicate a state change to the espnow client.
## The client (receiver)
```
# espnow.py: This simple communication program demonstrates the use of espnow
# It uses 2 esp32 boards, one of which is equipped with a push button switch
# When the button is pushed, a message is sent to the other esp32 and its
# user LED goes on
# This is the server part reading the switch and sending the message
# Copyright (c) U. Raich, 22.4.2026
# The program is part of the IoT workshop at the African School of Physics
# It is released under the MIT license

import network
import sys
from espnow import ESPNow
from machine import Pin
from micropython import const
from time import sleep_ms

USER_LED = const(2)

user_led = Pin(USER_LED,Pin.OUT)
user_led.off()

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

host, msg = e.recv()

while True:
    try:
#         user_led.toggle()
#         sleep_ms(500)
        host, msg = e.recv()
        if msg:
            print("From: ",end="")
            for i in range(len(host)-1):
                print("{:02x}:".format(host[i]),end="")
            print("{:02x}".format(host[len(host)-1]),end="")
            print(": ",end="")
            message = msg.decode('ascii')
            print(message)
            if message == "Switch closed":
                user_led.on()
            elif message == "Switch open":
                user_led.off()
            else:
                print("Unknown command")
                
        else:
            print("espnow timeout")
            
    except KeyboardInterrupt:
        break
```
Again we set up the network and espnow. We also configure the GPIO pin driving the LED. Then we wait for espnow messages to come it. e.recv() returns the MAC address of the sender as a bytearray and we can print it. In addition e.recv() returns the message itself, again as a bytearray. This message is converted into a string and interpreted setting the LED correspondingly.