This sections describes what you find in general on a PC Laptop MXM card and what tools are needed to make the vBIOS iMac compatible. The AMD BIOS contains in general two parts, the first is called legacy BIOS responsible for all functionality containing data and code for a number or modules, like the VRAM_INFO (responsible for VRAM type support). In general one can assume that the BIOS coming with a card already supports all hardware including the VRAM chips. We will focus on this first part here.

Tools to analyze:

- atomdis (prints out data and command tables)
- ATOMTableResize (allow to change complete modules and recalculates the CRC32 checksum)


So very first step will be adjusting the output connector table (OBJ_INFO module) within the legacy BIOS part. This is in general necessary because the PC cards have been used in Laptops with different hardware and different video ports. We need at least one connector of type eDP with correct parameters, and another of type DP to drive the external (miniDP) connected monitor. Only in a single case the BIOS came already correctly configured.

More details to follow ...

### Structure of the full BIOS

The usable storage of the BIOS has a fixed length of 0x20000 bytes (131072 in decimal) regardless which chip size you may find on physical MXM cards. These 0x20000 bytes are divided in 256 blocks of 512 bytes. So all BIOS parts together (legacy and GOP and possible other parts) cannot exceed this 256 blocks. In general both the legacy and GOP part have nearly equal size near 120 blocks, which leaves literally no space for additional parts (aka code). 

The internal structure demands to start on block boundaries, this is why you always start replace actions at the very same spot or you have to cross check if the starting address were you insert the new BIOS part is a multiple of 512 (byte).

All BIOS parts have a header  starting with `0xAA55` and a PCI data structure, short body, starting with `0x50434952` which is PCIR in ascii and both can be visually spotted using hex editor. One can have more than two those parts chained together in a single BIOS as shown below on the right hand side bar.

![Recognizing the BIOS structure in Hex Fiend using the PCI_OPTIONS_ROM template](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/PC_OPTION_ROM.png)

You can see the length of legacy BIOS part counted in blocks is mentioned two times within the print out on the right hand side, in the `ROM Header 0` it is called `Image Size` (79) and within the `PCI Data Structure` it is called `Image Length` (79, too). In case you manually modify the BIOS PCI Data structure cutting away code/datat you have to manually recalculate the new block size (measured in 512 byte) and change both entries. In the last step use ATOMTableResize to recalculate the checksum. 

You may have noticed from the upper picture that there is a `Last Image Index` marked. If it has the value `0x80` the computer stops reading/interpreting code after that part. If you add additional parts you have to make sure, the last part has the value `0x80`, all former ones the value `0x00`. It is quite easy. If you want to disable trailing parts from being used just set the `Last Image Index` in the last module you want to use to `0x80` and recalculate the checksum. The first part has an index value of `0x00`, the latter GOP part an index value of `0x80`. We will see EFI BIOS versions having four such parts, of course only the last one using the `0x80`.

The checksum does only apply to the first legacy part. Whenever you change data there a recalculation is necessary. Changing the following parts does not change the checksum at all!

### Structure of the Legacy Part

In order to understand modification explained later here a short overview. The legacy BIOS starts with it's ROM Signature:

- Seader starting with `AA55`
- PCI Data Structure starting with ascii `PCIR`
> - a few bytes of more data, a final ascii `AMD ATOMBIOS`, some trailing `0x00000000` blocks to fill the gap until the VGA parts starts
> - vga bios itself (starting in the W5170M BIOS at `0x280`)
> - COMMAND TABLE begins with mit `A6000101` (starting in the W5170M BIOS at `0x9D76`)
> - DATA TABLE beginnt mit `4A000101` oder `48000101` (starting in the W5170M BIOS at `0x9E1C`)
> - commands (code of modules, module by module) 
> - data (of modules)


### use ATOMTableResize to replace modules and recalculate the CRC32 checksum of the legacy part

You can mix and match modules found within the legacy BIOS of a common AMD GPU family (e.g. Venus) using this software. So if you already have adjusted the OBJ_INFO module responsible for connector settings to drive the iMac internal display you can pull this module out of a working BIOS and transplant it into a currently non working vBIOS of the same family. In fact I used the OBJ_INFO module found in the W5170M BIOS from a blue AMD card later for all other cards to enable the backlight on internal display on iMacs (here a green HP W5170M, a red Dell M5100 and finally a blue MXM-B M6000). This is the most easy way to get this most important part done.

The same applies to adjustment for VRAM support. As you may have noticed there are mostly three suppliers of VRAM, Samsung, Hynix and Micron/Elpida. Not all BIOS versions support all memory types from the start. If you want to add support for a new card of the same family with different VRAM chips just pull the VRAM_INFO module out of the BIOS coming with that new card and replace it in the already working iMac BIOS. It is that easy.

After replacing modules always save the file either by pressing `save` or `save and fix everything`. This way the address tables are rebuild and the checksum will be updated-

### use Hex Fiend to manually edit the OBJ_INFO module to adjust the connector settings 

This is the dark art ....