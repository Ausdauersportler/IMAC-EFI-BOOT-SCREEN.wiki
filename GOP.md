This sections describes what you find in general on a PC Laptop MXM card and what tools are needed to make the vBIOS iMac compatible. The AMD BIOS contains in general two parts, the first is called legacy BIOS responsible for all functionality containing data and code for a number or modules, like the VRAM_INFO (responsible for VRAM type support). In general one can assume that the BIOS coming with a card already supports all hardware including the VRAM chips. The second part is called the (UEFI 2.0) GOP driver (EFIRom compressed) and it is (in our context) mainly responsible together with OpenCore to enable the internal LCD of an iMac on boot to show an emulated (OC or OpenCore) boot picker. You can leave the GOP part unchanged as long as it works with OpenCore as described, otherwise one can replace it completely with another GOP from a known to work GPU (even from a different chip type). Rarely you will find a third part containing microcode after the 0x20000 offset. Do not delete this data, do not change it. You may just make the complete BIOS unusable and brick the card flashing such a crippled vBIOS. The S7100X is such an example.

In case the AMD card comes without a GOP one can use this [tool](https://www.win-raid.com/t892f16-AMD-and-Nvidia-GOP-update-No-requests-DIY.html) to add a GOP automatically or one can copy and paste a GOP using a hex editor from a similar generation AMD card (in fact I believe we can use the very same GOP for all cards listed).

So very first step will be adjusting the output connector table (OBJ_INFO module) within the legacy BIOS part. This is in general necessary because the PC cards have been used in Laptops with different hardware and different video ports. We need at least one connector of type eDP with correct parameters, and another of type DP to drive the external (miniDP) connected monitor. Only in a single case the BIOS came already correctly configured.

More details to follow ...

### Limitations, again

The Saturn and Amethyst cards do not work in the iMac12,2 system properly. All those cards are of type MXM-B and will fit physically only in the big 27", additionally the TDP of those cards is 75W minimum, input can only be supplied by the bigger 27 PSU, heat output can only be guaranteed by the bigger MXM-B heat sink in conjunction with bigger space to get the hot air out of the closes system.
We observed NVRAM corruption on each restart (needing a single or double to triple NVRAM reset on each boot), the inability to wake from system sleep. Currently no real fixes have been found and in comparison to the older iMac11,1 and iMac11,3 systems, where those cards work without any such problem, we are unable to spot the differences in hardware architecture or firmware programming responsible fro this weird behavior. 
Ellesmere Ver 1.0 cards WX7100 and RX480 do not post in the iMac12,2 at all. While we found a hardware mod for the Baffin WX4150 to save this no post issue currently not workaround has been found.

### some basics

The usable part of the BIOS has a fixed length of 0x20000 bytes (131072 in decimal). These 0x20000 bytes are divided in 256 blocks of 512 bytes. So all BIOS parts together (legacy and GOP and possible other modules) cannot exceed this 256 blocks. In general both the legacy and GOP part have nearly equal size near 120 blocks, which leaves literally no space for additional modules (aka code). 
The internal structure demands to start on block boundaries, this is why you always start replace actions at the very same spot or you have to cross check if the starting address were you insert the new BIOS part is a multiple of 512.

All BIOS parts have a header  starting with `AA55` and a PCI data structure, short body, starting with `PCIR`. Even without the help of the pci_option_rom template of Hex Fiend one will find those points in the BIOS.

![Recognizing the BIOS structure in Hex Fiend using the PCI_OPTIONS_ROM template](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/PC_OPTION_ROM.png)

You can see the length of legacy BIOS part counted in blocks is mentioned two times within the print out on the right hand side, in the `ROM Header 0` it is called `Image Size` (79) and within the `PCI Data Structure` it is called `Image Length` (79, too). In case you manually modify the BIOS cutting away parts you have to manually recalculate the new block size (measured in 512 byte) and change both entries. In the last step use ATOMTableResize to recalculate the checksum. 

### use ATOMTableResize to replace modules and recalculate the CRC32 checksum of the legacy part

You can mix and match modules found within the legacy BIOS of a common AMD GPU family (e.g. Venus) using this software. So if you already have adjusted the OBJ_INFO module responsible for connector settings to drive the iMac internal display you can pull this module out of a working BIOS and transplant it into a currently non working vBIOS of the same family. In fact I used the OBJ_INFO module found in the W5170M BIOS from a blue AMD card later for all other cards to enable the backlight on internal display on iMacs (here a green HP W5170M, a red Dell M5100 and finally a blue MXM-B M6000). This is the most easy way to get this most important part done.

The same applies to adjustment for VRAM support. As you may have noticed there are mostly three suppliers of VRAM, Samsung, Hynix and Micron/Elpida. Not all BIOS versions support all memory types from the start. If you want to add support for a new card of the same family with different VRAM chips just pull the VRAM_INFO module out of the BIOS coming with that new card and replace it in the already working iMac BIOS. It is that easy.

After replacing modules always save the file either by pressing `save` or `save and fix everything`. This way the address tables are rebuild and the checksum will be updated-

### use Hex Fiend to manually edit the OBJ_INFO module to adjust the connector settings 

This is the dark art ....