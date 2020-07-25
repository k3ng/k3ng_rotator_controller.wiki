# Introduction

_This is under construction (Goody, K3NG 2020.07.25)_

# Features and Related Options


    #define FEATURE_SATELLITE_TRACKING 

## LCD Display

      OPTION_DISPLAY_SATELLITE_TRACKING_CONTINUOUSLY
      OPTION_DISPLAY_MOON_OR_SUN_OR_SAT_TRACKING_CONDITIONAL

      Setting LCD_MOON_OR_SUN_TRACKING_CONDITIONAL_ROW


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
    \$xxxxxxx           - change current satellite (xxxxxx = satellite name in stored TLE file)


Room to store about 27 satellite TLEs on Arduino Mega with 4K of local variable space free



