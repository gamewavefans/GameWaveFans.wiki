NOTE: where I've said z=zlib, it might refer to z=zapit (the company)...
- Data/
  - game.zbc
    - zlib compressed byte code
  - app_sdram_(3/a).cat.bin
- Fonts/
  - [str].dat
  - [str].zbm
    - zlib compressed bit map (fonts, probably)
- IFrames/
  - MPEG sequences for loading(?)
- Images/
  - zlib compressed bit map (images, probably)
- Movies/
  - MPEG sequences
- Sounds/
  - zlib compressed waveform (wav, probably)
- gamewave.diz
  - provides loader information of some kind

(this is from VeggieTales but should be generic enough)

To expand on my confusion about whether the "z"s are, there is typically zlib as a compression mechanism but there isn't an obvious file header (which is sensible considering they were dealing with their own format I'd assume).

## gamewave.diz
(from Lock 5)
```
[global]
appname=wilds
appfile=/Data/game.zbc
version=1.01.5bailr

[platform]
board=3
engine=/Data/app_sdram_3.cat.bin
version=0.11.3.65nhfs
```

We're currently assuming app_sdram_[board].cat.bin gets loaded first, and then provides the in-memory loader for lua.