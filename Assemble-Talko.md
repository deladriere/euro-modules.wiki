# How to assemble Talko 1.2 (current version)
(Talko 1.1 assembly manual is located [here](https://github.com/deladriere/euro-modules/wiki/Assemble-Talko_1.1)) 

![image](images/attention.png )

Attention: the 2 switches are differents but look almost the same. Read ahead for detailled instructions ! 

# BOM

https://octopart.com/bom-lookup/2TyRBt4B

## Extras

Thonkiconn’ – 3.5mm Jack Sockets (x50) : [Jacks connectors ](http://www.thonk.co.uk/shop/thonkiconn-3-5mm-jack-sockets-x50/)  
Thonk potentiometer [Alpha 9 mm Pots](https://www.thonk.co.uk/shop/alpha-9mm-pots/)  
Thonk Davies 1900h Clone Knob [Davies 1900h](https://www.thonk.co.uk/shop/knobs-davies-1900h-clone-metal/)


# SMD side

## Add connectors 
Start by adding the 3 connectors on the SMD side  
The power jumper is not necessary unless you want to take the module on the road or debug it before installing in the rack (I find useful to check the 7 segment led before soldering the other components)  

![connectors](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/connectors1-2.JPG)

## THT side

## Prepare the 7 segments display 
if you have the short legs version, Place the two 5 pins headers on the 7 segments display

![image](images/legs.png)


<span class="emoji-outer emoji-sizer"><span class="emoji-inner" style="background: url(chrome-extension://immhpnclomdloikkpcefncmfgjbkojmh/emoji-data/sheet_apple_64.png);background-position:5% 27.5%;background-size:4100%" title="warning"></span></span>  Please note that the 7 segments displays random information until the proper software is loaded.  
  This is a normal behavior because no level has been set yet by the micro-controller and all entries of the BCD decoder are floating undefined.  

## Protect the via
The rotary could short cut some via.
Place some tape as illustrated here to avoid these short cuts

![plastic pliers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/Rot1.JPG)

## Add the Switches

<span class="emoji-outer emoji-sizer"><span class="emoji-inner" style="background: url(chrome-extension://immhpnclomdloikkpcefncmfgjbkojmh/emoji-data/sheet_apple_64.png);background-position:5% 27.5%;background-size:4100%" title="warning"></span></span> Please note that the 3 levels switch **MUST** be placed to the **left** and the 2 levels switch **MUST** be placed to the **right**. These two switches look exactly identical, so you need to test them to find which one goes where.


## Adding the pots

Please check if your pot models have any anti-rotational tag to remove.
Use a pair of cutting plyers to remove the little nub on each pots (to have the panel sitting flush with the 7 segments display)

![remove tooth](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pot1.JPG)

## Place all the THT components

Add the component but don't solder them yet  
Please **make sure** the 3 positions switch is placed on the left and the 2 positions  is placed on the right.
Make sure the LED's dot is placed in the bottom right corner.

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/tht1-2.JPG)

## Place the panel

Add the panel and hold it in place by screwing the pot's nuts  
Adjust the position of the different item.
<span class="emoji-outer emoji-sizer"><span class="emoji-inner" style="background: url(chrome-extension://immhpnclomdloikkpcefncmfgjbkojmh/emoji-data/sheet_apple_64.png);background-position:5% 27.5%;background-size:4100%" title="warning"></span></span>  Do not solder yet  
(note that the rotary has no nut)

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/Panel1-2.JPG)


## Adjust the LED segment high

Use tape to make sure the LED display sit flat with the panel before soldering the header pins

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/Tape1_2.JPG)
 
Center and fix element in place (I use a pair of plastic pliers to avoid scratching the panel) before soldering

![plastic pliers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/plastic_plier1_2.JPG)

# Final

Add the knobs on the pots and you are done !

If you have the Davies 1900 lone knobs, don't let the knob sit all the way down because they will scrub on the nuts and add extra drag to the movement

The knob on the rotary must allows its switch to click, so don't fix it too low.

# Testing

You can use the USB power to test the module by placing the jumper in place

![jumpers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/test.JPG)

<span class="emoji-outer emoji-sizer"><span class="emoji-inner" style="background: url(chrome-extension://immhpnclomdloikkpcefncmfgjbkojmh/emoji-data/sheet_apple_64.png);background-position:5% 27.5%;background-size:4100%" title="warning"></span></span> You will need to remove it prior installing the module in the your modular case to allow resetting / declaring the USB port to the computer each time you plug it.  
If you leave it in place, you will have to switch your modular power off and on to allow connecting the USB.

The kit pcb comes with the ATmega328p fuses set and the bootloader already flashed. This allows Talko to behave like an Arduino Uno board.

**Note to Makers**: if you are making you own Talko from scratch (not assembling the kit),  you will need to set the ATmega328p fuses and flash the bootloader yourself using an ISP AVR programmer. The fuses seetings and the bootloader can be found here : [https://github.com/deladriere/euro-modules/tree/master/Talko/Firmware](https://github.com/deladriere/euro-modules/tree/master/Talko/Firmware)

The next steps consist of uploading the firmware as decribed in the [user manual](http://www.polaxis.be/wp-content/uploads/2016/05/Talko-Manual-1_2.pdf)


