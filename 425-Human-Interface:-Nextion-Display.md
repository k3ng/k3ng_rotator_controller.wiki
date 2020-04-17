# Introduction

The K3NG Arduino Rotator Controller support Nextion displays.  As of this writing the Nextion display functionality is in development on a Nextion NX4832TO35 3.5" display.

If you are unfamiliar with Nextion displays, [this is an excellent tutorial](https://randomnerdtutorials.com/nextion-display-with-arduino-getting-started/) on using them with Arduinos.  Some of the steps below are covered in more detail in this tutorial.


# Installation and Configuration

1. Download the [Nextion Arduino Library](https://github.com/itead/ITEADLIB_Arduino_Nextion/archive/master.zip) and place in your Arduino libraries directory.  Unzip the downloaded .ZIP folder which should create an ITEADLIB-Arduino-Nextion-master folder.  Rename the folder from to ITEADLIB_Arduino_Nextion and move to your Arduino IDE installation libraries folder.  Restart your Arduino IDE.

2. Edit NexConfig.h in your Nextion library directory:

Comment out line 27 as follows:

    //#define DEBUG_SERIAL_ENABLE
    
Comment out line 32 as follows:

    //#define dbSerial Serial

Edit line 37:

    #define nexSerial Serial

Change Serial to whatever Arduino Serial port you're connecting the Nextion display to (probably Serial1 or Serial2)

3. Change the following lines in NexHardware.cpp from:

    dbSerialBegin(9600);
    nexSerial.begin(9600);

To:

    dbSerialBegin(115200);
    nexSerial.begin(115200);  


4. Download and install the [Nextion Editor](https://nextion.itead.cc/).  Unfortunately there is no Mac OSX or Linux version.  I run it within Windows 10 on a VirtualBox virtual machine on a MacBook with no issues.  You can skip installing Nextion Editor if you want to use a pre-compiled TFT file and aren't going to customize your display (see next step).

5. Select an HMI file, compile a TFT file, and install on your Nextion display.  This is covered in detail in [this tutorial](https://randomnerdtutorials.com/nextion-display-with-arduino-getting-started/).  Various pre-built HMI files which define the Nextion screen are in the [Nextion](https://github.com/k3ng/k3ng_rotator_controller/tree/master/k3ng_rotator_controller/Nextion) directory from the K3NG Arduino Rotator Controller GitHub [download](https://github.com/k3ng/k3ng_rotator_controller).  The Nextion_HMI_Files directory also contains font .ZI files and pre-compiled TFT files.

6. Uncomment this line in your features file and save (default file: [rotator_feature.h](https://github.com/k3ng/k3ng_rotator_controller/blob/master/k3ng_rotator_controller/rotator_features.h) )

    #define FEATURE_NEXTION_DISPLAY 

7. Physically connect your Nextion display to the Arduino.  Be sure to use the correct Serial port and pair TX to RX and vice versa.  (The tutorial linked to above describes this.)

8. Compile and upload the code to the Arduino.  Shortly after boot up the Nextion display should show "K3NG Rotator Controller" at the top of the screen.  If the top of the screen is blank something is wrong (obviously).

# HMI Files

As of this writing, one HMI display definition file is being developed.  This contains the foundational API variables for building customized displays.

![](https://user-images.githubusercontent.com/3332720/77953530-749a7b80-729b-11ea-9f89-a469df7cdfd4.jpg)


# Creating or Customizing A Display 

This is under construction as an API is being developed to make this easier for mere mortals to customize and create displays.

API Variables

    vRCAPIv     Integer               The Arduino Rotator Controller's API version
    vAz         String[6]             The real azimuth heading in degrees (0 - 360)
    vEl         String[6]             The elevation in degrees (0 - 180)
    vClk        String[13]            The clock time
    vGPS        String[16]            GPS Status
    vGrid       String[6]             Grid Locator
    vCrd        String[25]            Coordinates
    gSC         Integer, Bit Mapped   System Capabilities
                                        Bit Values
                                           GS_232A 1
                                           GS_232B 2
                                           EASYCOM 4
                                           DCU_1 8
                                           ELEVATION 16
                                           CLOCK 32
                                           GPS 64
                                           MOON 128
                                           SUN 256
                                           RTC 512


# User Contributions

The provided HMI display definition files are examples, fully functional and usable in production.  However, there is so much more than can be done using the Nextion displays, and it's difficult to satisfy everyone's needs.  Creative radio artisans can undoubtedly more elaborate displays that other users may find useful.  If you create a customized display, please consider contributing it so others may benefit from it.  You will receive credit and kudos from your fellow radio artisans.

# Debugging and Troubleshooting

Uncomment the following lines in rotator_debug_log_activation.h:

    #define DEBUG_NEXTION_DISPLAY
    #define DEBUG_NEXTION_DISPLAY_SERIAL

# Notes

Do not attempt to use this display with an Arduino Uno or Nano.  Just.  Don't.  You need a serial port dedicated to the Nextion display serial port, so it would be difficult from a hardware perspective to do.

It is highly recommended to use an external 5 volt power supply to power your Nextion display.  Avoid using the Arduino 5 volt power, unless perhaps you're powering the Arduino with an external power supply and not just USB power.  (I haven't tried this, your mileage may vary, not responsible if you damage something.)

The Nextion display can be used in parallel with an LCD display.  (Not sure why anyone would want to do this, but it can be done.)



