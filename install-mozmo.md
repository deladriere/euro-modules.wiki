# Power setup
## Jumper

Leaving the jumper on allows the module to be **powered via the usb** cable.  
If you want to power it via the (16 or 10 pins) power cable, remove the jumper.

## Power cable
If you have installed the 5V regulator, use a 10 pins cable.  
If you want to power the module via 5V from the power cable, use a 16 pins cable.

# Usb driver

Under windows you need to install the [MCP2200 driver](http://www.microchip.com/wwwproducts/devices.aspx?dDocName=en546923) from Microchip.

# Mozzi library

## Install

You need to download the lasted version from the [Mozzi website ](http://sensorium.github.io/Mozzi/)

Unzip the file and install the mozzi folder under your Arduino libraries directory.

Here is a nice guide on how to install a library : [Arduino website ](http://arduino.cc/en/Guide/Libraries)




## Configure Mozzi library

MoZmo works in Hi-fi mode.   
You will have to edit the **mozzi_config.h** file to make it works in HIFI mode.
Do this by commenting  the standard mode and uncommenting the HIFI mode
like :

```c++
//#define AUDIO_MODE STANDARD
//#define AUDIO_MODE STANDARD_PLUS
#define AUDIO_MODE HIFI
```

You should also edit the **ead.h** file to correct a glitch with the enveloppe and comment line 104 `Q8n24state = 0;` to become :

```c++

void start(unsigned int attack_ms, unsigned int decay_ms)
	{
		set(attack_ms, decay_ms);
		//Q8n24state = 0;
		attack_phase = true;
	}
```

# Configure Arduino IDE
Consider this module as an Arduino Uno board.  
You should now be ready to upload you first sketch.


