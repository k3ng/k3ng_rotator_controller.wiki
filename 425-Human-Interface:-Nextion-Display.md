# Introduction
The K3NG Arduino Rotator Controller support Nextion displays.  As of this writing the Nextion display functionality is in development with 

If you are unfamiliar with Nextion displays, [this is an excellent tutorial](https://randomnerdtutorials.com/nextion-display-with-arduino-getting-started/) on using them with Arduinos.  Some of the steps below are covered in more detail in this tutorial.


# Installation and Configuration
1. Download the [Nextion Arduino Library](https://github.com/itead/ITEADLIB_Arduino_Nextion/archive/master.zip) and place in your Arduino libraries directory.  Unzip the downloaded .ZIP folder which should create an ITEADLIB-Arduino-Nextion-master folder.  Rename the folder from to ITEADLIB_Arduino_Nextion and move to your Arduino IDE installation libraries folder.  Restart your Arduino IDE.

2. Edit NexConfig.h in your Nextion library directory:

    Comment out line 27 as follows:
    ``//#define DEBUG_SERIAL_ENABLE
    
    Comment out line 32 as follows:
    ``//#define dbSerial Serial

    Edit line 37:
    ``#define nexSerial Serial

    Change Serial to whatever Arduino Serial port you're connecting the Nextion display to (probably Serial1 or Serial2)


2. Download and install the [Nextion Editor](https://nextion.itead.cc/).  Note there is no Mac OSX or Linux version.  I run it within Windows 10 on a VirtualBox virtual machine on a MacBook with no issues.

3. Select an HMI file, compile a TFT file, and install on your Nextion display.  This is covered in detail in [this tutorial](https://randomnerdtutorials.com/nextion-display-with-arduino-getting-started/).  Various pre-built HMI files which define the Nextion screen are in the Nextion_HMI_Files directory from the K3NG Arduino Rotator Controller GitHub [download](https://github.com/k3ng/k3ng_rotator_controller).


# Creating or Customizing A Display 



# Notes

Do not attempt to use this display with an Arduino Uno or Nano.  Just.  Don't.  You need a serial port dedicated to the Nextion display serial port, so it would be difficult from a hardware perspective to do.

It is highly recommended to use an external 5 volt power supply to power your Nextion display.  Avoid using the Arduino 5 volt power, unless perhaps you're powering the Arduino with an external power supply and not just USB power.  (I haven't tried this, your mileage may vary, not responsible if you damage something.)

The Nextion display can be used in parallel with an LCD display.  (Not sure why anyone would want to do this, but it can be done.)



