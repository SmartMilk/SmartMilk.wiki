1. Assessment of the responsiveness of the application in the context of the
task / environment.

-TBD

2. Overall latency permitted between physical event and output (control output
or display of data).

-TBD

3. What is the sampling rate?

-TBD

**Bus Protocol**

Bus Protocol used in this program is Dallas 1-wire rather than the conventional I2C or SPI protocols. The Dallas 1-wire sends temperature readings directly to the raspberry Pi, and unlike I2C and SPI it does not have a clock data line. The Dallas 1-wire device (i.e the DS18B20 temperature sensor) acts as a permanent master and the RPi the slave. Since we do not need precise resolution (in micro/nano or even millisecond) or control in the timing of the temperature readings, we felt that despite being one of the slowest forms of bus protocol, Dallas was an acceptable choice for the project. Another benefit of using Dallas and the DS18B20 sensor is that the sensor probe has a very long wire (about 50cm long) with no level-shifting required, which allows it to be easily physically configured to take direct readings from the milk carton.

5. How many channels?

-TBD

**Low Level Implementation**

Userspace is used over Kernel. Although Kernel is much faster, it is far more complex and it can result in accidentally overwriting important parts of the operating system. As this is our first c++ project, userspace is a no brainer. 

7. Data flow from hardware to GUI to output with data formats, latencies,
processing and conversions.

-TBD

8. Buffering of data: how many samples?

-TBD

9. How does the buffering impact on the realtime performance and how much
latency is introduced?

-TBD

**Postprocessing of Data**

We did not have to implement a realtime filter, so strictly speaking no postprocessing was required. However, we did find that in our realtime GUI plot, the value of the temperature could sometimes be inexplicably multiplied by a factor of 10 or 100, so we had to implement a filter to correct these values. This produced no noticeable latency or increase in processor load. 

11. How many threads are needed and/or how can the load be distributed to
allow a responsive application?

-TBD

12. How to implement the GUI? Permitted refresh rate and latency resulted
from it.

-The GUI is implemented by QT5, which can be viewed on a computer monitor. However, unless you have an interest in monitoring the temperature of your milk in real time, realistically, no GUI is really needed. 
Refresh rate and Latency TBD

13. Structure of the software in classes, associated unit tests to turn it into
reliable software

-TBD

**Team Structure**

Our team is comprised of 2 members, Alexander Jamieson and Calum MacLellan. Neither have any particular expertise in these sort of projects, so we split working on the code 50-50, swapping using the pi every few days. Alexander handles coding involving data acquisition from the temperature sensor and constructing the hardware for the system, while Calum is more focused on Prowl communication with the iPhone. We both have equal involvement in the GUI development. 

**Time division between hardware, software and debugging**

The hardware aspect (materials, circuit, PCB) of the project was fairly basic and so that was our main focus at the beginning of the project. Once that was dealt with, the remainder of the project has been a continuous cycle of software-debugging-software etc. etc. In general, we would both be responsible for debugging our own code and not each others'. However, in our bi-weekly meetings we often came together to co-write and debug code for our GUI. 

**Version Control Software**

Unsurprisingly, we used Git as our source of version control. Once we successfully managed to implement a working GUI, we named our first .exe file SmartMilkv1, and each successive version that implemented a new working feature was named SmartMilkv2, SmartMilkv3 etc, with the final version to be named SmartMilkX. In hindsight, this was a poor choice of version numbering (since each iteration was not actually anywhere near complete) and in any future projects we would name them SmartMilkv0.1.1. Major updates would be confined to the 0.[] and minor confined to 0.0.[], and the final version just being SmartMilkv1. 

**Publication of our project**

Aside from Github, we have our own twitter: [click here!](https://twitter.com/SmartMilk_RPi)
On our twitter we will provide a link to our github and the youtube video once it comes out, and tweet once the project is complete. Our measurement of success won't be something superficial like "number of retweets" or "youtube hits", but rather someone telling us they used the project and found it beneficial. Of course, being featured on a programming blog like hackaday would also be an indicator that we did well. 

**Self-Evaluation of the application**

-As our first embedded programming project, we were very proud of being able to create a system that achieved its key functionality, which was to alert the user via their Smartphone that their milk had been left out of the fridge. We realize that while using this project may not actually save users a whole lot of money (cost of buying materials for the system including a RPi would be about £30, vs. a new carton of milk for £2), we believe in an important non-financial value in the frustration of having lost a perfectly good carton of milk and the inconvenience of having to buy another. While we do regret not being able to enlarge the scope of our project (for instance, we had thoughts about implementing a nitrogen gas delivery system which would be able to keep the milk fresh, which was not possible due to logistical and financial reasons) , we feel that because our project can be so easily replicated, this is a huge benefit; anyone who is looking to get into embedded programming for practical purposes can use our project as a good starting point. 