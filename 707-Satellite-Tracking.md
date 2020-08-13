# Introduction

_This is under construction (Goody, K3NG 2020.08.09)_

# Features and Related Options


    #define FEATURE_SATELLITE_TRACKING 

## LCD Display

      OPTION_DISPLAY_SATELLITE_TRACKING_CONTINUOUSLY
      
      OPTION_DISPLAY_SATELLITE_TRACKING_ALTERNATING - LCD display one line that alternates current satellite az/el, AOS date/time, and AOS az/le 

      OPTION_DISPLAY_MOON_OR_SUN_OR_SAT_TRACKING_CONDITIONAL

      #define LCD_MOON_OR_SUN_OR_SAT_TRACKING_CONDITIONAL_ROW 4 
      #define OPTION_DISPLAY_SATELLITE_TRACKING_ALTERNATING_TIME_MS 5000
      #define LCD_DISPLAY_SATELLITE_VISIBLE_NOT_TRACKED_CHAR "~"


# Settings

    #define SATELLITE_UPDATE_POSITION_INTERVAL_MS 5000
    #define SATELLITE_TRACKING_UPDATE_INTERVAL 5000
    #define SATELLITE_AOS_AZIMUTH_MIN 0
    #define SATELLITE_AOS_AZIMUTH_MAX 360
    #define SATELLITE_AOS_ELEVATION_MIN 0
    #define SATELLITE_AOS_ELEVATION_MAX 180

# Pins
    #define satellite_tracking_active_pin 0
    #define satellite_tracking_activate_line 0
    #define satellite_tracking_button 0        // use with a normally open momentary switch to ground

# Commands

    \~                  - satellite tracking status
    \^x                 - activate or deactivate satellite tracking (x: 0 = deactivate, 1 = activate)
    \!                  - erase satellite TLE file area in eeprom
    \@                  - print satellite TLE file area from eeprom
    \#                  - load satellite Keplarian elements file into eeprom
                          DO NOT USE the Arduino IDE Serial Monitor or Termite terminal program (maybe others).  They strip
                          carriage returns and line feeds from pasted text.  You can use PuTTY on Windows, and on
                          Mac/Linux you can use the 'screen' command line program.

    \$xxxxxxx           - change current satellite (xxxxxx = satellite name in stored TLE file)
    \%x[x][x]           - print next x passes of the current satellite (defaults to one with no parm)
    \|                  - list satellites available for tracking

Room to store about 34 satellite TLEs on Arduino Mega with 4K of local variable space free

# Script to Pull TLEs Automagically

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



