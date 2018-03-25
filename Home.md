# Overview
## The Problem
When sharing a house with lazy flatmates or family members, there are often times when they will leave the milk out of the fridge and forget to put it back in (e.g before going out or going to bed), which can lead to the milk being unnecessarily spoiled long before its expiry date. According to the Food and Drug Administration (FDA), the proliferation of the harmful bacteria that cause this is most enhanced when pasteurised milk has been left out at room temperature for more than 2 hours [1].   
## The Solution
SmartMilk is a simple, but effective embedded programming system that monitors the temperature of the milk in real time, alerting the user's smartphone when the milk has been left out of the fridge for too long. 

# How it works
The temperature sensor's probe is placed inside the user's milk container (ideally this would be a re-usable bottle/container) and monitors the temperature of the milk. The sensor communicates with the RPi (located externally) using Dallas 1-wire communication protocol. When certain milk temperature measurements are recorded, the RPi will alert the user by sending specific notifications to their smartphone on the condition of their milk via the Prowl app. This all starts when the user leaves their milk out of the fridge. 

Three messages will be communicated to the user's phone:
1. After 30 minutes, a message will be sent to warn the user that they have left their milk out of the fridge, and prompt them to put it back. This message is for those still at home who have merely forgotten about the milk. 
2. When the milk has reached room temperature, the user will receive another notification warning them that they now have two hours to return it to the fridge.
3. The final message will inform the user that their milk has been at room temperature for two hours, and that they should throw it out and buy more (as its highly recommended not to drink such milk!). 
 
Additional graphical output will be sent to a PC monitor which uses Qt5 to display the temperature of the milk (Tmilk) in real time, with buttons for displaying temperature in Celsius or Farenheit. The overall system can be viewed in the diagram below.

![alt text](https://github.com/SmartMilk/SmartMilk/blob/master/pics/smartmilkDiagram.png)
Figure 1: Schematic of SmartMilk

# Hardware
1. Raspberry Pi (Model B Rev 2)
2. DS18B20 Waterproof Temperature Sensor
3. 4.7k Ohm pullup resistor
4. Custom PCB (connecting the sensor to the raspberry pi)
5. Smartphone (an iPhone is best suited, but communication with an Android or Windows phone is also possible) 
6. Milk in a container 

# Configuring the RPi 
The following libraries and packages need to be installed on to your Pi: 
1. Qt5:
`sudo apt-get install qtdeclarative5-dev-tools libqwt-qt5-dev`
2. Prowl dependencies:
`sudo apt-get install libwww-perl`
3. Linux display server:
`sudo apt-get install xorg`

# Getting the RPi-iPhone communication working
## Command-line test
For this project the 'Prowl' app was used, which sends messages to the iPhone automatically upon certain temperature measurements. To get this up and running, you need to do a quick command-line test run first to make sure it's all working. 
###  Phone
First you'll need to get Prowl on your smartphone:
- go to https://www.prowlapp.com and create a prowl account (username and password).
- generate an API key (for linking the RPi and phone). This makes sure you send notifications to the right phone!
- download Prowl from app store (price: £2.99) onto your iOS device.
- open the app and log in using credentials.

### RPi
We utilise the perl script written for the Prowl application (written and developed by Zachary West: see description in the perl script), and have edited the original script to send three distinctive messages.

 From your pi's home directory:
- Make sure the perl scripts are authorised and executable (see README.md).
- Take a note of the API key (from https://www.prowlapp.com/api_settings.php) and copy and paste it into the prowlApiKey.txt file. 
- The last thing is now to send a test message to your phone from the RPi command-line. For the first message, run the first perl script using:

```
cd Prowl_Scripts
./prowl1.pl
```

After a few seconds, you should get a message on the RPi command line: “Notification successfully posted.”, closely followed by a notification on your iPhone - DONE! All of your notifications can be viewed from the app. 

##  Automatic Prowl notifications 
The previous section is merely for making sure the perl script can perform a basic communication with the phone app. This was, however, done manually from the RPi's command-line. This section walks through how to make the perl script send notifications from the main program automatically. 

### Specify options
You can access the `prowl.pl` scripts to specify the message contents from the `nano` editor. We have defined these within three separate scripts (prowl1, prowl2 and prowl3) for each of the three messages, but you're free to change them as you see fit. Do this from the `$options` commands. 

### Shell scripts
describe the process for getting the shell scripts to work from the cmd line (initial test: make exec, then run ./shellscript.sh). now that this works, you'll know it'll work when the .cpp program calls system(); to execute it automatically.

# Software description
Outline how all of the code works, and each of the functions.

**add flowchart showing how the code works at each step**

# Team Roles
Alexander Jamieson - Data Acquisition, Hardware, GUI, Debugging

Calum MacLellan - Communication, GUI, Wiki handling, Debugging

# References
[1] FDA 

[2] WHO