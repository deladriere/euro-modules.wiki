# How to assemble talko 1.2
(Talko 1.1 assembly manual is located [here](https://github.com/deladriere/euro-modules/wiki/Assemble-Talko_1.1)) 

# BOM

https://octopart.com/bom-lookup/2TyRBt4B

## Extras

Thonkiconn’ – 3.5mm Jack Sockets (x50) : [Jacks connectors ](http://www.thonk.co.uk/shop/thonkiconn-3-5mm-jack-sockets-x50/)

Alternative 7segment Fischer Electronic receptacle : [receptacle](http://be.farnell.com/fr-BE/fischer-elektronik/bl5-36z/header-socket-2-54mm-36way/dp/9728910)

Thonk potentiometer [Alpha 9 mm Pots](https://www.thonk.co.uk/shop/alpha-9mm-pots/)  
Thonk Davies 1900h Clone Knob [Davies 1900h](https://www.thonk.co.uk/shop/knobs-davies-1900h-clone-metal/)


# SMD side

## Add connectors 
Start by adding the 3 connectors on the SMD side  
The power jumper is not necessary unless you want to take the module on the road or debug it before installing in the rack (I find useful to check the 7 segment led before soldering the other components)  

![connectors](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/connectors.JPG)

## THT side

## Prepare the 7 segments display 

![7 segments](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/7seg.JPG)

You need to solder all the 10 pins to the header to have it staying in place.  
Do this before soldering on the pcb.

⚠️  Please note that the 7 segments displays random information until the proper software is loaded.  
  This is a normal behavior because no level has been set yet by the micro-controller and all entries of the BCD decoder are floating undefined.  

## Adding the pots

First remove the little nubs on each pots (to have the panel flush with the 7 segments display)

![remove tooth](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pot1.JPG)


##Place all the THT components


## Place the panel

Add the component but don't solder them yet  

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/tht.JPG)

Add the panel and hold it in place with some rubber band and adjust the position before soldering

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/rubber.JPG)
 
Center and fix element in place (I use a pair of plastic pliers to avoid scratching the panel)

![plastic pliers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/plastic_plier.JPG)

Add the knobs on the pots and you are done.

# Testing

You can use the USB power to test the module by placing the jumper in place

![jumpers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/test.JPG)

⚠️ You will need to remove it prior installing the module in the your modular case to allow resetting / declaring the USB port to the computer each time you plug it.  
If you leave it in place, you will have to switch your modular's power off and on to allow connecting the USB.


