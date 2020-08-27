# Introduction

This is under construction and consists mainly of notes and copy-and-paste information.  I intend to complete this documentation and release a video describing the functionality in detail.

Goody, K3NG 2020.08.27

The K3NG Arduino Rotator Controller has the capability to track satellites realtime. 

# Quickstart

1.  Hardware - You need an Arduino Mega or similar platform.  Don't even try this with an Uno or Nano.  (No, don't even for support for these.)

2.  Software - Enable FEATURE_SATELLITE_TRACKING in your features and options file.  Compile, and upload to your Arduino.

3.  The Arduino will boot up as normal.  The first time you run the software with satellite tracking, it will load up a hardcoded Two Line Element (TLE) from code and write it to EEPROM.  The satellite is called AO7TEST, and is the venerable AO-7 satellite.  (_Please be aware the age of the TLE data and the accuracy of the tracking of AO-7 will vary depending on when you downloaded the code and how recently the hardcoded TLE in the Arduino code was updated.  The hardcoded AO7TEST TLE data is intended only to bootstrap the unit initially and give you the ability to test out the functionality immediately, prior to loading a real TLE file_)

4.  You can see the current status of the current satellite (AO7TEST) by running the \~  (backslash, tilde) command in the CLI (serial interface).  Running it without parameters prints the status once.  Provide a number as an argument will cause the command to periodically print the status every X seconds. For example, \~5 would cause the unit to print out the status every 5 seconds.  Running the \~ command again will cause one more print out and cease the periodic status print outs.

5.  The list of satellites loaded can be viewed with the \| (backslash, pipe) command.  Upon first boot with the satellite tracking functionality you will see only the AO7TEST satellite.  The satellite azimuth, elevation, latitude, longitude, next AOS time, and next LOS are displayed.  

6.  You can load TLEs into the controller using the \# command.  TLE Loading is described in more detail below.

7.  Change the current satellite using the \$.  Examples: \$AO-07   \$NO-44  \$MAX VALIER SAT.  Names can be matched using just four characters.  Example: \$AO-0

8.  To initiate tracking, issue the \^1 command.  To stop tracking, issue a \^0 command, or the Yaesu S command, or any other command that initiates manual rotation, rotation to a heading, or moon or sun tracking.  Hitting a rotation button will also deactivate satellite tracking.
I
# Features and Related Options


    #define FEATURE_SATELLITE_TRACKING 

## LCD Display

      OPTION_DISPLAY_SATELLITE_TRACKING_CONTINUOUSLY
      
      OPTION_DISPLAY_SATELLITE_TRACKING_ALTERNATING - LCD display one line that alternates current satellite az/el, AOS date/time, and AOS az/le 

      OPTION_DISPLAY_MOON_OR_SUN_OR_SAT_TRACKING_CONDITIONAL

      #define LCD_MOON_OR_SUN_OR_SAT_TRACKING_CONDITIONAL_ROW 4 
      #define OPTION_DISPLAY_SATELLITE_TRACKING_ALTERNATING_TIME_MS 5000
      #define LCD_DISPLAY_SATELLITE_VISIBLE_NOT_TRACKED_CHAR "~"

## Nextion Touch Display

Satellite tracking is fully suported on the Nextion display (FEATURE_NEXTION_DISPLAY).  No special settings are needed to enable this, the Nextion will recognize the presence of the satellite tracking feature and will enable the corresponding screen during boot up.

# Settings

    #define SATELLITE_UPDATE_POSITION_INTERVAL_MS 5000
    #define SATELLITE_TRACKING_UPDATE_INTERVAL 5000
    #define SATELLITE_AOS_AZIMUTH_MIN 0
    #define SATELLITE_AOS_AZIMUTH_MAX 360
    #define SATELLITE_AOS_ELEVATION_MIN 0
    #define SATELLITE_AOS_ELEVATION_MAX 180

_(TODO: Need to update this, include VT100 emulation option)_

# Pins
    #define satellite_tracking_active_pin 0
    #define satellite_tracking_activate_line 0
    #define satellite_tracking_button 0        // use with a normally open momentary switch to ground

# Commands

    \|xxx               - list all satellites with current azimuth, elevation, latitude, longitude, and next AOS and LOS times
                            xxx = seconds between period reports (optional)
    \~xxx               - current satellite tracking status; xxx = seconds between period reports (optional)
    \^x                 - activate or deactivate satellite tracking (x: 0 = deactivate, 1 = activate)
    \!                  - erase satellite TLE file area in eeprom
    \@                  - print satellite TLE file area from eeprom
    \#                  - load satellite Keplarian elements file into eeprom
                            DO NOT USE the Arduino IDE Serial Monitor or Termite terminal program (maybe others).  They strip
                            carriage returns and line feeds from pasted text.  You can use PuTTY on Windows, and on
                            Mac/Linux you can use the 'screen' command line program.

    \$xxxxxxx           - change current satellite (xxxxxx = satellite name in stored TLE file)
    \%x[x][x]           - print next x passes of the current satellite (defaults to one with no parm)




# Loading TLEs and General Operation

Two Line Elements, or TLEs can be loaded into the system using the \# command.  TLEs define the orbit of satellites and are used to predict their position at any given time.  TLEs are stored in the EEPROM, are non-volatile, and remain across reboots.

TLEs look like this:

    AO-07
    1 07530U 74089B   20233.79932519 -.00000039  00000-0  38858-4 0  9997
    2 07530 101.8053 203.1944 0011782 239.9463 182.3764 12.53644665 94290

They are updated regularly and you should refresh your TLEs every week or two to ensure that you have the latest data for the satellites you want to track.  Old TLEs may produce inaccurate results.  A good description of TLEs and satellite orbital mechanics is [here](https://en.wikipedia.org/wiki/Two-line_element_set).

The process for loading TLEs is as follows.

1.  Download bare TLEs into a text file.  [AMSAT](https://en.wikipedia.org/wiki/Two-line_element_set) is a good source for amateur radio related satellites.  Note that the TLEs ned to be [bare](https://en.wikipedia.org/wiki/Two-line_element_set) TLEs and not the ones that contain any headers like [these](https://www.amsat.org/amsat/ftp/keps/current/nasa.all).

2.  Use a terminal program like PuTTY or Termite on Windows, or screen in the command prompt on Linux/BSD/MacOS.  The Arduino serial monitor WILL NOT WORK for this uploading operation because it strips carriage returns and line feeds from pasted text.  Don't try it.  It will not work.

3.  Issue the \# command on the Arduino command line interface.  You will see a prompt to begin pasting the lines.

4.  Paste the TLE file lines, in groups of about five to ten satellites.  On a Mega you will definitely not be able to paste the entire set of TLEs at once as the serial buffer will overrun.  I've had reports that you can on the Teensy.  I tend to load the Mega like so:

    AO-07
      1 07530U 74089B   20233.79932519 -.00000039  00000-0  38858-4 0  9997
      2 07530 101.8053 203.1944 0011782 239.9463 182.3764 12.53644665 94290
      UO-11
      1 14781U 84021B   20233.78519042  .00000041  00000-0  11051-4 0  9999
      2 14781  97.5902 242.5586 0008363   0.8591 359.2636 14.83185413962368
      LO-19
      1 20442U 90005G   20233.40271911 -.00000006  00000-0  14411-4 0  9993
      2 20442  98.6958 180.8820 0011243 332.1305  27.9276 14.32958680597778
      HUBBLE
      1 20580U 90037B   20233.50489622  .00000348  00000-0  10155-4 0  9991
      2 20580  28.4690 256.0165 0002942  63.4891  70.2416 15.09419185465748
      MET-2/21
      1 22782U 93055A   20233.00753295  .00000055  00000-0  36033-4 0  9993
      2 22782  82.5508 183.1511 0023742  58.6568  10.8677 13.83827975362101
      AO-27
      1 22825U 93061C   20233.74080456 -.00000025  00000-0  84880-5 0  9993
      2 22825  98.9251 237.8152 0008295 182.7400 177.3737 14.30090786403278
      <enter>
      IO-26
      1 22826U 93061D   20233.78209686 -.00000018  00000-0  11048-4 0  9993
      2 22826  98.9191 237.7972 0009043 171.0546 189.0798 14.30426991403497
      FO-29
      1 24278U 96046B   20233.35074512  .00000009  00000-0  45819-4 0  9995
      2 24278  98.5880 334.8325 0349870 209.2467 148.8678 13.53099405185771
      NOAA-15
      1 25338U 98030A   20233.35631408  .00000032  00000-0  31962-4 0  9991
      2 25338  98.7142 258.0717 0011543  78.8303 281.4174 14.25986070158347
      GO-32
      1 25397U 98043D   20233.11879115 -.00000021  00000-0  10064-4 0  9992
      2 25397  98.7307 174.1422 0000654 173.8002 186.3185 14.23688971148834
      ISS
      1 25544U 98067A   20240.87522716  .00016717  00000-0  10270-3 0  9047
      2 25544  51.6411 353.7013 0001805  60.0450 300.0879 15.49175605  3127
      NO-44
      1 26931U 01043C   20232.99931700 -.00000032  00000-0  19573-4 0  9991
      2 26931  67.0531 338.4074 0006158 275.0912  84.9486 14.30584748986231
      <enter>


...and so on.

5.  The upload will automatically terminate if there has been 20 seconds of serial port inactivity, double return was sent, or the end of the EEPROM is reached.  You will receive a message that the file has been saved.  If you did hit the end of the EEPROM, you will receive a message that the file was truncated.  Do not worry, the TLE will still work fine if it is truncated.

6.  Run the \@ command to view the currently stored TLE file.  It should look like what you pasted, however necessary data on TLE line 1 is not stored in order to save space and give you room for more TLEs.  It will look like this:

      AO-07
      1 07530U 74089B   20233.79932519 -.00000039 
      2 07530 101.8053 203.1944 0011782 239.9463 182.3764 12.53644665 94290
      UO-11
      1 14781U 84021B   20233.78519042  .00000041 
      2 14781  97.5902 242.5586 0008363   0.8591 359.2636 14.83185413962368
      LO-19
      1 20442U 90005G   20233.40271911 -.00000006 
      2 20442  98.6958 180.8820 0011243 332.1305  27.9276 14.32958680597778

7.  If you were running with the default hardcoded AO7TEST TLE, the system will automatically load up the first satellite in the saved TLE and make it the current satellite.

8.  You can switch to any satellite in the TLE file (view with the \@ or \| commands) using the \$ command.  The current satellite is stored in the non-volatile EEPROM configuration within 30 seconds of changing it.

9. All tracking operations are performed on the current satellite.  The current satellite can be viewed with the \~ command, in the debug log \D, or appears in bold in the \| command if the VT100 terminal emulation option is enabled.

There is room to store about 34 satellite TLEs on an Arduino Mega wiwhich has 4K of EEPROM.  You do not need to erase the EEPROM TLE file store area prior to uploading new TLEs, but you can erase the area with the \! command.


# Satellite Data Updating Algorithm

Here are details on how the K3NG Rotator Controller initializes the satellite tracking subsystem and updates satellite data:
 
1.  The system waits 4 seconds before initializing the satellite “subsystem”.   A lot of other stuff going on with the controller in the beginning.
2.  Load up the satellite data array with the names of the satellites from the TLE file in EEPROM.  If the TLE file area is empty or there are no valid satellites, default to a hardcoded TLE called AO7TEST and write the TLE to EEPROM.  Change the current satellite to whatever is stored in the configuration from EEPROM from the previous runtime.
3.  Calculate az, el, lat, long, next AOS, and next LOS for the current satellite at low (120 second) resolution
4.  Calculate az, el, lat, long, next AOS, and next LOS for each satellite in the array, sequentially, at low (120 second) resolution.
5.  Update the order of the array based on AOS status, and next event time.
6.  Continually perform updates to the data array:

6a. If the satellite next AOS is within 1 hour, recalculate the next AOS/LOS at high resolution (10 second) resolution.

6b. If the satellite next AOS is within the next 3 hours, recalculate the next AOS/LOS at medium (30 second) resolution.

6c. If the satellite doesn’t meet any of the over criteria, just recalculate the az, el, lat, and long

6d. If a satellite got tagged with a terminated calculation (see below), calculate it at low (120 second) resolution.
Update the order of the array based on AOS status, and next event time.

 
Additionally, there is “calculation resolution throttling” in the satellite data calculation routine:
 
1.  If a high resolution calculation has been running for more than 1 second, drop down to medium resolution.

2.  If a medium resolution calculation has been running for more than 5 seconds, drop down to low resolution.

3.  If a calculation has been running for more than 10 seconds, terminate it.
 
Higher resolution times mean more calculation iterations to get to a result and more execution time, however the resulting time calculation is naturally more accurate.  An effect of this throttling is that you’ll get very accurate time predictions for times closer in future than ones further out.  So, an upcoming AOS in the next few hours will usually be within 10 seconds of what Gpredict or another computer program will predict.  The corresponding LOS time or an AOS or LOS time for tomorrow will have lower resolution and may differ as much as 30 or 120 seconds, but it’s good enough to know a general time for passes you have tomorrow.  Most folks only watch the clock seconds when they’re waiting for a satellite to pop up over the horizon

# Script to Pull TLEs Automagically

This script should work on most any Unix variant including Linux, BSD, and the MacOS terminal.

    #!/bin/sh
    rm nasabare.txt
    wget https://www.amsat.org/tle/current/nasabare.txt
    grep -A 2 AO-07 nasabare.txt > tles.txt
    grep -A 2 AO-27 nasabare.txt >> tles.txt
    grep -A 2 AO-73 nasabare.txt >> tles.txt
    grep -A 2 AO-91 nasabare.txt >> tles.txt
    grep -A 2 AO-92 nasabare.txt >> tles.txt
    grep -A 2 AO-95 nasabare.txt >> tles.txt
    grep -A 2 ISS nasabare.txt >> tles.txt
    grep -A 2 Max nasabare.txt >> tles.txt
    grep -A 2 FO-29 nasabare.txt >> tles.txt
    grep -A 2 NO-44 nasabare.txt >> tles.txt
    grep -A 2 RS-44 nasabare.txt >> tles.txt
    grep -A 2 CAS-4A nasabare.txt >> tles.txt
    grep -A 2 CAS-4B nasabare.txt >> tles.txt
    grep -A 2 SO-50 nasabare.txt >> tles.txt
    grep -A 2 IO-86 nasabare.txt >> tles.txt
    grep -A 2 EO-88 nasabare.txt >> tles.txt
    grep -A 2 PO-101 nasabare.txt >> tles.txt
    grep -A 2 XW-2A nasabare.txt >> tles.txt
    grep -A 2 XW-2C nasabare.txt >> tles.txt
    grep -A 2 XW-2C nasabare.txt >> tles.txt
    grep -A 2 XW-2D nasabare.txt >> tles.txt
    grep -A 2 XW-2E nasabare.txt >> tles.txt
    grep -A 2 XW-2F nasabare.txt >> tles.txt
    cat tles.txt



