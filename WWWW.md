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

### Support for: iMac9,1 24" and iMac10,1 21,5

All details about LVDS support can be found in this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31995643). Please also read this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-31995643) to understand how to setup OpenCore through OLCP in advance to boot macOS properly.

There are different versions for iMac10,1 (EnableGop-LVDS) and iMac9,1 (EnableGop91-LVDS) - please check carefully which version you need. The bigger MXM-B cards will only fit into the 24" iMac9,1 with GT130 or ATI 4850 card. This GPU generation named GCN1-3 need macOS 10.10 minimum.

Modern graphics cards like GCN4 generation and later lack hardware support for LVDS signals. So we will not see any GCN4 cards with LVDS BIOS. But there is a hardware hack for the iMac9,1 and iMac10,1 to connect the internal LCD with a [display driver board](https://www.ifixit.com/Answers/View/213674/iMac+dead.+used+as+a+monitor+lcd+panel), rerouting the connector trough the memory door to the miniDP port. This makes the internal panel working as an external one and thus supports more recent GCN4 and NVIDIA cards - but without any brightness control. If you find a controller board with DCC tools like MonitorControl will work. Since the EFI picker will also show up on the externally connected internal display you could have everything what you want.

Cards can have different VRAM, please download the version matching your card.

Card | BIOS | Boot Screen | Brightness Control | 21.5/24/MXM | Heat Sink Mod | OGL | MET
-- | -- | -- | -- | -- | -- | -- | --
Venus family: |   |   |   |   |   |   |  
AMD M4000 | BIOS | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 809 | 19
AMD M6000 | BIOS | yes (EFI) | yes (natively) | no/yes/B | 24 iMac9,1 only | 1010 | 30
AMD M5100 | BIOS | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 983 | 31
AMD W5170M | BIOS | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 932 | 30
AMD M6100 | BIOS | yes (EFI) | yes (natively) | no/yes/B | 24 iMac9,1 only | 1300 | 45
AMD W6170M | BIOS | yes (EFI) | yes (natively) | no/yes/B | 24 iMac9,1 only | 1500 | 45

The W6170M overheats the iMac9,1 on long Valley or gaming runs. So it is a working option unless you are abusing it. The older C2D CPU limits OpenGL test results while metal results remain the same.

### Support for: iMac10,1 27" - iMac11,1 - iMac11,2 - iMac11,3 only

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

#### GPU table

Card | INFO | Boot Screen | Brightness Control | 21.5/27/MXM | Heat Sink Mod | OGL | MET
-- | -- | -- | -- | -- | -- | -- | --
Venus family: |   |   |   |   |   |   |  
AMD M4000 | Info | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 809 | 19
AMD M6000 | Info | yes (EFI) | yes (natively) | no/yes/B | yes, 2 pipe MXM-B | 1010 | 30
AMD M5100 | Info | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 983 | 31
AMD W5170M | Info | yes (EFI) | yes (natively) | yes/yes/A | no, special install | 932 | 31
Saturn family: |   |   |   |   |   |   |  
AMD M6100 | InfoInfo | yes (EFI) | yes (natively) | no/yes/B | yes, 2 pipe MXM-B | 1024 | 30
AMD W6170M | Info | yes (EFI) | yes (natively) | no/yes/B | yes, 3 pipe special install | 1805 | 57
AMD W6150M & E8870 | InfoInfo | yes (EFI) | yes (natively) | no/yes/B | yes, 3 pipe special install |   |  
Tonga family: |   |   |   |   |   |   |  
AMD W7170M | Info | yes (EFI) | yes (natively) | no/yes/B | yes, 3 pipe |   |  
AMD S7100X | InfoInfo | yes (EFI) | no (hw mod needed) | no/yes/B | yes, 3 pipe | 1812 | 86

OGL column: OpenGL performance based on the [Unigine Valley](https://docs.google.com/spreadsheets/d/1-sV4vxvmq30jvjIo3iXxe42LJjv2qRwVtVWCjobhxLI/edit?usp=sharing) score from this [table](https://docs.google.com/spreadsheets/d/1-sV4vxvmq30jvjIo3iXxe42LJjv2qRwVtVWCjobhxLI/edit?usp=sharing).

MET column: Metal performance based on [MetalBench](https://github.com/Alia-Traces/MetalBench/releases/download/v2.0-beta.1/MetalBench_2.0b1.zip) score from the [table](https://docs.google.com/spreadsheets/d/1A7H3O9AMEREvZz1yEOmf5I0L202gJ4TEQZdIioUMzSM/edit?usp=sharing).

Heat Sink Mod AMD MXM-B: Take a look at this [post](https://forums.macrumors.com/threads/2011-imac-graphics-card-upgrade.1596614/post-30434959) - and these cards do not fit in smaller 21.5 models
