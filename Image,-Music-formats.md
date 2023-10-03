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

dat - fonts:
TBD

Letter zap additionally contains files named `dic38.zdt, `lfreq.dat, `tag.mtx`:
`file` output:
* dic38.zdt: PDP-11 UNIX/RT ldp
* lfreq.dat: ASCII text, with very long lines (10011), with no line terminators
* tag.mtx:   Adobe Photoshop Color swatch, version 0, 4000 colors; 1st RGB space (0), w 0xbd0, x 0, y 0, z 0; 2nd RGB space (0), w 0x3137, x 0x3431, y 0x3035, z 0x3733

