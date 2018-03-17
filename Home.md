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
The DS18B20 temperature sensor's probe is placed inside the user's milk carton (ideally this would be a re-usable bottle/container) and monitors the temperature of the milk. The sensor communicates with the raspberry pi (located externally) using Dallas 1-wire communication protocol. Once the temperature of the milk is approaching room temperature, the raspberry pi will, after a certain period of time, alert the user by sending a notification to their smartphone, notifying them that the milk has reached unsafe temperatures and are at risk of spoiling their milk. As time further passes, 2 further notifications will be sent out: the first reminds the user that the milk is at critically unsafe temperatures, and the second recommends that the user dispose of the milk. We are currently researching and experimenting on making the time intervals between notifications as accurate as possible. 

Communication is delivered in two ways. The default communication will be to send an e-mail to the user, which allows this device to be compatible with Android and Windows phones. The software also offers communication via the prowl app to iPhone users, which will make communication more immediate (and more flashy). The pi will need a wi-fi connection in order to communicate. 

Additional graphical output will be sent to a PC monitor which uses QT5 to display the temperature of the milk in real time, and can be configured to display temperature in celsius and farenheit. 

# Getting the RPi-iPhone communication working
For this project the 'Prowl' app was used, which sends messages to the iPhone automatically upon certain temperature measurements. To get this up and running, you need to do a quick test run first. 
## iPhone/android
- go to https://www.prowlapp.com and create a prowl account (username and password).
- generate an API key (for linking the phone to pi).
- download prowl app from app store onto iOS device (price: £2.99).
- login using credentials.

## RPi
From your home directory:
- Install perl library dependencies onto pi for perl script to run: 

`sudo apt-get install libwww-perl`
- Make sure the perl script is authorised and executable:

`sudo chmod u+x prowl.pl `
- Now type `./prowl.pl` to see a list of command line options for the script.
- Take a note of the API key (from https://www.prowlapp.com/api_settings.php) and put into a .txt file: 
    - you can do this by creating a .txt file on the RPi command line using:

`    touch prowlApiKey.txt`
    - now type that API key into the text editor and save.
- The last thing is now to send a test message to your phone from the RPi command line using:

`./prowl.pl -apikeyfile=prowlApiKey.txt -event="Test" -notification="Hello from RasPi"`

after a few seconds, you show get a message on the RPi command line “Notification successfully posted.”, closely followed by a notification on your iPhone. DONE!
