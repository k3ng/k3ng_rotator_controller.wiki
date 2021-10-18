## A short description of what some of the variable names are and their meaning

The main sketch _k3ng_rotator_controller.ino_ uses a number of labels to refer to various instances of 'azimuth'.

The following list is the best description of each type that I can deduce.

**analog_az** = analogReadEnhanced(rotator_analog_az); the digital value read from the ADC, in the range 0 - 1023

**raw_azimuth** = float_map(analog_az, configuration.analog_az_full_ccw, configuration.analog_az_full_cw, configuration.azimuth_starting_point, (configuration.azimuth_starting_point + configuration.azimuth_rotation_capability));

**raw_azimuth** could have a value anywhere from 135 to 585 for my 450 degree north centred rotator which has a starting azimuth defined by AZIMUTH_STARTING_POINT_DEFAULT of 135 and AZIMUTH_ROTATION_CAPABILITY_DEFAULT of 450.

**azimuth** (is this also referred to as real_azimuth?) is always a value between 0 and 359. This is what is displayed as the heading.

**apply_azimuth_offset()**;     applies azimuth_offset to raw_azimuth, (but in the code only for negative values of azimuth_offset).

**convert_raw_azimuth_to_real_azimuth();**   for positive values of raw_azimuth, it removes integer multiples of 360 from the raw_azimuth value, otherwise for negative values of raw_azimuth it adds 360 to raw_azimuth;  **real_azimuth** (simply called azimuth) ends up either in the range 135 to 360 or from 0 to 225. **azimuth **is always between 0 and 359.

**analog_az** is the analog value read from the azimuth feedback potentiometer by the ADC. It is in the range 0 to 1023.

**raw_azimuth** is what results when analog_az is mapped into the range of: the rotator starting point, to that starting point plus the rotation capability as per:
configuration.analog_az_full_ccw to configuration.analog_az_full_cw    (0 to 1023) maps to 
configuration.azimuth_starting_point to (configuration.azimuth_starting_point + configuration.azimuth_rotation_capability)  in the range 135 to 585 (135+450)?) for my north centred configuration.

**heading** is a variable used for many non-potentiometer position sensors.

**bearing** is used in calculating satellite position and for the direction to a remote lat/long or maidenhead.

