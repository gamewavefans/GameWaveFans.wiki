- CPU: MediaMatics 8611
- CPU Architecture: MIPS ~~-X~~ (we saw a CV [1] and read into it too far)
- Flash: 2MiB Flash (S29AL016D70TFI02)
- RAM: 16MiB DRAM (can run at 100-166MHz, speed here unknown) (is42s32400b-6tl)
(please expand)
- EEPROM: 

The GameWave uses Nucleus RTOS as a base operating system.

The binary seem to be MIPS Big Endian 32-bit. Rizin appears to handle this correctly (many thanks to user deroad in rizinorg mattermost for your help on this!).

Binary executables appear to map out to `0x80600000` on Lock 5 disc.

[1] https://stevedefrisco.com/engineering.htm - not specific to GameWave (1996-2003 section).

# Firmware
Firmware is kept in the 2MiB flash memory.
Base address should be set to `0x9FC00000`, at least that's what Ghidra accepts and happily loads assembly.

After the assembly data there is a 0x1234567887654321 header and list of files:

|type|data|
|-|-|
|long|0x`12 34 56 78 87 65 43 21`|
|uint| fileCount|
|fileDescriptor[fileCount]| each fileDescriptor consists of 40 char filename (null terminated), uint with offset (relative to the fileCount start), and uint with file size|
|char[]|files data|


File size in the fileDescriptor can go through EOF, if observed in upgrade data, as it is smaller than the Flash capacity