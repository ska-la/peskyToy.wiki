# Overview.

### Features.

_Note, that board of hw rev.02 has different numeration of chips and some other elements than previous one. To see changes look at [TODO.txt] (../../blob/master/TODO.txt)_

1. Separated power consumption: one 3.3v regulator for SD-card (IC2) and other (IC3) for enc28j60 chip.
2. Full size SD/TF card slot (users will can use an old fashion cards). It's placed on the PCB's bottom side.
3. Hardware implementation of MISO splitting from both devices (U1 on bottom side).
4. SSOP28 chip of enc28j60 (U2), same one is used on EthernetShield v1.0 for Arduino Nano board.
5. It can consume power from motherboard or supply one with power vice versa (J6).
6. There is a test point (TP) on up side of the board. It's dubbing a CLKOUT (pin3) of enc28j60, which provides 6.25 MHz when normal operates.
7. Interrupt and Wake-On-Lan are routed on pins 2 and 3 (J1).
8. MISO, MOSI and CLK signals are routed on ICSP connector (J5), as result - it can be used on UNO, Mega, Yun, Zero, Due and other Arduino boards which compliant to 1.0 pinout (now supported only 5v boards, hw rev.03 must implement support 3.3v).
9. There are 5 LEDs of different colors: 5v - red, 3v3s(SDcard power) - blue, 3v3e(Ethernet power) - white, 10M - orange and Link - green. When device operate it looks like Christmas Tree.
10. And main feature is that ICSP connector is through-holed and users get a real stackable architecture (more than one board with SPI interface over a motherboard): other daughter boards will can be placed over the board and work together.

***
Next [Gallery >>] (Gallery)

Next [HowTo >>] (HowTo)