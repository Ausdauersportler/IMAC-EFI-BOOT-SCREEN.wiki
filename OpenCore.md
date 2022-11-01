### How to test EG2 vBIOS version without iMac firmware EG2 mod

Within the EG2 subfolder you can find both EFI drivers fetched from an 2017 iMac firmware named [CoreEG2_x64.efi](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/EG2/CoreEG2_x64.efi) and [EDIDParser_x64.efi](https://github.com/Ausdauersportler/IMAC-EFI-BOOT-SCREEN/blob/main/EG2/EDIDParser_x64.efi).

Simply add both files to the Drivers folder of your OpenCore installation. For each driver add entry within the config.plist to the OpenCore UEFI/Drivers section next to OpenCanopy and friends and finally set the value to true of the already existing variable named ReconnectGraphicsOnConnect. The config.plist would partially look like this, here the CoreEG2_x64.efi and EDIDParser_x64.efi entries in UEFI/Drivers

```
                        <dict>
                                <key>Arguments</key>
                                <string></string>
                                <key>Comment</key>
                                <string></string>
                                <key>Enabled</key>
                                <true/>
                                <key>Path</key>
                                <string>EDIDParser_x64.efi</string>
                        </dict>
                        <dict>
                                <key>Arguments</key>
                                <string></string>
                                <key>Comment</key>
                                <string></string>
                                <key>Enabled</key>
                                <true/>
                                <key>Path</key>
                                <string>CoreEG2_x64.efi</string>
                        </dict>
```

OpenCore will load these drives instead loading both drivers during the early the boot process. Since the EFI Boot Picker has already passed when OpenCore can load those drivers you cannot get the EFI Boot Picker working this way. But the graphics card flashed with EG2 drivers will work.

