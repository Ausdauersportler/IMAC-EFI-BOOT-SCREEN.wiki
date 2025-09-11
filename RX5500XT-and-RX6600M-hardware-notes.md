There are several versions of these cards available, all seem to have the same hardware layout. So I assume the modifications as shown on this picture should be sufficient. This card needs a 2011 heat sink as all cards burning 75 watts. There is no debate about this.

The modifications: You to grind down the bridge in the upper card and adding two additional holes. Make sure no component of the card has contact with the sink after fixing the screws. In doubt use tape for insulation.

![alt](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/RX5500XT_HeatSink_Mods.jpg)

Neither OpenCore using the GOP driver nor an EG2 version using a MacPro7,1 EFI firmware driver is able to enable the LCD backlight on boot. Therefore all installations of the RX5500XT family need the [PCB](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/wiki/Add-on-PCB) described in great detail by @dfranetic. Backlight control can be enabled by OpenCore injecting a modded vBIOS and using a patched version of WhateverGreen. [OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher) will create the configuration needed and provide the patched version automatically. Ventura+ support has been pulled in, but unfortunately has not been included so far.

Unfortunately the RX6660M behaves worse, you need the PCB to get the macOS drivers to enable the internal LCD on full boot (login screen), but it cannot enable the backlight during the EFI Boot phase. So you have to use the EFI and OpenCore picker blindly. Backlight control can only be enabled using hardware solutions, the OpenCore hack used with the RX5500XT does not work. 
