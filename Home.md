# Overview
## The Problem
When sharing a house with lazy flatmates or family members, there are often times when they will leave the milk out of the fridge and forget to put it back in e.g before going out or going to bed, which can lead to the milk being unnecessarily spoiled long before its expiry date.
## The Solution
SmartMilk is a simple but effective embedded programming system that monitors the temperature of the milk in real time, alerting the user's smartphone when the milk has been left out of the fridge for too long. 

# Hardware

1. Raspberry Pi (Model B Rev 2)
2. DS18B20 Waterproof Temperature Sensor
3. 4.7k pullup resistor
4. Custom PCB (connecting the sensor to the raspberry pi)
5. Smartphone (an iPhone is best suited, but communication with an android or Windows phone is also possible) 
6. Milk in a container 

# How it works
The DS18B20 temperature sensor's probe is placed inside the user's milk carton (ideally this would be a re-usable bottle/container) and monitors the temperature of the milk. The sensor communicates with the RPi (located externally) using Dallas 1-wire communication protocol. When certain milk temperature measurements are recorded, the RPi will alert the user by sending specific notifications to their smartphone on the condition of their milk. This all starts when the user leaves their milk out of the fridge. 

Three messages will be communicated to the user's phone:
1. After 30 minutes, a message will be sent to warn the user that they have left their milk out of the fridge, and prompt them to put it back. This message is for those still at home who have merely forgotten about the milk. 
2. When the milk has reached room temperature, the user will receive another notification. According to the Food and Drug Administration (FDA), leaving milk at room temperature for more than 2 hours will . and 
3. The final message will inform the user that their milk has been at room temperature for two hours. 

Communication is delivered in two ways. The default communication will be to send an e-mail to the user, which allows this device to be compatible with Android and Windows phones. The software also offers communication via the prowl app to iPhone users, which will make communication more immediate (and more flashy). The pi will need a wi-fi connection in order to communicate. 

Additional graphical output will be sent to a PC monitor which uses QT5 to display the temperature of the milk in real time, and can be configured to display temperature in celsius and farenheit. 

# Getting the RPi-iPhone communication working
For this project the 'Prowl' app was used, which sends messages to the iPhone automatically upon certain temperature measurements. To get this up and running, you need to do a quick command-line test run first to make sure it's all working. 
## iPhone/android
First you'll need to get Prowl on your phone:
- go to https://www.prowlapp.com and create a prowl account (username and password).
- generate an API key (for linking the RPi and phone). This makes sure you send notifications to the right phone!
- download Prowl from app store (price: £2.99) onto iOS device.
- open the app and log in using credentials.

## RPi
We utilise the perl script written for the Prowl application (written and developed by Zachary West: see description in the perl script). From your pi's home directory:
- Install perl library dependencies onto your RPi for the perl script to run. Type: 

`sudo apt-get install libwww-perl`
- Make sure the perl script is authorised and executable by typing:

`sudo chmod u+x prowl.pl `
- Take a note of the API key (from https://www.prowlapp.com/api_settings.php) and put into a .txt file: 
    - you can do this by creating a .txt file on the RPi command-line using:

`    touch prowlApiKey.txt`
    - now type that API key into the text editor and save.
- The last thing is now to send a test message to your phone from the RPi command-line using:

`./prowl.pl -apikeyfile=prowlApiKey.txt -event="Test" -notification="Hello from RasPi"`

After a few seconds, you should get a message on the RPi command line: “Notification successfully posted.”, closely followed by your specified event and notification on your iPhone - DONE!

# Automatic Prowl notifications 
The previous section 


