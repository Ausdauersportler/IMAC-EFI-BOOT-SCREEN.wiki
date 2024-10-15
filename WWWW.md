# What works with what?

After years of suffering with web technology of the last millennia on Mac Rumors I decided to move the documentation post over to this page and give up maintenance there.

Goal of this page is to provide tools, information, and software to upgrade your iMac using a working metal [MXM3](https://en.wikipedia.org/wiki/Mobile_PCI_Express_Module) slot GPU opening the gates to most recent macOS versions including Mojave, Catalina, Big Sur, Monterey, Ventura, Sonoma, and Sequoia. There is information how to repair or revive broken graphics cards, this is out of scope.

This is not really a plug and play solution! You need some macOS / Unix system administration knowledge, the ability to run programs from the Terminal app and some manual skills to assemble your iMac again. If you have not done this before, get some local help in advance and make a complete [plan](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-29967927), get the tools, make notes while reading through this page several times and check the thread! Get a card, wait for another rainy Sunday and start your project and have fun!

It is HIGHLY recommended that you read through this post, open all known issues sections in all spoiler sections below, check the FAQ section before asking questions. Then, reread the information. This forum does not provide internal page links, therefore we have to use the SPOILER tags to force some structure into this long and complex post. Just open the SPOILER sections to discover more information.

Before you post a question please add a signature to your account settings reflecting your machine type, graphics card, and possible even the problem you have. This signature sticks with every post you make and helps other to keep track and understand what is going on. If you do not get an answer you likely ignored to read this docs.

## Please read me first!

#### Q: Which graphics card will work at all?

Only cards fitting into the [MXM3](https://en.wikipedia.org/wiki/Mobile_PCI_Express_Module) slot can be installed in the iMacs models listed below. Older iMacs have an MXM2 type slot which is incompatible with newer MXMX3 cards.

#### Q: Which MXM3 card will physically fit into my iMac?

There are smaller MXM-A cards which can be physically installed in all systems listed below. No heat sink mod needed! (see picture attached to post).

There are bigger MXM-B cards running stablely only in the 27" models. These cards can be installed into a 21.5" or 24" model MXM3 slot, but will be unstable due to their high [power draw](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/page-127?post=27861323#post-27861323), will not fit onto the smaller heat sink, will over heat the iMac after a short while or simply not boot. Do not try it and do not ask for support!

Nearly all those MXM-B cards need the big three copper pipe MXM-B [heat sink](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-29450971) from the 27" mid 2011 model with the 6970M card to get the generated heat out of the system under load - and all NVIDIA need a heat sink mod with a Dremel (see picture attached to post). A few AMD cards need a different Dremel mod. Check the GPU tables for details.

#### Q: Which card can be installed in my iMac model and will work properly?

You will find for every graphics card family a more detailed support table below.


graphics card/iMac model | iMac9,1 24 | iMac10,1 21.5 | iMac10,1 27 | iMac11,1 | iMac11,2 | iMac11,3 | iMac12,1 | iMac12,2
-- | -- | -- | -- | -- | -- | -- | -- | --
connector type | LVDS | LVDS | eDP | eDP | eDP | eDP | eDP | eDP
NVIDIA (EFI) | no | no | no | yes | yes | yes | yes | yes
AMD GCN 1-3 | yes | yes | yes | yes | yes | yes | no | no
AMD GCN4 | no | no | yes | yes | yes | yes | yes | yes
AMD RDNA | no | no | yes | yes | no | yes | no | yes

#### Q: Is there is a single optimal card?

No! Your iMac model, your budget, your comfort level with doing modifications, your ability to live with unresolved issues, your computing needs, the local market, etc. will determine the card to be used.

#### Q: Where do I get a card?

Unfortunately, this thread cannot help you source cards as there are too many variables involved. Do not post online offers, these are out of date the moment you publish it.

#### Q: Is there a most feature rich card?

There is a feature rich card - the AMD WX4130. But it will work only in eDP (see table below) iMacs without modification using the EFI or GOP vBIOS. Like other GCN4 cards this model offers DRM, 4K HEVC, 4K H.265, VideoToolbox, and native macOS Monterey support. Still usable with patches on Ventura and Sonoma and Sequoia, but YMMV.

#### Q: What are the most future proof cards?

AMD GCN4 and AMD RX 5500 XT cards - the latter lacks Ventura, Sonoma, and Sequoia support with OCLP.

#### Q: Is there a card which will fit in all iMac models?

No, unfortunately not. Check the table above. No card will run in all iMacs properly regardless which BIOS you have flashed.

#### Q: Are there incompatible combinations of cards an iMacs?

Yes, there are! But there is a most compatible receiver, the iMac11,3 27, which can run literally every card tested, listed, or mentioned on the thread (iMac11,1 is compatibly in the same way). For all other iMacs you have to read and work through this entire page.

Read through this information carefully in order to choose the best card for your needs.

#### Q: Which graphics card will work at all?

Only cards fitting into the [MXM3](https://en.wikipedia.org/wiki/Mobile_PCI_Express_Module) slot can be installed in the iMacs models listed below. Older iMacs have an MXM2 type slot which is incompatible with newer MXMX3 cards.

#### Q: Which MXM3 card will physically fit into my iMac?

There are smaller MXM-A cards which can be physically installed in all systems listed below. No heat sink mod needed! (see picture attached to post).

There are bigger MXM-B cards running stablely only in the 27" models. These cards can be installed into a 21.5" or 24" model MXM3 slot, but will be unstable due to their high [power draw](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/page-127?post=27861323#post-27861323), will not fit onto the smaller heat sink, will over heat the iMac after a short while or simply not boot. Do not try it and do not ask for support!

Nearly all those MXM-B cards need the big three copper pipe MXM-B [heat sink](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-29450971) from the 27" mid 2011 model with the 6970M card to get the generated heat out of the system under load - and all NVIDIA need a heat sink mod with a Dremel (see picture attached to post). A few AMD cards need a different Dremel mod. Check the GPU tables for details.

#### Q: Which card can be installed in my iMac model and will work properly?

You will find for every graphics card family a more detailed support table below.

graphics card/iMac model	iMac9,1 24	iMac10,1 21.5	iMac10,1 27	iMac11,1	iMac11,2	iMac11,3	iMac12,1	iMac12,2
connector type	LVDS	LVDS	eDP	eDP	eDP	eDP	eDP	eDP
NVIDIA (EFI)	no	no	no	[yes](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31995643)	[yes](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31995643)	yes	yes	yes
AMD GCN 1-3	yes	yes	yes	yes	yes	yes	[no](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30780910)	[no](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30780910)
AMD GCN4	no	no	yes	yes	yes	yes	yes	yes
AMD RDNA	no	no	yes	yes	no	yes	no	yes

#### Q: Is there is a single optimal card?

No! Your iMac model, your budget, your comfort level with doing modifications, your ability to live with unresolved issues, your computing needs, the local market, etc. will determine the card to be used.

#### Q: Where do I get a card?

Unfortunately, this thread cannot help you source cards as there are too many variables involved. Do not post online offers, these are out of date the moment you publish it.

#### Q: Is there a most feature rich card?

There is a feature rich card - the AMD WX4130. But it will work only in eDP (see table below) iMacs without modification using the EFI or GOP vBIOS. Like other GCN4 cards this model offers DRM, 4K HEVC, 4K H.265, VideoToolbox, and native macOS Monterey support. Still usable with patches on Ventura and Sonoma and Sequoia, but YMMV.

#### Q: What are the most future proof cards?

AMD GCN4 and AMD RX 5500 XT cards - the latter lacks Ventura, Sonoma, and Sequoia support with OCLP.

#### Q: Is there a card which will fit in all iMac models?

No, unfortunately not. Check the table above. No card will run in all iMacs properly regardless which BIOS you have flashed.

#### Q: Are there incompatible combinations of cards an iMacs?

Yes, there are! But there is a most compatible receiver, the iMac11,3 27, which can run literally every card tested, listed, or mentioned on the thread (iMac11,1 is compatibly in the same way). For all other iMacs you have to read and work through this entire page.

Read through this information carefully in order to choose the best card for your needs.

card/system family | iMac9,1 24 | iMac10,1 21.5 | iMac10,1 27 | iMac11,1 | iMac11,2 | iMac11,3 | iMac12,1 | iMac12,2
-- | -- | -- | -- | -- | -- | -- | -- | --
connector type | LVDS | LVDS | eDP | eDP | eDP | eDP | eDP | eDP
NVIDIA (EFI) | no | no | no | yes | yes | yes | yes | yes
AMD (GOP) | yes | yes | yes | yes | yes | yes | yes | yes
AMD EG2 (EFI) | no | no | no | yes | yes | yes | yes | yes
AMD EG (EFI) | yes | yes | yes | yes | yes | yes | yes | yes


* NVIDIA (EFI): EFI boot screen support, press alt/option on boot, Windows EFI/UEFI support, only eDP
* GOP: OpenCore for emulated boot picker (press ESC on boot, not alt/option), Windows UEFI support
* AMD EG2: EFI Boot screen support with [iMac EG2 firmware modification](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31668342), limited Windows UEFI [support](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/wiki/Limitations#windows-10-uefi-support)
* AMD EG: EFI Boot screen using the EnableGop driver enhancing GOP, Windows EFI/UEFI supporNVIDIA (EFI): EFI boot screen support, press alt/option on boot, Windows EFI/UEFI support, only eDP
* GOP: OpenCore for emulated boot picker (press ESC on bootQ: Which iMac models can be upgraded?

#### Q: What does GOP and EFI mean at all?

GOP is an UEFI2.0 driver found in any properly flashed post 2012 graphics cards. Our iMacs uses EFI 1.1 drivers to provide the well known Apple EFI boot screen. The GOP driver - on the other hand - will provide an emulated boot picker (press ESC on boot, not alt/option) when using OpenCore boot loader and it provides Windows 10/11 UEFI driver support.

Since Apple owners are used to the EFI boot picker we developed drivers to support the EFI picker. All NVIDIA vBIOS have an EFI driver included, for AMD we have two different developments named EG2 and EG. We recommend using the EG version.

#### Q: What is the difference between AMD and NVIDIA cards?

AMD cards have better macOS support, in particular on Monterey and later and there is at least a single model for every MXM3 iMacs available. AMD GCN1-3 need 10.10, AMD GCN4 need 10.12 and Navi cards need 10.15 minimum to get macOS driver support.

NVIDIA cards lost support with Monterey. Patching started there an became with Ventura and Sonoma more and more difficult, expect to only limited support with Ventura and later macOS versions. Do not fall for old over priced 8GB cards just to run Big Sur. But you can run older macOS versions back to 10.8.3 using a NVIDIA card. You cannot use NVIDIA properly in LVDS iMacs (no EFI boot screen support).

#### Q: What is about other MXM3 cards?

Post High Sierra macOS support is limited to NVIDA Kepler GPU and AMD GPU from 2012+ (GCN1-4, RDNA), therefore we do not discuss the use of Maxwell or Pascal cards here, although these run perfectly with High Sierra, Windows, and Linux. Check this [thread](https://forums.macrumors.com/threads/imac-2011-maxwell-and-pascal-gpu-upgrade.2300989/) to get more information.

#### Q: What does patching with OCLP does to my macOS installation?

When Apple publishes a new macOS and drops support for older hardware usually drivers for older hardware will be removed from new macOS versions. To maintain support the OCLP team has to identify those drivers and re-insert them into the recent macOS. This sounds like playing with Lego (software) pieces, unfortunately it is much more complex. Starting with Monterey for Kepler and with Ventura for AMD this patching process could not completely recover full functionality. Patching is now altering the root volume installation provided by Apple. It needs lowering SIP (disable it partially, which cannot be enabled, again). One result is the loss of delta OTA updates. Whenever the update process starts Apple will notice the altered root volume and load a full installer to recover the complete installation. Finally Apple changed compiler flags for macOS and now it needs a CPU capable of running AVX2 instructions - another obstacle since no iMac CPU from the list above supports AVX2.

## Working AMD graphics cards

### AMD cards with LVDS support

Support for: iMac9,1 24" and iMac10,1 21,5

All details about LVDS support can be found in this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31995643). Please also read this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31995643) to understand how to setup OpenCore through OLCP in advance to boot macOS properly.

There are different versions for iMac10,1 (EnableGop-LVDS) and iMac9,1 (EnableGop91-LVDS) - please check carefully which version you need. The bigger MXM-B cards will only fit into the 24" iMac9,1 with GT130 or ATI 4850 card. This GPU generation named GCN1-3 need macOS 10.10 minimum.

Modern graphics cards like GCN4 generation and later lack hardware support for LVDS signals. So we will not see any GCN4 cards with LVDS BIOS. But there is a hardware hack for the iMac9,1 and iMac10,1 to connect the internal LCD with a [display driver board](https://www.ifixit.com/Answers/View/213674/iMac+dead.+used+as+a+monitor+lcd+panel), rerouting the connector trough the memory door to the miniDP port. This makes the internal panel working as an external one and thus supports more recent GCN4 and NVIDIA cards - but without any brightness control. If you find a controller board with DCC tools like MonitorControl will work. Since the EFI picker will also show up on the externally connected internal display you could have everything what you want.

Cards can have different VRAM, please download the version matching your card.

#### LVDS GPU table

Card | Boot Screen | Brightness Control | 21.5/24/MXM | Heat Sink Mod | OGL | MET
-- | -- | -- | -- | -- | -- | --
Venus family: |   |   |   |   |   |  
AMD M4000 | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 809 | 19
AMD M6000 | yes (EFI) | yes (natively) | no/yes/B | 24 iMac9,1 only | 1010 | 30
AMD M5100 | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 983 | 31
AMD W5170M | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 932 | 30
AMD M6100 | yes (EFI) | yes (natively) | no/yes/B | 24 iMac9,1 only | 1300 | 45
AMD W6170M | yes (EFI) | yes (natively) | no/yes/B | 24 iMac9,1 only | 1500 | 45

The W6170M overheats the iMac9,1 on long Valley or gaming runs. So it is a working option unless you are abusing it. The older C2D CPU limits OpenGL test results while metal results remain the same.

### AMD GCN 1-3 cards

Support for: iMac10,1 27" - iMac11,1 - iMac11,2 - iMac11,3 only

This GPU generation is named GCN1-3 and needs macOS 10.8 minimum.

All EG and [EG2](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31668342) (both) EFI and GOP (no EFI, only OC picker) vBIOS version can be found on the external Github [repository](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/tree/main/EG). Since there are similar cards with different VRAM, please download the version matching your card. The Info links below lead you to one or more posts where support has been announced for that particular card. Read the information published in those Info post.

#### known issues

- all cards listed below cause a crash on wake on iMac12,x systems (disable sleep) or severe NVRAM corruption on cold boot needing one or more PRAM reset to start properly. It is not a great idea to use such a card in the iMac12,x systems. A few cases were reported with working cards, in all cases the old 3.5 inch HDD was still in use. This device may cause some delays in the power on and wake process avoiding the GPU to fail (aka wake successfully).
- you need OpenCore (OCLP 0.4.0 and later) to setup and run those + cards, no EFI boot picker available
- check the vBIOS links for more details and compare OCLP generated config.plist with the settings there in case to trouble
- some cards cause additional SMBUS address problems (W6170M, W5170M), CPU thermal readings are partly broken (hardware issue, needs modding the card)
- W5170M does not run properly in the iMac11,2 (hardware issue, needs [modding](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-32048220) the card), use Dell M5100 instead
- no card liste below will run properly in iMac12,2, please do not try unless you want to develop/explore a solution for the NVRAM corruption problems and failing start/reboot/boot problems happening on this machine, sleep and wake is broken using such a card
- VRAM support may not be complete, we have already created some special versions. So please visually check your own card and read the print on the VRAM chips to get the correct version to flash! Using the wrong vBIOS may brick your card and would need a clip to recover.
- GOP vBIOS version have problems to work/sync with external displays. sync needs display sleep, press SHIFT+CRTL+EJECT and wake the iMac up again.
- all MXM-B cards need a heat sink mod with a Dremel

#### GCN 1-3 GPU table

Card | Boot Screen | Brightness Control | 21.5/27/MXM | Heat Sink Mod | OGL | MET
-- | -- | -- | -- | -- | -- | --
Venus family: |   |   |   |   |   |  
AMD M4000 | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 809 | 19
AMD M6000 | yes (EFI) | yes (natively) | no/yes/B | yes, 2 pipe MXM-B | 1010 | 30
AMD M5100 | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 983 | 31
AMD W5170M | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 932 | 31
Saturn family: |   |   |   |   |   |  
AMD M6100 | yes (EFI) | yes (natively) | no/yes/B | yes, 2 pipe MXM-B | 1024 | 30
AMD W6170M | yes (EFI) | yes (natively) | no/yes/B | yes, 3 pipe special install | 1805 | 57
AMD W6150M & E8870 | yes (EFI) | yes (natively) | no/yes/B | yes, 3 pipe special install |   |  
Tonga family: |   |   |   |   |   |  
AMD W7170M | yes (EFI) | yes (natively) | no/yes/B | yes, 3 pipe |   |  
AMD S7100X | yes (EFI) | no (hw mod needed) | no/yes/B | yes, 3 pipe | 1812 | 86

OGL column: OpenGL performance based on the [Unigine Valley](https://docs.google.com/spreadsheets/d/1-sV4vxvmq30jvjIo3iXxe42LJjv2qRwVtVWCjobhxLI/edit?usp=sharing) score from this [table](https://docs.google.com/spreadsheets/d/1-sV4vxvmq30jvjIo3iXxe42LJjv2qRwVtVWCjobhxLI/edit?usp=sharing).

MET column: Metal performance based on [MetalBench](https://github.com/Alia-Traces/MetalBench/releases/download/v2.0-beta.1/MetalBench_2.0b1.zip) score from the [table](https://docs.google.com/spreadsheets/d/1A7H3O9AMEREvZz1yEOmf5I0L202gJ4TEQZdIioUMzSM/edit?usp=sharing).

### AMD GCN4 cards

Support for: iMac10,1 27" - iMac11,1 - iMac11,2 - iMac11,3 - iMac12,1 - iMac 12,2

Card | Boot Screen | Brightness Control | 21.5/27/MXM | Heat Sink Mod | OGL | MET
-- | -- | -- | -- | -- | -- | --
AMD WX3200* | yes (OC and EFI) | yes (natively) | yes/yes/A | no, special install | 1753 | 49
AMD WX4130 ** | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 1805 | 53
AMD WX4150 ** | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 1805 | 62
AMD WX4170 ** | yes (EFI) | yes (natively) | no/yes/B | no, special install | 2156 | 73
AMD RX470 ** | yes (EFI) | yes (natively) | no/yes/B | no, 3 pipe 2011 | 2700 | 145
AMD RX480 ** | yes (EFI) | yes (natively) | no/yes/B | no, 3 pipe 2011 | 2800 | 150
AMD WX7100 ** | yes (EFI) | yes (natively) | no/yes/B | no, 3 pipe 2011 | 2949 | 170

OpenGL performance based on the [Unigine Valley](https://docs.google.com/spreadsheets/d/1-sV4vxvmq30jvjIo3iXxe42LJjv2qRwVtVWCjobhxLI/edit?usp=sharing) score from this [table](https://docs.google.com/spreadsheets/d/1-sV4vxvmq30jvjIo3iXxe42LJjv2qRwVtVWCjobhxLI/edit?usp=sharing). T
MET column: Metal performance based on [MetalBench](https://github.com/Alia-Traces/MetalBench/releases/download/v2.0-beta.1/MetalBench_2.0b1.zip) score from the [table](https://docs.google.com/spreadsheets/d/1A7H3O9AMEREvZz1yEOmf5I0L202gJ4TEQZdIioUMzSM/edit?usp=sharing).

** These AMD cards are much more modern, but more difficult to source. Check the online offers carefully (the differences are explained above). The cards are be [supported](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html#polaris-10-and-20-series) natively with Sierra and later. Latest known working macOS version is currently Monterey. Partial support on Ventura.
* The AMD WX3200 uses a simple Lexa GPU core, supported by macOS using a spoofing trick. It does not offer VA (needed for FinalCut and DaVince and similar) but DRM support. At a similar price the WX4130 is possibly a better choice. The card is relatively new from 2019.

### AMD RDNA GPU

Support for: iMac10,1 27" - iMac11,1 - iMac11,3 - iMac 12,2

Lately some used RX 5500 XT MXM dGPU models were available in China built for crypto mining back in 2019/2020.
Additionally Sonnet used different models (MXM non standard size) in their eGPU offerings.
You find preliminary results with such a [Sonnet RX 5500 XT](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30872439) AMD Navi GPU in iMac11,3. There is also a RX5700XT version of the Sonnet Puck, possibly one can find such a card in a few months cheaply on eBay...
A full report about the cards from China can be found on the post following the ROM link below in the table.


This GPU generation named NAVI need macOS 10.15.5 Catalina minimum.

Card | Boot Screen | Brightness Control | 21.5/27/MXM | Heat Sink Mod | OGL | MET
-- | -- | -- | -- | -- | -- | --
RDNA 1: |   |   |   |   |   |  
RX5700XT | yes (OpenCore) |   | no/yes/A | 3 pipe |   |  
Navi 14: |   |   |   |   |   |  
RX5500XT | yes (OpenCore / EFI) | yes (OpenCore / HW) | no/yes/B | absolutely! 3 pipe | 2729 | 233

<span style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(33, 33, 33); color: rgb(33, 33, 33); font-family: Verdana, Arial, sans-serif; font-size: 14px; background-color: rgb(250, 250, 250); float: none; display: inline !important;"></span><br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><br class="Apple-interchange-newline">Card	INFO	Boot Screen	Brightness Control	21.5/27/MXM	Heat Sink Mod	OGL	MET
RDNA 1:							
RX5700XT		yes ([OpenCore](https://github.com/dortania/OpenCore-Legacy-Patcher))		no/yes/A	3 pipe		
Navi 14:							
RX5500XT	[Info](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31815505)	yes ([OpenCore](https://github.com/dortania/OpenCore-Legacy-Patcher) / EFI)	yes ([OpenCore](https://github.com/dortania/OpenCore-Legacy-Patcher) / HW)	no/yes/B	absolutely! 3 pipe	2729	233
The China RX5500XT is the ultimative GPU to be used in iMac12,2 systems. It offers support for at least two external display and highest performance ever measured here.

Valley results were really similar regardless which resolution and quality I picked ( 2560x1440, normal 2455, ultra 2066 ) and (1920x1080 normal 2729, high 2371, ultra 2396). This is surely different from all other cards we ever had tested.

## Which heat sinks can I use?

If you look closely into the GPU tables you will find a row named Heat Sink which indicates both the compatibility with your system (21,5 or 27) and if there is a physical modification using a Dremel needed. Since most people miss this crucial information I decided to collect it and put it here together again:

Heat Sink Type | Thermal Design Power (TDP) | iMac Models (source)
-- | -- | --
MXM-A | 35W | used in all supported iMac models
MXM-B until mid 2010 | 50W | 27 iMac10,1+iMac11,1+iMac11,3
MXM-B mid 2011 | 75W | only 27 iMac12,2

The MXM3 slot can handle enough current to provide 75W sustained in 27" models. So you can mix and match heat sink and cards between those bigger iMacs.

Solving this riddle from the other side one can list cards in the same TDP range:

Thermal Design Power (TDP) | Card Name
-- | --
<= 35W | K1000M, K1100M, K2000M, AMD M4000, K2100M, AMD M5100, AMD W5170M
35W < TPD < 50W | AMD WX4130, AMD WX4150, AMD WX4170, AMD WX3200, AMD M6000
= 75W | all other MXM-B cards listed here in the GPU tables

All MXM-A cards will run on MXM-A heat sinks but you will observe higher fan speed needed compared with using the very same card type on a bigger MXM-B heat sink. The bigger the sink the more effective it will dissipate the heat. If you have a bigger sink please use it!

Please note the AMD M6000 and AMD WX4170 are full sized MXM-B cards and will not fit properly into 21.5 iMac models. [@internetzel](https://forums.macrumors.com/members/959462/) reduced the TPD of the RX480 to 67W just because users experienced shut downs in long gaming sessions. The fans cannot remove the heat from the iMac through the small holes in the top and bottom.

One can - of course - drill bigger holes into the bottom (air input) and top (heat exhaust) to avoid this.

BTW:
Do not place the iMac in front of a south directed windows - the heat of the summer and the sun will do the job even with low load on the card. People living in non moderate climate zones will know what I mean.
