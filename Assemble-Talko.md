How to assemble talko

![Front](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/tht_side.jpg)

# BOM

| Qty | Value | Device | Parts | MOUSER Ref.
|-----|---------------|-----------------------|---------------|------------------------|
| 1 |  | 10 PIN HEADER | POWER |  571-5-146258-5 |
| 1 |  | VREG LM1117SOT223 | IC3  | 621-AZ1117H-5.0TRE |
| 4 | 100nf | C-EUC0805 | C1, C2 , C8, C10 | 77-VJ0805V104MXBPBC |
| 5 | 10K | POT | BANK, RV1, RV2, RV3, RV4 |  688-RK09L1140A2U |
| 3 | 10K | R-US_M0805 | R2, R10, R11 |  754-RR1220P-103D |
| 1 | 10nf | C-EUC0805 | C7  |77-VJ0805Y103JXAPBC |
| 3 | 10u | CPOL-EUR/2012-12R | C3, C4, C9 | 581-F981C106MSAAS1 |
| 1 | 16 MHz | CRYSTALCTS406 | Q1 | 774-406C35S16M00000 |
| 2 | 18p | C-USC0805K | C5, C6 | 77-VJ0805A180GXQCBC |
| 5 | 1K | R-US_M0805 | R12, R14, R15, R16, R17 | 71-TNPW08051K00BEEA |
| 1 | 1u | CAP0805 | C15 | 77-VJ0805Y105KXQTBC |
| 8 | 390R | R-US_M0805 | R1, R3, R4, R5, R6, R7, R8, R9 | 754-RR1220P-391D |
| 1 | 4511D | 4511D | IC2 | 863-MC14511BDG |
| 1 | 470n | CAP0805 | C13 | 77-VJ0805Y474KXQTBC |
| 1 | 47K | R-EU_M0805 | R13 | 754-RR1220P-473D |
| 1 | 7-SEG_SA52-11 | 7-SEG_SA52-11 | LED3 | 604-SC52-11SRWA |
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

[Mouser cart]( http://www.mouser.com/ProjectManager/ProjectDetail.aspx?AccessID=418bc33a09)


## Extras

Thonkiconn’ – 3.5mm Jack Sockets (x50)

[Jacks connectors ](http://www.thonk.co.uk/shop/thonkiconn-3-5mm-jack-sockets-x50/)

# Populate PCB

## SMD side

There are 3 errors on the pcb

1. the thermal pad of the 5V regulator should not connect to ground.  
I've used a Dremel to cut the faulty connections (it should be save now) but don't make a bridge with solder to the milled ground pane.
![Front](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pcb-e1.jpg)

2. I forgot to connect the display's ground to the the ground.
Just use a little bit of wire to do so when you are done with the SMD components.
![Front](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pcb-e2.jpg)

3. I dont' like the sound of the low-pass RC filter, so if you want to bypass it, just do like illustrated here :
![Front](https://raw.githubusercontent.com/deladriere/euro-modules/master/Talko/Img/pcb-e3.jpg)

## THT side
