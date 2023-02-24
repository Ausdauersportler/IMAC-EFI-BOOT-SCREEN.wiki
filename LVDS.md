Just a short update on this topic!

The M4000 and the red Dell M5100 cards came with LVDS compatible vBIOS version. Unfortunately the connector definitions used a notation not compatible with Apple macOS drivers. In detail these VBIOS version used within the `Object_Info` table the connector identifier `16` instead of `0E` as used on Apples vBIOS versions of the AMD 4670 (iMac10,1 21.5") and AMD 4850 (iMac9,1 24") cards. 

Apples drivers simply drop all connectors defined with `16` immediately and from the six connectors visible from Ubuntu Linux or with the BIOS decoder tools only the last four where recognized by macOS. Without an visible LVDS connector the internal display will not be recognized.

There are three approaches possible: 

1. adjust the vBIOS, but this would also need to populate another data table called `LVDS_Info` with values found in the Apple AMD vBIOS
2. adjust WhateverGreen (at the connector patch engine in there) to do this conversion automatically
3. using the stock WhateverGreen and a connector patch in the OpenCore config.plist 

Before I describe what can be learned from the former two possible solutions I just outline the latter approach offering working solution. 

Since macOS drops the (unknown) LVDS connectors we had to change the definition from `16` to `0E` - this broke unfortunately backlight support on the internal display. Using an external (DP connected) display we could boot into macOS and install OpenCore through OCLP with all debug flags enabled. Rebooting through OC debug into macOS using again the external display (DP connected) we could now grab the WhateverGreen debug log with all six connectors shown as defined within the vBIOS:

The  WhateverGreen debug log revealed this connector info:

```
con: @ (DBG) 0 is type 00000002 (LVDS) flags 00000040 feat 0009 pri 0000 txmit 02 enc 05 hotplug 04 sense 04
con: @ (DBG) 1 is type 00000002 (LVDS) flags 00000040 feat 0009 pri 0000 txmit 00 enc 00 hotplug 05 sense 05
con: @ (DBG) 2 is type 00000400 (DP  ) flags 00000304 feat 0100 pri 0000 txmit 11 enc 02 hotplug 01 sense 01
con: @ (DBG) 3 is type 00000400 (DP  ) flags 00000304 feat 0100 pri 0000 txmit 21 enc 03 hotplug 02 sense 02
con: @ (DBG) 4 is type 00000400 (DP  ) flags 00000304 feat 0100 pri 0000 txmit 12 enc 04 hotplug 03 sense 03
con: @ (DBG) 5 is type 00000010 (VGA ) flags 00000010 feat 0000 pri 0000 txmit 00 enc 00 hotplug 00 sense 08
```
Pulling the data out you get:
```
00000002 00000040 0009 0000 02 05 04 04
00000002 00000040 0009 0000 00 00 05 05
00000400 00000304 0100 0000 11 02 01 01
00000400 00000304 0100 0000 21 02 02 02
00000400 00000304 0100 0000 12 04 03 03
00000010 00000010 0000 0000 00 00 00 08
```
Now you have to reorder all data blocks longer that one byte (endian)
```
02000000 40000000 0900 0000 02 05 04 04
02000000 40000000 0900 0000 00 00 05 05
00040000 04030000 0001 0000 11 02 01 01
00040000 04030000 0001 0000 21 02 02 02
00040000 04030000 0001 0000 12 04 03 03
10000000 10000000 0000 0000 00 00 00 08
```
and you get this (not base64 encoded) both for the connector patch and count of 6 (Use Xcode to insert the strings!)
```
<key>connectors</key>
<data>020000004000000009000000020504040200000040000000090000000000050500040000040300000001000011020101000400000403000000010000210202020004000004030000000100001204030310000000100000000000000000000008</data>
<key>connector-count</key>
<data>06000000</data>
```

Put this into OpenCore to define `connector-count` (here 6) and `connectors` properties, reverted to the original vBIOS with 16 as LVDS connector definition and let OC do the 16->0E conversion on the fly while macOS was running! 

After Xcode insertion you can open the config.plist using a normal text editor and you will discover the base64 conversion result. These four lines below can used via copy and paste into the plist using a normal text editor. 

```
<key>connectors</key>
<data>AgAAAEAAAAAJAAAAAgUEBAIAAABAAAAACQAAAAAABQUABAAABAMAAAABAAARAgEBAAQAAAQDAAAAAQAAIQICAgAEAAAEAwAAAAEAABIEAwMQAAAAEAAAAAAAAAAAAAAI</data>
<key>connector-count</key>
<data>BgAAAA==</data>
```

After adding these lines into the DeviceProperties section side by side to the CAIL settings already provided by OCLP the iMac happily booted macOS High Sierra and later Monterey with full metal graphics acceleration support.

Uploaded the M4000 and the potentially also working M5100 (red Dell only) versions. You can create LVDS versions for the AMD M5100, HP W5170M or M6000 replacing the `Object_Info` module with the one you will find in the LVDS M5100 or M4000 versions.


