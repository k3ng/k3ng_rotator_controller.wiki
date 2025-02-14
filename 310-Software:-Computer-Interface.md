The unit is interfaced to the computer simply using the native Arduino USB port.  Currently Yaesu and Easycom protocols are supported.

To enable Yaesu GS-232A emulation, uncomment this line:

`#define FEATURE_YAESU_EMULATION`

To activate Yaesu GS-232B emulation, also uncomment this line:

`#define OPTION_GS_232B_EMULATION`

To activate Easycom emulation, uncomment just this line:

`#define FEATURE_EASYCOM_EMULATION`

Further information specific to the protocols is subsequent sections.

[Command Reference](https://github.com/k3ng/k3ng_rotator_controller/wiki/820-Command-Reference)

### **NOTE:** if using a terminal emulation app to send serial commands to the rotator controller, the app must append a Carriage Return (CR) and a Line Feed (LF, sometimes referred to a New Line (NL)) to the sent command string.
