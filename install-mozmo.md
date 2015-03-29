# Power setup
## Jumper
## Power cable

use 10 pin ?
image

# Mozzi library

## Install

You need to download the lasted version from the [Mozzi website ](http://sensorium.github.io/Mozzi/)

Unzip the file and install the mozzi folder under your Arduino libraries directory.

## Configure Mozzi library

MoZmo works in Hi-fi mode.   
You will have to edit the mozzi_config.h file to make it works in HIFI mode.
Do this by commenting  the standard mode and uncommenting the HIFI mode
like :

```
//#define AUDIO_MODE STANDARD
//#define AUDIO_MODE STANDARD_PLUS
#define AUDIO_MODE HIFI
```

You should also edit the ead.h file to correct a glitch with the enveloppe and comment line 104 `Q8n24state = 0;` to become :

```

void start(unsigned int attack_ms, unsigned int decay_ms)
	{
		set(attack_ms, decay_ms);
		//Q8n24state = 0;
		attack_phase = true;
	}
```

# Configure Arduino IDE


