This is my incomplete list to the most common (hardware) issues collected and compiled until 2021 with Apple iMac models build and offered between 2009 and 2011 and some thoughts about it. The information, links and experiences have been provided by many more users from the great MacRumors thread. 

Before starting your repair please check your current hardware using either [AHT](https://github.com/upekkha/AppleHardwareTest) or download [ASD](https://forums.macrumors.com/members/1132239/). It would be a nightmare to add a new expensive GPU, memory, a faster CPU, BT modules and more just to figure out the system board has a defect beyond repair. Starting with a GPU dead iMac does not mean only the GPU is dead.

### Some valuable resources

1. You need some hardware tools or a guide: Check the ifixit.com [repair guides](https://www.ifixit.com/Device/iMac_Intel) for Intel iMacs build between 2009 and 2011
2. [Apple Service Diagnostic](https://www.makeuseof.com/tag/apple-service-diagnostics-mac/) (short ASD) a chance (e.g. version [3S145A](https://mega.nz/folder/axkn1IYT#m9u0y945CYMpljuBJGx8tQ) is for both iMac mid 2011, this is copyright protected software, hard to find and get and run). Do not use OpenCore to set another board-ID, ASD will fail. Disconnect all other boot devices and boot the EFI version and choose on error: "Continue". 
3. [Apple Hardware Test](https://github.com/upekkha/AppleHardwareTest) another test tool provided by Apple.
4. You have no terminal or hardware experience: Try to find local help with more sophisticated MacOS or Linux system administration experience!
5. Apple Technician Guide: - [2009 and 2010 iMacs (iMac11,1 iMac11,2 iMac11,3)](http://tim.id.au/laptops/apple/imac/) - [21.5" 2011 (iMac21,1)](http://docshare01.docshare.tips/files/23542/235427388.pdf) - [27" 2011 (iMac12,2)](https://vdocuments.site/apple-technicians-guide-imac-27-inch-mid-2011.html)

 The first steps will be resetting the PRAM and resetting the SMC - following these guides.


### Upgrading your hardware 

Just follow a simple step by step plan:

- add an SSD and check it because using the older HDD with modern Big Sur+ macOS versions is a pain (iMac11,3 and iMac12,2 have a 2nd SATA port for a 2nd disk, you only need an additional SATA connector cables and a SATA-PWR splitter)
- then upgrade memory and do the AHT/ASD test, again!
- install the latest supported macOS (High Sierra or El Capitan on iMac9,1) to avoid any additional software/patcher problems later on. This latest supported macOS will also update your iMac firmware to the latest and greatest Apple provided.
- backup your iMac firmware and the new dGPU vBIOS in advance usage the [GRML Linux tool](https://github.com/Ausdauersportler/GRML-FLASH)
- no replace the GPU and check it running some simple benchmarks
- then upgrade the BT/WiFi and check it
- finally do the macOS update using the famous [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher)
- please avoid starting with a patched and unsupported macOS 
- finally do the AHT/ASD test, again!

If you change several things in one big step and something breaks you have no clue where to start searching! 


### You are in trouble, something is not working, here some shots

1. run AHT or ASD (EFI version) to check all hardware components, especially memory modules 
2. PRAM reset 
3. SMC reset (how to: see others 4.) 
4. BR2032 battery check and replacement with CR2032 (BR is a high temper version and sometimes difficult to find) 
5. check GPU with Linux or Windows using the UNIGINE Valley if MacOS boot fails 
6. get an external display (miniDP) to check video output and a wired keyboard/mouse to be sure that you can use the system after a PRAM reset 

### Some common hardware problems experienced

0. New GPU is not working!
Are you sure to have a working video card and have you ever seen it running in another system?
No? This is really bad! 
1. Linux flash utility does not work (check it using another Mac or PC in advance, check your router settings)
2. amdvbflash does not recognize your AMD GPU: reset the PRAM once and use the lastest version, you may also need to re-seat the GPU within the MXM slot or clean the MXM slot. Happened to me from time to time when trying a lot of cards in my test system. (S7100X needs clip flashing all the time)
3. HP NVIDIA GPU not flashed: You will likely not see more than a single status LED until it has been flashed.
4. Dell NVIDIA GPU not flashed: If you do not get a chime and a second LED it is likely dead. Flash and check, again.
5. Dell or HP NVIDIA GPU flashed: If you do not get a chime and a third LED it is likely dead or badly installed or you tried the wrong GPU!
6. new WX7100 AMD or RX480 GPU: Mid 2011 system does not boot. Most likely you have a [VER 1.0 card](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30121373) which is simply not working in these system. GPU can be perfectly fine running in PC or Late 2009 and Mid 2010 system. 2011 systems need a VER 1.1 card!
7. There is no RX480 VER 1.1 card - so it will never run in iMac 2011
8. Dell/HP WX4130/WX4150/WX3200 card: The blue HP WX4150/WX3200 needs this [mod](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/wiki/A-mod-for-HP-WX4150-and-WX3200-cards%E2%80%8B) to work in the 2011 iMac12,2 27 inch models and another mod described on the same page top run on iMac11,2 systems. Check your card before applying any mod.
9. HP WX4170 card: some come without a vBIOS chip and needs another [mod](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/wiki/A-mod-for-the-EEPROM%E2%80%90less-AMD-WX4170-cards%E2%80%8B) to add the BIOS chip. (solved and solution added to first post)
10. NVIDIA GPU in iMac11,x (Late 2009 and 2010) causing sleep problems: This is a GPU or hardware issue. Sleep is working with these systems without any known problems. If you have such issues you either got a slightly not working GPU or you messed up the rebuild of the system after installing the GPU.
11. NVIDIA MXM-B GPU causing high temps (90C+) under load. You might have just a bad hardware installation of card on sink, not properly prepared the sink with a Dremel, over clocking the vBIOS or a mix of all. If you need a gaming machine take care of heat management and installation.
12. iMac is not booting into the login screen/boot stuck at approx. after 60% or the progress bar/iMac reboots after short period of time: GPU is dying or badly installed. Getting a boot screen or booting the Linux flash utility does not prove a card to be fully functional. You need to get it into the MacOS login screen and then run some real load tests.
13. NVIDIA GPU booting into white screen: possibly no video memory support, check your card and first post table of BIOS links and read the posts about the supported memory types.
14. NVIDIA GPU causing sleep issues on iMac12,x: happens rarely and since it is not the normal case it must be related to this particular card. Check if this happens on High Sierra, too. If this test fails you have a broken or incompatible card. (software sleep issues on OCLP based systems are solved by disabling the other known cause, the HD3000 iGPU by default. So if you still have sleep issues with OCLP it is another hardware problem, not the software!)
15. missing USB support on boot: POST did not work completely after new GPU has been installed. Sometimes you cannot use mouse, keyboard, BT (all USB devices) - this is likely caused by a failing POST (power on self test) and the root cause is the newly inserted GPU. Check the GPU in another system. Disconnect GPU and do three PRAM resets and retry. Try this [fix](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31016904)....
16. iMac does not boot at all or crashes under GPU load:
    1. dying GPU
    2. bad card installation, making contact of card components with the sink *or* have no firm direct contact of the GPU with the copper part of the sink, this needs an additional copper plate to bridge the gap. To avoid contact use electrical tape to isolate the part, where big coils or caps may touch the sink. On the 21.5" sinks you already find such strips only usable for the original cards. The layout of each MXM GPU card is slightly different.
    3. happens rarely: a new SSD and a new GPU and the internal LCD on iMac12,2 may not work at the same time. this might be a [fix](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31016904). root cause is an SMBUS collision
17. boot-chime-boot-chime loop: had to pull the wall power connector to stop this, then pull the GPU, again. Start the system without the GPU and do three RPAM resets in a row. Then shutdown, reinstall the GPU and power on. The loop should be history!! Reason unknown…
18. system crashes: bad memory, it may even survive a memtest or 2h ASD memory check, but let the system crash anyway - replace modules one by one or boot using only a single one. We had even one case where it worked which High Sierra and not with Catalina on very the same system.
19. system does not boot, only three beeps after chime: missing memory, install at least one module
20. missing functionality: forgot to connect a single cable or did not press the plugs firmly in (had all this at least once with USB, BT, WIFI, microphone, sound, thermal sensors)
21. fast GPU check fails: checking the bigger MXM-B cards without a sink, the system shuts down shortly after post because GPU is overheating or the GPU die is reporting no heat transport or too fast heat up. This is the best method to kill a new card!
22. bad logic board - hard to find out: had one 27" 2011 board working somehow with a K2100M with regular unforced reboots from time to time and not really working with a bigger K4100M installed. After boot it made it barely to the login screen, failed to work for more than 5 minutes, then rebooted. Changing every single part does not end with another result. Missing USB and BT functionality from time to time. Had to give up this board at the very end after three days checking. Found bad memory in this system, too.
23. new AMD GPU and a GOP or EG bios flashed, no third LED by default: Only first, second and finally the fourth will work after boot . If you do not get the internal LCD and the fourth LED running after complete boot the GPU is likely dead or not working within your particular systems (WX4130, WX4150, WX7100)
24. new AMD GPU and GOP or EG bios flashed, High Sierra and no internal LCD working: You will not get the internal LCD switched on unless you connect an external display to the miniDP ports close to the USB ports.
25. AMD GCN1-3 GPU installed in iMac12,x does not boot properly: known issue, no fix, no support
26. AMD GCN1-3 GPU installed in iMac12,x does not wake after sleep: known issue, no fix, no support
27. new different GPU - cannot find a suitable BIOS: you missed to read the tables on the post #1 in advance or got another GPU because it was so cheap or lying around. bad luck, no help available.
28. system crashes under heavy GPU load: only on a different level, GPU may be dying or overclocking is overloading the system. Check the vBIOS versions in advances. Happens most likely with 780M and 880M while gaming. Use the fans to get the heat out!
29. system turns off automatically while gaming: the power draw and heat production was too high. the system was designed to handle 75W cards. Some new cards can easily draw up to 130W. New vBIOS versions are limited to this 75W - overclocking or turning back to original settings will cause an unstable system. Get yourself a play station.
30. LCD remains dark: (black screen issue NVIDIA -> software 3.) or dead inverter board (check both with original GPU)
31. system unstable under load, installation of an Nvidia MXM-B card in an 21.5 system: power supply cannot deliver peak voltage used by combination if GPU, CPU, memory, disks, etc.
32. observing x8 PCI lane width with some AMD cards (K610M, Wx4130/WX4150/WX4170): this is normal and not a problem
33. observing x8 PCI lane width with Nivida card or AMD WX7100: this might not be normal and a problem
34. bad Valley performance compared to published results: a single missing temp sensor will deny the CPU boosting . Valley depends to 50% on the CPU. So you will only see max values with a properly boosting CPU. Check all cables, probably do a SMC reset (how to: section other 4. below) and a cold start
35. bad Valley performance compared to published results: check the Valley settings!!! Valley result became worse with new macOS versions, highest scores will be likely achieved on High Sierra using the very same hardware. Valley depends on the CPU, too! The more powerful the CPU, the better the results.
36. system does not start any longer after internal installation of (new) SSD: try to use a SATA splitter cable (it will disconnect one unused pin) - has happened on all systems with various cards (may depend on SSD only)
37. iMac 27 Late 2009/Mid 2010 internal LCD stays black: possibly you knocked off a little [component](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-29924849) Q9001 from your system board when pulling the GPU including the metal frame.
38. iMac 27 Mid 2011 system will not boost and all sensors are connected: possibly you knocked one or both a little [components](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-29852563) L5500 and/or L5501 from your system board when pulling the CPU fan connector. [Here](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30029170) you can see you to wire the left over solder points to get you CPU boosting, again.
39. internal LCD has a known defect: if you own or buy another panel (same size) from a different system (late 2009 until end 2011) you can [exchange the electronics](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-29816795) of the panels.
40. CPU does not boost: The PSU has [three temp sensors,](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30696981) too. If [these](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30697501) do not report the correct temp value back to the system board and the SMC CPU boost will break. Take a look at this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30703791).
41. fans going wild: either you forgot a temp sensor to connect back or you damaged your system board. try SMC and PRAM reset before reopening the iMac.
42. I lost a temp sensor, what can I do? Depending on the type buy a spare part via eBay or take a look at this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30199915).
43. W5170M card is not working properly in your iMac11,2 or iMac9,1: SMBUS conflict, needs desoldering of [resistors](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-32048220)
44. sleep/wake failing even with the stock Apple GPU - happens rarely and a new Gpu will not fix it. could be firmware, could be system board -> disable system sleep
45. [PCH temp](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-32386236) reading broke after update and eventually the user found out it was a broken firmware. re-flashing his firmware-backup solved the problem.
46. facing a combination of some of the listed problems: have fun to sort this out on your own
software

### Some notes:

1. OCLP has included all kind fixes. If you need more information please read the great [OCLP documentation ](https://dortania.github.io/OpenCore-Legacy-Patcher/) or the [OLCP issues list](https://github.com/dortania/OpenCore-Legacy-Patcher/issues).
2. Using OCLP OpenCore injection of WhatEvergreen and Lilu and installing the same extensions at the same time on disk in S/L/E as proposed in the past prevents the system booting (same symptom and hardware 9.)
3. Black or blank screen (post#1) - sometimes you can solve this only with remote access or with connecting an external display to get working screen. Boot into the AGC patched system or installation of OCLP solves the issue. PRAM reset may give it a come back in Mid 2010 and Mid 2011 systems.
4. iMac12,x 2011 system cannot sleep with [@dosdude1](https://forums.macrumors.com/members/669685/) patched Mojave or Catalina, check MacRumorses famous post #1 section
5. AMD card has no acceleration (wrong or missing OpenCore or OCLP installation, post #1)
6. Mojave or Catalina with sluggish video performance: ([@dosdude1](https://forums.macrumors.com/members/669685/) patcher installed the legacy video patch, post #1)
7. QuickSync aka HD3000 iGPU H.264 acceleration does not work with Big Sur and Monterey on iMac12,1 Mid 2011, the former patches using parts from High Sierra break other functionality on Big Sur+. You have to give it up on Big Sur+
8. Monterey dropped Kepler support. Patching succeeded, but it became harder on Ventura and Sonoma.

