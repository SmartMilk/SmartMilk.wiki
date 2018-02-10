# Overview
## The Problem
When sharing a house with lazy flatmates or family members, there are often times when they will leave the milk out of the fridge and forget to put it back in e.g before going out or going to bed, which can lead to the milk being unnecessarily spoiled long before its expiry date.
## The Solution
SmartMilk is a simple but effective embedded programming system that monitors the temperature of the milk in real time, alerting the user's smartphone when the milk has been left out of the fridge for too long. The embedded program uses a custom-built ios app which will also allow the user to input and then track the expiry date of their milk. 

# Hardware

1. Raspberry Pi (Model B Rev 2)
2. DS18B20 Waterproof Temperature Sensor
3. 4.7k pullup resistor
4. Custom PCB (connecting the sensor to the raspberry pi)
5. iPhone running custom ios app
6. Milk container with milk

# Software

1. Raspbian (for programming the raspberry pi)
2. QT (generates a GUI for the PC monitor)
3. XCode (for programming the ios app) 

# How it works
The DS18B20 temperature sensor's probe is placed inside the user's milk carton (ideally this would be a re-usable bottle/container) and monitors the temperature of the milk. The sensor communicates with the raspberry pi (located externally) using Dallas 1-wire communication protocol. Once the temperature of the milk is approaching room temperature, the raspberry pi will, after a certain period of time, alert the user by sending a notification to their smartphone, notifying them on a custom ios app that the milk has reached unsafe temperatures and are at risk of spoiling their milk. As time further passes, 2 further notifications will be sent out: the first reminding the user that the milk is at critically unsafe temperatures, and the second recommending that the user dispose of the milk. We are currently looking into a way to make these time intervals scientifically accurate (as opposed to ballpark estimations) using the temperature and the type of milk to determine when the bacterial growth in the milk reaches unsafe levels.

The communication protocol used in this project has yet to be finalized. Our current thought is to use bluetooth, but the extremely short range of the dongle means communication will be limited (and defeats the purpose of the system). We are looking into communicating with the iphone using wi-fi, but this appears to be quite technically challenging. 

The custom ios app will also allow the user to program in the expiry date of the milk, which the app will then use to remind the user the day before and on the day of expiration to replace their milk. 

Additional graphical output will be sent to a PC monitor which displays the temperature of the milk in real time, and can be configured to display temperature in celsius, farenheit and kelvin. 


