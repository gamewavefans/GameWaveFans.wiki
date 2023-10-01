- CPU: MediaMatics 8611
- CPU Architecture: MIPS ~~-X~~ (currently unconfirmed, but opcodes do not match with MIPS-X) [1]
- Memory:
(please expand)

The GameWave uses Nucleus RTOS as a base operating system.

The binary seem to be compatible with MIPS Big Endian 32-bit, just with a smaller instruction set. Rizin appears to handle this correctly (many thanks to user deroad in rizinorg mattermost for your help on this!).

Binary executables appear to map out to `0x80600000` on Lock 5 disc.

[1] https://stevedefrisco.com/engineering.htm - not specific to GameWave (1996-2003 section).