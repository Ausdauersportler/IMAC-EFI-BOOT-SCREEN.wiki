## Software Tools

### ATOMTableResize

When the legacy part has a full size of 128 blocks any change of the data tables made with tool makes a nasty bug appearing: If you parse visually the header of the legacy BIOS with the Hex Fiend tool you spot easily the PCIR signature. At position `14` (`0xE`) the byte normally set to `00`, but the tool changes it to an invalid value of `FF` and the checksum value is calculated including this wrong byte. The checksum value is stored at location `0x21`. 

Use the known AMD BIOS checksum tools to get the correct value.

(Converting a single byte of `00` into `FF` should add a value of 1 to the XOR generated CRC value. If you revert this change subtract the same 1 from the CRC value stored at absolute location `0x21` in the BIOS header (CRC hex calculation rules apply, i.e. 0x0 - 0x1 = 0xFF)).
