The second part of the BIOS is called the (UEFI 2.0) GOP driver (EFIRom compressed) and it is (in our context) mainly responsible together with OpenCore to enable the internal LCD of an iMac on boot to show an emulated (OC or OpenCore) boot picker (after fixing the OBJ_INFO connector information). 

You can leave the GOP part unchanged as long as it works with OpenCore as described, otherwise one can replace it completely with another GOP from a known to work GPU (even from a different chip type). Rarely you will find a third part containing microcode after the 0x20000 offset. Do not delete this data, do not change it. You may just make the complete BIOS unusable and brick the card flashing such a crippled vBIOS. The S7100X is such an example.

In case the AMD card comes without a GOP one can use this [tool](https://www.win-raid.com/t892f16-AMD-and-Nvidia-GOP-update-No-requests-DIY.html) to add a GOP automatically or one can copy and paste a GOP using a hex editor from a similar generation AMD card (in fact I believe we can use the very same GOP for all cards listed).

So very first step will be adjusting the output connector table (OBJ_INFO module) within the legacy BIOS part. This is in general necessary because the PC cards have been used in Laptops with different hardware and different video ports. We need at least one connector of type eDP with correct parameters, and another of type DP to drive the external (miniDP) connected monitor. Only in a single case the BIOS came already correctly configured.

More details to follow ...

### Limitations, again

The Saturn and Amethyst cards do not work in the iMac12,2 system properly. All those cards are of type MXM-B and will fit physically only in the big 27", additionally the TDP of those cards is 75W minimum, input can only be supplied by the bigger 27 PSU, heat output can only be guaranteed by the bigger MXM-B heat sink in conjunction with bigger space to get the hot air out of the closes system.
We observed NVRAM corruption on each restart (needing a single or double to triple NVRAM reset on each boot), the inability to wake from system sleep. Currently no real fixes have been found and in comparison to the older iMac11,1 and iMac11,3 systems, where those cards work without any such problem, we are unable to spot the differences in hardware architecture or firmware programming responsible fro this weird behavior. 
Ellesmere Ver 1.0 cards WX7100 and RX480 do not post in the iMac12,2 at all. While we found a hardware mod for the Baffin WX4150 to save this no post issue currently not workaround has been found.

