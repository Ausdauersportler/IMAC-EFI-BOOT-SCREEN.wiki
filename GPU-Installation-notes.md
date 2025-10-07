## AMD Special Installation Post

#### Facts: Which paste and prerequisites?

Use K5 Pro for the VRAM and coils, use MX-2/3/4/5 or better for the GPU and the copper plate or copper shim. Do not use K4 or K5 Pro there! In case your copper plate is not really flat use fine grain sand paper (>1000) to polish it on both sides to guarantee optimal contact to sink and GPU.

#### FAQ

You will find all information I gathered during my and other users installation attempts here. Most applies to AMD and NVIDIA cards in the same way depending on the card layout and the components needed. Sometimes one needs a Dremel to grind holes into the iMac heat sink, sometimes you need a shim to move the card up and away from the sink, sometimes both. 

##### Q1: Do I need a three pipe sink with the WX4170?

The WX4170 with the unlocked vBIOS and higher core/memory frequencies has a power draw of at least 50W on average. You will experience a more stable system using the 3-pipe Mid 2011 heat sink and you will avoid problems as shown in this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30193016).

#### Q2: Do I need the copper shim or some tape when installing the WX4130/WX4150/WX4170/M4000/M5100/M6000/W5170M/M6100/W6170M and RX5500XT/RX6600M# card?

Yes, you need it! It is not a nice to have, it is necessary to avoid burning the new card! Dozens of users experienced shorts, boot-chime-loops, and finally burned their cards to death trying so hard to get it working.

The GPU is flat, does barely get into contact with the copper part of the sink and needs an additional copper plate / shim to bridge this gap (size 15mm x 15mm size and 0,3 - 0,8 mm thickness at maximum). Depending on sink and card a thinner plate may work well. Check visually after premounting it using a flashlight. The main reason for problems are either the flat GPU or big metal components on the new card higher than the GPU itself causing shorts.

Put the shim directly on the CPU using thermal paste on both sides to guarantee optimal heat transfer from the GPU to the copper plate and down to the heat sink. The shim usually has a side with rounded edges, put this side on the sink! 

![placing the shim](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/WX4130%2B1mmCopper.jpg)

The success of this operation can be checked by running a Unigine Valley benchmark and observing the temperatures of the graphics card (Grafikkarte in attached pictures) and the GPU Heat sink (Grafikkarten-Kühler in picture). The difference should be less than 10C. This nearly perfect example I got after a 30 minute Valley run: 48C on the card and 46C on the sink using Macs Fan Control to control the ODD fan according to the GPU heat sink temperature (range 35C-55C).

Using the same WX4130 in a different iMac gave me a better benchmark result and a difference of 54C for the card and 52C for the sink running the fan at 2286 rpm. Using no copper plate a 20C difference and GPU temps above 70C.

![WX4130 GPu with copper shim installation](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/images/WX4130-TEMPS.png)


#### Q3: Do we need a special installation of the K610M?

Yes, depending on the heat sink you may need a 0.5mm or sometimes 1mm plate to avoid contact of cards components to the sink.

#### Q4: My GPU listed above sits perfectly on the heat sink, do I really need a copper plate?

Every week such a question comes up and shortly after the same user complains about high and uncontrollable temps on the GPU heat sink or even worse about a boot-looping iMac. I am so tired of all this.

#### Q5: Where do I get such a copper plate / shim and thermal paste?

Search the same sites as you would when looking for a new graphics card. It is standard stuff used by PC repair shops all over the world.