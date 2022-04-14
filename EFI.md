This page contains just a short construction plan how to create an EFI vBIOS starting with the standard GOP vBIOS....
You may come back here to check it the detailed construction paged becomes too long to follow or the outline gets out of my hands during editing. Please note that this plan will mention tools, which will be explained later on within the real construction example. 

1. Save the original BIOS of a MXM card named `AMDGPU` to `AMDGPU-ORIG.rom`, e.g. saving the `W5170M` BIOS to a file named `W5170M-ORIG.rom`. Keep it and make all upcoming modifications of copies of that file.
2. Create a copy and rename it to `AMDGPU-GOP.rom`, e.g. `W5170M-GOP.rom`.
3. Check of this BIOS already contains a GOP part, if not add one manually or with a tool.
4. Create another copy of the `AMDGPU-GOP.rom` and rename it to `AMDGPU-iMac.rom` (e.g. `W5170M-iMac.rom`). Now adjust the OBJ_INFO module within the legacy part of the BIOS to make the backlight of the internal iMac LCD work and test it on the iMac. This is a tricky operation.
5. Find the firmware of an Apple Mac system which uses the same AMD GPU family (here the MacBookPro12,1 2015). Extract the graphics driver EFI module from this firmware and save it using the GPU family name, here `VenusEG2.efi`.
6. Modify the module by changing the FrameBuffer name and save the modified file with the new name M370.efi (this is the name of the GPU within macOS when asking the system_profiler). 
7. to be continued
