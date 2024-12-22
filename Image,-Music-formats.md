zbm and zwf headers are in little endian, the packed data is in big endian
zbm - images:
- 0x01 - texture version, has to be `1` - 4B
- 0x04 - texture type, `1` for `TEXTURE_OSD` (all textures) - 4B
- 0x08 - (seen: 4 for ??? 100 for ARGB8888) - 4B
- 0x0C - bpp 2 or 4 - 4B
- 0x10 - width - 4B
- 0x14 - height - 4B
- 0x18 - set to 0 - 4B
- 0x1C - set to 0 - 4B
- 0x20 - set to 1 - 4B
- 0x24 - packed size - 4B
- 0x28 - unpacked size - 4B
- 0x2C - set to 0 - 4B
- 0x30 - packed zlib data -  until EOF
  - each pixel is stored in 2 bytes, big endian, possibly each two pixels are swapped or somehow intertwined
  - the game mentions "4633", this looks like correct-ish packing of 4 values into each two bytes

zwf - sound:
- 0x4 - number of samples - 4B
- 0x08 - 1 - 4B
- 0xC - packed size - 4B
- ~~0x10 - unpacked size? - 4B~~
- Sound is in signed 16-bit PCM Big Endian stereo 22050Hz format (at least the gong from Sudoku)

Video:
```bash
ffmpeg -i "bad_apple.webm" -y -c:v mpeg2video -r 30000/1001 -pix_fmt yuv420p -vf "scale=720x480,setdar=4/3" -c:a mp2 "gamewave_bad_apple.mpg"
```