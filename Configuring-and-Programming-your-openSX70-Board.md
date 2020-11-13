The openSX70 platform is highly customizable and has many different settings that change the overall functionality. The process of customization can be confusing for new users who have just had an openSX70 board installed, which is why we have made pre-configured files based on the current PCB versions that exist. These are located in the BUILDS folder in the repository root and contain baseline settings without any experimental features. While the files in the BUILDS folder should be set and forget, you may want to change certain settings in order to get the functionality you want out of your openSX70 board. The aim of this guide is to walk you through the config process and then program the device.

# Setup
The first step in configuring and programming your openSX70 board is to ensure you have the proper software installed. We recommend simply using the [Arduino IDE](https://www.arduino.cc/en/software) to configure and program the board if all you are doing is configuration.

Once you have the Arduino IDE installed on your computer, download a ZIP of the repository from the repo's main page. Unzip it and locate the build you wish to base your configuration on in the BUILDS folder. Run the Arduino IDE and open the opensx70_lib.ino file that is in the build folder you wish to use. This will also open all of the other files in that folder too. You are now set to begin the config process.

# Configuring settings.h
The settings.h file contains most of the important debug and board-specific settings that need to be changed to get the code to work on your specific PCB revision. 

### Debug
Having too many of these on eats at dynamic memory. We need to set the strings we write over serial to flash memory in the future. In the meantime only have as many of these on as you need to debug your specific issue. Having too many on can either cause it not to program/compile or even lead to instability if you run out of memory while running the software.

Setting Name | Possible values | Description
------------ | --------------- | -----------
DEBUG | 1 , 0 | Turns debug over serial on or off. Required for following debug options.
SIMPLEDEBUG | 1 , 0 | Gives details of non-physical camera operations
ADVANCEDEBUG | 1 , 0 | Higher level of detail than SIMPLEDEBUG. Used to see dongle selectors.
BASICDEBUG | 1 , 0 | Outputs basic camera functions. Mirror up, Mirror down, Shutter closed, etc.
MXDEBUG | 1 , 0 | Multi exp. Debug
LMDEBUG | 1 , 0 | Light Meter Debug
LMHELPERDEBUG | 1 , 0 | 
