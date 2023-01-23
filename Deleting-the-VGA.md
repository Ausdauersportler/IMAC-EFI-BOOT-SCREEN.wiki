Historically each legacy video BIOS contains a VGA driver not longer used by any modern OS for more than a decade now. In 2010 AMD started a development to replace the legacy video BIOS completely, but during the next decade the newly developed GOP vBIOS still read contents from ATOM tables with the legacy video BIOS.

So we cannot delete the complete legacy part, but the VGA part. Luckily this VGA part is stored in a single big binary blob right after the PCIR header of the legacy part and in front of the ATOM data and command tables. These tables in turn use two little directories with absolute addresses to find the contents of each (data and command) table. Again the ATOMDIS tool is a valuable resource to read those directories. Confusingly the directories are named code and data table and refer to a number of code and data organized in tables, too. The directory is a table to tables...

If we cut a fixed number N of bytes from the legacy part we would need to do some hex calculations and subtract this number N from each absolute address found in the directories and rewrite the newly calculated address. 

The PCIR header and the VGA part may have different sizes in each AMD vBIOS so we cannot do the work only once, we have to adjust each AMD vBIOS family/version separately. Fortunately we can use the same modified legacy part at least for similar cards like the WX4130/WX4150/WX4170 and another modification for both the W6150M/W6170M. The cutting process has only to be done once per AMD graphics card. 

Since I do no expect any new AMD vBIOS updates for cards released from 2012-2017 (GCN 1-4) there is no need to redo it, again. We thought about developing a tool doing this automatically, ATOMDIS will already provide all functionality to read and parse the legacy vBIOS. Since it is a change once and forget process a re-usable program is not really necessary once we modded all vBIOS versions (and we did it). 

Some thoughts before starting the cutting process. All vBIOS parts are 512 byte aligned (0x200). The image size of each vBIOS part in given in block numbers - each block has 512 bytes. So cutting a multiple of 512 would keep the alignment in place, would make it simple to change this image size by just subtracting the number of blocks deleted, and finally would also make the address math more easy. 

Each address contains two byte store in reverse order. The lower byte comes first, the higher counting the multiples of 256 at second place. If we cut exactly a multiple of 512 we would just to correct this second address byte. The remaining fragments of the VGA part will be happily ignored. 

To maintain the structure of data potentially stored in larger vBIOS chips beyond the 128k limit we would have to fill the first 128K bytes with padding information (`0x00` bytes) of he same length as we cut from the VGA part. Basically all changes to an AMD vBIOS have to made within the first 128k without moving the latter part (if there is one). To make this more easy one can copy this first 128K from each vBIOS to be changed and operate on this part only. After finishing and checking success using the tools described below you can copy back the complete modified block back. This way no move to training information can happen (a lot of vBIOS versions are of size 128K and do not need such special treatment).

To understand the PCIR header structure better I added some lines of code to a Hex fiend [template](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/Tools/pci_option_rom_aus.tcl). Please download and store in the Hex Fiend templates folder of your Mac.

Basically the image length (counted in blocks of 512 byte, here 0x79) is stored twice in the header (pink boxes), using the template it is called `Image Size` and stored at byte position 0x03 (by default) and later in this particular W5170M vBIOS at 0x23c (named `Image length` here). This address is not constant and depends on the size of the header, in particular on the number and length of strings added to describe the vBIOS (vendor information). Additionally both directory addresses of data (Data Table Offset) and command (Command Table Offset) tables (red boxes)as well as the beginning of the VGA part (blue box) is marked visually using colored squares.

![W5170M legacy header using Hex Fiend and special template to parse content](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/W5170M-GOP-HEADER.png)

In addition to the contents of the directories (aka `Data Table` and `Command Table`) weh have to change both Image Size/Length entries and the directory addresses, too. The math remains always similar. 

Before I describe the process in more detail her the resulting modified header after stripping the VGA part. In the green box you will find the start of the Command Table at 0x376. Image Length/Size and table addresses have been adjusted.


---

German language personal doc





