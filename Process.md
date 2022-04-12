Here is the basic process

* get the EG2, EDIDParser, and CoreEG2 parts from an suitable Apple Mac (efi module)
* compress the efi module into an compatible EG2 BIOS
* replaces the GOP with the newly created EG2 part
* either add the EDIDParser and CoreEG2 to OpenCore drivers section or the iMac firmware, in the latter case you the the EFI boot picker functionality on boot by pressing alt/option
* coming around the 128k (0x20000) size limitation

