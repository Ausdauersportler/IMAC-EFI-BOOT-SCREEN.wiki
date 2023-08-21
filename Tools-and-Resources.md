Used tools and helpful links

1. [ATOMTableResize](https://www.overclock.net/threads/gui-tool-atomtableresize.1686521/)
Exchange and modify ATOM objects easily, automatically fixing the checksum upon saving - can be used together with "Hex Fiend" by adding the correct path in the file "editor.ini". Has some known nasty bugs and unfortunately no source code is available to fix it. Use [upload](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/Tools/ATOMTableResize_0.03b4.zip) on this site.
2. [Hex Fiend](https://hexfiend.com/), together with PCI option ROM [template](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/Tools/pci_option_rom_aus.tcl.zip) - enhanced version of this [original](https://gist.github.com/al3xtjames/b58f22f12bd4952e08c9f30195cc8de6) post.
3. [EfiRom](https://github.com/tianocore/edk2) from EDK2
EfiRom (BaseTools/Source/C/EfiRom) can be compiled for macOS relatively easy.
Combines compressed EFI drivers and legacy VBIOS part into a VBIOS image ready for flashing
4. [AtomDis](https://www.phoronix.com/scan.php?page=article&item=amd_atombios_dumper&num=1)
For checking the ATOM pointer tables after manually moving/modifying them, compiled executable attached,
header file atombios.h contains valuable information about the structure of most ATOM objects
5. [netkas thread](http://forum.netkas.org/index.php/topic,10827.0.html)
about how to modify port mapping in assembly code
6. [radeon_bios_decode and redsock_bios_decoder](https://github.com/JogleLew/amd-framebuffer-utility/blob/master/AMDFramebufferUtility/)
7. [radeon_bios_decode with hotplug id output](https://www.tonymacx86.com/threads/radeon-compatibility-guide-ati-amd-graphics-cards.171291/)
get information about port mappings in a VBIOS file, does not work for NAVI and later
8. [Red BIOS Editor](https://www.igorslab.de/en/red-bios-editor-and-morepowertool-adjust-and-optimize-your-vbios-and-even-more-stable-overclocking-navi-unlimited/3/)
tune clock settings (transferring the PowerPlayInfo to a VIBOS accepted by RBE, editing it and finally transfer the edited PowerPlayInfo back to the target VBIOS),
can be used in macOS by means of wine
9. [Polaris BIOS Editor](http://polaris-bios-editor.eu/)
mainly helpful for quickly inspecting the VRAM_Info ATOM object and for correcting the checksum after manual modifications,
doesn't run in wine, so Windows only
10. [UEFIRomExtract](https://github.com/andyvand/UEFIRomExtract)
can be used to extract and decompress GOP or CoreEG2 EFI drivers from a VBIOS file
11. [GRML-FLASH](https://github.com/Ausdauersportler/GRML-FLASH) to save the iMac firmware, flash AMD and NVIDIA graphics cards.
12. [UEFITool-NE](https://github.com/LongSoft/UEFITool) can be used to modify the iMac firmware or extract modules for BIOS programming from it.
13. [Ghidra Disassembler](https://github.com/NationalSecurityAgency/ghidra) can be used to dissemble and analyze EBC (EFI Byte Code) using the extension below (can be installed directly or using package managing tools like [MacPorts](https://www.macports.org) and [HomeBrew](https://brew.sh)).
14. [Ghidra Disassembler EBC extension](https://github.com/meromwolff/Ghidra-EFI-Byte-Code-Processor)
15. [IDA Disassembler ](https://hex-rays.com/ida-free/) can be used to dissemble and analyze x32/64 efi code. 
16. [NAVI version of radeon_bios_decode](https://github.com/internetzel/radeon_bios_decode)
17. [Anorak Windows AMD CRC checker](https://github.com/AnorakTech/Anoraks-AMD-VBIOS-CRC-checker)
18. [atomtool.py](https://gist.github.com/Ausdauersportler/468736a91f576fe9152452c99c23f241) - fixes checksum and allows table changes, made it python3 compliant and replaced md5 by hashlib call. If your current python installation is different change the first line of the Python script accordingly. 

Other great resources:

1. The [AMD and NVIDIA GOP update](https://winraid.level1techs.com/t/amd-and-nvidia-gop-update-no-requests-diy/30917) explains in great detail how to add a GOP (manually and with a tool provided there) to an existing vBIOS and how the PCIR header structure is constructed. I am using the manual method described there when doing all modifications here. You can make the (original Windows only) python based tool work on macOS and Linux by adjusting the absolute path settings (change `\` with `/`).
2. The [AMD Linux header files](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/amd/include/atomfirmware.h) can be used to understand the legacy part, valid for NAVI and later.
3. The older [AMD Linux header files]( https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/radeon/atombios.h) can be used to understand the legacy part of all other and older GPU versions we are talking about here.
