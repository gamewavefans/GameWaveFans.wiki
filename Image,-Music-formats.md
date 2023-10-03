zbm and zwf headers are in little endian, the packed data is in big endian
zbm - images:
- 0x10 - width - 4B
- 0x14 - height - 4B
- 0x24 - packed size - 4B
- 0x28 - unpacked size - 4B

zwf - sound:
- 0x4 - number of samples - 2B
- 0xC - packed size - 4B
- ~~0x10 - unpacked size - 4B~~
- Sound is in signed 16-bit PCM Big Endian stereo 44100Hz format (at least the gong from Sudoku)
