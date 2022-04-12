Short overview ...

The basic recipe is searching for an Apple Mac model with has used the same GPU we are trying to us in an iMac. Then we will get the Apple graphics driver from the Apple firmware of this model and re-use it within our MXM GPU video BIOS.

The main problem with AMD vBIOS modifications so far is the limitation to the first 128k (0x20000) bytes regardless which size the chip on the card has. This makes it impossible to add all three modules gathers from the Apple Mac firmware into the video BIOS.