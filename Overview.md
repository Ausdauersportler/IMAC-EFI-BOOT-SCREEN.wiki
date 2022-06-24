The basic recipe is searching for an Apple Mac model with uses the same GPU (type) we are trying to use in an iMac. Then we will get the Apple graphics driver from the Apple firmware of this particular model and re-use it within our MXM GPU video BIOS.

AMD has tried to confuse customers with an endless series or rebranding and renaming of only a few different GPU cores. So one can group all the AMD GPU types (here we focus on MXM modules, only) into different subsets using the same driver and firmware on macOS and Apple systems.

1. Venus (M4000, M5100, M6000, W5170M)
2. Saturn (M6100, W6170M)
3. Amethyst (W7170M, S7100X)
4. Baffin (WX4130, WX4150, WX4170)
5. Ellesmere (WX7100, RX470, RX480)

So we will be able to reuse the same modifications on each member of these subsets and we have only to manage as of now five different video BIOS modifications (cum grano salis).

The main problem with AMD vBIOS modifications so far is the limitation to the first 128k (0x20000) bytes regardless which size the chip on the card has. This makes it impossible to add all three modules gathers from the Apple Mac firmware into the video BIOS in a single short operation. 