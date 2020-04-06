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

As of this writing, one HMI display definition files is being developed.

* EVERYTHING - HORIZ - This has all objects that are currently supported by the Arduino rotator controller code and it will likely be the basis for all other versions.  This is used to keep Object IDs across different versions below consistent, and simplify Object ID mappings.  (See below for more on this.)  It will work for azimuth only systems, however the screen layout is not optimal as the up and down buttons disappear but still take up space.  Code is being worked on to optimize the screen layout for azimuth-only systems at runtime.

![](https://user-images.githubusercontent.com/3332720/77953530-749a7b80-729b-11ea-9f89-a469df7cdfd4.jpg)


# Creating or Customizing A Display 

You can create your own displays (HMI files and TFT files for upload to the Nextion hardware) or customize the existing HMI files to your liking.  To save time and effort, it's recommended that you customize one of the provided HMI files in the Nextion_HMI_Files directory as the objects in these display definitions are already mapped in the Arduino code.

Each object in the Nextion display has three key identifiers:

  Page ID
  Object ID
  Object Name

The Arduino addresses each of the objects using these identifiers.  Events that occur in the Nextion display, like button presses are sent back to the Arduino, also using these identifiers.

Mapping of the Nextion display objects is located in the rotator_nextion.h file.  Here are the defines for one object, the tStat textbox object which displays the rotator controller status:

    #define NEXTION_OBJNAME_STATUS "tStat"
    #define NEXTION_OBJID_STATUS 7
    #define NEXTION_PAGE_STATUS 0

The _OBJNAME_ define corresponds to the objname property of the Nextion display object.  The _OBJID_ define is the id property, and the _PAGE_ define is the display page the control appears on.  The first page is page 0.

Unfortunately the current version of the Nextion Editor does not let you modify ObjectIDs.  This is a pain if you create an HMI file from scratch.  The ObjectIDs will be assigned sequentially, and whatever ObjectIDs are assigned by the editor need to be put in the rotator_nextion.h file, updating the _OBJID_ defines.

The provided HMI files contain all of the objects that most users will ever want or need.  Presumably most users can use these files and change fonts, foreground and background colors, screen location, etc. to fit their needs and not have to create new objects and update ObjectID mappings.

# User Contributions

The provided HMI display definition files are examples, fully functional and usable in production.  However, there is so much more than can be done using the Nextion displays, and it's difficult to satisfy everyone's needs.  Creative radio artisans can undoubtedly more elaborate displays that other users may find useful.  If you create a customized display, please consider contributing it so others may benefit from it.  You will receive credit and kudos from your fellow radio artisans.

# Debugging and Troubleshooting

The Nextion library provides some rudimentary debugging.  

Edit NexConfig.h in your Nextion library directory:

Uncomment line 27 as follows:

    #define DEBUG_SERIAL_ENABLE
    
Uncomment line 32 as follows and change Serial to an unused serial port (like Serial1, Serial2, etc.):

    #define dbSerial Serial

Then connect an FTDI friend or other TTL serial to USB device to the Arduino serial port specified above, and connect to a terminal program on your computer.

As of this writing there is no debugging within the K3NG Arduino Rotator Controller Nextion display support code.

# Notes

Do not attempt to use this display with an Arduino Uno or Nano.  Just.  Don't.  You need a serial port dedicated to the Nextion display serial port, so it would be difficult from a hardware perspective to do.

It is highly recommended to use an external 5 volt power supply to power your Nextion display.  Avoid using the Arduino 5 volt power, unless perhaps you're powering the Arduino with an external power supply and not just USB power.  (I haven't tried this, your mileage may vary, not responsible if you damage something.)

The Nextion display can be used in parallel with an LCD display.  (Not sure why anyone would want to do this, but it can be done.)



