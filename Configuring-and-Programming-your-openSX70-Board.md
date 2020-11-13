The openSX70 platform is highly customizable and has many different settings that change the overall functionality. The process of customization can be confusing for new users who have just had an openSX70 board installed, which is why we have made pre-configured files based on the current PCB versions that exist. These are located in the BUILDS folder in the repository root and contain baseline settings without any experimental features. While the files in the BUILDS folder should be set and forget, you may want to change certain settings in order to get the functionality you want out of your openSX70 board. The aim of this guide is to walk you through the config process and then program the device.

# Setup
The first step in configuring and programming your openSX70 board is to ensure you have the proper software installed. We recommend simply using the [Arduino IDE](https://www.arduino.cc/en/software) to configure and program the board if all you are doing is configuration.

Once you have the Arduino IDE installed on your computer, download a ZIP of the repository from the repo's main page. Unzip it and locate the build you wish to base your configuration on in the BUILDS folder. Run the Arduino IDE and open the opensx70_lib.ino file that is in the build folder you wish to use. This will also open all of the other files in that folder too. You are now set to begin the config process.

# Configuring settings.h
The settings.h file contains most of the important debug and board-specific settings that need to be changed to get the code to work on your specific PCB revision. In the Arduino IDE, open up the settings.h file. We will go through it and configure it section by section.

### Debug
Having too many of these on eats at dynamic memory. We need to set the strings we write over serial to flash memory in the future. In the meantime only have as many of these on as you need to debug your specific issue. Having too many on can either cause it not to program/compile or even lead to instability if you run out of memory while running the software. These should only be on if you are doing any sort of debugging. Turn them off during normal use or else you will have a sluggish device.

Setting Name | Possible values | Description
------------ | --------------- | -----------
DEBUG | 1 , 0 | Turns debug over serial on or off. Required for following debug options.
SIMPLEDEBUG | 1 , 0 | Gives details of non-physical camera operations
ADVANCEDEBUG | 1 , 0 | Higher level of detail than SIMPLEDEBUG. Used to see dongle selectors.
BASICDEBUG | 1 , 0 | Outputs basic camera functions. Mirror up, Mirror down, Shutter closed, etc.
MXDEBUG | 1 , 0 | Multi exp. Debug
LMDEBUG | 1 , 0 | Light Meter (auto exposure) Debug
LMHELPERDEBUG | 1 , 0 | Light meter debug
ROTARYDEBUG | 1 , 0 | Dongle rotary switch debug
STATEDEBUG | 1 , 0 | Debugs and outputs state machine transitions
FOCUSDEBUG | 1 , 0 | Debugs the autofocus of the sonar cameras
FFDEBUG | 1 , 0 | Debugs the fill flash function

### PCB Options
In the PCB options section there are several settings that either need to be commented out or uncommented depending on the board you have. If you have a TSL237T sensor on your board (edwin and older meroe boards) then uncomment the `#define TSL237T` line and comment out the `#define TCS3200` line. Most boards going forward (Meroe C, Land, Sonar boards) should be TCS3200.

The rest of the relevant settings for PCB options are as follows:
Setting Name | Possible values | Description
------------ | --------------- | -----------
S1Logic | HIGH , LOW | HIGH for Sonar cameras, LOW for cameras without sonar.
ALPHA | 1 , 0 | 1 if Alpha model camera, 0 if Sonar. Sets proper pins for the ATMEGA chip. Must be set either 1 or 0. Do not remove.
SONAR | 1 , 0 | 1 if Sonar model camera, 0 if Alpha. Sets proper pins for the ATMEGA chip. Must be set either 1 or 0. Do not remove.
ORIGAMI | 1 , 0 | For old style origami dongle. Keep 0.
ORIGAMIV1 | 1 , 0 | For old style origami dongle. Keep 0.
UDONGLE | 1 , 0 | Should work with both new analogworks "origami" dongle as well as standard Udongle. Keep 1.
DOUBLECLICK | 1 , 0 | Turns the double press for self timer without dongle on or off.
DEBOUNCECOUNT | INT | Number of times the state of a switch must stay the same to be considered pressed/unpressed closed/opened. Default is 5.

### ISO Value Options
Setting Name | Possible values | Description
------------ | --------------- | -----------
ISO_SX70 | INT | SX70 ISO value. This is only used for comparisons. THIS IS NOT THE MAGIC NUMBER.
ISO_600 | INT | 600 ISO value. This is only used for comparisons. THIS IS NOT THE MAGIC NUMBER.
DEFAULT_ISO | ISO_SX70 , ISO_600 | Sets the default ISO. This gets overwritten when using the dongle ISO save feature.

#Configuring Magic Numbers
The "magic numbers" the openSX70 uses for it's meter readings are set in the .h files of whatever senor you have on your board. These will be named generally either TCS3200.h or TSL237T.h.

The magic numbers can be changed if you are experiencing under or overexposure (lower is more sensitive, higher is less). We may begin recommending in the future to adjust the solenoid valve rather than these values.

Setting Name | Possible values | Description
------------ | --------------- | -----------
A100 | INT | The base magic number for SX-70. Default 400 for TCS3200, 950 for TSL237T
A600 | INT | The base magic number for 600. Default 150 for TCS3200, 420 for TSL237T
