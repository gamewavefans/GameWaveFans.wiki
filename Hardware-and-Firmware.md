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