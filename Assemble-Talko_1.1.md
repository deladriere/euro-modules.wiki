# How to assemble talko 1.1

Talko 1.2 assembly page is located here https://github.com/deladriere/euro-modules/wiki/Assemble-Talko

# BOM

| Qty | Value | Device | Parts | MOUSER Ref.
|-----|---------------|-----------------------|---------------|------------------------|
| 1 |  | 10 PIN HEADER | POWER |  571-5-146258-5 |
| 1 |  | VREG LM1117SOT223 | IC3  | 621-AZ1117H-5.0TRE |
| 2 |  | 7 seg Header |  | 517-929870-01-05-RA |
| 4 | 100nf | C-EUC0805 | C1, C2 , C8, C10 | 77-VJ0805V104MXBPBC |
| 5 | 10K | POT | BANK, RV1, RV2, RV3, RV4 |  688-RK09L1140A2U |
| 3 | 10K | R-US_M0805 | R2, R10, R11 |  754-RR1220P-103D |
| 1 | 10nf | C-EUC0805 | C7  |77-VJ0805Y103JXAPBC |
| 3 | 10u | CPOL-EUR/2012-12R | C3, C4, C9 | 581-F981C106MSAAS1 |
| 1 | 16 MHz | CRYSTALCTS406 | Q1 | 774-406C35S16M00000 |
| 2 | 18p | C-USC0805K | C5, C6 | 77-VJ0805A180GXQCBC |
| 5 | 1K | R-US_M0805 | R12, R14, R15, R16, R17 | 71-TNPW08051K00BEEA |
| 1 | 1u | CAP0805 | C15 | 77-VJ0805Y105KXQTBC |
| 8 | 470R | R-US_M0805 | R1, R3, R4, R5, R6, R7, R8, R9 | 754-RR1220P-471D |
| 1 | 4511D | 4511D | IC2 | 863-MC14511BDG |
| 1 | 470n | CAP0805 | C13 | 77-VJ0805Y474KXQTBC |
| 1 | 47K | R-EU_M0805 | R13 | 754-RR1220P-473D |
| 1 | 7-SEG| 7-SEG_SA52-11 | LED3 | 604-SC52-11SRWA |
| 1 | AVR_SPI | AVR_SPI_PRG_62X3_LOCK | J1 | 571-826925-3 |
| 5 | BAT54S | DIODE_2CACA-SOT23 | D2, D3, D4, D5, D12 | 78-BAT54S-E3-08 |
| 1 | BEND | TL36PO | S4 | 612-200ASP1T1A1M2R |
| 1 | CRYSTAL | CRYSTAL | U$9 |581-PBRC12.00HR50X |
| 3 | J1 | THONKICONN | AUDIO, CV, GATE | Thonkiconn’ – 3.5mm Jack Sockets (x50) |
| 1 | J2 | THONKICONN | SPEED | Thonkiconn’ – 3.5mm Jack Sockets (x50) |
| 1 | J3 | THONKICONN | PITCH | Thonkiconn’ – 3.5mm Jack Sockets (x50) |
| 1 | J4 | THONKICONN | BEND |  Thonkiconn’ – 3.5mm Jack Sockets (x50) |
| 1 | LOOP | TL36PO | S3 | 612-200ASP1T1A1M2R |
| 1 | MCP2200 | MCP2200 | IC5 | 579-MCP2200-I/SO |
| 1 | MEGA8-AI | MEGA8-AI | IC1 | 556-ATMEGA328P-AU |
| 1 | USB | USBPTH-VERTICAL | X3 | 855-M701-330442 |
| 1 | USB Power | JP1E | JP1 | 571-826646-2 |

## Mouser Project


[Mouser THT cart](http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=7e005e8e21)  
[Mouser SMD cart](http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=418bc33a09 )



## Extras

Thonkiconn’ – 3.5mm Jack Sockets (x50) : [Jacks connectors ](http://www.thonk.co.uk/shop/thonkiconn-3-5mm-jack-sockets-x50/)

Alternative 7segment Fischer Electronic receptacle : [receptacle](http://be.farnell.com/fr-BE/fischer-elektronik/bl5-36z/header-socket-2-54mm-36way/dp/9728910)

Thonk potentiometer [Alpha 9 mm Pots](https://www.thonk.co.uk/shop/alpha-9mm-pots/)  
Thonk Davies 1900h Clone Knob [Davies 1900h](https://www.thonk.co.uk/shop/knobs-davies-1900h-clone-metal/)

# Populate PCB

## THT side

## Fix missing via
There is a missing +5V via that need to be fixed.  
Add a little wire to connect these two vias :  

![missing via](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/wire.JPG)

Apply solder from the SMD side

## SMD side

## Add connectors 
Start by adding the 3 connectors on the SMD side  
The power jumper is not necessary unless you want to take the module on the road or debug it before installing in the rack (I find useful to check the 7 segment led before soldering the other components)  

![connectors](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/connectors.JPG)

## THT side

## Prepare the 7 segments display 

![7 segments](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/7seg.JPG)

You need to solder all the 10 pins to the header to have it staying in place.  
Do this before soldering on the pcb.

⚠️  Please note that the 7 segments display random information until the proper software is loaded.  This is a normal behavior because no level has been set yet by the micro-controller and all entries of the BCD decoder are floating undefined.   

## Adding the pots

First remove the little nubs on each pots (to have the panel flush with the 7 segments display)

![remove tooth](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pot1.JPG)

Cut/remove the foot on 2 pots (to avoid power shortcut via the panel's ground)

![remove foot](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pot2.JPG)

Place the pots in place  

![place pots](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pot3.JPG)

Notice the 2 pots without their foot

## Place the panel

Add the component but don't solder them yet  

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/tht.JPG)

Add the panel and hold it in place with some rubber band and adjust the position before soldering

![place panel](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/rubber.JPG)
 
Center and fix element in place (I use a pair of plastic pliers to avoid scratching the panel)

![plastic pliers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/plastic_plier.JPG)

Add the cap and you are done.

⚠️ Please note that the caps are really hard to get in place and need a firm press. I use a droplet of oil to help them fitting in.

# Testing

You can use the USB power to test the module by placing the jumper in place

![jumpers](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/test.JPG)

⚠️ You will need to remove it prior installing the module in the your modular case to allow resetting / declaring the USB port to the computer each time you plug it.  
If you leave it in place, you will have to switch your modular's power off and on to allow connecting the USB.


