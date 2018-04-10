The software developed for this project has been written predominantly in C++, accessible through github via this link:
https://github.com/SmartMilk/SmartMilk

The scripts contained within the repository serve distinctive purposes, and this page describes the main components (or classes) of each of these scripts, and their purpose towards the overall software. 

_[Note: numeric list (1., 2., etc) specifies the program and its overall purpose; bullet points define the functions contained within that program.]_

## Qt5 Graphical User Interface (GUI)
The programs involved in the design and construction of the Qt5 GUI are listed below:

1. `main.cpp`: constructs the GUI window, calls the `timerEvent()` function every 10ms, and executes the application. 
 
2. `window.h`: contains the variables, classes, and objects needed to build the GUI window (e.g. buttons, labels, plot layout, threshold colours and values, etc) and attach data to the figure.

3. `window.cpp`: contains the implementations of the everything defined in `window.h`. Also defines the shell scripts for accessing prowl scripts, in addition to the function for reading temperature measurements from the DS18B20 probe.

- `shellScript1, shellScript2, and shellScript3`: to send the messages to your phone automatically (as opposed to sending them manually, via the Home page instructions) we defined three shell scripts at the beginning of the window.cpp program, one for each prowl.pl script. The shell scripts act as a bridge between the Perl and C++ programs, and work by accessing their respective prowl scripts using the `perl` command, and then running when a particular condition is satisfied. The appropriate shell script is then called by invoking the `system()` function. 

- `tempreadbuster()`: function for reading the temperature measurements, and storing the values in the `a` pointer variable. Sets up path to DS18B20, opens w1 devices directory, and reads temperature infinitely until program stopped. Closes open w1 files after each iteration to clean up space for next reading.

## Prowl App Communication
The scripts involved in sending and receiving the user-defined messages from the RPi to the smartphone app, respectively, are listed below:

1. `prowl1.pl`: contains ... Called from `shellScript1` when `system(shellScript1);` is executed. 


2. `prowl2.pl`: contains ... Called from `shellScript2` when `system(shellScript2);` is executed.


3. `prowl3.pl`: contains ... Called from `shellScript3` when `system(shellScript3);` is executed.


4. `prowlApiKey.txt`: contains your Prowl API key generated from the website (see Home page). This is accessed by each of the `prowl.pl` scripts for specifying your Prowl account as the location to send the messages to. Copy and paste your own API key into this file.

## Compiling and Running SmartMilk
The project file (`SmartMilk.pro`) is used to compile the git repository for running on your own computer.
This file is required for telling your 'make' compiler how to compile the repository, and specifying what all of the main components central to the application are (e.g. libraries, classes, functions, header files, etc). 

It works through completing the following steps:

- Compile the code using 'qmake'. Type: `qmake SmartMilk.pro`
 
to generate `Makefile`, which instructs the 'make' compiler on how to compile and link the SmartMilk software.

- Now type `make` to use this Makefile to generate `SmartMilk`, the executable file that can now be run from the command-line by typing: `./SmartMilk` 

The program will then start with a quick pop-up of the SmartMilk logo (expertly designed by Alex), and then fire straight into plotting the milk temperature data on the Qt5 interface. 