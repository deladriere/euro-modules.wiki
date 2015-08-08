
# Usb driver

Under Windows you need to install the [MCP2200 driver](http://www.microchip.com/wwwproducts/devices.aspx?dDocName=en546923) from Microchip. to have the usb port recognized by the computer.  

# Arduino IDE

Install the Arduino IDE 1.6.X from the Arduino web site : https://www.arduino.cc/en/main/software  
Close the Aduino IDE for the moment.

# Library

Install the Time library : http://www.pjrc.com/teensy/td_libs_Time.html

If you forgot how to install a library,  check this out : https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries


# Main code

Get the Talko code from here : https://github.com/deladriere/euro-modules/tree/master/Talko/Software/Talko_1

Create a Talko_1 folder under you Arduino/sketches directory

Copy Talko_1.ino, talkie2.cpp, talkie2.h to that folder 


# Configure Arduino IDE
Consider this module as an Arduino Uno board using the "Tools/Board" menu  
Pick the appropriate usb port using the "Tools/Ports" menu 

You may want to try the blink example : the 7segment's dot is connected to pin 13 as the LED on the Arduino board

If this work you should be able to upload "Talko_1" code the same way.

