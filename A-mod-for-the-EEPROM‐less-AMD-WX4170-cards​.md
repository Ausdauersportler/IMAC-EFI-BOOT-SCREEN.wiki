(content and post by [@franetic](https://github.com/franetic))

Recently, [@m0bil](https://github.com/m0bil[franetic](https://github.com/franetic)) and I came up with a mod for the EEPROM-less AMD WX4170 cards to make them POST (and run) in iMac12,2 machines (2011 27' iMacs). (In all likelihood, they will also run in iMac11,1 and iMac11,3. They will not - see additional mod below.) It requires quite a bit more than 'above average' soldering skills, so I'll deliberately skip the details of the soldering process. (I did manage to do it with a soldering iron with a special 'drag soldering' tip, tweezers, a lot of flux and even more time and patience.)

(Original mod, next four photos) The 'missing' components - there are 4:
top layer: 0R 0603 size SMD resistor (R1342, jumper) and P25Q40H (or equivalent) EEPROM (U10). (Make sure that the EEPROM is in the narrow - 150 mils - SO8 package.)
bottom layer: 0R 1206 size SMD resistor (R2, jumper) and 4x 33R size 0804 resistor network (RP1).
[@m0bil](https://github.com/m0bil) was the one who traced the signal lines from the EEPROM to the missing RP1 resistor network. I simply added the two 0R resistors - similar to the [WX4150 mod](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/wiki/A-mod-for-HP-WX4150-and-WX3200-cards%E2%80%8B).

![top of original HP WX4170](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/top_origWX4170.jpg)
![top of modded HP WX4170](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/top_moddedWX4170.jpg)

![bottom of the original HP WX4170](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/bottom_origWX4170.jpg)
![bottom of modded WX4170](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/bottom_moddedWX4170.jpg)

(Additional mod) To make the card work properly in 27' 2009-2010 iMacs (iMac11,1 and iMac11,3) removal of two additional 0402-sized 0R resistors (jumpers) is required. On the bottom layer, lower left corner, to the left of the heatsink mounting hole, there are those two jumpers in (again) orange rectangles. These two need to be removed. See next two photos:

![jumpers to be removed](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/WX4170-0201jumpers.jpg)
![jumpers finally removed](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/WX4170-0201jumpers_removed.jpg)